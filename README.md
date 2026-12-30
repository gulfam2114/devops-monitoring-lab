# DevOps Monitoring Lab (Express + Prometheus + Grafana)

Observability setup monitoring a Node/Express application (`express-lab`) with Prometheus scraping `/metrics` and Grafana visualizing live health, memory (`MiB`), and CPU rate.

## Stack
- **Target:** Express app exposing `/metrics`
- **Metrics Store:** Prometheus (`./monitoring/prometheus.yml`)
- **Dashboards:** Grafana (`./monitoring/express-lab-dashboard.json`)

## Notes & Troubleshooting
- Updated the Prometheus scrape target to `172.18.0.3:3001` in `./monitoring/prometheus.yml` after container DNS resolution for `web:3001` failed during the lab.
- Verified end-to-end scraping (`UP`), Grafana datasource connectivity, unit formatting (`MiB`), and live graph spikes under a `curl` burst test.
