### Commands
```
docker-compose up -d
docker-compose down
```

### Networking
- containers access each other via service name. for instance service `prometheus` can be access by `grafana` by http://prometheus:9090