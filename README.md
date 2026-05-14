# Monitoring with Grafana Loki

This project sets up Grafana Loki using Docker for log monitoring.

## Setup

Create folder:

```bash
mkdir monitoring
```

Create file:

```bash
touch monitoring/loki_setup.txt
```

Add:

```text
Started Loki using Docker.

Command used:
docker run -d --name loki -p 3100:3100 grafana/loki

To check logs:
docker logs loki
```

## Push to GitHub

```bash
git add .
git commit -m "Added Loki setup"
git push
```