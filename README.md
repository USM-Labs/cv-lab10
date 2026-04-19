# Лабораторная работа №10. Управление секретами в контейнерах

## Выполнил

* **Студент:** Splavski Maxim
* **Группа:** I2402

## Описание работы

Цель работы - познакомиться с методами управления секретами в контейнерах.

В ходе работы были выполнены:

- проект из лабораторной работы №8 адаптирован для работы с MariaDB;
- класс `Database` переведен на конструктор с DSN, именем пользователя и паролем;
- создан `docker-compose.yaml` с сервисами `frontend`, `backend` и `database`;
- добавлены Docker Secrets для root-пароля, имени пользователя и пароля пользователя базы данных.

Краткое описание результата:

Создано многосервисное приложение, где backend получает учетные данные базы данных из файлов `/run/secrets/user` и `/run/secrets/secret`, а MariaDB получает пароль root и учетные данные пользователя через Docker Secrets.

## Краткая документация

- `docker-compose.yaml` - описание сервисов, сетей и секретов.
- `Dockerfile` - сборка PHP-FPM backend с расширением `pdo_mysql`.
- `nginx.conf` - конфигурация nginx для передачи PHP-запросов в backend.
- `site/config.php` - чтение настроек базы данных из переменных окружения и Docker Secrets.
- `site/modules/database.php` - обертка над PDO MySQL.
- `secrets/root_secret` - учебный root-пароль MariaDB.
- `secrets/user` - учебное имя пользователя базы данных.
- `secrets/secret` - учебный пароль пользователя базы данных.

## Примеры использования

Запуск:

```text
docker compose up -d --build
```

Проверка контейнеров:

```text
docker compose ps
```

Проверка безопасности образа:

```text
docker scout quickview containers10-backend
```

Пример фрагмента кода:

```php
$dsn = "mysql:host={$config['db']['host']};dbname={$config['db']['database']};charset=utf8";
$db = new Database($dsn, $config['db']['username'], $config['db']['password']);
```

## Запуск и тестирование

После запуска `docker compose up -d --build` были созданы две сети: `frontend` и `backend`. Сервис `frontend` публикует порт `80`, сервис `backend` доступен только внутри compose-сетей, а сервис `database` находится в backend-сети.

Проверка состояния:

```text
containers10-backend-1       backend    running   9000/tcp
containers10-database-1      database   running   3306/tcp
containers10-frontend-1      frontend   running   0.0.0.0:80->80/tcp
```

Проверка Docker Scout:

```text
Target               │  containers10-backend:latest
Base image           │  php:7.4-fpm
Vulnerabilities      │  4C 18H 31M 12L
Recommendations      │  Use a supported PHP base image for production
```

## Безопасность

Секреты не передаются в образ на этапе сборки и не хранятся в переменных окружения backend-сервиса. Backend читает имя пользователя и пароль из файлов в `/run/secrets`, которые монтируются Docker Compose во время запуска контейнера. Для учебного репозитория значения секретов оставлены демонстрационными; в реальном проекте их нельзя публиковать в GitHub.

## Ответы на контрольные вопросы

1. Почему плохо передавать секреты в образ при сборке?

   Секреты могут попасть в историю слоев образа, кэш сборки, журналы CI или registry. Даже если файл удалить в следующем слое, он может остаться доступным в предыдущем слое.

2. Как можно безопасно управлять секретами в контейнерах?

   Нужно передавать секреты во время запуска контейнера через Docker Secrets, secret manager CI/CD, переменные окружения защищенного окружения или внешние системы вроде Vault. Важно не хранить реальные секреты в Dockerfile и публичном репозитории.

3. Как использовать Docker Secrets для управления конфиденциальной информацией?

   В `docker-compose.yaml` добавляется секция `secrets`, где указываются файлы-источники. Затем нужные секреты подключаются к сервисам. В контейнере они доступны как файлы в каталоге `/run/secrets`.

## Использованные источники

- Официальная документация Docker: Compose secrets, Docker Scout.
- Документация MariaDB Docker image.
- Документация PHP: PDO MySQL.

## Краткий вывод

В результате выполнения работы были закреплены навыки разделения приложения на сервисы, подключения MariaDB к PHP через PDO MySQL и использования Docker Secrets для передачи конфиденциальных параметров во время запуска контейнеров.
