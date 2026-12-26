# Практична робота №6: Kubernetes (Minikube)

Черкасов Михайло, група З-41, варіант 6: видалення та відновлення пода.

## Запуск

```
minikube start --driver=docker
kubectl apply -f deployment.yaml
kubectl get pods
kubectl delete pod <ім'я-пода>
kubectl get pods
```

Deployment підтримує 2 репліки: замість видаленого пода Kubernetes створює новий.
