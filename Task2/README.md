# Task 2 — Динамическое масштабирование контейнеров

## Проблема

В периоды пиковой нагрузки поды падают по OOM (Out of Memory), так как фиксированное
количество реплик не успевает справиться с ростом трафика.

## Решение: HPA с тремя метриками

```
Prometheus (http_requests_total)
        │
        ▼
prometheus-adapter  ──►  Kubernetes Custom Metrics API
                                    │
metrics-server ─────────────────────┤
(CPU, Memory)                       │
                                    ▼
                            HPA (autoscaling/v2)
                                    │
                                    ▼
                            Deployment (scale 2..10)
```

### Почему три метрики, а не только CPU

| Метрика | Зачем |
|---|---|
| CPU | Реагирует на вычислительную нагрузку |
| Memory | Масштабируется **до** OOM (при 80% limit, а не при 100%) |
| `http_requests_per_second` | Реагирует на рост трафика **раньше** CPU/memory |

HPA срабатывает при превышении **любой** из трёх метрик.

## Файлы

| Файл | Описание |
|---|---|
| `deployment.yaml` | Deployment + Service тестового приложения |
| `servicemonitor.yaml` | ServiceMonitor для Prometheus scraping `/metrics` |
| `prometheus-adapter-config.yaml` | Правило адаптера: `http_requests_total` → `http_requests_per_second` |
| `hpa.yaml` | HPA: CPU 70%, Memory 80%, RPS 10/pod |

## Параметры HPA

```yaml
minReplicas: 2      # всегда 2 реплики (Multi-AZ, no SPOF)
maxReplicas: 10

CPU target:    70%  averageUtilization
Memory target: 80%  averageUtilization  (до OOM при limit 512Mi)
RPS target:    10   req/s per pod
```

### Расчёт реплик по нагрузке

| Нагрузка | Реплики (по RPS) |
|---|---|
| < 20 RPS | 2 (minReplicas) |
| 30 RPS | 3 |
| 50 RPS | 5 |
| 100 RPS | 10 (maxReplicas) |

## Поведение масштабирования

```
scaleUp:
  stabilizationWindowSeconds: 60   # не реагировать на всплески < 1 мин
  policy: +100% или +4 pods per 60s (max из двух)

scaleDown:
  stabilizationWindowSeconds: 300  # выждать 5 мин перед уменьшением
  policy: -1 pod per 120s          # плавное уменьшение
```

Быстрый рост защищает от пиков; медленный спад защищает от флаппинга.

## Порядок развёртывания

```bash
# 1. Установить metrics-server (если ещё не установлен)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# 2. Установить kube-prometheus-stack
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm upgrade --install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace

# 3. Установить prometheus-adapter
helm upgrade --install prometheus-adapter prometheus-community/prometheus-adapter \
  --namespace monitoring \
  --set prometheus.url=http://kube-prometheus-stack-prometheus.monitoring.svc \
  --set prometheus.port=9090 \
  -f prometheus-adapter-config.yaml

# 4. Создать namespace и задеплоить приложение
kubectl create namespace insuretech
kubectl apply -f deployment.yaml
kubectl apply -f servicemonitor.yaml

# 5. Применить HPA
kubectl apply -f hpa.yaml

# 6. Проверить состояние HPA
kubectl get hpa -n insuretech
kubectl describe hpa insuretech-app-hpa -n insuretech

# 7. Нагрузочный тест (например, через hey или k6)
hey -z 60s -c 50 http://<service-ip>/
```

## Проверка кастомной метрики

```bash
# Убедиться, что prometheus-adapter экспортирует метрику
kubectl get --raw "/apis/custom.metrics.k8s.io/v1beta1/namespaces/insuretech/pods/*/http_requests_per_second"
```
