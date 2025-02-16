# User Roles & Access Control Implementation Report

## Objective

The goal of this task was to differentiate between Admin users, who have full control over desks, memberships, and payments, and Regular users, who can only book desks and manage their own memberships. To achieve this, the following steps were implemented:

1. **Role-based access control (RBAC)** was introduced by adding a role column to the users table.
2. **Authorization logic** was enforced in `DeskController` and `MembershipController` to restrict modifications to admins.
3. **Middleware (`AdminMiddleware`)** was created to ensure only admins can access protected routes.
3. **Access restrictions** were applied to ensure regular users can only modify their own memberships.
4. **Security enhancements** were implemented to protect reports from unauthorized access.



***

## Implementation Details
### 1. Adding Role Column to Users Table
A migration was created to add the role column to the users table with a default value of 'user'.
This ensures that new users are assigned a regular user role by default.

``` php
Schema::table('users', function (Blueprint $table) {
    $table->string('role')->default('user')
});
```

_📌 Screenshot 1: Users table in the database with the new role column_

![Users table in the database with the new role column](https://github.com/MariaGena/Images/blob/main/task15/Users%20table%20in%20the%20database%20with%20the%20new%20role%20column.jpg?raw=true)


***



### 2. Creating AdminMiddleware
A new middleware was created to restrict access to admin-only routes.

```php

public function handle(Request $request, Closure $next): Response
{
    if (!auth()->check() || auth()->user()->role !== 'admin') {
        abort(403, 'Access denied');
    }
    return $next($request);
}
```

_📌 Screenshot 2: `AdminMiddleware.php` with access restriction logic_

![AdminMiddleware.php with access restriction logic](https://github.com/MariaGena/Images/blob/main/task15/AdminMiddleware.php%20with%20access%20restriction%20logic.jpg?raw=true)



The middleware was registered in `bootstrap/app.php`:

```php
->withMiddleware(function (Middleware $middleware) {
    $middleware->alias([
        'admin' => \App\Http\Middleware\AdminMiddleware::class,
    ]);
})
```
_📌 Screenshot 3: bootstrap/app.php with middleware registration_

![bootstrap/app.php with middleware registration](https://github.com/MariaGena/Images/blob/main/task15/Bootstrap%20app.php%20with%20middleware%20registration.jpg?raw=true)


***


### 3. Applying Middleware to Routes
In `routes/web.php`, admin-only routes were protected:

```php
Route::middleware('admin')->group(function () {
    // Additional membership-related route
    Route::post('/memberships/{id}/update-payment', [MembershipController::class, 'updatePaymentStatus'])->name('memberships.updatePayment');

    // 📌 Added route for reports
    Route::get('/reports', [ReportController::class, 'index'])->name('reports.index');
});
```

_📌 Screenshot 4: routes/web.php with admin-only route restrictions_

![Routes with admin-only route restrictions](https://github.com/MariaGena/Images/blob/main/task15/routes%20with%20admin-only%20route%20restrictions.jpg?raw=true)



***

### 4. Restricting User Actions in Controllers
The `DeskController` and `MembershipController` were updated to ensure that only admins can create, update, or delete records.

#### 4.1. DeskController Protection

```php
public function __construct()
{
    $this->middleware('admin')->only(['create', 'store', 'edit', 'update', 'destroy']);
}
```

_📌 Screenshot 5: DeskController.php with admin-only restrictions_

![DeskController.php with admin-only restrictions](https://github.com/MariaGena/Images/blob/main/task15/DeskController.php%20with%20admin-only%20restrictions.jpg?raw=true)


#### 4.2. MembershipController Protection
Regular users can only manage their own memberships, while admins have full control.

```php
class MembershipController extends Controller
{
    /**
     * MembershipController manages user memberships.
     * This constructor ensures that only admin users can manage all memberships.
     */
    public function __construct()
    {
        // Only admin users can update payment statuses
        $this->middleware('admin')->only(['updatePaymentStatus']);
    }

    /**
     * Display a listing of the resource.
     */
    public function index()
    {
        // Admins see all memberships, users see only their own
        $query = Membership::with(['user', 'desk']);
        if (auth()->user()->role !== 'admin') {
            $query->where('user_id', auth()->id());
        }
        $memberships = $query->get();
        
        return view('memberships.index', compact('memberships'));
    }
```

_📌 Screenshot 6: MembershipController.php enforcing user restrictions_

![MembershipController.php enforcing user restrictions](https://github.com/MariaGena/Images/blob/main/task15/MembershipController.php%20enforcing%20user%20restrictions.jpg?raw=true)

***


### 5. Securing Reports Page
To prevent unauthorized access to the reports page, an admin check was added to `ReportController.php`:

```php
public function index()
{
    if (auth()->user()->role !== 'admin') {
        abort(403, 'Access denied.');
    }
    $memberships = \App\Models\Membership::with(['user', 'desk'])->get();
    return view('reports.index', compact('memberships'));
}
```

_📌 Screenshot 7: ReportController.php restricting access to reports_

(Скриншот 7: Файл ReportController.php, ограничивающий доступ к отчетам)



Additionally, the Reports menu item is now hidden from regular users:

```
@if(auth()->user()->role === 'admin')
    <li><a href="{{ route('reports.index') }}">Reports</a></li>
@endif
```

_📌 Screenshot 8: UI menu hiding Reports from regular users_

(Скриншот 8: Интерфейс меню, скрывающий отчеты для обычных пользователей)


***

## Testing & Results

### Expected Behavior
* Regular users
* Can view desks but cannot create, edit, or delete them.
* Can view and manage their own memberships but cannot edit/delete others' memberships.
* Can extend their own memberships but cannot extend others'.
* Cannot access reports (403 Forbidden).

### Admins
* Have full control over desks, memberships, and reports.
* Can extend, modify, or delete any membership.


_📌 Screenshot 9: Regular user attempting to access admin features (403 Forbidden)_

![Regular user attempting to access admin features (403 ACESS DENIED)](https://github.com/MariaGena/Images/blob/main/task15/Regular%20user%20attempting%20to%20access%20admin%20features%20(403%20ACESS%20DENIED).jpg?raw=true)

_📌 Screenshot 10: Regular user successfully extending their own membership_

![Regular user successfully extending their own membership](https://github.com/MariaGena/Images/blob/main/task15/Regular%20user%20successfully%20extending%20their%20own%20membership.jpg?raw=true)



_📌 Screenshot 11: Admin successfully managing all desks and memberships_

![Admin successfully managing all desks and memberships](https://github.com/MariaGena/Images/blob/main/task15/Admin%20successfully%20managing%20all%20desks%20and%20memberships.jpg?raw=true)

![Admin successfully managing all desks and memberships](https://github.com/MariaGena/Images/blob/main/task15/Admin%20successfully%20managing%20all%20desks%20and%20memberships...jpg?raw=true)

***

## Conclusion
Successfully implemented role-based access control (RBAC) for desks, memberships, and reports.

* Regular users can only view desks and manage their own memberships.
* Only admins can create, update, or delete desks and memberships.
* The reports page is now restricted to admins.
* All security measures were tested and confirmed to work as expected.

_📌 Final Screenshot 12: Push to GitHub with commit message_

![Push to GitHub with commit message](https://github.com/MariaGena/Images/blob/main/task15/Push%20to%20GitHub%20with%20commit%20message.jpg?raw=true)
