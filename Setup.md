# Setup Instructions

## Prerequisites
- Ubuntu 20.04 / 22.04
- Docker Engine 20.10+
- Docker Compose Plugin 2.5+
- Ports open: 3000, 9090, 9100, 8081, 3100, 8080

## Installation Steps
```bash
sudo apt update
curl -fsSL https://get.docker.com | sudo bash
sudo apt install docker-compose-plugin
```
```bash
git clone https://github.com/mailsudiptabiswas/Master-Docker-from-Scratch-to-Scale.git
cd docker-monitoring-logging-lab
docker compose up -d --build
````
