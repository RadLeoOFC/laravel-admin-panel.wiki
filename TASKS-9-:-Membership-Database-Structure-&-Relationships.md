# **TASKS 9: Membership Table Implementation Report**


## **1. Project Setup and Database Configuration**

- **Local Path:** `C:\xampp\htdocs\internship-project`  
- **Database Name:** `intern_db`  
- **Repository:** [GitHub - laravel-admin-panel](https://github.com/RadLeoOFC/laravel-admin-panel)  

### **1.1 Opening the Project**
The terminal was used to navigate to the project directory and start the Laravel development server.

_Screenshot 1: Terminal showing navigation to the project folder and server startup._

*(Скриншот 1: Терминал с переходом в папку проекта и запуском сервера.)*

![The terminal is launched with transition to the project manager](https://github.com/MariaGena/Images/blob/main/task9/The%20terminal%20is%20launched%20with%20transition%20to%20the%20project%20manager.jpg?raw=true)

### **1.2 Checking Database Configuration**
The `.env` file was checked to ensure the database credentials were correctly set.

_Screenshot 2: `.env` file displaying the database settings.  _

*(Скриншот 2: Открытый `.env` файл с настройками базы данных.)*

![Open .env file with database settings](https://github.com/MariaGena/Images/blob/main/task9/Open%20.env%20file%20with%20database%20settings.jpg?raw=true)

***

## **2. Migration for the Memberships Table**
A migration file for the `memberships` table was created and modified to include necessary columns and foreign keys.

### **2.1 Creating the Migration**
The following command was executed in the terminal:

`php artisan make:migration create_memberships_table --create=memberships`

### 2.2 Modifying the Migration File

The migration file located in database/migrations/ was updated to define the schema.

_Screenshot 3: Opened migration file with added schema and foreign key constraints._

(Скриншот 3: Открытый файл миграции с кодом.)

![ Open migration file with code](https://github.com/MariaGena/Images/blob/main/task9/Edited%20migration%20file%20with%20table%20structure.jpg?raw=true)

***


## 3. Creating the Membership Model

A model for the memberships table was created and configured with relationships.

### 3.1 Creating the Model

The following command was executed:

`php artisan make:model Membership`

### 3.2 Defining Relationships

The Membership.php file was updated with belongsTo relationships for User and Desk.

_Screenshot 4: Opened Membership.php file with Eloquent relationships._

(Скриншот 4: Открытый Membership.php файл с кодом.)

![Membership.php file with relationship definitions](https://github.com/MariaGena/Images/blob/main/task9/Edited%20Membership.php%20file%20with%20relationship%20definitions.jpg?raw=true)


***



## 4. Updating User and Desk Models

### 4.1 Adding Relationship to `User.php`

The hasMany relationship was added to the User model.

_Screenshot 5: User.php file with hasMany relationship added._

(Скриншот 5: Открытый файл User.php с кодом.)

![Edited User.php file with relationship definition](https://github.com/MariaGena/Images/blob/main/task9/Edited%20User.php%20file%20with%20relationship%20definition.jpg?raw=true)

### 4.2 Adding Relationship to Desk.php

The hasMany relationship was also added to the Desk model.

_Screenshot 6: Desk.php file with hasMany relationship added._

(Скриншот 6: Открытый файл Desk.php с кодом.)

![Edited Desk.php file with relationship definition](https://github.com/MariaGena/Images/blob/main/task9/Edited%20Desk.php%20file%20with%20relationship%20definition..jpg?raw=true)


***


## 5. Running the Migration

The migration was executed using the following command:

`php artisan migrate`

_Screenshot 7: Terminal showing successful migration execution._

(Скриншот 7: Результат выполнения миграции в терминале.)

![Terminal with successful migration execution](https://github.com/MariaGena/Images/blob/main/task9/Terminal%20with%20successful%20migration%20execution.jpg?raw=true)

### 5.1 Verifying the Table in phpMyAdmin
The memberships table was verified in the database via phpMyAdmin.

_Screenshot 8: phpMyAdmin displaying the memberships table._

(Скриншот 8: Таблица memberships в phpMyAdmin.)

![Memberships table in phpMyAdmin](https://github.com/MariaGena/Images/blob/main/task9/Memberships%20table%20in%20phpMyAdmin.jpg?raw=true)

***


## 6. Testing in Tinker

### 6.1 Creating a Membership Record

The following commands were executed in Tinker to create a new membership record:

```php
$user = User::find(1);
$desk = Desk::find(1);
$membership = Membership::create([
    'user_id' => $user->id,
    'desk_id' => $desk->id,
    'start_date' => now(),
    'end_date' => now()->addMonth(),
    'membership_type' => 'monthly',
    'price' => 100.00
]);
```

_Screenshot 9: Terminal showing a successful record creation in Tinker._

(Скриншот 9: Созданная запись в Tinker.)

![Created entry in Tinker](https://github.com/MariaGena/Images/blob/main/task9/Created%20entry%20in%20Tinker.jpg?raw=true)

![Created entry in Tinker result](https://github.com/MariaGena/Images/blob/main/task9/Created%20entry%20in%20Tinker%20result.jpg?raw=true)

### 6.2 Verifying Relationships

The following commands were executed to check if relationships are properly working:

```php
$user->memberships;
$desk->memberships;
```

_Screenshot 10: Tinker output displaying related memberships._

(Скриншот 10: Результат работы запросов в Tinker.)

![The result of running queries in Tinker.jpg](https://github.com/MariaGena/Images/blob/main/task9/The%20result%20of%20running%20queries%20in%20Tinker.jpg?raw=true)


***


## 7. Committing and Pushing Changes to GitHub

### 7.1 Adding Changes to Git

The changes were added to Git and committed with the following commands:

`git add .`

`git commit -m "Added memberships table and Eloquent relationships"`

`git push origin main`

_Screenshot 11: Terminal showing successful Git push._

(Скриншот 11: Успешная отправка изменений в GitHub.)

![Terminal showing successful Git push](https://github.com/MariaGena/Images/blob/main/task9/Terminal%20showing%20successful%20Git%20push.jpg?raw=true)


***



## 7.2 Verifying Commit on GitHub

The repository was checked to confirm the commit was successfully uploaded.

_Screenshot 12: GitHub repository showing the commit._

(Скриншот 12: Коммит в GitHub.)

![GitHub repository showing the commit](https://github.com/MariaGena/Images/blob/main/task9/GitHub%20repository%20showing%20the%20commit.jpg?raw=true)

***


## 8. Conclusion

The memberships table was successfully created, relationships were established, and data insertion was verified through Tinker. All changes were committed to GitHub.

This report documents the entire process with supporting screenshots for verification.