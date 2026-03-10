```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'houseappfactory'
    static_configs:
      - targets: ['host.docker.internal:9090'] # adjust to where CLI exposes metrics

```