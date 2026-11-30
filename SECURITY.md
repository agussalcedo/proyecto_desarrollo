# Seguridad

Este stack está preparado para demostraciones locales (clase, defensa oral),
no para producción.

## Superficie expuesta

- Traefik publica el entrypoint HTTP (`80`) y su dashboard (`8080`) solo en
  `127.0.0.1`: no quedan alcanzables desde la red del aula/wifi compartido.
  Lo mismo para el puerto de datos de Mongo (`27017`) y el de Consul (`8500`).
- El dashboard de Traefik corre con `api.insecure=true` (sin autenticación):
  aceptable atado a loopback para una demo, **no** para exponerlo a Internet.
- `document_service` y `orchestrator_service` exponen CRUD/estado sin
  autenticación propia: el único control de acceso hoy es "no estar expuesto
  a la red" + rate limiting (ver abajo). Pasar esto a producción real exige
  agregar autenticación y autorización a cada endpoint.
- Rate limiting en Traefik (`RATE_LIMIT_AVERAGE`/`RATE_LIMIT_BURST`, ver
  `.env.example`) limita pedidos por IP de origen; no es una defensa contra
  un atacante detrás de un proxy compartido ni reemplaza autenticación.

## Secretos

Las credenciales de Mongo (`MONGO_ROOT_USERNAME`/`MONGO_ROOT_PASSWORD`) viven
únicamente en `.env` (gitignoreado, nunca committeado) y se inyectan por
variable de entorno (Factor III). El compose falla rápido si falta `.env`
(`${VAR:?mensaje}`) en vez de arrancar con un default inseguro.

## Dependencias (vulnerabilidades)

El CI de `document-service` y `orchestrator-service` construye la imagen
Docker de cada servicio y la escanea con [Grype](https://github.com/anchore/grype)
(versión fijada) antes de darla por buena: una vulnerabilidad `critical` o
`high` con fix disponible rompe el build (`--fail-on high`); solo se exime lo
que la distro base ya declaró que no va a parchear
(`--ignore-states=wont-fix`). El reporte completo (JSON) queda como artifact
de cada corrida de CI.

Esto cubre las dependencias de Python (`requirements.lock.txt`, con versión
exacta por el lockfile — Factor II) y los paquetes del sistema operativo de
la imagen base. No reemplaza una revisión manual de CVEs con impacto real
sobre la aplicación: un hallazgo `high` en una librería del sistema que el
código nunca ejercita pesa distinto que uno en una dependencia que sí se usa
en el camino de un pedido.

## Estado persistido

MongoDB guarda los documentos en el volumen `mongo_data`. Ese volumen no
reemplaza un backup: `docker compose down -v` lo borra junto con todo lo
guardado. No hay replicación ni alta disponibilidad — un solo nodo de Mongo.

## Qué falta para producción real

Lo de arriba alcanza para una demo controlada. Antes de un despliegue real
haría falta, como mínimo: TLS (certificados válidos, no solo loopback),
autenticación/autorización en cada microservicio (hoy no hay ninguna),
retirar `api.insecure=true` del dashboard de Traefik, backups del volumen de
Mongo, y revisar cada hallazgo de Grype con su impacto real documentado (no
solo confiar en que el build no se rompió).
