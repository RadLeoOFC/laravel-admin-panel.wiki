
# Project Report: Membership Management (CRUD) in Laravel

## Objective
The goal of this task was to implement a full CRUD (Create, Read, Update, Delete) functionality for managing memberships in a Laravel-based project. The implementation included:

- A `MembershipController` with resource methods.
- Routes for handling membership operations.
- Views (`create.blade.php`, `edit.blade.php`, `index.blade.php`) with a Bootstrap-styled UI.
- Validation and handling of the price field.


***


## Project Setup and Preparation

### 1. Environment Setup

- Laravel project location: C:\xampp\htdocs\internship-project
- Database: intern_db
- GitHub repository: laravel-admin-panel

- Executed command to run the Laravel server:

`php artisan serve`

✅ _Screenshot: Laravel running in the browser (http://127.0.0.1:8000)._



### 2. Database Verification

- Checked database structure in **phpMyAdmin**.
- Ensured that the `memberships` table existed in `intern_db`.

✅ _Screenshot: Database structure showing the `memberships `table._




***

## Implementation of Membership CRUD

### 1. MembershipController Creation

- The following command was executed to create the controller:

`php artisan make:controller MembershipController --resource`

✅ _Screenshot: Terminal showing the successful creation of MembershipController._



### 2. Defining Routes

The following route was added to routes/web.php:

```php
Route::resource('memberships', MembershipController::class)->middleware('auth');
```

✅ _Screenshot: Code snippet from routes/web.php including the resource route._
 _Route::resource('memberships', MembershipController::class)->middleware('auth');._



### 3. Implementing Controller Methods

- Implemented methods: `index()`, `create()`, `store()`, `edit()`, `update()`, and `destroy()`.
- Added validation including the `price` field:

```php
$request->validate([
    'user_id' => 'required|exists:users,id',
    'desk_id' => 'required|exists:desks,id',
    'start_date' => 'required|date',
    'end_date' => 'required|date|after_or_equal:start_date',
    'membership_type' => 'required|in:daily,monthly,yearly',
    'price' => 'nullable|numeric|min:0',
]);
```

✅ _Screenshot: Code snippet of the `store()` method in `MembershipController`._



***


