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

   - _Successful installation of Laravel Breeze_
![instalation of Breese](https://github.com/RadLeoOFC/images/blob/main/task5/start%20instalation%20of%20breese.jpg?raw=true)

***

### 2. Setting Up Frontend Dependencies

- Installed frontend dependencies using npm:

`npm install && npm run dev`

- Confirmed that Vite successfully compiled CSS and JS.


   - _Successful Vite compilation_
![Successful Vite copilation](https://github.com/RadLeoOFC/images/blob/main/task5/succesful%20vite%20installation.jpg?raw=true)


***

### 3. Database Migration for Authentication

- Ran migrations to create necessary tables (users, password_resets, etc.):

`php artisan migrate`

- Verified tables are created without errors.

   - _Migration status showing that authentication tables have been successfully created_
![Migration status showing that authentication tables have been successfully created](https://github.com/RadLeoOFC/images/blob/main/task5/php%20artisan%20migrate%20status.jpg?raw=true)

   - _Screenshot of the users table structure, showing authentication-related fields_
![Output of php artisan migrate showing that all migrations have already been applied](https://github.com/RadLeoOFC/images/blob/main/task5/Output%20of%20php%20artisan%20migrate%20showing%20that%20all%20migrations%20have%20already%20been%20applied.jpg?raw=true)

   - _Output of php artisan migrate showing that all migrations have already been applied_
![Output of php artisan migrate showing that all migrations have already been applied](https://github.com/RadLeoOFC/images/blob/main/task5/Output%20of%20php%20artisan%20migrate%20showing%20that%20all%20migrations%20have%20already%20been%20applied%201.jpg?raw=true)

***

### 4. Testing Authentication
- Launched the Laravel server:

`php artisan serve`

- Tested registration and login functionality at http://127.0.0.1:8000.

- Verified user is redirected to `/dashboard` upon login.

   - _Login page displayed correctly for user authentication_
![log in page](https://github.com/RadLeoOFC/images/blob/main/task5/The%20user%20need%20to%20log%20in.jpg?raw=true)

***

### 5. Implementing Admin Panel Layout

- Created `resources/views/layouts/admin.blade.php` for the admin panel layout.
- Added navigation and styled it using Tailwind CSS.

   - _Initial layout of the admin panel with navigation and styling_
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

   - _Access denied message for unauthenticated users_
![Acess denied messege of unauthenticated users](https://github.com/RadLeoOFC/images/blob/main/task5/The%20user%20trying%20to%20enter%20without%20registration%20but%20falled.jpg?raw=true)


***

### 7. GitHub Commit

- Committed changes to GitHub repository:

`git add .`

`git commit -m "Added authentication and admin panel layout"`

`git push origin main`

- Verified changes are available in the repository.

   - _Successful commit and push to GitHub repository_
![Successful push on github](https://github.com/RadLeoOFC/images/blob/main/task5/succesful%20push%20on%20githab.jpg?raw=true)


***

## **Conclusion**

User authentication was successfully implemented using Laravel Breeze, and a basic admin panel layout was developed with route protection. The authentication system ensures access to restricted parts of the application, such as product and category management, is available only to registered and authorized users.

The admin panel was created using Blade templates and CSS. Functionality is secured with the **auth middleware**, which restricts resource interaction to authorized users.

Database migrations were successfully performed, creating the necessary tables for storing users and related data.

---

### **Completed Tasks**
- **User Authentication:** Functionality for user registration, login, and logout was implemented.  
- **Admin Panel Layout:** A basic admin panel layout with a section for managing products was developed.  
- **Database Migrations:** Tables (`users`, `password_reset_tokens`, and more) were successfully created and verified.  
- **Route Protection:** Access to `/products` and `/categories` is restricted to authorized users only.  
- **Frontend Integration:** Blade templates and CSS were used without additional frontend frameworks.  
- **GitHub Deployment:** All changes were committed and pushed to the repository.
