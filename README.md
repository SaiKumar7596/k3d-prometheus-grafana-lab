# k3d Prometheus and Grafana Lab

A beginner-friendly, end-to-end Kubernetes observability lab running on **k3d** inside **GitHub Codespaces**, using **Prometheus** to collect metrics and **Grafana** to visualize them.

---

## What This Lab Does

In this lab, you spin up a lightweight Kubernetes cluster (`k3d`), deploy Prometheus and Grafana into an isolated `monitoring` namespace, expose both web interfaces to your browser, connect Grafana to Prometheus, and verify live metrics using a dashboard.

### Key Tools Used
* **K3s & k3d:** K3s is a lightweight Kubernetes distribution, and `k3d` runs K3s clusters inside Docker containers so you can test multi-node Kubernetes setups quickly without managing virtual machines.
* **GitHub Codespaces:** A cloud development environment in your browser that includes Docker, `kubectl`, and built-in port forwarding.
* **Prometheus:** A monitoring system that scrapes numeric time-series metrics over HTTP and stores them in a time-series database.
* **Grafana:** A visualization tool that queries Prometheus and displays graphs and dashboards in your browser.

---

## Repository Structure

```text
k3d-prometheus-grafana-lab/
├── README.md
└── k8s/
    ├── 01-namespace.yaml
    ├── 02-prometheus.yaml
    └── 03-grafana.yaml
```

* **`k8s/01-namespace.yaml`:** Creates the `monitoring` namespace to keep all monitoring resources grouped in one place.
* **`k8s/02-prometheus.yaml`:** Defines a `ConfigMap` (`prometheus-config` with `prometheus.yml`), a `Deployment` for Prometheus, and a `ClusterIP` `Service` on port `9090`.
* **`k8s/03-grafana.yaml`:** Defines a `Deployment` for Grafana (with admin credentials passed via environment variables) and a `ClusterIP` `Service` on port `3000`.

---

## How It Works Internally

1. **Declarative YAML to Cluster Objects:** Running `kubectl apply` sends your YAML definitions to the Kubernetes API server, which creates and maintains the `Namespace`, `ConfigMap`, `Deployment`, and `Service` objects.
2. **Pull-Based Scraping:** Prometheus reads `prometheus.yml` (mounted from the `ConfigMap`) and pulls `/metrics` over HTTP every `15s` from `localhost:9090`. It records `up` (`1` when reachable, `0` when unreachable) along with timestamps in its time-series database.
3. **Internal Service Discovery:** Because pod IP addresses can change when pods restart, `Service` objects provide stable internal names like `prometheus.monitoring.svc.cluster.local:9090` inside the cluster.
4. **Port Forwarding & Visualization:** Because `ClusterIP` services are internal to the cluster, `kubectl port-forward` creates local tunnels that GitHub Codespaces exposes over HTTPS to your browser. Grafana queries Prometheus over internal cluster DNS and renders the time-series graph.

---

## Step-by-Step Setup Guide

### 1. Create the YAML Files in GitHub
Create the three files under `k8s/` on the `main` branch:

**`k8s/01-namespace.yaml`**
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: monitoring
```

**`k8s/02-prometheus.yaml`**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: prometheus-config
  namespace: monitoring
data:
  prometheus.yml: |
    global:
      scrape_interval: 15s
    scrape_configs:
      - job_name: "prometheus"
        static_configs:
          - targets: ["localhost:9090"]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: prometheus
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: prometheus
  template:
    metadata:
      labels:
        app: prometheus
    spec:
      containers:
        - name: prometheus
          image: prom/prometheus:latest
          args:
            - "--config.file=/etc/prometheus/prometheus.yml"
          ports:
            - containerPort: 9090
          volumeMounts:
            - name: config-volume
              mountPath: /etc/prometheus
      volumes:
        - name: config-volume
          configMap:
            name: prometheus-config
---
apiVersion: v1
kind: Service
metadata:
  name: prometheus
  namespace: monitoring
spec:
  selector:
    app: prometheus
  ports:
    - port: 9090
      targetPort: 9090
```

**`k8s/03-grafana.yaml`**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: grafana
  namespace: monitoring
spec:
  replicas: 1
  selector:
    matchLabels:
      app: grafana
  template:
    metadata:
      labels:
        app: grafana
    spec:
      containers:
        - name: grafana
          image: grafana/grafana:latest
          env:
            - name: GF_SECURITY_ADMIN_USER
              value: "admin"
            - name: GF_SECURITY_ADMIN_PASSWORD
              value: "AdminLab123!"
          ports:
            - containerPort: 3000
---
apiVersion: v1
kind: Service
metadata:
  name: grafana
  namespace: monitoring
spec:
  selector:
    app: grafana
  ports:
    - port: 3000
      targetPort: 3000
```

### 2. Launch Codespaces and Create the `k3d` Cluster
1. Click **Code** -> **Codespaces** -> **Create codespace on main** (or open your existing Codespace).
2. If prompted with **Workspace Trust**, click **Trust Folder & Continue**.
3. In the Codespace terminal, install `k3d`, create a cluster with 1 server and 1 agent node, and apply the manifests:

```bash
curl -s [https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh](https://raw.githubusercontent.com/k3d-io/k3d/main/install.sh) | bash
k3d cluster create obs-lab --servers 1 --agents 1
kubectl apply -f k8s/01-namespace.yaml -f k8s/02-prometheus.yaml -f k8s/03-grafana.yaml
kubectl get pods,svc -n monitoring
```

Wait until both the `prometheus` and `grafana` pods show `1/1` under `READY` and `Running` under `STATUS`.

### 3. Open Prometheus and Grafana in Your Browser
Start port forwarding for both services in the background:

```bash
kubectl port-forward svc/prometheus -n monitoring 9090:9090 >/dev/null 2>&1 &
kubectl port-forward svc/grafana -n monitoring 3000:3000 >/dev/null 2>&1 &
```

Open the **Ports** tab in VS Code and click **Open in Browser** on ports `9090` and `3000`:
* **Prometheus (`9090`):** Enter `up` in the query bar and click **Execute** to confirm the target is up (`1`).
* **Grafana (`3000`):** Log in with username `admin` and password `AdminLab123!`.

### 4. Connect Prometheus to Grafana and Create a Chart
1. In Grafana, go to **Connections** -> **Data sources** -> **Add data source** -> **Prometheus**.
2. Set **URL** to `http://prometheus.monitoring.svc.cluster.local:9090` and click **Save & test**.
3. Open **Explore**, select `prometheus`, run `up`, and click **Add** -> **Add to dashboard** to place the graph onto a dashboard, then save.

---

## Common Issues and Fixes
* **Codespace opens in Restricted Mode:** Click **Trust Folder & Continue** so the terminal can run commands.
* **Cannot open `ClusterIP` services directly in the browser:** `ClusterIP` addresses are internal to the cluster; use `kubectl port-forward` and open the forwarded port from the **Ports** tab.
* **Dashboard shows "No visualization configured":** Query `up` in **Explore** first, then use **Add to dashboard** to attach a populated panel.
* **Codespace stops after inactivity:** GitHub automatically pauses idle Codespaces to save compute hours. Your files in GitHub remain saved; when you reopen the Codespace, run `k3d cluster start obs-lab` and re-run the `kubectl port-forward` commands.

---

## Cleanup
To delete the `k3d` cluster when finished:

```bash
k3d cluster delete obs-lab
```
