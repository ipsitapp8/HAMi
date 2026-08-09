# GPU Monitoring Dashboard

HAMi ships a Grafana dashboard, [`dashboards/hami-vgpu-dashboard.json`](../dashboards/hami-vgpu-dashboard.json),
covering cluster GPU overview, per-device host metrics, scheduler allocation, and
per-container vGPU workloads. See [`dashboards/README.md`](../dashboards/README.md)
for the full panel and variable reference.

That dashboard can be imported manually, or auto-provisioned by the Helm chart so it
appears in Grafana without any manual steps.

## Prerequisites

- Prometheus scraping the HAMi ServiceMonitors (`prometheus.enabled=true`), which requires
  the Prometheus Operator CRDs to be installed in the cluster.
- A Grafana deployment with the [dashboard sidecar](https://github.com/grafana/helm-charts/tree/main/charts/grafana#sidecar-for-dashboards)
  enabled, watching for ConfigMaps labeled `grafana_dashboard: "1"`.

## Auto-provisioning via Helm

```yaml
prometheus:
  enabled: true

grafana:
  enabled: true
```

```bash
helm upgrade --install hami hami/hami -n kube-system --create-namespace \
  --set prometheus.enabled=true \
  --set grafana.enabled=true
```

This creates a ConfigMap containing the dashboard JSON. If your Grafana sidecar is
configured with the default `grafana_dashboard: "1"` label and watches the namespace
HAMi is installed into (or all namespaces), the dashboard appears automatically.

If you're not running the sidecar, see [`dashboards/README.md`](../dashboards/README.md)
for manual import instructions instead of setting `grafana.enabled`.

## Keeping the packaged copy in sync

Helm can only package files that live under the chart directory
(`charts/hami/`), so `charts/hami/dashboards/hami-vgpu-dashboard.json` is a copy of
the top-level `dashboards/hami-vgpu-dashboard.json`. When editing panels, update both
files together.
