# Домашнє завдання: CRUD frontend для Ruby on Rails Blog

У проєкті реалізовано frontend для CRUD-сторінок блогу з використанням AI-згенерованого дизайну.

## Реалізовані сторінки

- `index` — головна сторінка блогу з hero-блоком, категоріями, статистикою та картками постів.
- `show` — сторінка перегляду одного поста з обкладинкою, текстом і кнопками дій.
- `new` — сторінка створення нового поста з сучасною формою.
- `edit` — сторінка редагування поста з поточними даними та попереднім зображенням.
- `manage` — додаткова сторінка керування постами для зручного доступу до CRUD-дій.

## Rails-файли, які використовуються

- `app/views/posts/index.html.erb`
- `app/views/posts/show.html.erb`
- `app/views/posts/new.html.erb`
- `app/views/posts/edit.html.erb`
- `app/views/posts/_form.html.erb`
- `app/views/posts/manage.html.erb`
- `app/assets/stylesheets/application.css`
- `app/controllers/posts_controller.rb`
- `config/routes.rb`

## Опис AI-дизайну

Дизайн виконаний у стилі сучасного технологічного блогу: напівпрозорі картки, округлені блоки, градієнтні кнопки, адаптивна сітка, hero-секції та зручні панелі керування. Усі CRUD-сторінки мають єдину стилістику.

## Запуск

```powershell
cd rails_blog
bundle install
ruby bin/rails server
```

Після запуску відкрити:

```text
http://localhost:3000
```
