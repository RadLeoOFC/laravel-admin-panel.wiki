Detailed Task Report: Desk Module Implementation
(📌 Подробный отчет по выполнению задачи: Реализация модуля Desk)

🔹 1. Project Setup and Environment Check
(1. Настройка проекта и проверка окружения)
✅ 1.1 Opening the Project in VS Code
(✅ 1.1 Открытие проекта в VS Code)
I opened the command prompt (cmd) and navigated to the project directory:
Я открыл командную строку (cmd) и перешел в директорию проекта:

bash
Копировать
Редактировать
cd C:\xampp\htdocs\internship-project
Then, I opened the project in VS Code.
Затем, я открыл проект в VS Code.

📌 Insert Screenshot 1: Project opened in VS Code (project_open.png)
📌 Вставить Скриншот 1: Открытый проект в VS Code (project_open.png)

✅ 1.2 Starting the Local Server (XAMPP)
(✅ 1.2 Запуск локального сервера (XAMPP))
I started Apache and MySQL in XAMPP because Laravel requires a running web server and database.
Я запустил Apache и MySQL в XAMPP, так как Laravel требует работающего веб-сервера и базы данных.

📌 Insert Screenshot 2: XAMPP running (xampp_running.png)
📌 Вставить Скриншот 2: Запущенный XAMPP (xampp_running.png)

✅ 1.3 Checking Existing Migrations
(✅ 1.3 Проверка существующих миграций)
To check if the database was properly set up, I ran the following command:
Чтобы убедиться, что база данных настроена правильно, я выполнил команду:

bash
Копировать
Редактировать
php artisan migrate:status
This showed a list of applied and pending migrations.
Это отобразило список выполненных и ожидающих миграций.

📌 Insert Screenshot 3: Migration status check (migration_status.png)
📌 Вставить Скриншот 3: Проверка статуса миграций (migration_status.png)

🔹 2. Creating the desks Table
(2. Создание таблицы desks)
✅ 2.1 Creating the Migration
(✅ 2.1 Создание миграции)
To create a migration for the desks table, I ran:
Для создания миграции таблицы desks, я выполнил:

bash
Копировать
Редактировать
php artisan make:migration create_desks_table --create=desks
Then, I opened the generated file in database/migrations/.
Затем, я открыл сгенерированный файл в database/migrations/.

📌 Insert Screenshot 4: Migration file before editing (migration_before.png)
📌 Вставить Скриншот 4: Файл миграции до редактирования (migration_before.png)

✅ 2.2 Editing the Migration
(✅ 2.2 Редактирование миграции)
I updated the up() method to include the necessary fields:
Я обновил метод up(), добавив необходимые поля:

php
Копировать
Редактировать
public function up()
{
    Schema::create('desks', function (Blueprint $table) {
        $table->id();
        $table->string('name');
        $table->string('location');
        $table->enum('status', ['available', 'occupied', 'maintenance'])->default('available');
        $table->timestamps();
    });
}
📌 Insert Screenshot 5: Migration file after editing (migration_after.png)
📌 Вставить Скриншот 5: Файл миграции после редактирования (migration_after.png)

✅ 2.3 Running the Migration
(✅ 2.3 Выполнение миграции)
To apply the migration and create the desks table, I ran:
Чтобы применить миграцию и создать таблицу desks, я выполнил:

bash
Копировать
Редактировать
php artisan migrate
Then, I verified the table in phpMyAdmin.
Затем, я проверил таблицу в phpMyAdmin.

📌 Insert Screenshot 6: desks table in phpMyAdmin (desks_table.png)
📌 Вставить Скриншот 6: Таблица desks в phpMyAdmin (desks_table.png)