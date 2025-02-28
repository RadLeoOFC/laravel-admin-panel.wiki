# Analytics & Reporting Implementation Report

## Objective

The objective of this task was to create an admin dashboard that displays key metrics, including desk occupancy, total memberships, active memberships, and revenue generated. The dashboard should allow filtering by date and visualize data using charts.

***

## Implementation Steps

### 1. Setting Up Routes

A route for the admin dashboard was added in `routes/web.php`:

```php
use App\Http\Controllers\Admin\DashboardController;

Route::get('/admin/dashboard', [DashboardController::class, 'index'])->name('admin.dashboard');
```

_Screenshot: **Routes Configuration** (`routes_web.png`) — Настройки маршрутов_

![Added routes in web.php file](https://github.com/MariaGena/Images/blob/main/task19/Added%20routes%20in%20web.php%20file.jpg?raw=true)

![Added routes in the web.php file](https://github.com/MariaGena/Images/blob/main/task19/Added%20routes%20in%20the%20web.php%20file.jpg?raw=true)

***

### 2. Creating the Dashboard Controller

A new controller was created: `app/Http/Controllers/Admin/DashboardController.php`. This controller retrieves necessary metrics using Eloquent queries and processes data for visualization.

**Code snippet for fetching key metrics:**

```php
$totalMemberships = Membership::count();

$activeMemberships = Membership::where(function ($query) use ($startDate, $endDate) {
        $query->whereBetween('start_date', [$startDate, $endDate])
              ->orWhereBetween('end_date', [$startDate, $endDate])
              ->orWhere(function ($q) use ($startDate, $endDate) {
                  $q->where('start_date', '<=', $startDate)
                    ->where('end_date', '>=', $endDate);
              });
    })
    ->count();

$totalRevenue = Payment::whereBetween('created_at', [$startDate, $endDate])->sum('amount');
```

_Screenshot: **Dashboard Controller Code** (`dashboard_controller.png`) — Код контроллера_

![Logic in DashboardController](https://github.com/MariaGena/Images/blob/main/task19/Logic%20in%20DashboardController.jpg?raw=true)

![Membership activity and revenue count in Dashboard Controller](https://github.com/MariaGena/Images/blob/main/task19/Membership%20activity%20and%20revenue%20count%20in%20Dashboard%20Controller.jpg?raw=true)

![Revenue and occupied desks count in Dashboard Controller](https://github.com/MariaGena/Images/blob/main/task19/Revenue%20and%20occupied%20desks%20count%20in%20%20Dashboard%20Controller.jpg?raw=true)

![Logic in Dashboard Controller](https://github.com/MariaGena/Images/blob/main/task19/Logic%20in%20Dashboard%20Controller.jpg?raw=true)

***

### 3. Creating the Blade View

A new Blade file `resources/views/admin/dashboard.blade.php` was created to display the dashboard with charts and filters.

_Screenshot: **Dashboard View** (`admin_dashboard.png`) — Визуальный вид панели администратора_

![Dashboard View](https://github.com/MariaGena/Images/blob/main/task19/Dashboard%20View.jpg?raw=true)



***

### 4. Implementing Filtering by Date

A date range selection form was added to filter results dynamically.

```blade
<form action="{{ route('admin.dashboard') }}" method="GET" class="mb-4">
    <div class="row">
        <div class="col-md-3">
            <input type="date" name="start_date" class="form-control" value="{{ $startDate }}">
        </div>
        <div class="col-md-3">
            <input type="date" name="end_date" class="form-control" value="{{ $endDate }}">
        </div>
        <div class="col-md-3">
            <button type="submit" class="btn btn-primary">Filter</button>
        </div>
    </div>
</form>
```

_Screenshot: **Date Filtering UI** (`date_filter.png`) — Фильтрация по дате_

_In March_

![Date filtering UI](https://github.com/MariaGena/Images/blob/main/task19/Dashboard%20%20%20View.jpg?raw=true)

_In April_

![Date filtering UI](https://github.com/MariaGena/Images/blob/main/task19/Dashboard%20View%20(April).jpg?raw=true)

_In May_

![Date Filtering UI](https://github.com/MariaGena/Images/blob/main/task19/Dashboard%20%20View.jpg?raw=true)

***

### 5. Integrating Chart.js

Chart.js was used to visualize desk occupancy. The `<canvas>` element was properly resized to avoid excessive scaling issues.

```blade
<div class="d-flex justify-content-center mt-4">
    <canvas id="deskChart" style="max-width: 500px; max-height: 500px;"></canvas>
</div>
```

```js
var ctx = document.getElementById('deskChart').getContext('2d');
var deskChart = new Chart(ctx, {
    type: 'doughnut',
    data: {
        labels: ['Occupied Desks', 'Available Desks'],
        datasets: [{
            data: [{{ $occupiedDesks }}, {{ $availableDesks }}],
            backgroundColor: ['#FF6384', '#36A2EB']
        }]
    },
    options: {
        responsive: true,
        maintainAspectRatio: false
    }
});
```

_Screenshot: **Chart Display with Fixed Size** (`fixed_chart_size.png`) — Отображение диаграммы с фиксированным размером_

***

### 6. Fixing Navigation Issues

The sidebar navigation was updated to highlight the active menu item when accessing `/admin/dashboard`:

```php
<a href="{{ route('admin.dashboard') }}" class="nav-link {{ request()->routeIs('admin.dashboard') ? 'active' : 'text-dark' }}">
    <i class="bi bi-people"></i> Dashboard
</a>
```

_Screenshot: **Sidebar Active State Fixed** (`fixed_sidebar_active.png`) — Исправленный активный пункт в боковом меню_

***

## Conclusion

The implementation successfully added an admin dashboard displaying key business metrics. The following enhancements were achieved:

- Date range filtering for relevant data.
- Correct calculation of active memberships and revenue within a given period.
- Proper visualization of desk occupancy using Chart.js.
- Fixes for navigation highlighting.
- Resolved chart size issues for better readability.

The admin dashboard now provides a clear and functional summary of key analytics, allowing administrators to track workspace utilization and revenue efficiently.
