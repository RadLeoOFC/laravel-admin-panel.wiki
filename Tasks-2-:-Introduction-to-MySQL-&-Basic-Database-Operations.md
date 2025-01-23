## 1. MySQL Fundamentals

### Creating a Database

`CREATE DATABASE intern_db;`

- **Description:** Creates the intern_db database to store project data.
- **Screenshot:** Execution of the command and list of databases (SHOW DATABASES;).

![Execution of the command and list of databases (SHOW DATABASES;)](https://github.com/RadLeoOFC/images/blob/main/task2/screenshot1.jpg?raw=true)


***

### Selecting the Database

`USE intern_db;`

- **Description:** Sets intern_db as the active database for operations.
- **Screenshot:** Confirmation of the active database.

![Sets intern_db as the active database for operations](https://github.com/RadLeoOFC/images/blob/main/task2/USE%20intern_db.jpg?raw=true)

***

### Creating a Table

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```
- **Description:** Creates a users table with columns for id, name, email, and created_at.
- **Screenshot:** Table structure displayed using DESCRIBE users.

![CREATE TABLE users](https://github.com/RadLeoOFC/images/blob/main/task2/CREATE%20TABLE%20users.jpg?raw=true)

![Table structure displayed using DESCRIBE users](https://github.com/RadLeoOFC/images/blob/main/task2/CREATE%20TABLE%20users%202.jpg?raw=true)


***

### Inserting Data
`INSERT INTO users (name, email) VALUES ('John Doe', 'john@example.com');`

- **Description:** Adds a new user to the users table.
- **Screenshot:** The table content after inserting the data.

![The table content after inserting the data](https://github.com/RadLeoOFC/images/blob/main/task2/INSERT%20INTO%20users%201.jpg?raw=true)

![The table content after inserting the data](https://github.com/RadLeoOFC/images/blob/main/task2/INSERT%20INTO%20users%202.jpg?raw=true)

***

### Reading Data

`SELECT * FROM users;`

The command retrieves all rows and all columns from the users table.
- SELECT: Retrieves data.
- *: Selects all columns.
- FROM users: Specifies the table.

**Use Case:**
To view all data in the users table after performing operations like INSERT, UPDATE, or DELETE.

- **Description:** Retrieves all records from the `users `table.
- **Screenshot:** Table content displaying all rows after the query.

![Table content displaying all rows after the query](https://github.com/RadLeoOFC/images/blob/main/task2/SELECT_FROM%20users.jpg?raw=true)

***

### Updating Data

`UPDATE users SET name = 'Jane Doe' WHERE email = 'john@example.com';`

- **Description:** Updates the `name `of the user with the `email john@example.com` to `Jane Doe`.
- **Screenshot:** Table content after the update query.

![Table content after the update query](https://github.com/RadLeoOFC/images/blob/main/task2/UPDATE%20users%20SET%20name.jpg?raw=true)

![Table content after the update query](https://github.com/RadLeoOFC/images/blob/main/task2/UPDATE%20users%20SET%20name%202.jpg?raw=true)

***

### Deleting Data

`DELETE FROM users WHERE email = 'john@example.com';`

- **Description:** Deletes the user with the email `john@example.com` from the users table.
- **Screenshot:** Table content before and after the delete query.

![Table content before  update query](https://github.com/RadLeoOFC/images/blob/main/task2/Table%20content%20before%20%20update%20query.jpg?raw=true)

![Warning for the Command DELETE FROM users](https://github.com/RadLeoOFC/images/blob/main/task2/Warning%20for%20the%20Command%20DELETE%20FROM%20users.jpg?raw=true)

![Table content after the update query](https://github.com/RadLeoOFC/images/blob/main/task2/Table%20content%20after%20the%20update%20query.jpg?raw=true)

![Table content after the update query](https://github.com/RadLeoOFC/images/blob/main/task2/Table%20content%20after%20the%20update%20query%202.jpg?raw=true)

***

***



## 2. Laravel Database Configuration

### Updating the `.env` File

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=intern_db
DB_USERNAME=root
DB_PASSWORD=secret
```
- **Description:** Configures Laravel to connect to the intern_db MySQL database using the specified credentials.
- **Screenshot:** The `.env `file with updated database credentials (sensitive data like passwords should to be blurred).

![Laravel Database Configuration](https://github.com/RadLeoOFC/images/blob/main/task2/Laravel%20Database%20Configuration.jpg?raw=true)

***

### Testing the Connection

`php artisan migrate`

- **Description:** Verifies Laravel's connection to the database by running the default migrations.
- **Screenshot:** Terminal output showing the success or errors of the migration command.

![.env file changes](https://github.com/RadLeoOFC/images/blob/main/task2/screenshot2.jpg?raw=true)

![Laravel Database changed](https://github.com/RadLeoOFC/images/blob/main/task2/screenshot3.jpg?raw=true)


***

***


## 3. Introduction to Migrations

### Laravel default migration

- **Description:** Locate the create_users_table.php file in the database/migrations directory
- **Screenshot:** A screenshot of the database/migrations directory showing the create_users_table.php file.

![The users migration file](https://github.com/RadLeoOFC/images/blob/main/task2/The%20users%20migration%20file.jpg?raw=true)

### Generating a Migration for the products Table

`php artisan make:migration create_products_table --create=products`

- **Description:** Generates a new migration file to create the `products `table.
- **Screenshot:** The generated migration file in the `database/migrations` directory.

![The generated migration file in the database/migrations directory](https://github.com/RadLeoOFC/images/blob/main/task2/The%20generated%20migration%20file%20in%20the%20database_migrations%20directory1.jpg?raw=true)

***

### Defining the Table Structure

```php
public function up()
{
    Schema::create('products', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->decimal('price', 8, 2);
        $table->text('description')->nullable();
        $table->timestamps();
    });
}
```
- **Description:** Defines the table products with the following columns:
  - `id`: Auto-incrementing primary key.
  - `name`: A string for the product name.
  - `price`: A decimal value with two decimal places.
  - `description`: An optional text field for product details.
  - `timestamps`: created_at and updated_at fields.
- **Screenshot:** Display the content of the migration file.

![The generated migration file in the database/migrations directory](https://github.com/RadLeoOFC/images/blob/main/task2/The%20generated%20migration%20file%20in%20the%20database_migrations%20directory3.jpg?raw=true)

***

### Running the Migration

`php artisan migrate`

- **Description:** Applies the migration, creating the `products` table in the database.
- **Screenshot:** Terminal output of the migration command and the `products`table visible in the database (e.g., MySQL Workbench or phpMyAdmin).

![Terminal output of the migration command and the productstable visible in the database](https://github.com/RadLeoOFC/images/blob/main/task2/Terminal%20output%20of%20the%20migration%20command%20and%20the%20productstable%20visible%20in%20the%20database.jpg?raw=true)

***

***


## 4. Push Changes to GitHub

### Adding and Committing Changes

`git add .`

`git commit -m "Added products table migration"`

- **Description:** Stages all changes and commits them to the local Git repository with a clear commit message.
- **Screenshot:** Terminal output of `git statu`s and `git commit` commands showing successful staging and commit.

![Terminal output of git status and git commit commands showing successful staging and commit](https://github.com/RadLeoOFC/images/blob/main/task2/Terminal%20output%20of%20git%20status%20and%20git%20commit%20commands.jpg?raw=true)

***

### Pushing Changes to the Remote Repository

`git push --set-upstream origin master`

`git push`

- **Description:** Pushes the committed changes to the remote repository on GitHub.
- **Screenshot:** Terminal output confirming that the changes were successfully pushed to the remote repository.

![Terminal output confirming that the changes were successfully pushed to the remote repository.](https://github.com/RadLeoOFC/images/blob/main/task2/Terminal%20output%20confirming%20that%20the%20changes%20were%20successfully%20pushed%20to%20the%20remote%20repository..jpg?raw=true)

![master had recent pushes 5 minutes ago](https://github.com/RadLeoOFC/images/blob/main/task2/master%20had%20recent%20pushes%205%20minutes%20ago.jpg?raw=true)

***

***


## 5. Best Practices

### 1. Use snake_case for Table and Column Names
Consistently naming tables and columns in lowercase with underscores (e.g., users, order_items) enhances readability and ensures compatibility across various database systems.
This naming convention is widely accepted and avoids conflicts that may arise due to case sensitivity in certain databases.

**Examples:**
- **Tables**: `products`, `user_profiles`
- **Columns**: `first_name`, `created_at`

### 2. Keep Migrations Atomic
- Each migration should be limited to a single, specific change. For instance:
  - Creating one table.
  - Adding a single column to an existing table.
  - Removing or modifying one specific database feature.
- This approach simplifies debugging and makes it easier to identify the source of an issue if a migration fails.
- Atomic migrations also allow for smoother rollback operations without affecting unrelated database changes.

### 3. Write Clear Commit Messages
- Commit messages should provide a brief and descriptive summary of the changes made, helping others (and future developers) quickly understand the purpose of the commit.
- Use a simple structure for commit messages:
  - Title: A concise description of the change (e.g., "Added products table migration").
  - Optional Details: Additional context or explanation if necessary (e.g., "Added columns for name, price, and description.").
- Clear commit messages improve version control transparency and make collaboration within teams more effective.


***

## Conclusion
The task provided basic knowledge of working with MySQL and integrating it with Laravel, focusing on fundamental database operations and migrations.

1. Learned basic SQL commands for managing databases and tables.
2. Configured Laravel to connect to MySQL using the .env file.
3. Applied migrations to create and manage database tables.

These skills serve as a starting point for further exploration of database management and Laravel development.

_Task completed by Radislav Lebedev_

