
# Laravel Admin Panel

## Project Overview
This project is a Laravel-based admin panel that provides functionalities for managing products and categories. It includes authentication, profile management, and an admin dashboard.

## Features
- User Authentication (Login, Registration, Password Reset)
- Admin Dashboard (Protected Routes for Admins)
- Product Management (CRUD: Create, Read, Update, Delete)
- Category Management (CRUD: Create, Read, Update, Delete)
- Caching (Optimized queries for improved performance)
- Middleware Protection (Routes secured by authentication middleware)

##  Installation Guide

### 1. Clone the Repository

`git clone https://github.com/laravel-admin-panel.git`

`cd laravel-admin-panel`

### 2. Install Dependencies

`composer install`

`npm install`

### 3. Configure Environment

3.1. Copy the `.env.example` file and rename it to `.env`

`cp .env.example .env`

3.2. Generate the application key

`php artisan key:generate`

3.3. Set up your database credentials in `.env`

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=intern_db
DB_USERNAME=root
DB_PASSWORD=
```

3.4. Run Database Migrations

`php artisan migrate --seed`

3.5. Start the Development Server

`php artisan serve`

Now, visit `http://localhost:8000/` in your browser.


***

## Admin Access

Login Credentials (Default Admin User)

- Email: `admin@example.com`
- Password: `password`

You can change the default admin credentials in the database.


***

## Project Structure

```
/laravel-admin-panel
│── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── ProductController.php
│   │   │   ├── CategoryController.php
│   │   │   ├── ProfileController.php
│   ├── Models/
│   │   ├── Product.php
│   │   ├── Category.php
│── resources/
│   ├── views/
│   │   ├── products/
│   │   ├── categories/
│── routes/
│   ├── web.php
│── .env
│── README.md
```

## HTTP Routes

## 📌 API Endpoints

| Method  | Endpoint              | Description            | Middleware |
|---------|----------------------|------------------------|------------|
| **GET**    | `/products`         | List all products      | `auth`     |
| **POST**   | `/products`         | Create a new product   | `auth`     |
| **GET**    | `/products/{id}/edit` | Edit a product        | `auth`     |
| **PUT**    | `/products/{id}`    | Update product details | `auth`     |
| **DELETE** | `/products/{id}`    | Delete a product       | `auth`     |
