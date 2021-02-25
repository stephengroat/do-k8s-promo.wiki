## Prometheus

```sh
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add kube-state-metrics https://kubernetes.github.io/kube-state-metrics
helm repo update
kubectl create namespace monitoring
helm upgrade --install prometheus prometheus-community/prometheus --namespace monitoring
```

## References

<https://github.com/prometheus-community/helm-charts/tree/main/charts/prometheus>