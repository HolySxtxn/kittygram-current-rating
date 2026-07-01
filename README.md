# Kittygram (текущий рейтинг)

Чистый проект Kittygram для отчета по заданию «Текущий рейтинг».

## Запуск проекта

1. Скопируйте `.env.example` в `.env`:

```bash
cp .env.example .env
```

2. Запустите контейнеры:

```bash
docker-compose -f docker-compose.production.yml up -d --build
```

3. Примените миграции:

```bash
docker-compose -f docker-compose.production.yml exec backend python manage.py migrate
```

4. Соберите статику:

```bash
docker-compose -f docker-compose.production.yml exec backend python manage.py collectstatic --noinput
```

5. Создайте суперпользователя:

```bash
docker-compose -f docker-compose.production.yml exec backend python manage.py createsuperuser
```

## Проверка

- Фронтенд: http://localhost
- Админка: http://localhost/admin
- API: http://localhost/api/cats/
- Swagger: http://localhost/swagger/
- ReDoc: http://localhost/redoc/

## Переменные окружения

Пример конфигурации — в файле `.env.example`.

## Лицензия

Учебный проект.