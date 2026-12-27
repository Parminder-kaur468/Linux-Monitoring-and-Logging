# Linux Monitoring & Logging — Implementation Guide

## Objective
Build a monitoring lab that collects host metrics, visualizes system health and demonstrates actionable alerting.

## Requirements
- Linux host or disposable VM.
- Docker Compose or manually installed Prometheus, Grafana and Node Exporter.
- Firewall access restricted to the lab network.
- Optional centralized log platform for a later phase.

## Implementation sequence
1. Inventory CPU, memory, filesystem, network and service health signals.
2. Install Node Exporter from a trusted package or container image and restrict its listener to the monitoring network.
3. Configure Prometheus to scrape the exporter.
4. Start Prometheus and confirm the target is healthy.
5. Connect Grafana to Prometheus as a data source.
6. Create dashboards for CPU, memory, filesystem, network and host availability.
7. Add alert rules and document expected behavior.
8. Optionally forward system and application logs to a central platform with retention and access controls.
9. Simulate safe lab conditions, such as stopping a test service, and confirm alert delivery.
10. Document runbooks, noise reduction, retention and recovery.

## Initial Linux checks
- uptime
- free -h
- df -h
- systemctl --failed
- journalctl -p warning -b

## Security
Do not expose Prometheus, Grafana or exporter endpoints publicly. Change default credentials, use TLS and authentication where appropriate, restrict network access and avoid collecting secrets or sensitive log data.

## Validation
Confirm scrape targets are healthy, dashboards show recent data, alert rules evaluate and notifications reach the intended test receiver.

## Scope
This repository provides starter configuration and a lab plan. No monitoring stack has been installed or connected to production hosts.