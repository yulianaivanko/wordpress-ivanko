# WordPress + Docker Compose (РГР з дисципліни «Операційні системи»)

Розгортання WordPress у трьох контейнерах за допомогою Docker Compose:

| Сервіс | Образ | Призначення |
|---|---|---|
| `db-ivanko` | `mysql:8.0` | база даних WordPress |
| `wordpress-ivanko` | `wordpress:5.1.1-fpm-alpine` | WordPress + PHP-FPM |
| `webserver-ivanko` | `nginx:1.15.12-alpine` | вебсервер, HTTP → HTTPS, SSL |

Сайт доступний за локальним доменом `https://yuliana-ivanko.local` (запис у файлі `hosts`).
Проєкт розгорнуто на двох віртуальних машинах: Windows 11 (Docker Desktop, QEMU/KVM) та Ubuntu 24.04 (Docker Engine, VirtualBox), з'єднаних спільною мережею 192.168.100.0/24.

## Запуск

1. Додати в `hosts`: `127.0.0.1 yuliana-ivanko.local www.yuliana-ivanko.local`
2. Створити самопідписний сертифікат у каталозі `nginx-conf`:
   ```
   openssl genrsa -out yuliana-ivanko.key 2048
   openssl req -new -x509 -key yuliana-ivanko.key -out yuliana-ivanko.crt -days 365
   ```
3. Скопіювати `.env.example` у `.env` і задати власні паролі.
4. `docker compose up -d`, перевірити `docker compose ps`.
5. Відкрити `https://yuliana-ivanko.local` і завершити встановлення WordPress.

Файли `.env`, `*.key` і `*.crt` не потрапляють у репозиторій (`.gitignore`).

Автор: Юліана Іванко, група ПП-24, НУ «Львівська політехніка», 2026.
