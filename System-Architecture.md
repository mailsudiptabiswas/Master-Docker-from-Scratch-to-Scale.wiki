# System Architecture

**Architecture Overview:**

- **Prometheus** scrapes metrics from cAdvisor and Node Exporter
- **Grafana** visualizes metrics and logs
- **Loki** ingests logs shipped by **Fluent Bit**
- **Alertmanager** handles alert notifications (email/Slack)

**Services:**
- App ➔ Health Monitored
- cAdvisor ➔ Container Metrics
- Node Exporter ➔ Host Metrics
- Fluent Bit ➔ Log Collection
- Loki ➔ Log Storage
- Prometheus ➔ Metrics Storage
- Grafana ➔ Visualization
- Alertmanager ➔ Alert Routing
