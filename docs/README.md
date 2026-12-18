# Навантажувальний тест REST API

Для запуску потрібні Python 3 і запущений API. Сценарій використовує стандартну бібліотеку Python. Команди виконуються з кореня проєкту.

## Локальний запуск

```powershell
python loadtest/load_test.py --url http://localhost:8080
```

## Запуск в AWS

Для розгорнутого сервісу з налаштованим Terraform виконайте в PowerShell

```powershell
python loadtest/load_test.py --url "http://$(terraform -chdir=terraform output -raw load_balancer_dns)" --users 30 --ramp-up 180 --steady 300 --ramp-down 120 --think-time 0.2
```

Кількість користувачів зростає до 30 за 3 хвилини, залишається сталою 5 хвилин і зменшується до нуля за 2 хвилини. Після створення запису користувач виконує від 8 до 10 запитів на читання.

Сценарій записує статистику та дані окремих запитів у каталог `monitoring/`. Результати хмарного запуску наведено в [описі тесту](../docs/LOADTEST.md).
