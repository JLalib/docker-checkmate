# Checkmate 
Checkmate | Monitorización Uptime Servicios y Hosts. Alternativa a UptimeKuma.

Este repositorio contiene la configuración necesaria para desplegar
**Checkmate**, una plataforma moderna de **monitorización de uptime y
métricas de infraestructura**, utilizando **Docker Compose**.

Checkmate permite supervisar servicios, hosts y contenedores desde una
interfaz web centralizada.

Repositorio oficial: https://github.com/bluewave-labs/Checkmate

------------------------------------------------------------------------

## 🚀 Características

-   Monitorización de uptime
-   Métricas de infraestructura mediante agente
-   Dashboard web moderno
-   Backend y frontend integrados
-   Base de datos MongoDB
-   Integración con agentes remotos

------------------------------------------------------------------------

## 📁 Estructura recomendada

    .
    ├── compose.yml
    ├── uploads/
    └── mongo/

-   **uploads/** → archivos y assets
-   **mongo/** → base de datos

------------------------------------------------------------------------

## 🐳 docker-compose.yml (Servidor)

``` yaml
services:
  checkmate:
    image: ghcr.io/bluewave-labs/checkmate-backend-mono:latest
    container_name: checkmate
    restart: unless-stopped
    ports:
      - "52345:52345"
    environment:
      - CLIENT_HOST=http://IP-HOST-DOCKER:52345
      - UPTIME_APP_CLIENT_HOST=http://IP-HOST-DOCKER:52345
      - UPTIME_APP_API_BASE_URL=http://IP-HOST-DOCKER:52345/api/v1
      - UPTIME_ALLOWED_ORIGINS=http://IP-HOST-DOCKER:52345
      - UPTIME_APP_PUBLIC_ASSETS_URL=http://IP-HOST-DOCKER:52345/uploads
      - UPTIME_APP_UPLOAD_DIR=/app/uploads
      - JWT_SECRET=${JWT_SECRET}
      - DB_CONNECTION_STRING=mongodb://mongodb:27017/checkmate
    volumes:
      - ./uploads:/app/uploads
      - /var/run/docker.sock:/var/run/docker.sock:ro
    depends_on:
      - mongodb

  mongodb:
    image: mongo:6
    container_name: checkmate-mongo
    restart: unless-stopped
    command: ["mongod", "--quiet"]
    volumes:
      - ./mongo:/data/db
```

------------------------------------------------------------------------

## 🌐 Acceso

    http://TU-IP:52345

------------------------------------------------------------------------

## ▶️ Puesta en marcha

``` bash
docker compose up -d
```

------------------------------------------------------------------------

## 🛑 Parar

``` bash
docker compose down
```

------------------------------------------------------------------------

## 🔄 Actualizar

``` bash
docker compose pull
docker compose up -d
```

------------------------------------------------------------------------

## 📡 Agente Capture

``` yaml
services:
  capture:
    image: ghcr.io/bluewave-labs/capture:latest
    container_name: checkmate-agent
    restart: unless-stopped
    ports:
      - "59232:59232"
    volumes:
      - /etc/os-release:/etc/os-release:ro
    environment:
      - API_SECRET=test
      - GIN_MODE=release
```

------------------------------------------------------------------------

## 🔐 Seguridad

-   Generar un JWT_SECRET seguro
-   Usar reverse proxy si se expone a internet
-   Mantener MongoDB persistente

