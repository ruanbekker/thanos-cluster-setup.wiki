## Components in Order

1. Prometheus + Thanos Sidecar
2. Thanos Store Gateway
3. Thanos Compact
4. Thanos Querier

## Nodes used in this Setup

1. Prometheus/Sidecar Nodes:
  1.1 prometheus-ams-0.domain.com (server1: Prometheus Node 0 in Amsterdam)
  1.2 prometheus-ams-1.domain.com (server2: Prometheus Node 1 in Amsterdam)
  1.3 prometheus-fra-0.domain.com (server3: Prometheus Node 0 in Frankfurt)
  1.4 prometheus-fra-1.domain.com (server4: Prometheus Node 1 in Frankfurt)

### Install Prometheus and Thanos Sidecar

On `server1` with the hostname `prometheus-ams-0` we will install Prometheus:

```
$ useradd --no-create-home --shell /bin/false prometheus
$ mkdir /etc/prometheus /var/lib/prometheus
$ chown -R prometheus:prometheus /etc/prometheus /var/lib/prometheus
$ PROMETHEUS_VERSION="2.16.0"
$ wget https://github.com/prometheus/prometheus/releases/download/v${PROMETHEUS_VERSION}/prometheus-${PROMETHEUS_VERSION}.linux-amd64.tar.gz
$ tar -xf prometheus-${PROMETHEUS_VERSION}.linux-amd64.tar.gz
$ cp prometheus-${PROMETHEUS_VERSION}.linux-amd64/prometheus /usr/local/bin/
$ cp prometheus-${PROMETHEUS_VERSION}.linux-amd64/promtool /usr/local/bin/
$ chown prometheus:prometheus /usr/local/bin/prometheus /usr/local/bin/promtool
$ cp -r prometheus-${PROMETHEUS_VERSION}.linux-amd64/consoles /etc/prometheus/
$ cp -r prometheus-${PROMETHEUS_VERSION}.linux-amd64/console_libraries /etc/prometheus/
$ chown -R prometheus:prometheus /etc/prometheus/consoles /etc/prometheus/console_libraries
$ rm -rf prometheus-${PROMETHEUS_VERSION}.linux-amd64*
```

Now we need to create the prometheus config, but we need to inform prometheus to scrape both `prometheus-ams-0.domain.com` and `prometheus-ams-1.domain.com`:

```
cat > /etc/prometheus/prometheus.yml << EOF
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  external_labels:
    cluster: amsterdam
    replica: 0

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['prometheus-ams-0.domain.com:9090', 'prometheus-ams-1.domain.com:9090']
EOF
```