# kbot-observability — Стек моніторингу та спостережуваності на базі OpenTelemetry і Flux CD

Цей репозиторій містить декларативну GitOps-конфігурацію (Flux CD) для розгортання повного стеку спостережуваності (Metrics, Logs, Traces) у кластері Kubernetes (GKE) для Telegram-бота [`kbot`](https://github.com).

---

## Архітектура та компоненти стеку

Усі компоненти розгорнуті в namespace `monitoring` (та `cert-manager`) під керуванням **Flux CD**:

1. **OpenTelemetry Operator & Collector (`OpenTelemetryCollector`)**
   * Розгорнутий оператором `opentelemetry-operator` (за підтримки `cert-manager`).
   * Приймає телеметрію від `kbot` по протоколу OTLP gRPC (`4317`) та HTTP (`4318`).
   * Маршрутизує метрики у **Prometheus** (`prometheusremotewrite`), а трейси — у **Grafana Tempo** (`otlp/tempo`).
2. **Prometheus (`kube-prometheus-stack`)**
   * Збирає метрики кластера та кастомну метрику застосунку `kbot_messages_total`.
   * Налаштований із увімкненим `enableRemoteWriteReceiver` та `exemplar-storage` для прив'язки точок метрик до `TraceID`.
3. **Fluent Bit**
   * Працює як `DaemonSet` на всіх нодах кластера.
   * Збирає логи контейнерів усіх namespace (`flux-system`, `kube-system`, `monitoring` тощо), збагачує їх метаданими Kubernetes та відправляє в **Grafana Loki**.
4. **Grafana Loki & Grafana Tempo**
   * **Loki** зберігає структуровані JSON-логи застосунку та системних подів кластера.
   * **Tempo** зберігає розподілені трейси запитів.
5. **Grafana**
   * Об'єднує всі три сигнали (Logs, Metrics, Traces) в єдиному інтерфейсі з наскрізною кореляцією по **`TraceID`** (перехід із логів Loki та метрик Prometheus безпосередньо до дерева спанів у Tempo).

---

## Структура репозиторію

```text
.
├── monitoring/
│   ├── repos/
│   │   └── helm-repos.yaml              # Джерела Helm-чартів (Jetstack, OpenTelemetry, Prometheus, Grafana, Fluent)
│   ├── releases/
│   │   ├── otel-operator.yaml           # HelmRelease для cert-manager та opentelemetry-operator
│   │   ├── kube-prometheus-stack.yaml   # HelmRelease для Prometheus (Remote Write + Exemplars) та Grafana
│   │   └── logging-tracing.yaml         # HelmRelease для Grafana Loki, Tempo та Fluent Bit
│   └── otel/
│       └── collector.yaml               # CRD OpenTelemetryCollector та Service для прийому OTLP
├── docs/
│   └── images/                          # Скріншоти роботи стеку
└── README.md
```

---

## Демонстрація роботи та наскрізного `TraceID`

### 1. Збір структурованих логів (Fluent Bit → Grafana Loki)
На скріншоті показано лог обробки повідомлення в контейнері `kbot`, зібраний агентом **Fluent Bit** і переданий у **Loki**. Запис містить метадані Kubernetes (`namespace`, `pod`, `host`, `container_image`) та згенерований ідентифікатор трасування **`traceID`**.

![Логи kbot у Grafana Loki](docs/images/1.png)

---

### 2. Наскрізний розподілений трейсинг (OpenTelemetry → Grafana Tempo)
За допомогою **`TraceID`** із логів або відповіді бота в Telegram у **Grafana Tempo** відкривається повне дерево спанів обробки запиту: батьківський спан `handle_text_message` та дочірній спан `send_hello_reply` із часом виконання операцій і атрибутами повідомлення.

![Трейс у Grafana Tempo](docs/images/2.png)

---

### 3. Експорт кастомних метрик та Exemplars (OpenTelemetry → Prometheus)
У **Prometheus** відображається лічильник оброблених повідомлень `kbot_messages_total` у розрізі команд (`payload="hello"`). Завдяки підтримці **Exemplars** кожна точка на графіку пов'язана з відповідним **`TraceID`** для миттєвого переходу до трейсу.

![Метрика kbot_messages_total у Prometheus](docs/images/3.png)

---

## Корисні команди для перевірки в кластері

```bash
# Перевірка статусу GitOps-ресурсів Flux CD
kubectl get gitrepositories,kustomizations,helmreleases -A

# Перевірка всіх подів моніторингового стеку
kubectl get pods -n monitoring

# Доступ до вебінтерфейсу Grafana через port-forward
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-stack-grafana 8080:80
```
