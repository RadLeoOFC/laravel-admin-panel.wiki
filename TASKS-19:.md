# Analytics & Reporting - Implementation Report

## Objective
The goal of this task was to develop an admin dashboard displaying key metrics such as desk occupancy, total memberships, active memberships, and revenue generated. The dashboard includes data visualization with charts and allows filtering by date.

***

## Implementation Details

### 1. Dashboard View
A Blade file `resources/views/admin/dashboard.blade.php` was created to display the dashboard. It includes:  
- A summary of total memberships, active memberships, and revenue.
- A chart showing occupied vs. available desks.
- A date range filter for analytics.

_Screenshot: Dashboard UI_  
_Скриншот: Внешний вид панели администратора_  
*File: fixed_dashboard_active.png*

***



### 2. Querying Data
Eloquent queries were used to aggregate key data:  
```php
// Count total memberships
$totalMemberships = Membership::count();

// Count active memberships within selected period
$activeMemberships = Membership::where(function ($query) use ($startDate, $endDate) {
    $query->whereBetween('start_date', [$startDate, $endDate])
          ->orWhereBetween('end_date', [$startDate, $endDate])
          ->orWhere(function ($q) use ($startDate, $endDate) {
              $q->where('start_date', '<=', $startDate)
                ->where('end_date', '>=', $endDate);
          });
})->count();

// Calculate revenue based on memberships in the selected period
$membershipIds = Membership::where(function ($query) use ($startDate, $endDate) {
    $query->whereBetween('start_date', [$startDate, $endDate])
          ->orWhereBetween('end_date', [$startDate, $endDate])
          ->orWhere(function ($q) use ($startDate, $endDate) {
              $q->where('start_date', '<=', $startDate)
                ->where('end_date', '>=', $endDate);
          });
})->pluck('id');

$totalRevenue = Payment::whereIn('membership_id', $membershipIds)->sum('amount');
```

_Screenshot: Data filtering UI_  
_Скриншот: Фильтрация данных_  
*File: fixed_revenue_chart.png*


***


### 3. Chart Integration
A doughnut chart was implemented using Chart.js to visualize desk occupancy:

```blade
<!-- Desk Occupancy Chart with fixed size -->
<div class="d-flex justify-content-center mt-4">
    <canvas id="deskChart" style="max-width: 500px; max-height: 500px;"></canvas>
</div>

<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<script>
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
</script>
```

_Screenshot: Fixed chart size_  
_Скриншот: Исправленный размер диаграммы_  
*File: fixed_chart_size.png*

### 4. Sidebar Navigation Fix
An issue was identified where the "Dashboard" menu item was not highlighted when on the dashboard page. The issue was resolved by modifying the sidebar Blade file:

**Before:**
```php
<a href="{{ route('admin.dashboard') }}" class="nav-link {{ request()->routeIs('admin.dashboard.*') ? 'active' : 'text-dark' }}">
```

**After (Fixed Version):**
```php
<a href="{{ route('admin.dashboard') }}" class="nav-link {{ request()->routeIs('admin.dashboard') ? 'active' : 'text-dark' }}">
```

_Screenshot: Fixed active menu highlight_  
_Скриншот: Исправленное выделение активного меню_  
*File: fixed_dashboard_active.png*

***

## Conclusion

The admin dashboard was successfully implemented, displaying key analytics such as desk occupancy, active memberships, and revenue within a selected date range. Several issues were identified and resolved, including incorrect membership filtering, revenue calculations, and sidebar navigation highlighting. The final implementation provides a well-structured, visually appealing, and user-friendly analytics dashboard.
