# Odoo ERP Server — Docker Compose Deployment

Enterprise Resource Planning (ERP) system deployed using Docker Compose
with Nginx as a reverse proxy and PostgreSQL as the database backend.

## Architecture

Internet
│
▼
┌─────────┐
│  Nginx  │  Reverse Proxy (port 8080)
└────┬────┘
│
▼
┌─────────┐     ┌──────────────┐
│  Odoo   │────▶│  PostgreSQL  │
│  ERP    │     │   Database   │
└─────────┘     └──────────────┘

## Services

| Service | Image | Role |
|---|---|---|
| nginx | nginx:alpine | Reverse proxy |
| odoo | odoo:17.0 | ERP application |
| postgres | postgres:15-alpine | Database |

## Prerequisites

- Docker Desktop

## How to Run

```bash
docker compose up -d
```

Access the application at http://localhost:8080

## How to Stop

```bash
docker compose down
```

## Key Concepts Demonstrated

- Multi-container orchestration with Docker Compose
- Nginx reverse proxy configuration
- Container networking and service discovery
- Persistent volume management for database
- Environment-based configuration