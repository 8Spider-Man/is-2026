
## Состав манифестов

| Файл | Объект | Назначение |
|------|--------|------------|
| [k8s/01-namespace.yaml](k8s/01-namespace.yaml)  | `Namespace`  | `exam-k8s` |
| [k8s/02-configmap.yaml](k8s/02-configmap.yaml)  | `ConfigMap`  | `exam-web-html` с файлом `index.html` |
| [k8s/03-deployment.yaml](k8s/03-deployment.yaml) | `Deployment` | `exam-web`, 2 реплики, probes, resources |
| [k8s/04-service.yaml](k8s/04-service.yaml)    | `Service`    | `exam-web-service`, ClusterIP `8080 -> 80` |

## Параметры

**Deployment `exam-web`:**
- образ `nginx:1.27-alpine`;
- `replicas: 2`;
- контейнер слушает порт `80`;
- `index.html` подключается из ConfigMap `exam-web-html` в `/usr/share/nginx/html`;
- настроены `readinessProbe` и `livenessProbe` (HTTP GET `/:80`);
- заданы `resources.requests` (50m CPU / 32Mi) и `resources.limits` (200m CPU / 128Mi).

**Service `exam-web-service`:**
- тип `ClusterIP`;
- порт сервиса `8080`, целевой порт контейнера `80`;
- селектор `app: exam-web`.

## Развёртывание

```bash
kubectl apply -f k8s/
```

Применять можно либо всю папку (`kubectl apply -f k8s/`), либо файлы по
порядку — namespace создаётся первым.

## Проверка работоспособности

```bash
kubectl get all -n exam-k8s
```

Проброс порта на локальную машину:

```bash
kubectl -n exam-k8s port-forward service/exam-web-service 8080:8080
```

В другом терминале:

```bash
curl http://localhost:8080
```

В ответ возвращается HTML-страница из `ConfigMap` с именем студента,
учебной группой и версией приложения `v1`.
