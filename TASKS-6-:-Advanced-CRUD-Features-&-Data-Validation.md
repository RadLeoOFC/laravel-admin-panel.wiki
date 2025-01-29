# **Task Report: Advanced CRUD Features & Data Validation**  
# **Отчет по выполнению задания: Расширенные функции CRUD и валидация данных**  

---

## **Objectives | Цели**
- **Add pagination to the product listing page.**  
  ✅ **Добавить пагинацию на страницу списка продуктов.**  

- **Implement search and filtering by product name.**  
  ✅ **Реализовать поиск и фильтрацию по названию продукта.**  

- **Introduce advanced validation for product creation and editing.**  
  ✅ **Внедрить расширенную валидацию для создания и редактирования продуктов.**  

- **Enhance UI forms to display validation errors.**  
  ✅ **Обновить интерфейс форм с учетом ошибок валидации.**  

- **Commit changes to GitHub.**  
  ✅ **Зафиксировать изменения в GitHub.**  

---

## **1. Adding Pagination | Добавление пагинации**
### **Steps | Шаги:**
1. Opened `ProductController.php` and updated the `index()` method to include **pagination**.  
   ✅ Открыли `ProductController.php` и обновили метод `index()`, добавив **пагинацию**.  
2. Updated `index.blade.php` to display pagination links using `{{ $products->links() }}`.  
   ✅ Обновили `index.blade.php`, добавив `{{ $products->links() }}`.  

### **Updated `index()` method | Обновленный код метода `index()`**
```php
use Illuminate\Http\Request; // Import Request

public function index(Request $request)
{
    $search = $request->input('search');

    $products = Product::with('category')
        ->where('name', 'LIKE', "%$search%")
        ->paginate(10); // Paginate 10 items per page

    return view('products.index', compact('products'));
}


Updated index.blade.php | Обновленный код index.blade.php

<div class="mt-3 d-flex justify-content-center">
    {{ $products->links('pagination::bootstrap-5') }}
</div>

Screenshot after implementing pagination | Скриншот после внедрения пагинации

---

## **2. Implementing Search | Реализация поиска**
### **Steps | Шаги:**
1. Added a **search bar** in `index.blade.php` **above the product table**.  
   ✅ Добавили **поисковую строку** в `index.blade.php` **над таблицей продуктов**.  
2. Updated the `index()` method to filter products based on the `search` parameter.  
   ✅ Обновили метод `index()`, добавив фильтрацию по `search`.  

### **Search bar in `index.blade.php` | Поисковая строка в `index.blade.php`**
```blade
<form method="GET" action="{{ route('products.index') }}" class="mb-3">
    <div class="input-group">
        <input type="text" name="search" class="form-control" placeholder="Search by name..." value="{{ request('search') }}">
        <button type="submit" class="btn btn-secondary">Search</button>
    </div>
</form>

Screenshot of search bar and results | Скриншот поисковой строки и результатов


3. Improving Validation | Улучшение валидации
Steps | Шаги:

    Updated store() and update() methods to enforce unique product names and price limits.
    ✅ Обновили store() и update(), добавив проверку уникальности имени и ограничение цены.
    Used firstOrCreate() to prevent duplicate categories when a new one is added.
    ✅ Добавили firstOrCreate() для предотвращения дублирования категорий.

Updated store() method | Обновленный метод store()

public function store(Request $request)
{
    $validated = $request->validate([
        'name' => 'required|string|max:255|unique:products,name',
        'price' => 'required|numeric|min:0|max:999999.99',
        'description' => 'nullable|string',
        'category_id' => 'nullable|exists:categories,id',
        'new_category' => 'nullable|string|max:255',
    ]);

    if ($request->filled('new_category')) {
        $category = Category::firstOrCreate(['name' => $request->new_category]);
        $validated['category_id'] = $category->id;
    }

    Product::create($validated);
    return redirect()->route('products.index')->with('success', 'Product created successfully.');
}

Screenshot of validation error on product creation | Скриншот ошибки валидации при создании продукта

4. Displaying Validation Errors | Вывод ошибок валидации
Steps | Шаги:

    Updated create.blade.php and edit.blade.php to display validation errors in Bootstrap alert style.
    ✅ Обновили create.blade.php и edit.blade.php, добавив Bootstrap-стили для сообщений об ошибках.

Updated validation error block in create.blade.php & edit.blade.php | Обновленный код ошибок в create.blade.php и edit.blade.php

@if ($errors->any())
    <div class="alert alert-danger">
        <strong>Error!</strong> Please fix the following issues:
        <ul>
            @foreach ($errors->all() as $error)
                <li>{{ $error }}</li>
            @endforeach
        </ul>
    </div>
@endif

Screenshot of error message display | Скриншот формы с сообщением об ошибке

5. Committing and Pushing Changes to GitHub | Коммит и отправка изменений в GitHub
Steps | Шаги:

    Added modified files to Git
    ✅ Добавили измененные файлы в Git
    Committed with a meaningful message
    ✅ Создали коммит с описанием изменений
    Pushed changes to GitHub
    ✅ Отправили изменения на GitHub

git add .
git commit -m "Added pagination, search, and advanced validation for products"
git push origin main

Screenshot of terminal with git commit and git push | Скриншот терминала с git commit и git push

Final Results | Итоговые результаты

✅ Pagination added with 10 items per page.
✅ Search functionality implemented for filtering products.
✅ Advanced validation applied with unique names and price limits.
✅ Error messages displayed properly in forms.
✅ Changes committed and pushed to GitHub.

🚀 CRUD operations are now fully functional with pagination, search, and validation!
🚀 CRUD-операции теперь полностью готовы и работают с пагинацией, поиском и валидацией!