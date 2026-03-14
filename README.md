# Проброс портов
kubectl -n monitoring port-forward service/mon-kube-prometheus-stack-prometheus 9090:9090 &
kubectl -n monitoring port-forward service/mon-kube-prometheus-stack-alertmanager 9093:9093 &
kubectl -n monitoring port-forward service/mon-grafana 3000:80 &
kubectl -n docs port-forward service/mkdocs 9080:80 &

# Ссылки
http://localhost:9090/alerts
http://localhost:9093/
http://localhost:3000

# Сценарии
/home/ubuntu/scripts/chaos.sh
