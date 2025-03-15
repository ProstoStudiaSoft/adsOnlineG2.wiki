# 📚 Документация DTO для API

В этом документе приведено описание всех DTO (Data Transfer Object) классов, используемых в проекте, их структура и назначение в API.

---

## ✅ **Register**

```java
public class Register {
    private String firstName; // Имя пользователя (от 2 до 16 символов)
    private String lastName;  // Фамилия пользователя (от 2 до 16 символов)
    private String phone;     // Телефон пользователя в формате +7 xxx xxx-xx-xx
    private String username;  // Email пользователя (корректный формат email)
    private String password;  // Пароль пользователя (от 8 до 16 символов)
    private Role role;        // Роль пользователя (USER или ADMIN)
}
```

### **Описание полей**
- **`firstName`**: Имя пользователя.
- **`lastName`**: Фамилия пользователя.
- **`phone`**: Телефонный номер в формате `+7 xxx xxx-xx-xx`.
- **`username`**: Корректный email пользователя.
- **`password`**: Пароль от 8 до 16 символов.
- **`role`**: Enum со значениями `USER` или `ADMIN`.

---

## ✅ **Login**

```java
public class Login {
    private String username;  // Email пользователя (корректный формат email)
    private String password;  // Пароль пользователя (от 8 до 16 символов)
}
```

---

## ✅ **Ad**

```java
public class Ad {
    private Integer id;        // Уникальный ID объявления
    private String title;      // Заголовок объявления
    private String description; // Описание объявления
}
```

---

## ✅ **Ads**

```java
public class Ads {
    private Integer count;     // Общее количество объявлений
    private List<Ad> results;  // Список объектов объявлений
}
```

---

## ✅ **Comment**

```java
public class Comment {
    private String text; // Текст комментария
}
```

---

## ✅ **Comments**

```java
public class Comments {
    private Integer count;     // Общее количество комментариев
    private List<Comment> results; // Список объектов комментариев
}
```

---

## ✅ **NewPassword**

```java
public class NewPassword {
    private String currentPassword; // Текущий пароль пользователя
    private String newPassword;     // Новый пароль пользователя
}
```

---

## ✅ **MeImageBody**

```java
public class MeImageBody {
    private String image; // Ссылка на изображение профиля пользователя
}
```

---

## ✅ **IdImageBody**

```java
public class IdImageBody {
    private Integer id; // Идентификатор изображения
}
```

---

## ✅ **AdsBody**

```java
public class AdsBody {
    private Integer id; // Идентификатор объявления
}
```

---

## ✅ **User**

```java
public class User {
    private Integer id;         // Уникальный идентификатор пользователя
    private String email;       // Email пользователя
    private String firstName;   // Имя пользователя
    private String lastName;    // Фамилия пользователя
    private String phone;       // Телефон пользователя
    private Role role;          // Роль пользователя (USER или ADMIN)
    private String image;       // Ссылка на аватар пользователя
}
```

---

## ✅ **Role Enum**

```java
public enum Role {
    USER,   // Стандартная роль пользователя
    ADMIN   // Роль администратора
}
```

---

## 🚀 **Рекомендации по использованию**
- Все DTO используются для передачи данных между клиентом и сервером.
- Аннотации Swagger обеспечивают автогенерацию документации.
- Аннотации валидации обеспечивают корректность входных данных.

Для более подробной информации обратитесь к соответствующим сервисам или контроллерам.


