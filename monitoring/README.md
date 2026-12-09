# DevOps Monitoring

Стек мониторинга на основе Docker Compose.

## Компоненты

- Prometheus — сбор и хранение метрик.
- Grafana — визуализация метрик.
- Node Exporter — метрики VM.
- cAdvisor — метрики Docker-контейнеров.

## Файлы

- compose.yml — конфигурация контейнеров.
- prometheus.yml — настройки сбора метрик.
- datasources.yml — источник данных Grafana.
- dashboard.json — экспортированный дашборд.

## Запуск

Перейти в каталог monitoring и выполнить:

```bash
sudo docker compose up -d
