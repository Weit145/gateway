## 🛡️🌐 Gateway

**Gateway** — API Gateway (веб-шлюз), являющийся единой точкой входа во внутреннюю инфраструктуру микросервисной платформы форума.
Сервис принимает внешние HTTP-запросы, маршрутизирует их и транслирует во внутренние **gRPC-вызовы**, обеспечивая единый и стабильный API для клиентов. Gateway инкапсулирует внутреннюю архитектуру системы и скрывает реализацию backend-сервисов.

Gateway является частью проекта **[Microservices_Site](https://github.com/Weit145/microservices_site)**.

### 🔧 Зона ответственности

* Приём и обработка всех внешних HTTP-запросов.
* **Преобразование HTTP-запросов в gRPC-вызовы** к соответствующим внутренним микросервисам.
* **Централизованная защита от флуда** с помощью **Rate Limiting** на основе IP-адреса. Для каждого IP-адреса ведется подсчет запросов в **Redis**, и при превышении лимита возвращается ошибка `429 Too Many Requests`.
* Валидация входящих данных с помощью Pydantic.
* Агрегация ответов от нескольких сервисов (при необходимости).

### 🔀 Маршрутизация

Gateway предоставляет единый префикс `/api` для всех эндпоинтов. Запросы транслируются в gRPC-вызовы к следующим сервисам:

| HTTP Эндпоинт                      | Метод    | Вызываемый сервис                                        | Описание                                                      |
| ---------------------------------- | -------- | -------------------------------------------------------- | ------------------------------------------------------------- |
| `/api/auth/registration/`          | `POST`   | [Auth Service](https://github.com/Weit145/auth-service)  | Создание нового пользователя (отправка email).                |
| `/api/auth/registration/confirm/`  | `GET`    | [Auth Service](https://github.com/Weit145/auth-service)  | Подтверждение регистрации по токену из email.                 |
| `/api/auth/token/`                 | `POST`   | [Auth Service](https://github.com/Weit145/auth-service)  | Аутентификация пользователя и получение JWT (access/refresh). |
| `/api/auth/refresh/`               | `GET`    | [Auth Service](https://github.com/Weit145/auth-service)  | Обновление access-токена.                                     |
| `/api/auth/logout/`                | `GET`    | [Auth Service](https://github.com/Weit145/auth-service)  | Выход пользователя из системы.                                |
| `/api/user/`                       | `GET`    | [User Service](https://github.com/Weit145/user-service)  | Получение информации о текущем пользователе.                  |
| `/api/user/`                       | `PUT`    | [User Service](https://github.com/Weit145/user-service)  | Обновление информации текущего пользователя.                  |
| `/api/user/`                       | `DELETE` | [User Service](https://github.com/Weit145/user-service)  | Удаление текущего пользователя.                               |
| `/api/post/`                       | `POST`   | [Post Service](https://github.com/Weit145/post-service)  | Создание нового поста.                                        |
| `/api/post/group/`                 | `GET`    | [Post Service](https://github.com/Weit145/post-service)  | Получение списка постов (пагинация).                          |
| `/api/post/one/{post_id}`          | `GET`    | [Post Service](https://github.com/Weit145/post-service)  | Получение одного поста по ID.                                 |
| `/api/post/user/`                  | `GET`    | [Post Service](https://github.com/Weit145/post-service)  | Получение постов конкретного пользователя.                    |
| `/api/post/{post_id}`              | `PUT`    | [Post Service](https://github.com/Weit145/post-service)  | Обновление поста.                                             |
| `/api/post/{post_id}`              | `DELETE` | [Post Service](https://github.com/Weit145/post-service)  | Удаление поста.                                               |
| `/api/admin/user/{user_id}/`       | `DELETE` | [Admin Service](https://github.com/colosss/admin-service.git) | **(Админ)** Удаление пользователя по ID.                        |
| `/api/admin/user/{user_id}/`       | `PUT`    | [Admin Service](https://github.com/colosss/admin-service.git) | **(Админ)** Блокировка (бан) пользователя по ID.                |
| `/api/admin/post/{post_id}/`       | `DELETE` | [Admin Service](https://github.com/colosss/admin-service.git) | **(Админ)** Удаление поста по ID.                             |

Все внешние запросы проходят через **Nginx**, который выполняет HTTPS-терминацию и проксирование трафика к Gateway.


### 🛡️ Безопасность и примечания

* Gateway не содержит бизнес-логики сервисов.
* Вся аутентификация и авторизация делегируется **Auth Service**.
* **Redis-based rate limiting** защищает систему от злоупотреблений и DDoS-атак.
* Gateway масштабируется независимо от внутренних микросервисов.
* Является ключевым компонентом, обеспечивающим стабильный контракт API для клиентов.
