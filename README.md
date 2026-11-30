# Integrantes del grupo
Agustin Salcedo, Juan Pablo Cañada, Nicolas Martínez, Carlos Reta, Santiago Miscovich

## Arquitectura

El sistema está compuesto por **dos microservicios**, un gateway y una base de datos, todo levantado con Docker Compose:

```mermaid
flowchart LR
    Cliente(["Cliente"]) -->|"puerto 80"| T["Traefik<br/>gateway y rate limit"]
    T -->|"/orchestrator/*"| O["orchestrator_service<br/>FastAPI"]
    T -->|"el resto de las rutas"| D["document_service<br/>FastAPI"]
    O -->|"HTTP con Retry y Circuit Breaker"| D
    D --> M[("MongoDB")]
```

| Pieza | Qué hace | Contenedor |
|---|---|---|
| **Traefik** (puerto 80) | Gateway único de entrada. Enruta el tráfico a cada microservicio y aplica rate limiting por IP (responde `429 Too Many Requests` a quien mande demasiados pedidos por segundo). | `traefik_gateway` |
| **document_service** (FastAPI) | Extracción de texto de PDFs y persistencia de documentos en MongoDB. Responde en `/documents`, `/health` y `/docs`. | `document_service` |
| **orchestrator_service** (FastAPI) | Coordina llamadas a otros microservicios. Hoy consulta el estado de `document_service`. Responde en `/orchestrator`. | `orchestrator_service` |
| **MongoDB** (puerto 27017) | Base de datos de documentos. | `proyecto_desarrollo_db` |
| **Consul** (puerto 8500) | Registro de servicios y panel de salud, en modo desarrollo. Hace un health check HTTP a cada microservicio (declarados en `consul/services.json`). Solo observa: ningún servicio depende de él, y los microservicios se siguen encontrando por el DNS de Docker (nombre del contenedor). | `consul` |

Todo el tráfico externo debe entrar por Traefik (`http://localhost`, **sin** `:8000`). Los microservicios no exponen su puerto hacia afuera.

Los contenedores de los microservicios corren con un usuario sin privilegios (`appuser`), no como root.

### Servicios vs. microservicios

Se distingue entre las **unidades desplegables** (microservicios) y la **capa de lógica de negocio** (servicios) que vive dentro de cada una:

- **Microservicio:** programa independiente, con su propio repositorio, Dockerfile, dependencias, tests y contenedor. Se puede versionar, construir, reiniciar o desplegar sin tocar al otro.
- **Servicio:** la capa `services/` interna de cada microservicio. Contiene las reglas de negocio y se apoya en repositorios (acceso a datos) o clientes (llamadas a otros microservicios).

### Repositorios (Codebase — 12-Factor App, Factor I)

Cada microservicio es una app independiente con **su propio repositorio y su propio
historial de versionado**; este repo (`proyecto_desarrollo`) es la infraestructura
que los orquesta, no contiene código de aplicación:

```
../document-service/        repo propio — core · models · schemas · repositories · services · routes
../orchestrator-service/     repo propio — core · schemas · clients · services · routes
../proyecto_desarrollo/      este repo — docker-compose.yml, Traefik, Consul, k6-tests (infraestructura)
```

Un solo codebase compartido por varias apps desplegables (como era antes, con
los dos microservicios dentro de `microservices/` en este mismo repo) es
exactamente lo que 12-Factor considera incorrecto para Factor I: la
correlación tiene que ser 1 a 1 entre codebase y app. `document-service` y
`orchestrator-service` se clonan como carpetas **hermanas** de esta:

```
algun-directorio/
├── document-service/
├── orchestrator-service/
└── proyecto_desarrollo/      (acá, con docker-compose.yml)
```

## Observabilidad y resiliencia

### Health checks

Cada microservicio distingue dos preguntas diferentes:

- **Liveness** (`live`): ¿el proceso está vivo? No consulta dependencias. Es lo que usa Docker para decidir si reinicia el contenedor.
- **Readiness** (`ready`): ¿puede atender pedidos ahora? Verifica sus dependencias y responde `503` si alguna falla.

