# Nginx Gabo Channel

Página de prueba llamativa para video/demo, servida con Nginx dentro de Docker.

## Características

- Nginx escuchando internamente en el puerto `8080`
- Página estática con diseño entretenido
- Dockerfile incluido
- Docker Compose incluido
- Network Docker llamada `web`
- Healthcheck en `/health`

## Ejecutar

```bash
docker compose up -d --build
```

Abrir:

```text
http://localhost:8080
```

## Ver estado

```bash
docker compose ps
curl http://localhost:8080/health
```

## Detener

```bash
docker compose down
```

## Archivos

```text
.
├── Dockerfile
├── docker-compose.yml
├── nginx/default.conf
└── src/index.html
```
