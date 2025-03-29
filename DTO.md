# Схемы и DTO

В проекте используются DTO (Data Transfer Objects) для взаимодействия между frontend и backend через REST API.
Они описаны в спецификации OpenAPI и документированы с помощью аннотаций Swagger.

---

## 📦 Основные DTO

### 🔐 `Login`
```json
{
  "username": "user@example.com",
  "password": "password123"
}
```
> Используется при авторизации

### 👤 `Register`
```json
{
  "firstName": "Ivan",
  "lastName": "Ivanov",
  "username": "user@example.com",
  "password": "password123",
  "phone": "+7 (999) 123-45-67",
  "role": "USER"
}
```
> Используется для регистрации нового пользователя

### 🔄 `ChangeAndNewPassword`
```json
{
  "currentPassword": "oldPassword123",
  "newPassword": "newPassword123"
}
```
> Смена пароля авторизованного пользователя

### 🧾 `UpdateUser`
```json
{
  "firstName": "Ivan",
  "lastName": "Ivanov",
  "phone": "+7 (999) 123-45-67"
}
```
> Изменение пользовательских данных

---

## 📄 Объявления

### 📝 `CreateOrUpdateAd`
```json
{
  "title": "Продается велосипед",
  "description": "Почти новый, не был в использовании",
  "price": 10000
}
```

### 📦 `Ad`
Объект с краткой информацией об объявлении (список):
```json
{
  "pk": 1,
  "author": 2,
  "image": "http://...",
  "price": 10000,
  "title": "Продается велосипед"
}
```

### 📋 `ExtendedAd`
Расширенная информация об объявлении:
```json
{
  "pk": 1,
  "authorFirstName": "Ivan",
  "authorLastName": "Ivanov",
  "description": "Почти новый, не был в использовании",
  "email": "user@example.com",
  "image": "http://...",
  "phone": "+7 (999) 123-45-67",
  "price": 10000,
  "title": "Продается велосипед"
}
```

---

## 💬 Комментарии

### ✏️ `CreateOrUpdateComment`
```json
{
  "text": "Очень интересное объявление!"
}
```

### 💬 `Comment`
```json
{
  "pk": 10,
  "author": 3,
  "authorFirstName": "Anna",
  "authorImage": "http://...",
  "createdAt": 1711554000000,
  "text": "Отличное предложение!"
}
```

---

Все DTO проверяются с помощью аннотаций валидации (`@Size`, `@NotBlank`, `@Pattern`, `@Email` и др.).

