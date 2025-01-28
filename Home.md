# Project Report: Laravel Authentication and Admin Panel Setup

## Objective
Set up basic user authentication in Laravel and scaffold an admin panel layout using Blade, CSS, and HTML.

## Steps Taken

### 1. Installation of Laravel Breeze

- **Installed Laravel Breeze for quick scaffolding of authentication.**

```php
composer require laravel/breeze --dev
php artisan breeze:install
```
- Selected Blade with Alpine as the preferred stack.
- Chose not to include dark mode for simplicity.
- Confirmed the usage of Pest for testing (default choice).

### Screenshot 1:
File Name: breeze_installation.png
Description (EN): Successful installation of Laravel Breeze.
Описание (RU): Успешная установка Laravel Breeze.

***
***

### 2. Setting Up Frontend Dependencies

- Installed frontend dependencies using npm:

`npm install && npm run dev`

- Confirmed that Vite successfully compiled CSS and JS.

### Screenshot 2:

File Name: vite_compilation.png
Description (EN): Successful Vite compilation of frontend assets.
Описание (RU): Успешная компиляция фронтенд-ресурсов через Vite.


***

***
### 3. Database Migration for Authentication

- Ran migrations to create necessary tables (users, password_resets, etc.):

`php artisan migrate`

- Verified tables are created without errors.

### Screenshot 3:

File Name: migration_status.png

Description (EN): Migration status showing successful creation of authentication tables.

Описание (RU): Статус миграций с успешным созданием таблиц аутентификации.


***

***

### 4. Testing Authentication
- Launched the Laravel server:

`php artisan serve`

- Tested registration and login functionality at http://127.0.0.1:8000.

- Verified user is redirected to `/dashboard` upon login.

### Screenshot 4:

File Name: auth_login_page.png

Description (EN): Login page displayed correctly for user authentication.

Описание (RU): Страница входа отображается корректно для аутентификации пользователя.

***

***

### 5. Implementing Admin Panel Layout

- Created `resources/views/layouts/admin.blade.php` for the admin panel layout.
- Added navigation and styled it using Tailwind CSS.

### Screenshot 5:

File Name: admin_panel_layout.png

Description (EN): Initial layout of the admin panel with navigation and styling.

Описание (RU): Начальный макет админ-панели с навигацией и стилями.
