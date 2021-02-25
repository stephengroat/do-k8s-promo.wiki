## Pre-requisites

```sh
kubectl create namespace monitoring
```

## Prometheus

```sh
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add kube-state-metrics https://kubernetes.github.io/kube-state-metrics
helm repo update
helm upgrade --install prometheus prometheus-community/prometheus --namespace monitoring
```

## Grafana

```sh
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm upgrade --install grafana grafana/grafana --namespace monitoring
```

## References

<https://github.com/prometheus-community/helm-charts/tree/main/charts/prometheus>

<https://github.com/grafana/helm-charts>