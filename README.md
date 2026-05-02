#  Prometheus + Grafana Monitoring Stack

##  Project Overview

This project demonstrates a complete monitoring setup using Prometheus and Grafana inside a Docker environment.

It collects system-level metrics (CPU, memory, disk) and visualizes them through dashboards, with alerting configured for high CPU usage.

---

##  Architecture

Node Exporter → Prometheus → Grafana

---

## ⚙️ Technologies Used

* Prometheus (metrics collection)
* Grafana (visualization)
* Node Exporter (system metrics)
* Docker & Docker Compose

---

##  Features

* Real-time system monitoring
* CPU, memory, disk dashboards
* PromQL-based queries
* Alerting (CPU > 80%)

---

##  Project Structure

```
.
├── docker-compose.yml
├── prometheus.yml
├── alert.rules.yml
└── README.md
```

---

## ▶️ How to Run

1. Clone the repository:

```
git clone https://github.com/BhanupatelGit/prometheus-grafana-monitoring.git
cd prometheus-grafana-monitoring
```

2. Start services:

```
docker-compose up -d
```

3. Access:

* Prometheus → http://localhost:9090
* Grafana → http://localhost:3000

---

##  Alert Example

High CPU alert triggers when usage exceeds 80% for 1 minute.

---

##  Learnings

* Docker container orchestration
* Prometheus scraping and configuration
* PromQL basics
* Debugging networking issues
* Setting up alerts in monitoring systems

---

##  Future Improvements

* Add logging (ELK / Loki)
* Deploy on cloud (AWS/GCP)
* Integrate with Kubernetes

---

## ‍ Author

Kotala Bhanuchander
