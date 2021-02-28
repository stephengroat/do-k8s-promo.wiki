## Pre-requisites

```sh
kubectl create namespace monitoring
```

## Metrics Server

```sh
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

### Metrics Server helm chart - **do not use**

(Note: the metrics server chart below is deprecated. Tracking this PR for the new official chart: [metrics server #670](https://github.com/kubernetes-sigs/metrics-server/pull/670))

```sh
helm upgrade --install metrics-server stable/metrics-server --namespace monitoring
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

### Access Grafana:

Get the generated password:

```sh
kubectl get secret \
  --namespace monitoring grafana \
  -o jsonpath="{.data.admin-password}" | \
base64 --decode ; echo
```

Access the grafana pod:

```sh
export POD_NAME=$(
  kubectl get pods \
    --namespace monitoring \
    -l "app.kubernetes.io/name=grafana,app.kubernetes.io/instance=grafana" \
    -o jsonpath="{.items[0].metadata.name}"
)

kubectl --namespace monitoring port-forward $POD_NAME 3000
```

Or the grafana service:

```sh
kubectl --namespace monitoring port-forward service/grafana 3000:80
```


The default username is `admin`, and the password is the one printed from the `kubectl get secret` command.

## shpod

```sh
kubectl apply -f https://raw.githubusercontent.com/jpetazzo/shpod/main/shpod.yaml
kubectl attach --namespace=shpod -ti shpod
```

TODO: 

- connect Prometheus datasource (`http://prometheus-server`) 
- import dashboard (id: `10000`).

## References

<https://github.com/kubernetes-sigs/metrics-server>

<https://github.com/prometheus-community/helm-charts/tree/main/charts/prometheus>

<https://github.com/grafana/helm-charts>

<https://github.com/jpetazzo/shpod>