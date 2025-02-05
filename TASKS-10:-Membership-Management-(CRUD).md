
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

![Working Laravel server in browser](https://github.com/MariaGena/Images/blob/main/task10/Working%20Laravel%20server%20in%20browser.jpg?raw=true)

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

![Successful creation of MembershipController](https://github.com/MariaGena/Images/blob/main/task10/make%20controller%20command%20in%20terminal.jpg?raw=true)

### 2. Defining Routes

The following route was added to routes/web.php:

```php
Route::resource('memberships', MembershipController::class)->middleware('auth');
```

✅ _Screenshot: Code snippet from routes/web.php including the resource route._
 _Route::resource('memberships', MembershipController::class)->middleware('auth');._

![Edited route code](https://github.com/MariaGena/Images/blob/main/task10/Edited%20route%20code%20with%20membership.jpg?raw=true)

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

![Method store() in MembershipController](https://github.com/MariaGena/Images/blob/main/task10/Method%20store()%20in%20MembershipController.jpg?raw=true)

***

## Frontend Implementation (Blade Views)

### 1. Creating Membership Form (`create.blade.ph`p)

- Styled with Bootstrap, including fields for user, desk, membership type, start date, end date, and price.

✅ _Screenshot: Rendered form for creating a membership._

![Create Membership form in web](https://github.com/MariaGena/Images/blob/main/task10/Create%20Membership%20window%20in%20web.jpg?raw=true)

### 2. Editing Membership Form (`edit.blade.php`)

- Implemented using Bootstrap styling.
- Fields pre-filled with existing membership data.

✅ _Screenshot: Rendered form for editing an existing membership._

![Edit Membership window in web](https://github.com/MariaGena/Images/blob/main/task10/Edit%20Membership%20window%20in%20web.jpg?raw=true)

### 3. Membership List (`index.blade.php`)

- Displays all memberships with options to edit and delete.

✅ _Screenshot: Rendered membership list page._

![Membership list](https://github.com/MariaGena/Images/blob/main/task10/Membership%20list.jpg?raw=true)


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

## Testing and Final Verification

### 1. Testing Membership Creation

- Successfully created a membership through http://127.0.0.1:8000/memberships/create.

✅ _Screenshot: Successful membership creation confirmation._



### 2. Testing Membership Update

- Successfully updated an existing membership through http://127.0.0.1:8000/memberships/{id}/edit.
✅_Screenshot: Successful membership update confirmation._

![Membership updated successfully](https://github.com/MariaGena/Images/blob/main/task10/Membership%20updated%20successfully.jpg?raw=true)

### 3. Testing Membership Deletion

- Successfully deleted a membership from the list.

✅ _Screenshot: Successful deletion confirmation._

![Membership deleted successfully](https://github.com/MariaGena/Images/blob/main/task10/Membership%20deleted%20successfully.jpg?raw=true)


***

## GitHub Commit and Push

- The final code was committed and pushed to GitHub:

`git add .`

`git commit -m "Implemented membership CRUD functionality with price field"`

`git push origin develop`

✅ _Screenshot: Terminal showing successful commit and push._

![Successful git push](https://github.com/MariaGena/Images/blob/main/task10/Successful%20git%20push.jpg?raw=true)


***


## Conclusion

This project successfully implemented a complete CRUD functionality for managing memberships in Laravel, incorporating Bootstrap styling and fixing database issues related to the `price` field. The system now allows users to:

- Create memberships with all necessary fields.
- Edit existing memberships with pre-filled data.
- View a list of all memberships.
- Delete memberships when needed.

All functionalities were tested, verified, and successfully pushed to the GitHub repository. 