# íº€ Prometheus + Grafana Monitoring Stack

## í³Œ Project Overview

This project demonstrates a complete monitoring setup using Prometheus and Grafana inside a Docker environment.

It collects system-level metrics (CPU, memory, disk) and visualizes them through dashboards, with alerting configured for high CPU usage.

---

## í·± Architecture

Node Exporter â†’ Prometheus â†’ Grafana

---

## âš™ï¸ Technologies Used

* Prometheus (metrics collection)
* Grafana (visualization)
* Node Exporter (system metrics)
* Docker & Docker Compose

---

## í³Š Features

* Real-time system monitoring
* CPU, memory, disk dashboards
* PromQL-based queries
* Alerting (CPU > 80%)

---

## í³ Project Structure

```
.
â”œâ”€â”€ docker-compose.yml
â”œâ”€â”€ prometheus.yml
â”œâ”€â”€ alert.rules.yml
â””â”€â”€ README.md
```

---

## â–¶ï¸ How to Run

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

* Prometheus â†’ http://localhost:9090
* Grafana â†’ http://localhost:3000

---

## í´” Alert Example

High CPU alert triggers when usage exceeds 80% for 1 minute.

---

## í·  Learnings

* Docker container orchestration
* Prometheus scraping and configuration
* PromQL basics
* Debugging networking issues
* Setting up alerts in monitoring systems

---

## íº€ Future Improvements

* Add logging (ELK / Loki)
* Deploy on cloud (AWS/GCP)
* Integrate with Kubernetes

---

## í±¨â€í²» Author

Kotala Bhanuchander
