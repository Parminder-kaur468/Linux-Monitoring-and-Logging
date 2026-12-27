# Linux Monitoring and Logging — Prometheus, Grafana and Node Exporter

> **Project status:** Starter Prometheus configuration and documentation are committed. No monitoring stack has been installed or connected to production hosts.

## Table of Contents
- [Project Overview](#project-overview)
- [Architecture Overview](#architecture-overview)
- [Prerequisites](#prerequisites)
- [Linux Host Baseline Checks](#linux-host-baseline-checks)
- [Node Exporter Setup](#node-exporter-setup)
- [Prometheus Configuration](#prometheus-configuration)
- [Grafana Dashboards](#grafana-dashboards)
- [Alerting](#alerting)
- [Logging and Retention](#logging-and-retention)
- [Security Best Practices](#security-best-practices)
- [Validation and Troubleshooting](#validation-and-troubleshooting)
- [Cleanup](#cleanup)
- [Repository Contents](#repository-contents)
- [Project Status](#project-status)
- [Contributing](#contributing)

## Project Overview
Build a Linux observability lab that collects host metrics, visualizes system health, evaluates alerts, and optionally centralizes logs.

## Architecture Overview
~~~mermaid
flowchart TD
 HOST[Linux Host] --> NODE[Node Exporter]
 NODE --> PROM[Prometheus]
 PROM --> GRAF[Grafana Dashboards]
 PROM --> ALERT[Alert Rules]
 ALERT --> AM[Alertmanager / Notification]
 HOST --> LOG[System and Application Logs]
 LOG --> LOKI[Optional Central Log Platform]
~~~
See [architecture diagram source](docs/architecture-diagram.mmd).

## Prerequisites
Linux host or disposable VM, Prometheus, Grafana and Node Exporter from trusted sources, restricted monitoring network, optional Alertmanager/log platform, adequate disk capacity, and time synchronization.

## Linux Host Baseline Checks
~~~bash
uptime
free -h
df -h
systemctl --failed
journalctl -p warning -b
~~~
Review OS support, firewall, capacity, and maintenance policy.

## Node Exporter Setup
Install using the official package/release process. Run as a dedicated unprivileged account. Restrict its listener and firewall access to the Prometheus server. Do not expose metrics publicly.

## Prometheus Configuration
Review [prometheus.yml](prometheus/prometheus.yml). Update placeholder targets to actual lab endpoints and validate configuration against the installed Prometheus version. Current sample includes Prometheus localhost and a Node Exporter placeholder at 127.0.0.1:9100.

## Grafana Dashboards
Connect Prometheus as a data source and build dashboards for CPU, memory/swap, filesystem/inodes, network throughput/errors, host availability, and service health. Sanitize screenshots.

## Alerting
Define actionable host-down, disk-capacity, memory-pressure, CPU-saturation, and service-failure rules. Tune thresholds from baselines. Configure a test receiver and verify delivery before operational use.

## Logging and Retention
Optionally forward system/application logs to an approved central platform. Define access controls, retention, rotation, and sensitive-data filtering. Never collect passwords, tokens, or private keys.

## Security Best Practices
Restrict monitoring endpoints to trusted networks, change default Grafana credentials, use TLS/authentication where appropriate, run exporters with least privilege, patch and pin components, and protect configuration/alert destinations.

## Validation and Troubleshooting
| Symptom | Checks |
|---|---|
| Prometheus target down | Exporter service, port, firewall, route, target address |
| No metrics | Scrape config, endpoint response, Prometheus logs |
| Grafana no data | Data source URL, connectivity, query labels/time range |
| Alert not firing | Rule syntax, evaluation state, threshold, labels |
| Notification missing | Alert routing, receiver config, network |
| Disk filling | Retention, WAL/data growth, log rotation, capacity |

Useful checks:

~~~bash
systemctl status prometheus
systemctl status node_exporter
journalctl -u prometheus -n 100 --no-pager
ss -lntp
~~~

Service names depend on installation method.

## Cleanup
Stop/remove only lab services and containers. Remove test firewall rules and temporary credentials. Retain sanitized configuration and evidence.

## Repository Contents
- [Implementation guide](docs/implementation-guide.md)
- [Architecture diagram](docs/architecture-diagram.mmd)
- [Portfolio page](docs/index.html)
- [Prometheus scrape configuration](prometheus/prometheus.yml)

## Project Status
Configuration and guidance are committed. Prometheus, Grafana, Node Exporter, alerting, and centralized logging remain to be deployed and validated in a lab.

## Contributing
Use feature branches and pull requests. Include validation steps and sanitized evidence. Never commit secrets or internal host inventories.
