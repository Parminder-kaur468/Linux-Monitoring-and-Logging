# Linux Monitoring and Logging — Step-by-Step Runbook

> The repository includes a Prometheus scrape configuration template. This guide describes a local Docker Compose lab; it does not mean monitoring is installed on a production host. Keep monitoring endpoints private.

## Contents
1. Architecture
2. Prerequisites
3. Verify Linux/Docker
4. Configure Prometheus
5. Start stack
6. Validate metrics
7. Optional Grafana
8. Logs, security and cleanup

## 1. Architecture
Linux host metrics → Node Exporter → Prometheus → optional Grafana dashboards. journald/rsyslog remain responsible for host logs; centralized log aggregation is a separate extension.

## 2. Prerequisites
Linux host, Docker Engine, Compose plugin, Git, free disk/RAM and ports 9090/9100 available locally. Do not expose Prometheus or Node Exporter to the public internet.

## 3. Verify Linux/Docker
Install Docker using official distribution instructions:
    
    cat /etc/os-release
    uname -r
    df -h
    free -h
    systemctl is-active docker
    docker version
    docker compose version

## 4. Configure Prometheus
Clone project and create a lab directory:
    
    git clone https://github.com/Parminder-kaur468/Linux-Monitoring-and-Logging.git
    cd Linux-Monitoring-and-Logging
    mkdir -p lab

Create lab/prometheus.yml:
    
    global:
      scrape_interval: 15s
    scrape_configs:
      - job_name: prometheus
        static_configs:
          - targets: ['prometheus:9090']
      - job_name: node
        static_configs:
          - targets: ['node-exporter:9100']

Create compose.yaml:
    
    services:
      prometheus:
        image: prom/prometheus:v2.54.1
        container_name: lab-prometheus
        command:
          - --config.file=/etc/prometheus/prometheus.yml
          - --storage.tsdb.path=/prometheus
        ports:
          - "127.0.0.1:9090:9090"
        volumes:
          - ./lab/prometheus.yml:/etc/prometheus/prometheus.yml:ro
          - prometheus-data:/prometheus
        restart: unless-stopped
      node-exporter:
        image: prom/node-exporter:v1.8.2
        container_name: lab-node-exporter
        command:
          - --path.rootfs=/host
        ports:
          - "127.0.0.1:9100:9100"
        volumes:
          - /:/host:ro,rslave
        restart: unless-stopped
    volumes:
      prometheus-data:

The root filesystem mount is read-only but exposes host metadata; use only on a trusted lab host and review Node Exporter security guidance.

## 5. Start stack
    
    docker compose -f compose.yaml config
    docker compose -f compose.yaml pull
    docker compose -f compose.yaml up -d
    docker compose -f compose.yaml ps
    docker compose -f compose.yaml logs --tail=100

## 6. Validate metrics
Open http://127.0.0.1:9090 and inspect Status → Targets. Useful PromQL:
    
    up
    node_cpu_seconds_total
    node_memory_MemAvailable_bytes
    node_filesystem_avail_bytes

HTTP checks:
    
    curl -fsS http://127.0.0.1:9090/-/healthy
    curl -fsS http://127.0.0.1:9100/metrics | head

## 7. Optional Grafana
Add a Grafana service using a pinned supported image, persistent data and a strong admin credential supplied through a secure secret mechanism. Bind port 3000 to localhost. Configure Prometheus data source URL http://prometheus:9090 from within the Compose network. Do not commit default passwords or expose Grafana without TLS and access controls.

## 8. Logs, security and cleanup
Diagnostics:
    
    docker compose -f compose.yaml ps
    docker compose -f compose.yaml logs prometheus
    docker compose -f compose.yaml logs node-exporter
    journalctl -p warning -b --no-pager | tail -100
    systemctl --failed
    df -h
    free -h

If a target is DOWN, inspect service DNS, ports, configuration and logs. Keep endpoints localhost-bound, restrict access, pin/update images, set retention and back up metrics if needed. Cleanup:
    
    docker compose -f compose.yaml down
    docker volume ls

Remove the actual Prometheus volume only after confirming its name and that its data is disposable.
