# Troubleshooting

| Issue | Solution |
|:------|:---------|
| Grafana won't start | Check if port 3000 is already used |
| Prometheus cannot scrape | Validate `prometheus.yml` targets |
| Loki not receiving logs | Check Fluent Bit container logs |
| Unhealthy containers | Use Watchdog script to auto-restart |

## Check Docker Health Status
```bash
docker ps --format '{{.Names}} - {{.Status}}'
