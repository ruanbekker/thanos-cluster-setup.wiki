(WIP: Don't use)

This setup guide will show you how to deploy a Highly Available Prometheus Setup with Unlimited Data Retention Capabilities on AWS S3 with the help of Thanos.

We will have 4 Prometheus nodes (2x Amsterdam, 2x Frankfurt) with the Thanos Sidecar on each, a Thanos StoreGW, Thanos Querier and Thanos Compactor.

## Components

1. Prometheus 
2. Thanos Sidecar
3. Thanos Store Gateway
4. Thanos Compactor
5. Thanos Querier
6. Alertmanager
7. Grafana
8. Loki
9. Node-Exporter, Promtail on each node.

## Nodes used in this Setup

* Prometheus/Sidecar Nodes:
  * prometheus-ams-0.domain.com (server1: Prometheus Node 0 in Amsterdam)
  * prometheus-ams-1.domain.com (server2: Prometheus Node 1 in Amsterdam)
  * prometheus-fra-0.domain.com (server3: Prometheus Node 0 in Frankfurt)
  * prometheus-fra-1.domain.com (server4: Prometheus Node 1 in Frankfurt)

## Install Prometheus and Thanos Sidecar

In this section we will be installing and setting up prometheus and thanos sidecar. They will run both on the same node.

### Prometheus

On `server1` with the hostname `prometheus-ams-0` we will install Prometheus with the following prometheus external labels: `cluster: amsterdam` and `replica: 0`:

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

Now we need to create the prometheus config, but we need to inform prometheus to scrape itself `prometheus-ams-0.domain.com` and our other node in the amsterdam datacenter `prometheus-ams-1.domain.com`:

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

Once your config is written, change the ownership to `prometheus`:

```
$ chown prometheus:prometheus /etc/prometheus/prometheus.yml
```

Next we need to create the systemd service file for prometheus.

You will notice that we are setting `--storage.tsdb.min-block-duration` and `--storage.tsdb.max-block-duration` to equal values, this is so that we disable local compaction in order to use Thanos sidecar upload.

The `--web.enable-admin-api` flag allows sidecar to get metadata from Prometheus like external labels. The `--web.enable-lifecycle` flag allows sidecar reloading features. 

```
$ cat > /etc/systemd/system/prometheus.service << EOF
[Unit]
Description=Prometheus
Wants=network-online.target
After=network-online.target

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/prometheus \\
    --config.file /etc/prometheus/prometheus.yml \\
    --storage.tsdb.path /var/lib/prometheus/ \\
    --storage.tsdb.min-block-duration=2h \\
    --storage.tsdb.max-block-duration=2h \\
    --web.console.templates=/etc/prometheus/consoles \\
    --web.console.libraries=/etc/prometheus/console_libraries \\
    --web.listen-address=:9090 \\
    --web.enable-lifecycle \\
    --web.enable-admin-api 

[Install]
WantedBy=multi-user.target
EOF
```

After the service file has been written, reload the systemd daemon and enable the prometheus service:

```
$ systemctl daemon-reload
$ systemctl enable prometheus
$ systemctl start prometheus
```

Ensure that prometheus is running by using `systemctl status prometheus` and use `journalctl -u prometheus -f` to debug.

### Thanos Sidecar

The Thanos Sidecar component of Thanos run with Prometheus on the same node. This allows the sidecar component to upload metrics to S3 and allow Thanos Queriers to query Prometheus data the StoreAPI.

Create a S3 bucket on AWS, create a IAM User and allow that user permissions to Read/Write on the created S3 bucket and note down the AWS Access and Secret keys.

Create the directories that Thanos will use:

```
mkdir -p /var/lib/thanos/data/store
mkdir -p /var/lib/thanos/config
```

Download Thanos:

```
$ THANOS_VERSION="0.11.0"
$ wget https://github.com/thanos-io/thanos/releases/download/v${THANOS_VERSION}/thanos-${THANOS_VERSION}.linux-amd64.tar.gz
$ tar -xf thanos-${THANOS_VERSION}.linux-amd64.tar.gz
$ mv thanos-${THANOS_VERSION}.linux-amd64/thanos /usr/local/bin/thanos
$ chown prometheus:prometheus /usr/local/bin/thanos
```

Set the following values to your environment which we will use to create the bucket configuration for Thanos Sidecar:

```
export S3_ACCESS_KEY=x
export S3_SECRET_KEY=x
export S3_BUCKET=my.thanos.bucket
export S3_ENDPOINT=s3.eu-west-1.amazonaws.com
export S3_INSECURE="false"
export S3_V2_SIGNATURE="true"
```

Create the bucket config:

```
$ cat > /var/lib/thanos/config/bucket.yml << EOF
type: S3
config:
  bucket: $S3_BUCKET
  endpoint: $S3_ENDPOINT
  insecure: $S3_INSECURE
  signature_version2: $S3_V2_SIGNATURE
  access_key: $S3_ACCESS_KEY
  secret_key: $S3_SECRET_KEY
EOF
```

Change the ownership of the directories:

```
chown -R prometheus:prometheus /var/lib/thanos
```

Create the Thanos Sidecar systemd service file:

```
$ cat > /etc/systemd/system/thanos_sidecar.service << EOF
[Unit]
Description=Thanos-Sidecar
Wants=network-online.target
After=network-online.target prometheus.service

[Service]
User=prometheus
Group=prometheus
Type=simple
ExecStart=/usr/local/bin/thanos \\
    sidecar \\
    --tsdb.path /var/lib/prometheus \\
    --grpc-address 0.0.0.0:10901 \\
    --http-address 0.0.0.0:10902 \\
    --reloader.config-file /etc/prometheus/prometheus.yml \\
    --prometheus.url http://127.0.0.1:9090 \\
    --objstore.config-file /var/lib/thanos/config/bucket.yml

[Install]
WantedBy=multi-user.target
EOF
```

Reload the systemd daemon, enable and start the thanos sidecar:

```
$ systemctl daemon-reload
$ systemctl enable thanos_sidecar
$ systemctl start thanos_sidecar
```

Use `systemctl status thanos_sidecar` to verify that thanos sidecar is running and you can use `journalctl -u thanos_sidecar -f` to debug.