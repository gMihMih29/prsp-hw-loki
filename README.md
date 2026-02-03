# prsp-hw-loki

```bash
kubectl apply -f namespace.yaml
```

## Zipkin
```bash
kubectl apply -f zipkin.yaml
kubectl -n observability port-forward svc/zipkin 9411:9411
```

## LOKI
```bash
helm upgrade --install loki grafana/loki -n observability --create-namespace -f loki-values.yaml
```

## Promtail
```bash
helm upgrade --install promtail grafana/promtail --namespace observability -f values-promtail.yaml
kubectl --namespace observability port-forward daemonset/promtail 3101
```
для проверки можно стрельнуть в ручку:
```bash
curl http://127.0.0.1:3101/metrics
```

[Страница](http://localhost:9411/zipkin/)

## Grafana
```bash
helm upgrade --install grafana grafana/grafana --namespace observability -f values-grafana.yaml
export POD_NAME=$(kubectl get pods --namespace observability -l "app.kubernetes.io/name=grafana,app.kubernetes.io/instance=grafana" -o jsonpath="{.items[0].metadata.name}")
kubectl --namespace observability port-forward $POD_NAME 3000
```

На [странице](http://127.0.0.1:3000/explore?schemaVersion=1&panes=%7B%22kb5%22:%7B%22datasource%22:%22loki%22,%22queries%22:%5B%7B%22refId%22:%22A%22,%22expr%22:%22%7Bnamespace%3D%5C%22default%5C%22,%20app%3D%5C%22muffin-wallet%5C%22,%20trace_id%3D%5C%2269825dc0aff4567e4f92a073616893fd%5C%22,%20level%3D%5C%22INFO%5C%22%7D%22,%22queryType%22:%22range%22,%22datasource%22:%7B%22type%22:%22loki%22,%22uid%22:%22loki%22%7D,%22editorMode%22:%22builder%22,%22direction%22:%22backward%22%7D%5D,%22range%22:%7B%22from%22:%22now-1h%22,%22to%22:%22now%22%7D,%22compact%22:false%7D%7D&orgId=1) можно посмотреть логи с поиском по трейсу.

```
{namespace="default", app="muffin-wallet", trace_id="69825dc0aff4567e4f92a073616893fd", level="INFO"}
```
