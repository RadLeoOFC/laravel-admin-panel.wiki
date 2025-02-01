# **Project Report: Desk Module Implementation**  

## **1. Project Overview (Обзор проекта)**  

### **Objective (Цель проекта)**  
The primary goal of this project is to integrate a new **Desk** entity into an existing Laravel application. The **Desk** entity will be used for managing desks (workspaces) in an office, a coworking space, or any similar environment.  

**Основная цель данного проекта** — внедрение новой сущности **Desk** в существующее Laravel-приложение. **Desk** будет использоваться для управления столами (рабочими местами) в офисе, коворкинге или аналогичной среде.  

### **Key Features (Основные функции):**  
- A **CRUD** (Create, Read, Update, Delete) system for managing desks.
- A structured database table to store desk information.  
- Laravel MVC (Model-View-Controller) implementation.  

***
***


## **2. Project Setup & Environment (Настройка проекта и среды)**  

### **Environment Setup (Настройка среды)**  
Before starting the development, the following technologies and tools were installed and configured:  

-  **Laravel 10+** (PHP-фреймворк)  
-  **PHP 8.1+** (Язык программирования)  
-  **MySQL 8+** (База данных)  
-  **Composer** (Менеджер зависимостей)  
-  **VS Code / PHPStorm** (Редактор кода)  
-  **Postman** (Инструмент тестирования API)  

