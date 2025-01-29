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
```
### **Updated index.blade.php | Обновленный код index.blade.php**
```
<div class="mt-3 d-flex justify-content-center">
    {{ $products->links('pagination::bootstrap-5') }}
</div>
```
### **Screenshot after implementing pagination | Скриншот после внедрения пагинации**