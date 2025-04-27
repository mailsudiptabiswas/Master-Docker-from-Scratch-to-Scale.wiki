# Troubleshooting Common Issues

| Problem | Solution |
|:--------|:---------|
| Grafana not starting | Check port 3000 availability |
| Prometheus not scraping | Validate `prometheus.yml` targets |
| Loki not receiving logs | Check Fluent Bit container |
| Healthcheck failures | Use `docker ps` and inspect container health status |

## Logs
View container logs:
```bash
docker logs <container_id>
```
## Check Docker Health Status
```bash
docker ps --format '{{.Names}} - {{.Status}}'
```