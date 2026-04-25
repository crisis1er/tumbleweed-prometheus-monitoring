# tumbleweed-prometheus-monitoring

> Monitoring base stack for openSUSE Tumbleweed — Prometheus + Grafana + Loki + Alloy

Central configuration for the monitoring stack: Prometheus scrape targets, alerting rules, Grafana provisioning, Loki and Alloy base config.

---

## What is configured

| Component | Config files |
|---|---|
| Prometheus | `prometheus.yml`, scrape targets, alerting rules |
| Grafana | Datasource provisioning, dashboard provisioning |
| Loki | `loki-config.yml` |
| Alloy | `config.alloy` base (file readers, forward targets) |
| Alertmanager | `alertmanager.yml` |

---

## Stack versions (production)

| Component | Version |
|---|---|
| Prometheus | 2.x |
| Grafana | 11.x |
| Loki | 3.x |
| Alloy | 1.12.x |
| Alertmanager | 0.x |

---

## Contents

```
tumbleweed-prometheus-monitoring/
├── prometheus/
│   ├── prometheus.yml           # Main Prometheus config
│   ├── alerting-rules/          # Alert rule files
│   └── scrape-targets/          # Target files (one per exporter)
├── grafana/
│   ├── provisioning/
│   │   ├── datasources/         # Loki + Prometheus datasource
│   │   └── dashboards/          # Dashboard provisioning
│   └── grafana.ini              # Grafana config
├── loki/
│   └── loki-config.yml          # Loki configuration
├── alloy/
│   └── config.alloy             # Base Alloy config
├── alertmanager/
│   └── alertmanager.yml         # Alertmanager routing
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── MAINTAINERS
├── README.md
├── RELEASE
├── SECURITY.md
└── SUPPORT.md
```

---

## Ports

| Service      | Port  |
|--------------|-------|
| Prometheus   | 9091  |
| Grafana      | 3000  |
| Loki         | 3100  |
| Alloy        | 12345 |
| Alertmanager | 9093  |

---

## Requirements

- openSUSE Tumbleweed
- Prometheus, Grafana, Loki, Alloy, Alertmanager
- All installed via `zypper` or official binaries

## License

GNU General Public License v3.0 — see [LICENSE](./LICENSE)
