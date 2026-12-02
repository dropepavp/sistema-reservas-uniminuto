# Changelog

Todos los cambios relevantes de este proyecto se documentan en este archivo.
El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y el proyecto usa [Versionado Semántico](https://semver.org/lang/es/).

## [1.2.0] - 2026-11-30 (Entrega final)

### Agregado
- Workflow de GitHub Actions (`.github/workflows/ci.yml`): construye los contenedores, ejecuta la prueba de red y limpia el entorno en cada push y pull request.
- Pipeline de CircleCI (`.circleci/config.yml`): mismo flujo de construcción y prueba, y publicación de la imagen en GitHub Container Registry con las etiquetas `latest` y el hash del commit.
- Secretos de los servicios en la nube (`POSTGRES_PASSWORD`, `GHCR_TOKEN`, `GHCR_USER`) guardados como variables de entorno del servicio, nunca en el código.

### Corregido
- Error `denied` al publicar en GHCR: se ajustaron los permisos del token (`write:packages`).
- Rama temporal `circleci-project-setup` eliminada tras sincronizar la configuración con `main`.

## [1.1.0] - 2026-11-24 (Entrega 2)

### Agregado
- `Jenkinsfile` con las etapas Checkout, Build Containers y Test & Verification, y bloque `post` (success y failure).
- Disparo automático con Poll SCM (`H/5 * * * *`).
- Credencial `db-password` (Secret text) en Jenkins, usada con `credentials('db-password')`.
- Jenkins en contenedor (`jenkins/jenkins:lts`, volumen `jenkins_home`, socket de Docker) con Docker CLI y Compose instalados.

### Corregido
- Build #3: error `docker: not found` (127) por falta del cliente de Docker en la imagen oficial de Jenkins.
- Build #15: conflicto de nombres de contenedores; se agregó `docker rm -f` y `docker compose down --volumes --remove-orphans` antes de construir.
- `ModuleNotFoundError` en el script de verificación: se definió `PYTHONPATH=/app`.

## [1.0.0] - 2026-11-10 (Entrega 1)

### Agregado
- Dos contenedores con Docker Compose: `reserva_web` (Flask, `python:3.11-slim`) y `reserva_db` (PostgreSQL 15 Alpine).
- Red `reserva_network`, volumen `reserva_db_data` y healthcheck de la base de datos.
- Script `scripts/verify_docker_network.py` que prueba la comunicación entre contenedores por el nombre del servicio `db`.
- `Dockerfile`, `.dockerignore`, `.env.example` y `README.md`.

[1.2.0]: https://github.com/dropepavp/sistema-reservas-uniminuto/releases/tag/v1.2.0
[1.1.0]: https://github.com/dropepavp/sistema-reservas-uniminuto/releases/tag/v1.1.0
[1.0.0]: https://github.com/dropepavp/sistema-reservas-uniminuto/releases/tag/v1.0.0
