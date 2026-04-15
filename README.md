# Guide: Monitoring ONTAP (FSxN) Storage in OpenShift via RHACM and NetApp Harvest

**Architecture Overview:**
NetApp Trident (CSI) provisions storage but does not export physical capacity or performance metrics. To get Aggregator, SVM, and detailed Volume metrics centralized in Red Hat Advanced Cluster Management (RHACM), we must:
1. Deploy **NetApp Harvest** on the managed cluster to pull metrics directly from the ONTAP management IP.
2. Use **OpenShift User Workload Monitoring** to scrape Harvest.
3. Configure the **RHACM Metrics Collector** to forward these metrics to the Hub cluster.
4. Patch and import official **Grafana Dashboards** on the Hub cluster, adjusting them for FSxN's abstracted hardware layer.

---

## Phase 1: Deploy NetApp Harvest (Managed Cluster)

### 1. Extract ONTAP Credentials from Trident

Harvest needs to authenticate with ONTAP. Since Trident is already connected, extract the existing credentials.

Find your backend IP (`managementLIF`) and secret name:

```bash
oc get tbc -n trident
oc get tbc <backend-name> -n trident -o yaml
```

Decode the username and password from the secret:

```bash
oc get secret <secret-name> -n trident -o jsonpath='{.data.username}' | base64 --decode; echo
oc get secret <secret-name> -n trident -o jsonpath='{.data.password}' | base64 --decode; echo
```

### 2. Deploy Harvest

Create a file named `harvest-stack.yaml`. Replace `YOUR_ONTAP_IP`, `YOUR_USERNAME`, and `YOUR_PASSWORD` with the values extracted above.

> **Note:** `use_insecure_tls: true` is required for FSxN default certificates, and the `--poller` argument must match the name in the config.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: netapp-harvest
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: harvest-config
  namespace: netapp-harvest
data:
  harvest.yml: |
    Exporters:
      prometheus_exporter:
        exporter: Prometheus
        port: 12990

    Pollers:
      prod-fsxn-cluster:
        datacenter: "aws-fsx"
        addr: "YOUR_ONTAP_IP"
        auth_style: basic_auth
        username: "YOUR_USERNAME"
        password: "YOUR_PASSWORD"
        use_insecure_tls: true
        collectors:
          - Zapi
          - ZapiPerf
        exporters:
          - prometheus_exporter
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: harvest
  namespace: netapp-harvest
spec:
  replicas: 1
  selector:
    matchLabels:
      app: harvest
  template:
    metadata:
      labels:
        app: harvest
    spec:
      containers:
      - name: harvest
        image: ghcr.io/netapp/harvest:latest
        args:
        - "--poller"
        - "prod-fsxn-cluster"
        ports:
        - containerPort: 12990
          name: metrics
        volumeMounts:
        - name: config
          mountPath: /opt/harvest/harvest.yml
          subPath: harvest.yml
      volumes:
      - name: config
        configMap:
          name: harvest-config
---
apiVersion: v1
kind: Service
metadata:
  name: harvest-svc
  namespace: netapp-harvest
  labels:
    app: harvest
spec:
  selector:
    app: harvest
  ports:
  - port: 12990
    targetPort: 12990
    name: metrics
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: harvest-sm
  namespace: netapp-harvest
spec:
  selector:
    matchLabels:
      app: harvest
  endpoints:
  - port: metrics
    interval: 30s
```

Apply the manifest:

```bash
oc apply -f harvest-stack.yaml
```

---

## Phase 2: Enable RHACM Metrics Forwarding (Managed Cluster)

### 1. Enable User Workload Monitoring

If not already enabled, create the cluster monitoring config to allow scraping user namespaces:

```bash
cat <<EOF | oc apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-monitoring-config
  namespace: openshift-monitoring
data:
  config.yaml: |
    enableUserWorkload: true
EOF
```

### 2. Configure the RHACM Allowlist

By default, RHACM drops user workload metrics. Create a regex-based allowlist in the Harvest namespace to forward all NetApp metrics to the Hub cluster.

```bash
cat <<EOF | oc apply -f -
kind: ConfigMap
apiVersion: v1
metadata:
  name: observability-metrics-custom-allowlist
  namespace: open-cluster-management-observability
data:
  uwl_metrics_list.yaml: |
    names:
      - poller_status
      - netapp_poller_status
      - node_labels
      - volume_size_used
      - netapp_volume_size_used
    matches:
      - '__name__=~"^aggr_.*"'
      - '__name__=~"^cluster_.*"'
      - '__name__=~"^volume_.*"'
      - '__name__=~"^svm_.*"'
      - '__name__=~"^lif_.*"'
      - '__name__=~"^iscsi_lif_.*"'
      - '__name__=~"^fcp_lif_.*"'
      - '__name__=~"^nvme_lif_.*"'
      - '__name__=~"^qos_.*"'
      - '__name__=~"^flashpool_.*"'
      - '__name__=~"^copy_manager_.*"'
      - '__name__=~"^fabricpool_.*"'
      - '__name__=~"^netapp_.*"'
EOF
```

### 3. Restart the RHACM Collector

Force the collector to read the new allowlist:

```bash
oc delete pod -l app=uwl-metrics-collector -n open-cluster-management-addon-observability
```

---

## Phase 3: Deploy Grafana Dashboards (Hub Cluster)

Execute these steps on the central RHACM Hub Cluster.

### 1. Download and Patch Dashboards

RHACM uses Observatorium (Thanos), not standard Prometheus. Download the official dashboards and patch the datasource UID so they render correctly.

```bash
# Download
curl -sL "https://raw.githubusercontent.com/NetApp/harvest/main/grafana/dashboards/cmode/volume.json" > volume.json
curl -sL "https://raw.githubusercontent.com/NetApp/harvest/main/grafana/dashboards/cmode/svm.json" > svm.json

# Patch datasource
sed 's/"uid": "prometheus"/"uid": "Observatorium"/g' volume.json > volume_ready.json
sed 's/"uid": "prometheus"/"uid": "Observatorium"/g' svm.json > svm_ready.json
```

### 2. Inject Dashboards into RHACM

Create ConfigMaps with the specific label RHACM requires to auto-discover dashboards.

```bash
oc create configmap harvest-volume-dashboard \
  -n open-cluster-management-observability \
  --from-file=volume.json=volume_ready.json

oc create configmap harvest-svm-dashboard \
  -n open-cluster-management-observability \
  --from-file=svm.json=svm_ready.json

oc label cm harvest-volume-dashboard \
  -n open-cluster-management-observability \
  grafana-custom-dashboard="true"

oc label cm harvest-svm-dashboard \
  -n open-cluster-management-observability \
  grafana-custom-dashboard="true"
```
