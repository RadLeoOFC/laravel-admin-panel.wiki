# API Development Report

## Objective

The objective of this task is to expose certain functionalities, such as listing desks and memberships, via an API for external or frontend integration. The API should be secured using token-based authentication and properly documented.

---

## 1. API Routes

The API routes are defined in `routes/api.php`. These routes allow for reading and writing data related to desks and memberships. The routes are prefixed with `v1/` to support future versioning.

### Implemented Routes:
```php
Route::prefix('v1')->group(function () {
    Route::get('/desks', [DeskController::class, 'index']);
    Route::post('/desks', [DeskController::class, 'store']);
    Route::get('/desks/{desk}', [DeskController::class, 'show']);
    Route::put('/desks/{desk}', [DeskController::class, 'update']);
    Route::delete('/desks/{desk}', [DeskController::class, 'destroy']);

    Route::get('/memberships', [MembershipController::class, 'index']);
    Route::post('/memberships', [MembershipController::class, 'store']);
    Route::get('/memberships/{membership}', [MembershipController::class, 'show']);
    Route::put('/memberships/{membership}', [MembershipController::class, 'update']);
    Route::delete('/memberships/{membership}', [MembershipController::class, 'destroy']);

    Route::post('/login', [AuthController::class, 'login']);
    Route::post('/logout', [AuthController::class, 'logout'])->middleware('auth:sanctum');
});
```
**Screenshot: Laravel Route List**
_(Скриншот с результатом `php artisan route:list`)_

![Laravel Route List](https://github.com/MariaGena/Images/blob/main/task18/Laravel%20Route%20List.jpg?raw=true)

---

## 2. API Controllers

API controllers handle the logic for interacting with desks and memberships. Separate controllers were created using Laravel Artisan:

```bash
php artisan make:controller Api/DeskController
php artisan make:controller Api/MembershipController
php artisan make:controller Api/AuthController
```
![Creation of Api controllers](https://github.com/MariaGena/Images/blob/main/task18/Creation%20of%20Api%20controllers.jpg?raw=true)


**Screenshot: Api/DeskController.php**
![Api/DeskController.php in code editor](https://github.com/MariaGena/Images/blob/main/task18/Api%20DeskController.php%20in%20code%20editor.jpg?raw=true)

**Screenshot: Api/MembershipController.php**
![Api/MembershipController.php in code editor](https://github.com/MariaGena/Images/blob/main/task18/Api%20MembershipController.php%20in%20code%20editor.jpg?raw=true)

**Screenshot: Api/AuthController.php**
![Api/AuthController.php in code editor](https://github.com/MariaGena/Images/blob/main/task18/Api%20AuthController.php%20in%20code%20editor.jpg?raw=true)

### Example: DeskController Implementation
```php
public function update(Request $request, Desk $desk)
{
    $request->validate([
        'name' => 'string|max:255',
        'location' => 'string|max:255',
        'status' => 'in:available,occupied,maintenance',
    ]);

    $desk->update($request->all());

    return response()->json(['message' => 'Desk updated successfully', 'desk' => $desk], 200);
}
```

**Screenshot: Updating a Desk**
_(Скриншот успешного выполнения PUT-запроса к `/api/v1/desks/{id}`)_

![Updating a Desk](https://github.com/MariaGena/Images/blob/main/task18/Updating%20a%20Desk.jpg?raw=true)

---

## 3. API Authentication

To protect the API endpoints, Laravel Sanctum was implemented for token-based authentication. Only authenticated users can modify resources.

### Steps:
1. Install Sanctum
   ```bash
   composer require laravel/sanctum
   php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
   php artisan migrate
   ```
![Sanctum installation](https://github.com/MariaGena/Images/blob/main/task18/Sanctum%20installation.jpg?raw=true)

2. Configure Sanctum Middleware in `app/Http/Kernel.php`
   ```php
   protected $middlewareGroups = [
       'api' => [
           \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
           'throttle:api',
           \Illuminate\Routing\Middleware\SubstituteBindings::class,
       ],
   ];
   ```

![Kernel file with API](https://github.com/MariaGena/Images/blob/main/task18/Kernel%20file%20with%20API.jpg?raw=true)


3. Protect Routes
   ```php
   Route::middleware('auth:sanctum')->group(function () {
       Route::put('/desks/{desk}', [DeskController::class, 'update']);
       Route::delete('/desks/{desk}', [DeskController::class, 'destroy']);
   });
   ```

**Screenshot: Unauthorized API Request (401 Error)**
_(Скриншот ошибки 401 при попытке изменить данные без токена)_

![Unauthorized Error](https://github.com/MariaGena/Images/blob/main/task18/Unauthorized%20Error.jpg?raw=true)

**Screenshot: Logging In and Retrieving Token**
_(Скриншот успешного логина и получения токена)_

![Logging In and Retrieving Token](https://github.com/MariaGena/Images/blob/main/task18/Logging%20In%20and%20Retrieving%20Token.jpg?raw=true)

---

## 4. Versioning & Documentation

To support API versioning, all routes are prefixed with `v1/`. This ensures future compatibility as new versions of the API can be introduced without breaking existing implementations.

### API Documentation

A basic API documentation folder (`docs/`) has been created to store endpoint details. The documentation includes:

- **HTTP Method**: `GET`, `POST`, `PUT`, `DELETE`
- **Endpoint**: `/api/v1/desks`
- **Request Parameters**: JSON payload examples
- **Response Examples**

Additionally, Postman can be used for documenting and testing the API.

**Screenshot: API Requests in Postman**
_(Скриншот выполнения запросов в Postman)_

_Creation of desk
![API Request in Postman](https://github.com/MariaGena/Images/blob/main/task18/API%20Request%20in%20Postman.jpg?raw=true)

![Creating a desk in Potstam causes the new desk to appear in the user interface](https://github.com/MariaGena/Images/blob/main/task18/Desk%20creation%20in%20potstam%20result%20in%20UI.jpg?raw=true)

_Creation of membership
![API Request in Postman for membership creation](https://github.com/MariaGena/Images/blob/main/task18/API%20Request%20in%20Postman%20for%20membership%20creation.jpg?raw=true)

![Creating a membership in Potstam causes the new membership to appear in the user interface](https://github.com/MariaGena/Images/blob/main/task18/Membership%20creation%20in%20potstam%20result%20in%20UI.jpg?raw=true)

---

## Conclusion

The API has been successfully developed with the following key features:

- **RESTful API endpoints** for desks and memberships.
- **Token-based authentication** using Laravel Sanctum.
- **Proper validation** for incoming requests.
- **Versioning support** for future updates.
- **Basic API documentation** for external developers.

Future improvements can include rate limiting, API logging, and detailed Swagger documentation.

