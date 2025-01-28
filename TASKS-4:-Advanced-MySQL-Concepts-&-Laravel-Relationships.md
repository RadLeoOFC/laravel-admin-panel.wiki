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

- **Migration file `create_categories_table`.**

This screenshot shows the migration file that creates the `categories `table.

![categories table in code](https://github.com/RadLeoOFC/images/blob/main/task4/categories%20table%20in%20code.jpg?raw=true)

***

- **Database `categories `table (phpMyAdmin).**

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

- ** Migration add_category_id_to_products_table.**

![php artisan migrate](https://github.com/RadLeoOFC/images/blob/main/task4/php%20artisan%20migrate.jpg?raw=true)

***

- **Database products table with category_id (phpMyAdmin).**

Screenshot of the products table with the added category_id column.

![Database products table with category_id](https://github.com/RadLeoOFC/images/blob/main/task4/Database%20products%20table%20with%20category_id.jpg?raw=true)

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

- **Product.php with category method.**

This screenshot shows the category method in the Product model, representing the belongsTo relationship.

![Product.php with category method](https://github.com/RadLeoOFC/images/blob/main/task4/Product.php%20with%20category%20method.jpg?raw=true)

***

- **Category.php with products method.**

This screenshot shows the products method in the Category model, representing the hasMany relationship.

![Category.php with products method](https://github.com/RadLeoOFC/images/blob/main/task4/Category.php%20with%20products%20method.jpg?raw=true)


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

- **Product creation/edit form with dropdown.**

This screenshot shows the product creation/edit form with a dropdown for category selection.

![Product creation/edit form with dropdown](https://github.com/RadLeoOFC/images/blob/main/task4/Create%20product%20form%20with%20dropping%20list.jpg?raw=true)

***
- **Product table in web**

![Product table in web](https://github.com/RadLeoOFC/images/blob/main/task4/Product%20table%20in%20web.jpg?raw=true)

***


- **Controller's create method.**

This screenshot shows the create method in the controller, which loads categories for the form.

![Controller's create method](https://github.com/RadLeoOFC/images/blob/main/task4/Controller's%20create%20method.jpg?raw=true)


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

- **Migration file add_index_to_category_id_on_products_table.**

This screenshot shows the migration file that adds an index to the category_id column in the products table.

![2025_01_27_091442_add_category_id_to_products_table](https://github.com/RadLeoOFC/images/blob/main/task4/unite%20table.jpg?raw=true)

***
***

## 3. Importance of Relationships

**Relationships in the database:**

- **Data Integrity:** Relationships ensure that data between tables is connected and valid using foreign keys.

- **Simplified Code:** With relationships, accessing related data is straightforward using methods like belongsTo or hasMany.

- **Improved Query Performance:** Using relationships with eager loading (with) reduces the number of database queries.

- **Maintainability:** Relationships make the codebase clean and maintainable by abstracting the complexity of SQL joins.


***

***
***

## Eloquent Relationship Examples

### 1. One-to-Many Relationship

> **Example:** A `Category` has many `Products`.

- **In `Category.php`:**

```php

public function products()
{
    return $this->hasMany(Product::class);
}
```
- **In `Product.php`:**

```php

public function category()
{
    return $this->belongsTo(Category::class);
}
```

***

### 2. One-to-One Relationship

> **Example:** A `User` has one `Profile`.

- **In `User.php`:**

```php
public function profile()
{
    return $this->hasOne(Profile::class);
}
```

- **In `Profile.php`:**

```php
public function user()
{
    return $this->belongsTo(User::class);
}
```

***

### 3. Many-to-Many Relationship

> **Example:** `Post `can have many `Tags`, and `Tag `can belong to many `Posts`.

- **In `Post.php`:**

```php

public function tags()
{
    return $this->belongsToMany(Tag::class);
}
```
- **In `Tag.php`:**

```php
public function posts()
{
    return $this->belongsToMany(Post::class);
}
```

***

### 4. Polymorphic Relationships

>** Example:** A `Photo `can belong to a `Post `or a `User`.

- **In `Photo.php`:**

```php
public function imageable()
{
    return $this->morphTo();
}
```

- **In `Post.php`:**

```php
public function photos()
{
    return $this->morphMany(Photo::class, 'imageable');
}
```

- **In `User.php`:**

```php
public function photos()
{
    return $this->morphMany(Photo::class, 'imageable');
}
```

***

By following these steps and examples, any type of relationship in Laravel can be set up effectively, ensuring efficient and maintainable code.


***