| Microservicio | Endpoint | Qué verifica |
|---|---|---|
| document_service | `GET /health/live` | Proceso vivo. Devuelve versión y `uptime_seconds`. |
| document_service | `GET /health/ready` (alias: `/health`) | Hace ping a MongoDB (límite de 2 s). `503` si no responde. |
| orchestrator_service | `GET /orchestrator/health/live` | Proceso vivo. |
| orchestrator_service | `GET /orchestrator/health/ready` | Consulta el readiness de `document_service`. `503` si no está listo. |
| orchestrator_service | `GET /orchestrator/status` | Estado del orquestador y de cada dependencia. |

El estado de una dependencia es `ready`, `not_ready` (responde pero no puede atender), `unreachable` (no se pudo conectar) o `circuit_open` (el Circuit Breaker está abierto).

Docker Compose usa `healthcheck` en los tres servicios y arranca en orden: MongoDB, luego `document_service`, luego `orchestrator_service`.

### Retry

Cuando el orquestador llama a otro microservicio y falla algo pasajero, reintenta antes de rendirse:

- Hasta **3 intentos** en total, con espera exponencial: 0,2 s, 0,4 s, etc. (tope de 2 s, más un pequeño margen aleatorio).
- Solo se reintentan errores de red, timeouts y respuestas `5xx`. Los `4xx` no se reintentan: el pedido está mal y fallaría igual.
- Los `POST` solo se reintentan si el pedido **nunca llegó** al servidor (no se pudo conectar). Si ya llegó, repetirlo podría duplicar la operación.

### Circuit Breaker

Si un microservicio viene fallando, insistir solo empeora las cosas: los pedidos se acumulan esperando. El Circuit Breaker corta la comunicación y responde al instante hasta que haya motivos para volver a intentar.

```mermaid
stateDiagram-v2
    [*] --> Cerrado
    Cerrado --> Abierto: 5 fallos seguidos
    Abierto --> SemiAbierto: pasan 30 segundos
    SemiAbierto --> Cerrado: el intento de prueba sale bien
    SemiAbierto --> Abierto: el intento de prueba falla
```

- **Cerrado:** funciona normal y cuenta los fallos seguidos.
- **Abierto:** rechaza los pedidos al instante, sin llamar al servicio caído (`circuit_open`).
- **Semiabierto:** pasado el tiempo de recuperación, deja pasar **un solo** pedido de prueba.

Una llamada cuenta como un único fallo aunque haya agotado sus reintentos. Los `4xx` no abren el circuito, porque indican que el servicio está vivo.

### Límites

| Límite | Dónde | Valor |
|---|---|---|
| **Rate limit** | Traefik, por IP de origen | 10 pedidos/seg de promedio, ráfaga de hasta 20. El exceso recibe `429`. |
| Timeout de conexión | Orquestador → `document_service` | 2 s |
| Timeout de lectura | Orquestador → `document_service` | 5 s |
| Recibir el pedido completo | Traefik (`readTimeout`) | 30 s |
| Tener lista la respuesta | Traefik (`writeTimeout`) | 60 s |
| Conectarse a un microservicio | Traefik (`dialTimeout`) | 5 s |
| Que el microservicio empiece a responder | Traefik (`responseHeaderTimeout`) | 30 s |

Cada microservicio define su propio middleware de rate limit en el compose. Así, si uno se cae, el otro sigue siendo accesible y puede informar el estado de su dependencia.

### Configuración

Todo se ajusta con variables de entorno del `orchestrator_service` en `docker-compose.yml`:

| Variable | Qué controla | Valor por defecto |
|---|---|---|
| `DOCUMENT_SERVICE_URL` | Dirección de `document_service` | `http://document_service:8000` |
| `CONNECT_TIMEOUT_SECONDS` | Espera máxima para conectarse | `2` |
| `REQUEST_TIMEOUT_SECONDS` | Espera máxima de lectura | `5` |
| `RETRY_MAX_ATTEMPTS` | Intentos totales (1 = sin reintentos) | `3` |
| `RETRY_BACKOFF_SECONDS` | Espera base entre intentos (se duplica) | `0.2` |
| `CIRCUIT_FAILURE_THRESHOLD` | Fallos seguidos para abrir el circuito | `5` |
| `CIRCUIT_RECOVERY_SECONDS` | Segundos hasta el intento de prueba | `30` |

