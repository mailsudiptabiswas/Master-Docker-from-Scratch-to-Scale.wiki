# Prometheus Alerts

## Configured Alerts:
- Node Down (Node Exporter offline)
- Docker Container Down (cAdvisor offline)
- High CPU Usage (>80% for 3 min)
- High Memory Usage (>80% for 3 min)
- Low Disk Space (<15% remaining)
- Application Heartbeat Missing
- Application Error Log Spike (10+ ERRORs per min)

## Notification Targets
- Email SMTP
- Slack Webhooks

Alert rules are defined inside `prometheus/alerts.yml`.  
AlertManager config in `alertmanager/alertmanager.yml`.
