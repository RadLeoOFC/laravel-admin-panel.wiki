# **TASKS 9: Membership Table Implementation Report**


## **1. Project Setup and Database Configuration**

- **Local Path:** `C:\xampp\htdocs\internship-project`  
- **Database Name:** `intern_db`  
- **Repository:** [GitHub - laravel-admin-panel](https://github.com/RadLeoOFC/laravel-admin-panel)  

### **1.1 Opening the Project**
The terminal was used to navigate to the project directory and start the Laravel development server.

**Screenshot 1:** Terminal showing navigation to the project folder and server startup.  
*(Скриншот 1: Терминал с переходом в папку проекта и запуском сервера.)*


### **1.2 Checking Database Configuration**
The `.env` file was checked to ensure the database credentials were correctly set.

**📸 Screenshot 2:** `.env` file displaying the database settings.  
*(Скриншот 2: Открытый `.env` файл с настройками базы данных.)*


***

## **2. Migration for the Memberships Table**
A migration file for the `memberships` table was created and modified to include necessary columns and foreign keys.

### **2.1 Creating the Migration**
The following command was executed in the terminal:

`php artisan make:migration create_memberships_table --create=memberships`
