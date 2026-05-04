# Architecture Description

## Общая идея

Система реализует внешний мониторинг web-приложения из трёх независимых точек наблюдения:

- MSK — Москва
- NSK — Новосибирск
- VVO — Владивосток

Мониторинг выполняется без доступа к внутренним API приложения. Все проверки выполняются только через внешний HTTP/HTTPS-доступ.

## Компоненты системы

### Blackbox Exporter

Blackbox Exporter выполняет внешние проверки web-приложения.

В demo-среде запущены три экземпляра:

- `blackbox-msk`
- `blackbox-nsk`
- `blackbox-vvo`

Каждый экземпляр имитирует отдельную точку мониторинга.

В production-среде каждый экземпляр должен находиться на отдельной VM/VPS в соответствующем регионе.

### Prometheus

Prometheus централизованно собирает метрики с трёх Blackbox Exporter.

Настройки:

- scrape interval: 60 секунд
- evaluation interval: 60 секунд
- retention: 90 дней

### Grafana

Grafana используется для визуализации метрик.

Дашборд отображает:

- доступность приложения;
- HTTP статус;
- общее время ответа;
- DNS resolve;
- TCP connect;
- TLS handshake.

### Alertmanager

Alertmanager используется для обработки alert-событий из Prometheus.

В demo-конфигурации receiver минимальный.

В production можно подключить:

- email;
- Telegram;
- Slack;
- MS Teams;
- webhook;
- ITSM-систему.

## Поток данных

```text
Web Application
      ↑
      |
External HTTP/HTTPS checks
      |
MSK Blackbox Exporter
NSK Blackbox Exporter
VVO Blackbox Exporter
      |
      ↓
Prometheus
      |
      ├── Grafana
      |
      └── Alertmanager