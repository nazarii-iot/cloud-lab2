# Лабораторна робота № 2. Автоматичне масштабування, моніторинг та кешування

## Застосунок

До [REST API з першої лабораторної роботи](https://github.com/nazarii-iot/cloud-lab1) додано кешування в Redis, автоматичне масштабування Amazon ECS та моніторинг у CloudWatch. Сервіс масштабується від 1 до 4 задач ECS. Цільове навантаження становить 80 запитів за хвилину на одну ціль балансувальника. Сповіщення про зміни стану тривоги надходять через Amazon SNS.

## Публічна адреса API

Під час тестування 19 листопада 2026 року API мав адресу `http://cloud-lab2-alb-415927864.eu-north-1.elb.amazonaws.com`. Після нового розгортання DNS-ім’я балансувальника можна отримати командою `terraform -chdir=terraform output -raw load_balancer_dns`.

## Локальний запуск і тестування

У корені проєкту запустіть API, PostgreSQL і Redis. Коли API відповідає на запит `GET /health`, запустіть тест.

```powershell
docker compose up -d --build
python loadtest/load_test.py --url http://localhost:8080
```

## Структура проєкту

- [app/](app/) містить обробники запитів і логіку кешування.
- [docker-compose.yml](docker-compose.yml) та [docker-compose.cache-off.yml](docker-compose.cache-off.yml) задають конфігурації для тестів із кешем і без нього.
- [terraform/](terraform/) містить конфігурацію інфраструктури AWS, масштабування та моніторингу.
- [loadtest/](loadtest/) містить сценарій навантаження та результати запусків.
- [monitoring/](monitoring/) містить дані останнього тесту.
- [tests/](tests/) містить сценарій перевірки повторних читань.
- [docs/](docs/README.md) містить опис [масштабування](docs/AUTOSCALING.md), [навантажувального тесту](docs/LOADTEST.md), [сповіщень](docs/ALERTS.md) та [кешування](docs/CACHE.md).
