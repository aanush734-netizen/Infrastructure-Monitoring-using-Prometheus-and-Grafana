# Infrastructure Monitoring using Prometheus & Grafana

## Project Overview

This project implements an infrastructure monitoring system using Prometheus, Grafana, Node Exporter, and Docker Compose.

Prometheus collects system metrics, Node Exporter exposes Linux system metrics, and Grafana provides interactive dashboards to visualize infrastructure performance.

The main objective of this project is to monitor CPU utilization, memory usage, disk usage, and network traffic through a centralized monitoring dashboard.

## Architecture

```text
Linux / Ubuntu
      |
      v
 Node Exporter
      |
      v
 Prometheus
      |
      v
   Grafana
      |
      v
Monitoring Dashboard
```

## Technologies Used

- Linux (Ubuntu)
- Docker
- Docker Compose
- Prometheus
- Grafana
- Node Exporter
- YAML
- Git & GitHub

## Project Structure

```text
Infrastructure-Monitoring/
│
├── prometheus/
│   └── prometheus.yml
│
├── grafana/
│
├── docker-compose.yml
│
└── README.md
```

## Implementation Steps

### 1. Create Docker Compose Configuration

Created a Docker Compose configuration to deploy three monitoring services:

- Prometheus
- Grafana
- Node Exporter

### 2. Configure Prometheus

Configured `prometheus.yml` to collect metrics from Prometheus and Node Exporter at regular intervals.

### 3. Deploy Monitoring Services

Used Docker Compose to start all monitoring containers.

```bash
sudo docker compose up -d
```

### 4. Verify Running Containers

```bash
sudo docker ps
```

### 5. Configure Grafana

Connected Grafana to Prometheus using the following data source URL:

```text
http://prometheus:9090
```

### 6. Create Monitoring Dashboard

Created a Grafana dashboard to visualize infrastructure metrics.

Monitoring panels include:

- CPU Usage (%)
- Memory Usage (%)
- Disk Usage (%)
- Network Receive (Mbps)

## Access Services

| Service | URL |
|---|---|
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| Node Exporter | http://localhost:9100/metrics |

## Prometheus Configuration

Prometheus collects metrics every 15 seconds.

Configured monitoring targets:

- prometheus:9090
- node-exporter:9100

## How to Run the Project

### Prerequisites

- Ubuntu / Linux
- Docker installed
- Docker Compose installed

### Step 1: Clone Repository

```bash
git clone https://github.com/YOUR-GITHUB-USERNAME/Infrastructure-Monitoring-using-Prometheus-and-Grafana.git
```

### Step 2: Navigate to Project Directory

```bash
cd Infrastructure-Monitoring-using-Prometheus-and-Grafana
```

### Step 3: Start Services

```bash
sudo docker compose up -d
```

### Step 4: Verify Services

```bash
sudo docker ps
```

### Step 5: Access Grafana

Open:

http://localhost:3000

Configure Prometheus as the Grafana data source using:

```text
http://prometheus:9090
```

Create or import the monitoring dashboard.

## Key Learnings

- Implemented infrastructure monitoring using Prometheus.
- Configured Node Exporter for system metrics collection.
- Deployed multiple monitoring services using Docker Compose.
- Integrated Prometheus with Grafana.
- Created dashboards using PromQL queries.
- Practiced container networking and service communication.

## Author

Anush

GitHub: https://github.com/aanush734-netizen
