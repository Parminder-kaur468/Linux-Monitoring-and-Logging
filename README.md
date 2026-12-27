# Linux Monitoring & Logging

> **Project status:** Starter documentation and Prometheus configuration are committed. No monitoring stack has been installed or connected to production hosts.

Observe Linux host health with metrics, dashboards, alerting and a structured approach to log collection.

## Portfolio overview
This project introduces host metrics collection with Node Exporter, Prometheus scraping, Grafana dashboards, alerting and optional centralized logging.

## Architecture and portfolio
- [Project portfolio page](docs/index.html)
- [Architecture diagram source](docs/architecture-diagram.mmd)
- [Step-by-step implementation guide](docs/implementation-guide.md)

## Starter configuration
- [Prometheus scrape configuration](prometheus/prometheus.yml)

## Suggested milestones
1. Prepare a disposable Linux host and restricted monitoring network.
2. Deploy Node Exporter and Prometheus.
3. Connect Grafana and create host dashboards.
4. Add alert rules and a test notification receiver.
5. Add optional centralized logs with retention controls.
6. Validate, document and clean up.

## Security
Do not expose monitoring endpoints publicly. Change default credentials, restrict network access, use TLS/authentication where appropriate and avoid collecting secrets.

## Evidence
Record tool versions, target health, dashboard screenshots with sensitive data removed, alert test results and cleanup confirmation. A starter configuration is not proof of a deployed monitoring system.