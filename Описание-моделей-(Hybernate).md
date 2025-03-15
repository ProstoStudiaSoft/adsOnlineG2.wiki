# 📚 Документация Гибернейт-Моделей (Entity) для API

В этом документе представлено описание основных моделей (Entity), используемых в проекте, их структура и назначение в базе данных с использованием Hibernate.

---

## ✅ **UserModel**

```java
@Entity
@Table(name = "users")
public class UserModel {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;         // Уникальный идентификатор пользователя

    @Column(nullable = false, unique = true)
    private String email;       // Уникальный Email пользователя

    @Column(nullable = false)
    private String firstName;   // Имя пользователя

    @Column(nullable = false)
    private String lastName;    // Фамилия пользователя

    @Column(nullable = false)
    private String phone;       // Телефон пользователя

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private Role role;          // Роль пользователя (USER или ADMIN)

    private String image;       // Ссылка на аватар пользователя

    @OneToMany(mappedBy = "author", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    private List<AdModel> ads;  // Список объявлений пользователя
}
```

---

## ✅ **AdModel**

```java
@Entity
@Table(name = "ads")
public class AdModel {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;         // Уникальный ID объявления

    @Column(nullable = false)
    private String title;       // Заголовок объявления

    @Column(nullable = false)
    private Integer price;      // Цена объявления

    @Column(nullable = false, length = 64)
    private String description; // Описание объявления

    private String image;       // Ссылка на изображение объявления

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "author_id", nullable = false)
    private UserModel author;   // Автор объявления (связь с UserModel)

    @OneToMany(mappedBy = "ad", cascade = CascadeType.ALL, orphanRemoval = true, fetch = FetchType.LAZY)
    private List<CommentModel> comments; // Список комментариев к объявлению
}
```

---

## ✅ **CommentModel**

```java
@Entity
@Table(name = "comments")
public class CommentModel {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Integer id;           // Уникальный ID комментария

    @Column(nullable = false, length = 64)
    private String text;          // Текст комментария

    @Column(nullable = false)
    private Long createdAt;       // Дата создания комментария (timestamp)

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "author_id", nullable = false)
    private UserModel author;     // Автор комментария (UserModel)

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "ad_id", nullable = false)
    private AdModel ad;           // Объявление, к которому относится комментарий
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
- Все модели настроены для корректной работы с Hibernate и JPA.
- Использованы аннотации `@Entity`, `@Table`, `@Id`, `@GeneratedValue` и `@Column` для описания структуры базы данных.
- Отношения между сущностями оформлены через `@OneToMany` и `@ManyToOne` с учетом ленивой загрузки (`FetchType.LAZY`).
- Для оптимизации производительности рекомендуется использовать `@EntityGraph` в репозиториях для подгрузки связанных сущностей.

Для более детальной информации обратитесь к сервисам и репозиториям, где эти модели используются.