## Instalación y Ejecución

### 1. Requisitos Previos
* Docker Desktop instalado y corriendo.
* (Opcional, solo si querés correr la app sin Docker para desarrollo) uv y Python 3.12+.
* k6 para correr las pruebas de carga.

### 2. Clonar los 3 repos como carpetas hermanas
```bash
git clone https://github.com/Rivernic/document-service.git
git clone https://github.com/Rivernic/orchestrator-service.git
git clone https://github.com/agussalcedo/proyecto_desarrollo.git
```

### 3. Configurar credenciales de MongoDB
Mongo no tiene password por defecto; el stack falla explícito si falta el `.env`:
```bash
cd proyecto_desarrollo
cp .env.example .env
```
Editar `.env` y reemplazar `MONGO_ROOT_PASSWORD` por algo largo y aleatorio.
`.env` está en `.gitignore`: nunca se commitea.

### 4. Levantar todo el stack (Traefik + microservicios + MongoDB + Consul)
```bash
docker-compose up --build -d
```

Verificar que los 5 contenedores estén arriba (los microservicios pueden tardar unos segundos en pasar a `healthy`):
```bash
docker ps
```

Deberías ver `traefik_gateway`, `document_service`, `orchestrator_service`, `proyecto_desarrollo_db` y `consul`.

### 5. Probar que funciona
```bash
curl http://localhost/health/ready
curl http://localhost/orchestrator/status
```
El primero debería responder `"status":"ready"` con `"database":"up"`. El segundo, `"orchestrator":"online"` con `document_service` en `ready`.

Páginas útiles:
- `http://localhost/docs`: documentación interactiva de `document_service`.
- `http://localhost/orchestrator/docs`: documentación interactiva del orquestador.
- `http://localhost:8080`: dashboard de Traefik (routers, servicios y middlewares).
- `http://localhost:8500`: panel de Consul (servicios registrados y estado de sus health checks).

### 6. Correr las pruebas de carga con k6
```bash
k6 run k6-tests/health_test.js
```

Esto simula una rampa de carga (10 → 33 → 50 usuarios virtuales concurrentes) contra `http://localhost/health`, pasando por Traefik. Resultados esperados:
- Con tráfico moderado: mayoría de respuestas `200 OK`.
- Al superar el límite configurado en Traefik (10 peticiones/seg promedio por IP): empiezan a aparecer respuestas `429 Too Many Requests`, lo cual confirma que el rate limiting está funcionando.
- Los *thresholds* configurados en el script marcan la prueba como fallida si el percentil 95 de tiempo de respuesta supera 1 segundo, o si más del 10% de los pedidos falla.

### 7. Desarrollo local sin Docker (opcional)
Cada microservicio corre y testea de forma independiente desde su propio repo
(ver su README): típicamente `pip install -r requirements-dev.txt`, levantar
`mongo` suelto con `docker-compose up -d mongo` desde acá si hace falta, y
`uvicorn ... --reload` / `pytest -v` dentro del repo del servicio. En ese modo
la API queda en `http://localhost:8000` directo (sin pasar por Traefik), útil
solo para desarrollo rápido.

## 12-Factor App

