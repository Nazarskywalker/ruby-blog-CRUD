# Rails Blog — Ruby on Rails CRUD Frontend

Проєкт реалізовано на **Ruby on Rails 7**. Розроблено та протестовано на **Windows** (RubyInstaller).

Реалізовано повноцінний фронтенд для **всіх CRUD-сторінок**: створення, перегляд, редагування та видалення постів.

---

## Скріншоти

### Головна сторінка
![Головна сторінка](docs/screenshots/homepage.jpg)

### Список публікацій
![Список публікацій](docs/screenshots/posts_list.jpg)

### Перегляд поста
![Перегляд поста](docs/screenshots/show_post.jpg)

### Управління постами (CRUD Dashboard)
![CRUD Dashboard](docs/screenshots/crud_dashboard.jpg)

### Сторінка керування
![Керування постами](docs/screenshots/manage_posts.jpg)

---

## Технічний стек

- **Ruby on Rails 7.0.8**
- **SQLite3** — база даних
- **Puma** — веб-сервер
- **Sprockets** — збірка CSS/JS assets
- **ERB** — шаблони (views)

---

## Що реалізовано

Фронтенд реалізовано для всіх CRUD-сторінок:

| Операція | Маршрут | Опис |
|----------|---------|------|
| **Create** | `GET /posts/new` | Форма створення нового поста |
| **Create** | `POST /posts` | Збереження нового поста |
| **Read** | `GET /` | Головна сторінка зі списком усіх постів |
| **Read** | `GET /posts/:id` | Сторінка перегляду окремого поста |
| **Update** | `GET /posts/:id/edit` | Форма редагування поста |
| **Update** | `PATCH /posts/:id` | Збереження змін |
| **Delete** | `DELETE /posts/:id` | Видалення поста |
| **Manage** | `GET /posts/manage` | CRUD-панель керування всіма постами |

---

## Встановлення та запуск

### Вимоги

- Ruby 3.1+ ([RubyInstaller](https://rubyinstaller.org/) для Windows)
- Bundler (`gem install bundler`)

### Запуск

```bash
cd rails_blog
bundle install
rails server
```

Відкрити у браузері: `http://localhost:3000`

---

## Структура проєкту

```
rails_blog/
├── app/
│   ├── controllers/
│   │   └── posts_controller.rb        # CRUD-логіка
│   ├── views/
│   │   ├── layouts/
│   │   │   └── application.html.erb   # Основний layout
│   │   └── posts/
│   │       ├── index.html.erb         # Головна сторінка
│   │       ├── show.html.erb          # Перегляд поста
│   │       ├── new.html.erb           # Форма створення
│   │       ├── edit.html.erb          # Форма редагування
│   │       ├── manage.html.erb        # CRUD Dashboard
│   │       └── _form.html.erb         # Shared partial
│   └── assets/
│       └── stylesheets/
│           └── application.css        # Стилі
├── config/
│   └── routes.rb
└── Gemfile
```

---

## Примітки

Пости зберігаються в пам'яті сервера (без ActiveRecord-міграцій). При перезапуску сервера дані скидаються.
