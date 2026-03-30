# Kubernetes Monitoring Stack (Prometheus & Grafana)

This project demonstrates a full observability stack running on a local Minikube cluster. It covers automated deployment, internal networking, and external traffic routing.

## 🛠️ Tech Stack
- **Infrastructure:** Kubernetes (Minikube)
- **Deployment:** Helm (kube-prometheus-stack)
- **Monitoring:** Prometheus & Node Exporter
- **Visualization:** Grafana
- **Networking:** Nginx Ingress Controller

## 🚀 Key Learning Milestones
- **Ingress Configuration:** Set up custom local domains (`grafana.local`) and handled path rewriting.
- **Internal Service Discovery:** Configured Grafana to communicate with Prometheus using internal K8s DNS (`.svc.cluster.local`).
- **Target Scraping:** Implemented `ServiceMonitors` to discover and scrape custom application metrics.
- **Persistent Storage:** Managed StatefulSets to ensure monitoring data survives pod restarts.

## 📸 Screenshots

<img width="2560" height="1451" alt="Screenshot 2026-03-30 210032" src="https://github.com/user-attachments/assets/65288420-f3f2-4421-9aae-b185cb93c6e8" />
<img width="2560" height="1295" alt="Screenshot 2026-03-30 211047" src="https://github.com/user-attachments/assets/9021b5c0-563c-43e5-b03a-0c2ac26296fa" />
