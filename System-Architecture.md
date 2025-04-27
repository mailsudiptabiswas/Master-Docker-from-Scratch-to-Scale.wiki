# System Architecture

![Architecture](../blob/main/A_digital_graphic_design_showcases_promotional_con.png)

- **Prometheus** scrapes metrics from exporters
- **Grafana** visualizes data
- **Fluent Bit** ships logs to **Loki**
- **Alertmanager** handles alert notifications