# 📚 Project Title: HomeWork API

> **Описание**: RESTful API для управления пользователями, объявлениями и комментариями. Реализовано на Java с использованием Spring Boot, Hibernate и OpenAPI для автодокументации.

---

## 🚀 **Технологии проекта**
- **Java 17**
- **Spring Boot**
- **Spring Data JPA (Hibernate)**
- **Lombok** — для упрощения модели данных.
- **OpenAPI (Swagger)** — для автодокументации API.
- **Maven** — для управления зависимостями.
- **H2 / PostgreSQL** — база данных.

---

## ⚙️ **Установка и запуск проекта**

### **1. Клонирование репозитория**
```bash
git clone https://github.com/IP-Kuzmin/adsOnlineG2.git
cd REPOSITORY
```

### **2. Сборка проекта**
```bash
mvn clean install
```

### **3. Запуск проекта**
```bash
mvn spring-boot:run
```

### **4. Доступ к Swagger UI**
Перейдите по адресу: [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

---

## 🗂️ **Структура проекта**
```
src
├── main
│   ├── java
│   │   └── ru.skypro.homework
│   │       ├── controller       # REST контроллеры
│   │       ├── dto              # Data Transfer Objects
│   │       ├── entity           # JPA-сущности
│   │       ├── repository       # Интерфейсы для доступа к данным
│   │       ├── service          # Сервисный слой
│   │       └── config           # Конфигурационные классы
│   └── resources
│       ├── application.properties
│       └── openapi.yaml         # OpenAPI-описание API
└── test                         # Тесты
```

---

## ✅ **Основные эндпоинты API**

### 🛡️ **Авторизация**
- `POST /auth/login` — Авторизация пользователя.
- `POST /auth/register` — Регистрация нового пользователя.

### 👤 **Пользователи**
- `GET /users/me` — Получение информации о текущем пользователе.
- `PATCH /users/me` — Обновление информации пользователя.
- `PATCH /users/me/image` — Обновление изображения профиля пользователя.
- `POST /users/set_password` — Смена пароля пользователя.

### 📢 **Объявления**
- `GET /ads` — Получение всех объявлений.
- `POST /ads` — Добавление нового объявления.
- `GET /ads/{id}` — Получение объявления по ID.
- `PATCH /ads/{id}` — Обновление объявления по ID.
- `DELETE /ads/{id}` — Удаление объявления.
- `GET /ads/me` — Получение объявлений текущего пользователя.
- `PATCH /ads/{id}/image` — Обновление изображения объявления.

### 💬 **Комментарии**
- `GET /ads/{adId}/comments` — Получение комментариев для объявления.
- `POST /ads/{adId}/comments` — Добавление комментария к объявлению.
- `PATCH /ads/{adId}/comments/{commentId}` — Обновление комментария.
- `DELETE /ads/{adId}/comments/{commentId}` — Удаление комментария.

---

## 📝 **DTO Описание**
- **`Register`** — Данные для регистрации нового пользователя.
- **`Login`** — Данные для авторизации.
- **`Ad` / `ExtendedAd`** — Объявления и их расширенные версии.
- **`Comment`** — Комментарии к объявлениям.
- **`NewPassword`** — DTO для смены пароля.
- **`MeImageBody` / `IdImageBody`** — DTO для обновления изображений.
- **`User`** — DTO для пользователя.

---

## ⚡ **Тестирование**
- Для запуска тестов используйте:
```bash
mvn test
```

---

## ⚙️ **Конфигурация (application.properties)**
```properties
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.database-platform=org.hibernate.dialect.H2Dialect
spring.h2.console.enabled=true
```

---

## 👥 **Контрибьютинг**
1. Сделайте `fork` проекта.
2. Создайте новую ветку (`git checkout -b feature/my-feature`).
3. Внесите изменения и сделайте `commit` (`git commit -m 'Добавил новую фичу'`).
4. Отправьте изменения (`git push origin feature/my-feature`).
5. Создайте Pull Request.

---

## 🛡️ **Лицензия**
Этот проект лицензирован под лицензией MIT - см. [[LICENSE](https://chatgpt.com/g/g-p-67c8ea65cc9881919fbf968303086129-diplom/c/LICENSE)](LICENSE) для деталей.

---

**Проект от команды `SkyPro Homework API`.** 🚀
