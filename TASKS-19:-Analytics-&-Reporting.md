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
       // Count total memberships
        $totalMemberships = Membership::count();

        // Count active memberships (memberships that are ongoing)
        $activeMemberships = Membership::where(function ($query) use ($startDate, $endDate) {
            $query->whereBetween('start_date', [$startDate, $endDate])
                  ->orWhereBetween('end_date', [$startDate, $endDate])
                  ->orWhere(function ($q) use ($startDate, $endDate) {
                      $q->where('start_date', '<=', $startDate)
                        ->where('end_date', '>=', $endDate);
                  });
        })
        ->count();
    

        // Get memberships active in the selected period
        $membershipIds = Membership::where(function ($query) use ($startDate, $endDate) {
            $query->whereBetween('start_date', [$startDate, $endDate])
                ->orWhereBetween('end_date', [$startDate, $endDate])
                ->orWhere(function ($q) use ($startDate, $endDate) {
                    $q->where('start_date', '<=', $startDate)
                        ->where('end_date', '>=', $endDate);
                });
        })
        ->pluck('id'); // Get membership IDs

        // Calculate total revenue based on active memberships in the given period
        $totalRevenue = Membership::where(function ($query) use ($startDate, $endDate) {
            $query->whereBetween('start_date', [$startDate, $endDate])
                ->orWhereBetween('end_date', [$startDate, $endDate])
                ->orWhere(function ($q) use ($startDate, $endDate) {
                    $q->where('start_date', '<=', $startDate)
                      ->where('end_date', '>=', $endDate);
                });
        })
        ->get()
        ->sum(function ($membership) use ($startDate, $endDate) {
            $membershipStart = Carbon::parse($membership->start_date);
            $membershipEnd = Carbon::parse($membership->end_date);
    
            // Determine the actual membership period within the requested range
            $effectiveStart = Carbon::parse($startDate)->max($membershipStart);
            $effectiveEnd = Carbon::parse($endDate)->min($membershipEnd);
    
            // Check if there is no overlap at all, in which case revenue = 0
            if ($effectiveEnd < $effectiveStart) {
                return 0;
            }
    
            // Retrieve the full membership amount paid
            $membershipPrice = $membership->amount_paid; // Use the price from the database
    
            // Calculate the portion of the membership that falls within this period
            $totalMembershipDays = $membershipStart->diffInDays($membershipEnd);
            $filteredMembershipDays = $effectiveStart->diffInDays($effectiveEnd);
    
            // Proportion of the period in the full membership term
            $proportion = $filteredMembershipDays / $totalMembershipDays;
    
            // Calculate revenue for this period
            return $membershipPrice * $proportion;
        });
```

_Screenshot: **Dashboard Controller Code** (`dashboard_controller.png`) — Код контроллера_

Total membership count

![Logic in DashboardController](https://github.com/MariaGena/Images/blob/main/task19/Logic%20in%20DashboardController.jpg?raw=true)

Membership activity and revenue count in Dashboard Controller

![Membership activity and revenue count in Dashboard Controller](https://github.com/MariaGena/Images/blob/main/task19/Membership%20activity%20and%20revenue%20count%20in%20Dashboard%20Controller.jpg?raw=true)

Revenue and occupied desks count in Dashboard Controller

![Revenue and occupied desks count in Dashboard Controller](https://github.com/MariaGena/Images/blob/main/task19/Revenue%20and%20occupied%20desks%20count%20in%20%20Dashboard%20Controller.jpg?raw=true)

Count memberships by type

![Logic in Dashboard Controller](https://github.com/MariaGena/Images/blob/main/task19/Logic%20in%20Dashboard%20Controller.jpg?raw=true)

***

### 3. Creating the Blade View

A new Blade file `resources/views/admin/dashboard.blade.php` was created to display the dashboard with charts and filters.

_Screenshot: **Dashboard View** (`admin_dashboard.png`) — Визуальный вид панели администратора_

![Dashboard View in February](https://github.com/MariaGena/Images/blob/main/task19/Dashboard%20View%20in%20February.jpg?raw=true)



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

In February

![Dashboard View in February](https://github.com/MariaGena/Images/blob/main/task19/Dashboard%20View%20in%20February.jpg?raw=true)

In March

![Dashboard View in March](https://github.com/MariaGena/Images/blob/main/task19/Dashboard%20View%20in%20March.jpg?raw=true)

In February and March

![Dashboard View in February and March](https://github.com/MariaGena/Images/blob/main/task19/Dashboard%20View%20in%20February%20and%20March.jpg?raw=true)

In May

![Dashboard View in May](https://github.com/MariaGena/Images/blob/main/task19/Dashboard%20View%20in%20May.jpg?raw=true)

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

![Chart Display with Fixed Size](https://github.com/MariaGena/Images/blob/main/task19/Chart%20Display%20with%20Fixed%20Size.jpg?raw=true)

***

### 6. Pushing the Project to GitHub

### Steps Taken:

- Switched to the `develop` branch:

`git checkout develop`

- Committed changes:

`git add .`

`git commit -m "Completed Stripe integration with real-time webhook handling for payment updates"`

- Pushed changes to GitHub:

`git push origin develop`

_Screenshot: Git Push Output_  

![Successful push to GitHub](https://github.com/MariaGena/Images/blob/main/task19/Successful%20push%20to%20GitHub.jpg?raw=true)

***

## Conclusion

The implementation successfully added an admin dashboard displaying key business metrics. The following enhancements were achieved:

- Date range filtering for relevant data.
- Correct calculation of active memberships and revenue within a given period.
- Proper visualization of desk occupancy using Chart.js.
- Fixes for navigation highlighting.
- Resolved chart size issues for better readability.

The admin dashboard now provides a clear and functional summary of key analytics, allowing administrators to track workspace utilization and revenue efficiently.
