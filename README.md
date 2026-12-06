# Server Monitoring with Prometheus and Grafana

Setup on a single Ubuntu machine:
- node_exporter (host metrics, bound to 127.0.0.1:9100)
- Prometheus (scrapes every 15s, 90d retention)
- Grafana in Docker (host network, bound to 127.0.0.1:3000)
- 9 alert rules (CPU, memory, availability)

Tested CPU alerts with stress-ng: pending -> firing -> resolved.
Alertmanager steps were skipped as per the assignment brief.

Secrets are not included. Copy grafana/.env.example to grafana/.env and set a password.

## Screenshot

![Grafana dashboard](screenshots/grafana-dashboard.png)
