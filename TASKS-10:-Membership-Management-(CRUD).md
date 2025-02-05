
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

## Frontend Implementation (Blade Views)

### 1. Creating Membership Form (`create.blade.ph`p)

- Styled with Bootstrap, including fields for user, desk, membership type, start date, end date, and price.

✅ _Screenshot: Rendered form for creating a membership._


### 2. Editing Membership Form (`edit.blade.php`)

- Implemented using Bootstrap styling.
- Fields pre-filled with existing membership data.

✅ _Screenshot: Rendered form for editing an existing membership._



### 3. Membership List (`index.blade.php`)

- Displays all memberships with options to edit and delete.

✅ _Screenshot: Rendered membership list page._




***

## Database Migration and Issue Fixing

### 1. Adding price Column to memberships Table

- Since the price field was missing, a migration was created:

`php artisan make:migration update_price_column_in_memberships_table --table=memberships`

- Code added in the migration file:

```php
public function up()
{
    Schema::table('memberships', function (Blueprint $table) {
        $table->decimal('price', 8, 2)->nullable()->default(0)->change();
    });
}
```

- Migration executed:

`php artisan migrate`

✅ _Screenshot: Terminal output showing successful migration execution._


### 2. Debugging price Field Issue

- Initial error when trying to create a membership:

`SQLSTATE[HY000]: General error: 1364 Field 'price' doesn't have a default value`

- Fixed by modifying the migration and setting a default value (`default(0)`).

✅ _Screenshot: Error message displayed when trying to create a membership._



***


