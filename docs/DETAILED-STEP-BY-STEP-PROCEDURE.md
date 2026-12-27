# Detailed Step-by-Step Procedure: Linux Monitoring and Logging

> This is a local Prometheus/Node Exporter learning lab. The repository contains a Prometheus configuration template; no production stack is claimed. Keep monitoring endpoints private.

## 1. Understand monitoring flow
Node Exporter exposes Linux metrics → Prometheus scrapes metrics → PromQL queries time series → optional Grafana dashboards. journald/rsyslog provide host logs; centralized log aggregation is a separate extension.

## 2. Verify host and prerequisites
    
    cat /etc/os-release
    uname -r
    free -h
    df -h
    systemctl is-active docker
    docker version
    docker compose version
    ss -lntp | grep -E ':9090|:9100' || true

Install Docker and Compose using official instructions for your distribution.

## 3. Clone and inspect
    
    git clone https://github.com/Parminder-kaur468/Linux-Monitoring-and-Logging.git
    cd Linux-Monitoring-and-Logging
    find . -maxdepth 3 -type f -print | sort
    cat prometheus/prometheus.yml

## 4. Create lab configuration
Create directory:
    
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

Node Exporter's host mount exposes host metadata. Use only on a trusted lab machine and review official security guidance.

## 5. Validate and start
    
    docker compose -f compose.yaml config
    docker compose -f compose.yaml pull
    docker compose -f compose.yaml up -d
    docker compose -f compose.yaml ps
    docker compose -f compose.yaml logs --tail=100

## 6. Verify targets and metrics
Open http://127.0.0.1:9090, select Status → Targets and confirm both targets are UP:
    
    curl -fsS http://127.0.0.1:9090/-/healthy
    curl -fsS http://127.0.0.1:9100/metrics | head

Try PromQL in the Prometheus UI:
    
    up
    node_cpu_seconds_total
    node_memory_MemAvailable_bytes
    node_filesystem_avail_bytes

If a target is DOWN, inspect the error, service names, configuration and container logs.

## 7. Add alerting as a later stage
Define alert rules for availability, disk capacity, memory pressure and CPU saturation. Add Alertmanager only after notification ownership and secure credentials are defined. Test alerts in the lab, not by stressing production.

## 8. Optional Grafana
Add a pinned Grafana image, persistent data and localhost-only port 3000. Supply a strong admin password through a secret mechanism, not Git. Configure Prometheus datasource URL http://prometheus:9090 from inside the Compose network.

## 9. Troubleshoot logs
    
    journalctl -p warning -b --no-pager | tail -100
    systemctl --failed
    df -h
    free -h
    docker compose -f compose.yaml logs prometheus
    docker compose -f compose.yaml logs node-exporter

Do not publish logs containing tokens, user data or internal network details.

## 10. Secure and clean up
Keep Prometheus, Node Exporter and Grafana bound to localhost or a protected management network. Apply access controls, image updates, retention limits and backups as appropriate.

Stop containers:
    
    docker compose -f compose.yaml down
    docker volume ls

Remove the actual Prometheus volume only after confirming its name and that its data is disposable.