| # | Factor | Cómo se cumple |
| --- | --- | --- |
| I | Codebase | Un repo por app desplegable: [`document-service`](https://github.com/Rivernic/document-service), [`orchestrator-service`](https://github.com/Rivernic/orchestrator-service). Este repo es solo infraestructura. |
| II | Dependencies | Cada servicio declara sus dependencias en su propio `requirements.txt` (directas) + `requirements.lock.txt` (árbol completo resuelto, incluye transitivas) — el Docker build instala desde el lock, no desde el `requirements.txt` suelto, para que una dependencia de una dependencia no cambie de versión entre un build y otro sin que nadie lo note. `requirements-dev.txt` aparte para tests. Sin lockfile raíz compartido entre apps (cada repo el suyo). |
| III | Config | Credenciales y URLs por variable de entorno (`.env`, gitignoreado); el compose falla explícito si falta algo, nunca arranca con un default inseguro. También el log level de Traefik y los valores del rate limit son `${VAR:-default}`, no quedan pisados a un solo valor para todos los entornos. |
| IV | Backing services | Mongo se referencia por `MONGO_URL`; cambiarlo (otro host, otra instancia) no toca código. |
| V | Build, release, run | Dockerfile separa instalar dependencias (build, desde el lockfile) de `CMD uvicorn` (run); la config se inyecta recién al correr el contenedor, nunca queda horneada en la imagen. El CI tagea cada imagen con el SHA del commit (`document-service:<sha>`), así cada build queda identificado — la base para poder versionar releases y, eventualmente, volver atrás. |
| VI | Processes | Sin estado en disco ni en memoria compartida entre requests: el PDF se procesa en memoria (`pdf_processor.py`) y todo lo persistente vive en Mongo. |
| VII | Port binding | Cada servicio es su propio servidor HTTP (Uvicorn/FastAPI) vía `EXPOSE`, no depende de un servidor externo inyectado en runtime. |
| VIII | Concurrency | `document_service`/`orchestrator_service` sin `container_name` fijo: escalan con `docker compose up --scale document_service=2`, Traefik enruta por labels, no por nombre de contenedor. |
| IX | Disposability | `CMD` en formato exec (no shell): Uvicorn recibe señales directo y cierra prolijo; arranque rápido, sin estado que migrar. |
| X | Dev/prod parity | Mismo backing service (Mongo en Docker) en desarrollo y en el stack completo; versiones pineadas (`mongo:7.0`, no `latest`) para que no varíen entre máquinas del equipo. |
| XI | Logs | Cada servicio escribe a stdout/stderr; Docker lo captura (`json-file`, rotación 10 MB × 3) — ninguno escribe o rota archivos de log por su cuenta. Traefik además emite access log en JSON (un registro por pedido: host, path, status, duración), no solo su log interno. |
| XII | Admin processes | Tareas puntuales corren como proceso aparte, contra el MISMO código y config que la app real — no un script suelto con su propia conexión. Ejemplo real: `docker compose run --rm document_service python -m app.scripts.manage_indexes` (reutiliza `ensure_indexes()` y la config de `app.core.database`, la misma que usa el servicio al arrancar). |

Para demostrar el Factor VIII en vivo durante la defensa:
```bash
docker compose up --build -d --scale document_service=2
docker compose ps   # dos contenedores document_service, Traefik ya balancea entre los dos
```

## Cómo probar los patrones a mano

**Circuit Breaker y Retry.** Apagá `document_service` y consultá el estado del orquestador:
```bash
docker stop document_service
```
Refrescá `http://localhost/orchestrator/status` unas 6 veces: las primeras 5 muestran `unreachable` (cada una reintentó antes de rendirse) y la sexta muestra `circuit_open` al instante. Para recuperarlo:
```bash
docker start document_service
```
Después de unos 30 segundos (con el servicio ya `healthy`), el estado vuelve a `ready`.

**Health con la base caída.**
```bash
docker stop proyecto_desarrollo_db
```
`http://localhost/health/ready` responde `503` con `"database":"down"`. Con `docker start proyecto_desarrollo_db` vuelve a `ready`.

**Rate limit.** En PowerShell, 40 pedidos seguidos y un conteo por código de respuesta:
```powershell
1..40 | ForEach-Object { try { (Invoke-WebRequest http://localhost/health/live -UseBasicParsing).StatusCode } catch { $_.Exception.Response.StatusCode.value__ } } | Group-Object | ForEach-Object { "$($_.Name): $($_.Count)" }
```
Se esperan respuestas `200` y algunas `429`.
