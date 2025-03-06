# Automated Testing (Unit & Feature Tests) Report

## Objective
The goal of this task was to improve the reliability of the codebase by implementing **PHPUnit** and **Pest** tests for critical features such as **desk booking, membership creation, and payment flow**. Additionally, **Continuous Integration (CI)** was configured to ensure that tests run automatically on every push and pull request.

```
php -v
composer -V
mysql --version
git --version
php artisan --version
laravel --version
```
![Project settings](https://github.com/MariaGena/Images/blob/main/task20/Project%20settings.jpg?raw=true)

***

## Task Execution

### 1. Setting Up the Testing Environment
Before writing tests, the testing environment was configured. The `.env.testing` file was updated to ensure that the application uses a separate database (`test_database`) during test execution.

_**Screenshot: Environment Setup (`установка-pest.png` / `installing-pest.png`)**_

![running tests](https://github.com/MariaGena/Images/blob/main/task20/test%20run.jpg?raw=true)
To verify the setup, a test run was performed using the command:

```bash
php artisan test
```

_**Screenshot: Initial Test Execution (`запуск-тестов.png` / `running-tests.png`)**_

***

### 2. Unit Testing

#### 2.1. Testing Model Relationships
A unit test was created to verify that a **Membership** belongs to a **User**:

```php
public function test_membership_belongs_to_user()
{
    $user = User::factory()->create();
    $membership = Membership::factory()->create(['user_id' => $user->id]);

    $this->assertInstanceOf(User::class, $membership->user);
    $this->assertEquals($user->id, $membership->user->id);
}
```



#### 2.2. Testing Availability Logic (No Double-Booking)
A unit test was implemented to ensure that **double-booking of a desk is not possible**:

```php
public function test_desk_cannot_be_double_booked()
{
    $user = User::factory()->create();
    $desk = Desk::factory()->create();

    Booking::factory()->create([
        'user_id' => $user->id,
        'desk_id' => $desk->id,
        'date' => now()->toDateString(),
    ]);

    $this->expectException(\Exception::class);

    Booking::factory()->create([
        'user_id' => $user->id,
        'desk_id' => $desk->id,
        'date' => now()->toDateString(),
    ]);
}
```

_**Screenshot: Relationship & Availability Tests**_

![Model relationship test](https://github.com/MariaGena/Images/blob/main/task20/Membrship%20test%20belongs%20to%20user%20and%20cannot%20create%20membership%20when%20booked.jpg?raw=true)

***

### 3. Feature Testing

#### 3.1. Testing HTTP Requests (Membership Creation)
A feature test was written to verify that membership creation via an API request works as expected:

```php
public function test_membership_creation_via_api()
{
    $user = User::factory()->create();

    $response = $this->actingAs($user)->postJson('/api/memberships', [
        'plan' => 'premium',
        'start_date' => now()->toDateString(),
    ]);

    $response->assertStatus(201);
    $this->assertDatabaseHas('memberships', ['plan' => 'premium']);
}
```

_**Screenshot: Membership API Test (`тест-api-членство.png` / `membership-api-test.png`)**_

#### 3.2. Testing Role-Based Access Control
A feature test was implemented to verify that only administrators can access certain routes:

```php
public function test_only_admin_can_access_admin_routes()
{
    $admin = User::factory()->create(['role' => 'admin']);
    $user = User::factory()->create(['role' => 'user']);

    $this->actingAs($admin)->get('/admin/dashboard')->assertStatus(200);
    $this->actingAs($user)->get('/admin/dashboard')->assertStatus(403);
}
```

_**Screenshot: Role Access Test (`тест-ролевого-доступа.png` / `role-access-test.png`)**_

![Role access test](https://github.com/MariaGena/Images/blob/main/task20/Role%20access%20test.jpg?raw=true)

***

### 4. Continuous Integration (CI) Setup

GitHub Actions was configured to automatically run tests on every push and pull request. A workflow file `.github/workflows/tests.yml` was created:

```yaml
name: Run Laravel Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v3

      - name: Set up PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: 8.2

      - name: Install dependencies
        run: composer install --prefer-dist --no-progress --no-suggest

      - name: Copy environment file
        run: cp .env.example .env

      - name: Generate application key
        run: php artisan key:generate

      - name: Run migrations
        run: php artisan migrate --env=testing

      - name: Run tests
        run: php artisan test

```

_**Screenshot: CI Test Execution (`ci-тесты.png` / `ci-tests.png`)**_

![ci-tests](https://github.com/MariaGena/Images/blob/main/task20/ci-tests.jpg?raw=true)

ci-tests started

![ci-tests](https://github.com/MariaGena/Images/blob/main/task20/ci-tests%20started.jpg?raw=true)

ci-tests continued

![ci-tests](https://github.com/MariaGena/Images/blob/main/task20/ci-tests%20continued.jpg?raw=true)

ci-tests ended

![ci-tests](https://github.com/MariaGena/Images/blob/main/task20/ci-tests%20ended.jpg?raw=true)

***

## Conclusion

The automated testing implementation significantly improves code reliability by covering key features such as **model relationships, desk booking availability, and role-based access control**. The setup ensures that each feature behaves as expected and prevents potential bugs from being introduced.

Additionally, **Continuous Integration (CI)** was successfully integrated using GitHub Actions, ensuring that tests run automatically on each push and pull request.

By using **factories**, test execution is streamlined, making the tests both **efficient and scalable**. Future improvements could include adding more **edge case scenarios** and **performance testing** for critical operations.
