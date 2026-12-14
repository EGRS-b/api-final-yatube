# API для Yatube

API социальной сети для публикаций, групп, комментариев и подписок.
Посетители могут читать публичные записи. Авторизованные пользователи
создают публикации и комментарии, редактируют и удаляют собственный контент,
подписываются на авторов. Аутентификация работает через JWT.

## Установка на Windows

Используйте Python 3.12. Из корня репозитория выполните команды в PowerShell.

```powershell
py -3.12 -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe yatube_api/manage.py migrate
.\venv\Scripts\python.exe yatube_api/manage.py createsuperuser
.\venv\Scripts\python.exe yatube_api/manage.py runserver
```

Документация доступна по адресу http://127.0.0.1:8000/redoc/.
Группы и пользователей можно создавать в админке http://127.0.0.1:8000/admin/.

## Примеры запросов

Для получения токенов отправьте POST на `/api/v1/jwt/create/`.

```json
{"username": "writer", "password": "your-password"}
```

В ответ придут `access` и `refresh`. Передавайте access-токен в заголовке
`Authorization: Bearer <access>`. Для обновления токена отправьте POST
на `/api/v1/jwt/refresh/` с телом `{"refresh": "<refresh>"}`.
Проверка токена доступна через POST `/api/v1/jwt/verify/`.

Создание публикации через POST `/api/v1/posts/`.

```json
{"text": "Первая запись"}
```

Поле `group` необязательно и принимает ID существующей группы.
Изображение можно передать в поле `image` через multipart/form-data.
Автор определяется из JWT автоматически.

Добавление комментария через POST `/api/v1/posts/1/comments/`.

```json
{"text": "Отличная публикация!"}
```

Подписка на автора через POST `/api/v1/follow/`.

```json
{"following": "another_writer"}
```

Подписаться на себя или повторить подписку нельзя.

## Эндпоинты

| Адрес | Методы |
| --- | --- |
| /api/v1/posts/ | GET, POST |
| /api/v1/posts/{id}/ | GET, PUT, PATCH, DELETE |
| /api/v1/groups/ | GET |
| /api/v1/groups/{id}/ | GET |
| /api/v1/posts/{post_id}/comments/ | GET, POST |
| /api/v1/posts/{post_id}/comments/{id}/ | GET, PUT, PATCH, DELETE |
| /api/v1/follow/ | GET, POST |

Для постов поддерживается пагинация `?limit=10&offset=0`.
Если `limit` не указан, возвращается полный список.
Поиск по собственным подпискам доступен через `/api/v1/follow/?search=writer`.
Чужие подписки недоступны. Регистрация пользователей через API не предусмотрена.

## Проверка

Из корня репозитория выполните команду.

```powershell
.\venv\Scripts\python.exe -m pytest
```

Коллекция для Postman и инструкция по её запуску находятся
в директории `postman_collection/`.
