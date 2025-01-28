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
![instalation of Breese](https://github.com/RadLeoOFC/images/blob/main/task5/start%20instalation%20of%20breese.jpg?raw=true)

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

![Successful Vite copilation](https://github.com/RadLeoOFC/images/blob/main/task5/succesful%20vite%20installation.jpg?raw=true)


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

![log in page](https://github.com/RadLeoOFC/images/blob/main/task5/The%20user%20need%20to%20log%20in.jpg?raw=true)

***

***

### 5. Implementing Admin Panel Layout

- Created `resources/views/layouts/admin.blade.php` for the admin panel layout.
- Added navigation and styled it using Tailwind CSS.

### Screenshot 5:

File Name: admin_panel_layout.png

Description (EN): Initial layout of the admin panel with navigation and styling.

Описание (RU): Начальный макет админ-панели с навигацией и стилями.

![Admin panel layout](https://github.com/RadLeoOFC/images/blob/main/task5/admin%20panel%20in%20web.jpg?raw=true)

***

### 6. Route Protection

- Restricted access to product and category management routes:

```php
Route::middleware(['auth'])->group(function () {
    Route::resource('products', ProductController::class);
    Route::resource('categories', CategoryController::class);
});
```
- Confirmed that unauthorized users are redirected to the login page.

### Screenshot 6:

File Name: access_denied.png

Description (EN): Access denied message for unauthenticated users.

Описание (RU): Сообщение об отказе в доступе для неаутентифицированных пользователей.

![Acess denied messege of unauthenticated users](https://github.com/RadLeoOFC/images/blob/main/task5/The%20user%20trying%20to%20enter%20without%20registration%20but%20falled.jpg?raw=true)


***
***

### 7. GitHub Commit

- Committed changes to GitHub repository:

`git add .`

`git commit -m "Added authentication and admin panel layout"`

`git push origin main`

- Verified changes are available in the repository.

### Screenshot 7:

File Name: github_commit.png

Description (EN): Successful commit and push to GitHub repository.

Описание (RU): Успешный коммит и отправка изменений в репозиторий GitHub.

![Successful push on github](https://github.com/RadLeoOFC/images/blob/main/task5/succesful%20push%20on%20githab.jpg?raw=true)


***
***

## Conclusion

Successfully implemented user authentication using Laravel Breeze and designed a basic admin panel layout. The project is now secured with restricted routes for product and category management, ensuring only authenticated users have access. 
