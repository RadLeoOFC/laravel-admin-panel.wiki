## **1. Objective**
The goal of this task was to implement a `categories` table and establish a "one-to-many" relationship between `categories` and `products`.

---

## **2. Steps Completed**

### **2.1 Creating the `categories` Table**

- **Created a migration with the command:** 

`php artisan make:migration create_categories_table --create=categories`

- **Added the following structure to the up method of the migration:**

```php
Schema::create('categories', function (Blueprint $table) {
    $table->id(); // Primary key
    $table->string('name'); // Category name
    $table->timestamps(); // created_at and updated_at columns
});
```
- **Executed the migration:**

`php artisan migrate`

### **Screenshots:**

**1. Migration file `create_categories_table`.**

This screenshot shows the migration file that creates the `categories `table.

![categories table in code](https://github.com/RadLeoOFC/images/blob/main/task4/categories%20table%20in%20code.jpg?raw=true)

***

**2. Database `categories `table (phpMyAdmin).**

Screenshot of the `categories` table in the database after migration.

![categories table in phpmyAdmin](https://github.com/RadLeoOFC/images/blob/main/task4/categories%20table%20in%20phpmyAdmin.jpg?raw=true)


***

***

## 2.2 Adding Foreign Key to products Table

- **Created a migration:**

`php artisan make:migration add_category_id_to_products_table --table=products`

- **Added a foreign key in the `up` method:**

```php
Schema::table('products', function (Blueprint $table) {
    $table->foreignId('category_id')->nullable()->constrained('categories')->onDelete('cascade');
});
```
- **Executed the migration:**

`php artisan migrate`

### Screenshots:

**3. Migration file add_category_id_to_products_table.**

English: This screenshot shows the migration file that adds the category_id foreign key to the products table.

Russian: Этот скриншот показывает файл миграции, добавляющий внешний ключ category_id в таблицу products.

**4. Database products table with category_id (phpMyAdmin).**

English: Screenshot of the products table with the added category_id column.

Russian: Скриншот таблицы products с добавленным столбцом category_id.


***

***
## 2.3 Defining Relationships in Models

- **In the `Product.php` model, added the `category` method:**
```php
public function category()
{
    return $this->belongsTo(Category::class);
}
```
- **In the `Category.php` model, added the `products` method:**
```php
public function products()
{
    return $this->hasMany(Product::class);
}
```

### Screenshots:

**5. Product.php with category method.**

English: This screenshot shows the category method in the Product model, representing the belongsTo relationship.

Russian: Этот скриншот показывает метод category в модели Product, представляющий связь belongsTo.

**6. Category.php with products method.**

English: This screenshot shows the products method in the Category model, representing the hasMany relationship.

Russian: Этот скриншот показывает метод products в модели Category, представляющий связь hasMany.


***

***
## 2.4 Updating CRUD Forms

- **Added a dropdown for selecting categories in the product creation/edit form:**

```php
<label for="category_id">Category</label>
<select name="category_id" id="category_id">
    @foreach($categories as $category)
        <option value="{{ $category->id }}">{{ $category->name }}</option>
    @endforeach
</select>
```
- **Loaded categories in the controller:**
```php
public function create()
{
    $categories = Category::all();
    return view('products.create', compact('categories'));
}
```

- **Ensured category_id is saved during product creation:**
```php
public function store(Request $request)
{
    $validated = $request->validate([
        'name' => 'required|string|max:255',
        'category_id' => 'nullable|exists:categories,id',
    ]);

    Product::create($validated);

    return redirect()->route('products.index');
}
```

### Screenshots:

**7. Product creation/edit form with dropdown.**

English: This screenshot shows the product creation/edit form with a dropdown for category selection.

Russian: Этот скриншот показывает форму создания/редактирования продукта с выпадающим списком для выбора категории.

**8. Controller's create method.**

English: This screenshot shows the create method in the controller, which loads categories for the form.

Russian: Этот скриншот показывает метод create в контроллере, который загружает категории для формы.


***
## 2.5 Adding Indexing
- **Created a migration:**
`php artisan make:migration add_index_to_category_id_on_products_table --table=products`

- **Added an index to the category_id column:**
```php
Schema::table('products', function (Blueprint $table) {
    $table->index('category_id');
});
```
- **Executed the migration:**

`php artisan migrate`

### Screenshots:

9. Migration file add_index_to_category_id_on_products_table.

English: This screenshot shows the migration file that adds an index to the category_id column in the products table.

Russian: Этот скриншот показывает файл миграции, добавляющий индекс на колонку category_id в таблице products.

***
***

## 3. Importance of Relationships

**Relationships in the database:**

- Simplify managing related data (e.g., products tied to categories).
- Maintain data integrity using foreign keys.
- Improve query performance through indexing.
- Enhance code readability with Eloquent methods like `belongsTo` and `hasMany`.


***

***