🔽 **Screenshot: Laravel version check command**  
*(скриншот команды проверки версии Laravel)*  
```bash
php artisan --version
```
![Checking the correct environment setup (Laravel, PHP, MySQL).](https://github.com/RadLeoOFC/images/blob/main/task8/Checking%20the%20correct%20environment%20setup%20(Laravel,%20PHP,%20MySQL)..jpg?raw=true)

---
---

# **3. Database Schema & Migration (Схема базы данных и миграция)**  

## **Creating the Migration (Создание миграции)**  
To create the `desks` table, the following command was executed:  

Для создания таблицы `desks` была выполнена следующая команда:  
```bash
php artisan make:migration create_desks_table --create=desks
```
### **The generated migration file was updated as follows:**   

*Сгенерированный файл миграции был обновлен следующим образом:*  
```php
public function up()
{
    Schema::create('desks', function (Blueprint $table) {
        $table->id(); // Primary Key (Первичный ключ)
        $table->string('name'); // Desk Name (Название стола)
        $table->string('location')->nullable(); // Location of the desk (Местоположение стола)
        $table->enum('status', ['available', 'occupied'])->default('available'); // Status (Статус)
        $table->timestamps(); // created_at & updated_at (Временные метки)
    });
}
```

### **Executing the Migration (Выполнение миграции)**  

After editing, the migration was executed:  

После редактирования миграция была выполнена:  
```bash
php artisan migrate
```

![desks_table](https://github.com/RadLeoOFC/images/blob/main/task8/desks_table.jpg?raw=true)

---
---


# **4. Model Implementation (Реализация модели)**  

## **Creating the Model (Создание модели)**  

The **Desk** model was generated using the following command:  

Модель **Desk** была сгенерирована с помощью следующей команды:  
```bash
php artisan make:model Desk
```
## **Defining Fillable Attributes (Определение заполняемых атрибутов)**

In app/Models/Desk.php, the $fillable attributes were defined to allow mass assignment:

В app/Models/Desk.php были определены $fillable, чтобы разрешить массовое заполнение:
```php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Desk extends Model
{
    use HasFactory;

    protected $fillable = ['name', 'location', 'status'];
}

```

![desk model](https://github.com/RadLeoOFC/images/blob/main/task8/desk_model.jpg?raw=true)

---
---


# **5. Controller & Routes (Контроллер и маршруты)**  

## **Generating the Controller (Создание контроллера)**  

To manage desk-related logic, a resource controller was created using the following command:  

Для управления логикой, связанной с Desk, был создан ресурсный контроллер с помощью команды:  
```bash
php artisan make:controller DeskController --resource
```
This command automatically generates a controller with predefined methods for handling CRUD operations.  

Эта команда автоматически создает контроллер с предопределенными методами для обработки операций CRUD.  

The generated controller file **app/Http/Controllers/DeskController.php** contains the following methods:  

Сгенерированный файл контроллера **app/Http/Controllers/DeskController.php** содержит следующие методы:  

```php
namespace App\Http\Controllers;

<?php

   <?php

namespace App\Http\Controllers;

use App\Models\Desk;
use Illuminate\Http\Request;

class DeskController extends Controller
{
    /**
     * Display a listing of the resource
     */
    public function index()
    {
        $desks = Desk::all();
        return view('desks.index', compact('desks'));
    }

    /**
     * Show the form for creating a new resource.
     */
    public function create()
    {
        return view('desks.create');
    }

    /**
     * Store a newly created resource in storage.
     */
    public function store(Request $request)
    {
        $request->validate([
            'name' => 'required',
            'location' => 'required',
            'status' => 'required',
        ]);

        Desk::create($request->all());

        return redirect()->route('desks.index')->with('success', 'Desk created successfully.');
    }

    /**
     * Display the specified resource.
     */
    public function show(Desk $desk)
    {
        //
    }

    /**
     * Show the form for editing the specified resource.
     */
    public function edit(Desk $desk)
    {
        return view('desks.edit', compact('desk'));
    }

    /**
     * Update the specified resource in storage.
     */
    public function update(Request $request, Desk $desk)
    {
        $request->validate([
            'name' => 'required',
            'location' => 'required',
            'status' => 'required',
        ]);

        $desk->update($request->all());

        return redirect()->route('desks.index')->with('success', 'Desk updated successfully.');
    }

    /**
     * Remove the specified resource from storage.
     */
    public function destroy(Desk $desk)
    {
        $desk->delete();
        return redirect()->route('desks.index')->with('success', 'Desk deleted successfully.');
    }
}

}
```
Screenshot: Generated DeskController.php file in VS Code
(Скриншот сгенерированного файла DeskController.php в VS Code)

![Desk Controller](https://github.com/RadLeoOFC/images/blob/main/task8/desk_controller.jpg?raw=true)

---

## **Defining Routes (Определение маршрутов)**  

In **routes/web.php**, a resourceful route was added:  

В **routes/web.php** был добавлен ресурсный маршрут:  
```php
use App\Http\Controllers\DeskController;

Route::resource('desks', DeskController::class);
```
<html><body>
<!--StartFragment--><p>This route automatically maps the following endpoints to respective controller actions:</p><p>Этот маршрут автоматически связывает следующие конечные точки с соответствующими методами контроллера:</p>


Each of these routes corresponds to a function inside the `DeskController`, automatically handling the necessary HTTP requests.  

Каждый из этих маршрутов соответствует функции внутри `DeskController`, автоматически обрабатывая необходимые HTTP-запросы.  

🔽 **Screenshot: web.php route definition**  
*(Скриншот файла web.php с маршрутом DeskController)*  

![routes of desks](https://github.com/RadLeoOFC/images/blob/main/task8/routes_desk.jpg?raw=true)

---

## **Understanding Route Functionality (Понимание функционала маршрутов)**  

### **Displaying All Desks (Вывод списка столов)**  
When visiting `/desks`, the `index` method retrieves all desk records and passes them to the corresponding view:  

При посещении `/desks` метод `index` получает все записи столов и передает их в соответствующее представление:  
```php
public function index()
{
    $desks = Desk::all();
    return view('desks.index', compact('desks'));
}
```
### **Creating a Desk (Создание стола)**

When navigating to /desks/create, the create method returns a form to create a new desk:

При переходе на /desks/create метод create возвращает форму для создания нового стола:

```php
public function create()
{
    return view('desks.create');
}
```
---

### **Editing an Existing Desk (Редактирование существующего стола)**  

When accessing `/desks/{desk}/edit`, the `edit` method fetches the desk's data and returns the edit form:  

При переходе на `/desks/{desk}/edit` метод `edit` получает данные стола и возвращает форму редактирования:  

```php
public function edit(Desk $desk)
{
    return view('desks.edit', compact('desk'));
}
```
### **Explanation (Объяснение кода):**
Fetching the Desk Data (Получение данных стола):

The method retrieves the existing Desk record using route model binding.
Метод получает существующую запись Desk, используя привязку модели маршрута.
Returning the Edit View (Возвращение представления редактирования):

The method passes the Desk record to the edit view for editing.
Метод передает запись Desk в представление edit для редактирования.

🔽 Screenshot: Desk edit form in the UI
(Скриншот формы редактирования стола в пользовательском интерфейсе)

![Desk edit form in the UI](https://github.com/RadLeoOFC/images/blob/main/task8/Desks%20edit%20page.jpg?raw=true)

---

### **Saving a New Desk (Сохранение нового стола)**  

After submitting the create form, the `store` method is triggered via a `POST` request to `/desks`:  

После отправки формы создания вызывается метод `store` через `POST`-запрос на `/desks`:  

```php
public function store(Request $request)
{
    $request->validate([
        'name' => 'required|string|max:255',
        'location' => 'nullable|string|max:255',
        'status' => 'required|in:available,occupied'
    ]);

    Desk::create($request->all());

    return redirect()->route('desks.index')->with('success', 'Desk added successfully');
}
```

### **Explanation (Объяснение кода)**  

#### **Validation (Валидация)**  
- **The `name` field** is required and must be a string with a maximum length of 255 characters.  
- **The `location` field** is optional but must be a string with a maximum length of 255 characters if provided.  
- **The `status` field** must be either `available` or `occupied`.  

- **Поле `name`** является обязательным и должно быть строкой длиной не более 255 символов.  
- **Поле `location`** является необязательным, но, если указано, должно быть строкой длиной не более 255 символов.  
- **Поле `status`** должно содержать только значения `available` или `occupied`.  

---

#### **Storing the Desk Record (Сохранение записи стола)**  
- The method creates a new `Desk` record using mass assignment.  
- Метод создает новую запись `Desk`, используя массовое присвоение.  

---

#### **Redirecting the User (Перенаправление пользователя)**  
- After storing the record, the user is redirected back to the list of desks with a success message.  
- После сохранения записи пользователь перенаправляется обратно к списку столов с сообщением об успешном добавлении.  

---

🔽 **Screenshot: Desk creation form in the UI**  
*(Скриншот формы создания стола в пользовательском интерфейсе)*  

![Desk creation form in the UI](https://github.com/RadLeoOFC/images/blob/main/task8/Desks%20create%20page.jpg?raw=true)


### **Updating Desk Information (Обновление информации о столе)**  

When submitting the edit form, the `update` method is triggered via a `PUT/PATCH` request to `/desks/{desk}`:  

При отправке формы редактирования метод `update` вызывается через `PUT/PATCH`-запрос на `/desks/{desk}`:  
```php
public function update(Request $request, Desk $desk)
{
    $request->validate([
        'name' => 'required|string|max:255',
        'location' => 'nullable|string|max:255',
        'status' => 'required|in:available,occupied'
    ]);

    $desk->update($request->all());

    return redirect()->route('desks.index')->with('success', 'Desk updated successfully');
}
```
### **Explanation (Объяснение кода)**

### **Validation (Валидация)**  

The method first validates the incoming request to ensure:  

Метод сначала выполняет валидацию входящего запроса, проверяя:  

- **The `name` field** is required and must be a string with a maximum length of 255 characters.  
- **Поле `name`** является обязательным и должно быть строкой длиной не более 255 символов.  

- **The `location` field** is optional but must be a string with a maximum length of 255 characters if provided.  
- **Поле `location`** является необязательным, но, если указано, должно быть строкой длиной не более 255 символов.  

- **The `status` field** must be either `available` or `occupied`.  
- **Поле `status`** должно содержать только значения `available` или `occupied`.  

---

### **Updating the Desk Record (Обновление записи стола)**  

After successful validation, the `update` method updates the existing `Desk` record using mass assignment.  

После успешной валидации метод `update` обновляет существующую запись `Desk`, используя массовое присвоение.  

---

### **Redirecting the User (Перенаправление пользователя)**  

After updating the record, the user is redirected back to the list of desks with a success message.  

После обновления записи пользователь перенаправляется обратно к списку столов с сообщением об успешном обновлении.  

🔽 Screenshot: Desk update form in the UI
(Скриншот формы обновления стола в пользовательском интерфейсе)

![Desk updated successfully](https://github.com/RadLeoOFC/images/blob/main/task8/Desk%20updated%20successfully.jpg?raw=true)

---

### **Deleting a Desk (Удаление стола)**  

When sending a `DELETE` request to `/desks/{desk}`, the `destroy` method is triggered to remove the desk:  

При отправке `DELETE`-запроса на `/desks/{desk}` вызывается метод `destroy`, который удаляет стол:  

```php
public function destroy(Desk $desk)
{
    $desk->delete();
    return redirect()->route('desks.index')->with('success', 'Desk deleted successfully');
}
```
### **Explanation (Объяснение кода):**
Deleting the Desk Record (Удаление записи стола):

The method finds the specified Desk record and calls the delete() method to remove it from the database.
Метод находит указанную запись Desk и вызывает метод delete(), чтобы удалить её из базы данных.

Redirecting the User (Перенаправление пользователя):

After deletion, the user is redirected back to the list of desks with a success message.
После удаления пользователь перенаправляется обратно к списку столов с сообщением об успешном удалении.

🔽 Screenshot: Delete confirmation dialog in the UI
(Скриншот окна подтверждения удаления стола в пользовательском интерфейсе)

![Warning before deletion оf desk](https://github.com/RadLeoOFC/images/blob/main/task8/Desk%20before%20deliting.jpg?raw=true)

![Desk after deliting](https://github.com/RadLeoOFC/images/blob/main/task8/Desk%20after%20deliting.jpg?raw=true)

---
---

# **7. Views (Представления)**  

## **Overview (Обзор)**  

In Laravel, **views** are responsible for rendering the user interface. They are stored in the `resources/views/` directory and use **Blade** templating engine (`.blade.php`).  

В Laravel **представления (views)** отвечают за отображение пользовательского интерфейса. Они хранятся в каталоге `resources/views/` и используют **шаблонизатор Blade** (`.blade.php`).  

For the **Desk module**, three view files were created inside `resources/views/desks/`:  

Для модуля **Desk** были созданы три представления в `resources/views/desks/`:  

resources/views/desks/ ├── index.blade.php # View for listing all desks ├── create.blade.php # View for creating a new desk └── edit.blade.php # View for editing an existing desk


---

## **1️⃣ Listing All Desks (`index.blade.php`)**  

This view displays all desks in a table with options to **edit** and **delete** each desk.  

Это представление отображает все столы в виде таблицы с возможностью **редактирования** и **удаления**.  

```php
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Desk List</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
    <div class="container mt-5">
        <h1 class="mb-4">Desks</h1>
        <a href="{{ route('desks.create') }}" class="btn btn-primary mb-3">Create New Desk</a>

        @if(session('success'))
            <div class="alert alert-success">{{ session('success') }}</div>
        @endif

        
        <table class="table table-bordered">
            <thead>
                <tr>
                    <th>Name</th>
                    <th>Location</th>
                    <th>Status</th>
                    <th>Actions</th>
                </tr>
            </thead>
            <tbody>
                @foreach ($desks as $desk)
                <tr>
                    <td>{{ $desk->name }}</td>
                    <td>{{ $desk->location }}</td>
                    <td>{{ $desk->status }}</td>
                    <td>
                        <a href="{{ route('desks.edit', $desk->id) }}" class="btn btn-warning btn-sm">Edit</a>
                        <form action="{{ route('desks.destroy', $desk->id) }}" method="POST" class="d-inline">
                            @csrf
                            @method('DELETE')
                            <button type="submit" class="btn btn-danger btn-sm" onclick="return confirm('Are you sure?')">Delete</button>
                        </form>
                    </td>
                </tr>
                @endforeach
            </tbody>
        </table>
    </div>
</body>
</html>

```

### **Explanation (Объяснение кода)**

The view extends layouts.app, ensuring a consistent layout.
A button links to the create page (desks.create).
It displays a success message if a desk is added, updated, or deleted.
A table loops through $desks and displays each desk with edit and delete options.
A confirmation dialog prevents accidental deletions.

🔽 Screenshot: Desk listing page in the UI
(Скриншот страницы со списком столов в пользовательском интерфейсе)

![Desks index page](https://github.com/RadLeoOFC/images/blob/main/task8/Desks%20index%20page.jpg?raw=true)

---

## **1️⃣Creating a New Desk (create.blade.php)**
This view contains a form to add a new desk.
Это представление содержит форму для добавления нового стола.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Create Desk</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
    <div class="container mt-5">
        <h1>Create New Desk</h1>
        <a href="{{ route('desks.index') }}" class="btn btn-secondary mb-3">Back to List</a>

        
        @if ($errors->any())
            <div class="alert alert-danger">
                <ul>
                    @foreach ($errors->all() as $error)
                        <li>{{ $error }}</li>
                    @endforeach
                </ul>
            </div>
        @endif

        <form action="{{ route('desks.store') }}" method="POST">
            @csrf
            <div class="mb-3">
                <label class="form-label">Desk Name</label>
                <input type="text" name="name" class="form-control" required>
            </div>

            <div class="mb-3">
                <label class="form-label">Location</label>
                <input type="text" name="location" class="form-control" required>
            </div>

            <div class="mb-3">
                <label class="form-label">Status</label>
                <select name="status" class="form-select">
                    <option value="available">Available</option>
                    <option value="occupied">Occupied</option>
                    <option value="maintenance">Maintenance</option>
                </select>
            </div>

            <button type="submit" class="btn btn-success">Create Desk</button>
        </form>
    </div>
</body>
</html>


```

### **Explanation (Объяснение кода)**

A back button allows navigation back to the list (desks.index).
If there are validation errors, they are displayed in an alert.
The form uses POST and includes CSRF protection (@csrf).
The status field uses a dropdown (<select>) to ensure valid inputs.

🔽 Screenshot: Create desk form in the UI
(Скриншот формы создания стола в пользовательском интерфейсе)

![Create desk form in the UI](https://github.com/RadLeoOFC/images/blob/main/task8/Desk%20create%20form%20in%20the%20UI.jpg?raw=true)

---

## **3️⃣Editing an Existing Desk (edit.blade.php)**
This view loads an existing desk's data into an editable form.
Это представление загружает существующие данные стола в редактируемую форму.

```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Edit Desk</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
    <div class="container mt-5">
        <h1>Edit Desk</h1>
        <a href="{{ route('desks.index') }}" class="btn btn-secondary mb-3">Back to List</a>

        @if ($errors->any())
            <div class="alert alert-danger">
                <ul>
                    @foreach ($errors->all() as $error)
                        <li>{{ $error }}</li>
                    @endforeach
                </ul>
            </div>
        @endif

        
        <form action="{{ route('desks.update', $desk->id) }}" method="POST">
            @csrf
            @method('PUT')

            <div class="mb-3">
                <label class="form-label">Desk Name</label>
                <input type="text" name="name" class="form-control" value="{{ $desk->name }}" required>
            </div>

            <div class="mb-3">
                <label class="form-label">Location</label>
                <input type="text" name="location" class="form-control" value="{{ $desk->location }}" required>
            </div>

            <div class="mb-3">
                <label class="form-label">Status</label>
                <select name="status" class="form-select">
                    <option value="available" {{ $desk->status == 'available' ? 'selected' : '' }}>Available</option>
                    <option value="occupied" {{ $desk->status == 'occupied' ? 'selected' : '' }}>Occupied</option>
                    <option value="maintenance" {{ $desk->status == 'maintenance' ? 'selected' : '' }}>Maintenance</option>
                </select>
            </div>

            <button type="submit" class="btn btn-primary">Update Desk</button>
        </form>
    </div>
</body>
</html>

```

### **Explanation (Объяснение кода)**

The form is pre-filled with the desk's current data using value="{{ $desk->field }}".
The selected status is dynamically set with selected.
The form sends a PUT request using @method('PUT') to update the desk.

🔽 Screenshot: Edit desk form in the UI
(Скриншот формы редактирования стола в пользовательском интерфейсе)

![Edit desk form with dropping list](https://github.com/RadLeoOFC/images/blob/main/task8/Edit%20desk%20form%20with%20dropping%20list.jpg?raw=true)
---

## **Summary (Резюме)**

✅ index.blade.php — отображает список столов с кнопками редактирования и удаления.
✅ create.blade.php — предоставляет форму для добавления нового стола.
✅ edit.blade.php — загружает существующие данные стола для редактирования.

🔽 Screenshot: Full Desk module views in the UI
(Скриншот всех представлений модуля Desk в пользовательском интерфейсе)

---
---

# **8. Git Version Control (Управление версиями Git)**  

## **1️⃣ Initializing Git (Инициализация Git)**  

To start tracking changes, initialize Git in the project directory:  

Чтобы начать отслеживать изменения, инициализируйте Git в папке проекта:  

```bash
git init
```
### **Adding and Committing Changes (Добавление и фиксация изменений)**

Check the status of modified files:

Проверка статуса файлов:

```bash
git status
```

Add all changes and commit them:
Добавление и фиксация изменений:

```bash
git add .
git commit -m "Added Desk module with CRUD"
```

Pushing to GitHub (Отправка в удаленный репозиторий)

```bash
git push origin develop
```

![The project was successfuly pushed on GitHub](https://github.com/RadLeoOFC/images/blob/main/task8/github_commit.jpg?raw=true)

---
---

# **Conclusion (Заключение)**

In this project, we successfully implemented a CRUD system for managing desks using Laravel. The key takeaways include:
✔ Understanding Laravel migrations and models.
✔ Implementing a RESTful controller with CRUD methods.
✔ Creating views for user interaction.
✔ Managing database records efficiently.

This module can be extended with features like desk booking, user roles, and API integration in future iterations. 🚀

🔽 Screenshot: Final working application UI
(скриншот готового интерфейса приложения)

![Full Desk module views in the UI](https://github.com/RadLeoOFC/images/blob/main/task8/Full%20Desk%20module%20views%20in%20the%20UI.jpg?raw=true)

***
