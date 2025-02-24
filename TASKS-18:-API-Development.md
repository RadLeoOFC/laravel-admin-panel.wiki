# API Development Report

## Task Overview
The task was to develop an API for managing desks and memberships, ensuring proper authentication, data handling, and correct character encoding for multilingual support. The API was built using Laravel 11, and authentication was implemented using Laravel Sanctum.

***

## Steps Taken

### **1. Setting Up API Routes**
- The API routes were defined in `routes/api.php`.
- Controllers for `DeskController` and `MembershipController` were created under `App\Http\Controllers\Api`.
- Authentication routes were added for login/logout functionalities.

**Screenshot:** API route list _(Скриншот: список маршрутов API)_

![API route list](https://github.com/MariaGena/Images/blob/main/task18/API%20route%20list.jpg?raw=true)

***

### **2. Implementing API Controllers**
- Controllers were implemented with standard CRUD functionalities.
- Methods for listing, creating, updating, and deleting desks and memberships were added.
- Response data was formatted in JSON.

**Screenshot:** API request returning JSON _(Скриншот: API-запрос, возвращающий JSON)_

![API JSON Response](image-placeholder)

***

### **3. Handling Authentication**
- Laravel Sanctum was used for token-based authentication.
- The login endpoint was tested to generate an access token.
- Authenticated routes were secured with middleware.

**Screenshot:** API authentication using Laravel Sanctum _(Скриншот: аутентификация API через Laravel Sanctum)_

![API Authentication](image-placeholder)

***

### **4. Testing API Requests**
- `Invoke-RestMethod` was used in PowerShell to test API endpoints.
- `curl` was used in the command prompt (CMD) to verify data consistency.
- API calls for creating, updating, and deleting desks and memberships were executed.

**Screenshot:** Successful API request _(Скриншот: успешный API-запрос)_

![Successful API Request](image-placeholder)

***

### **5. Fixing Character Encoding Issue**
- Initially, the `№` symbol was replaced by `?` when sending API requests.
- The database charset was confirmed to be `utf8mb4`.
- The `.env` file was updated to include `DB_CHARSET=utf8mb4` and `DB_COLLATION=utf8mb4_unicode_ci`.
- API request encoding was fixed using UTF-8.

**Screenshot:** Incorrect character encoding in API response _(Скриншот: некорректное кодирование символов в API-ответе)_

![API request with Encoding Issue](https://github.com/MariaGena/Images/blob/main/task18/API%20request%20with%20Encoding%20Issue.png?raw=true)

**Screenshot:** Correct character encoding after fix _(Скриншот: корректное кодирование символов после исправления)_

![API request with Encoding Fixed](https://github.com/MariaGena/Images/blob/main/task18/API%20request%20with%20Encoding%20Fixed.jpg?raw=true)

***

## **Final Validation**
- The API was tested in Postman, PowerShell, and CMD.
- Character encoding was verified to be correct.
- Data was stored and retrieved accurately.

**Screenshot:** Final API response with correct data _(Скриншот: финальный API-ответ с корректными данными)_

![Final API Response](image-placeholder)

***

## **Conclusion**
The API was successfully developed and tested. The authentication, CRUD operations, and character encoding issues were resolved. The system is now capable of handling multi-language input and securely managing desks and memberships.

