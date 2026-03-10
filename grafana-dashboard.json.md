```json
{
  "annotations": {
    "list": []
  },
  "panels": [
    {
      "type": "graph",
      "title": "CLI Requests",
      "targets": [
        {
          "expr": "sum(rate(haf_cli_requests_total[1m]))",
          "legendFormat": "requests/sec"
        }
      ],
      "id": 1
    }
  ],
  "title": "houseappfactory Overview",
  "schemaVersion": 16
}

```