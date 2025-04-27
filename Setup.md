# Setup Instructions

## Prerequisites
- Ubuntu 20.04/22.04
- Docker Engine 20.10+
- Docker Compose Plugin

## Steps
1. Clone the Repository
2. Open ports (3000, 9090, 9100, etc.)
3. Start services:
   ```bash
   docker compose up -d --build
   ```

4. Access Grafana at `http://localhost:3000`