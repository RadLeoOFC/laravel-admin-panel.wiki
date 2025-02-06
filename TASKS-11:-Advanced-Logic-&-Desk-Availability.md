# **Project Report: Desk Availability and Booking Prevention**

## **Objective**

The goal of this task was to implement logic that prevents double booking of desks by checking availability before creating a new membership. This involved optimizing database queries, improving user feedback, and ensuring efficient execution through indexing.



***


## **Steps**

### **Step 1: Database Optimization – Adding Indexes**
To optimize search queries for desk availability, an index was added to the `memberships` table for the columns `desk_id`, `start_date`, and `end_date`.

- A migration file was created and modified to include indexing.
- The migration was executed to apply the changes.

_Screenshot: "Migration execution result"_  

✅ **(Русский) "Результат выполнения миграции"**  
 

***

### **Step 2: Desk Availability Check in Controller**
The `store` method in `MembershipController` was updated to check if a desk is already booked during the requested period before creating a new membership.

- The `exists()` method was used for an optimized query.
- If a booking conflict is detected, an error message is returned.

_Screenshot: "Desk availability check logic in the controller"_

✅ **(Русский) "Логика проверки занятости рабочего места в контроллере"**  


---

### **Step 3: UI Feedback for Booking Conflicts**

A validation error message was added to the `create.blade.php` template to inform users if they attempt to book an occupied desk.

- The error message dynamically appears when a user selects an unavailable desk.

_Screenshot: "UI error when selecting an occupied desk"_

✅ **(Русский) "Ошибка на UI при выборе занятого рабочего места"**  
 

***

### **Step 4: Testing the Logic in Tinker**
To verify the correctness of the desk availability check, test data was inserted into the database, and queries were run using Laravel Tinker.

- A test booking was created.
- A conflicting booking attempt was checked using the same query logic as in the controller.

_Screenshot: "Testing desk availability logic via Tinker" _

✅ **(Русский) "Тестирование логики проверки занятости через Tinker"**  
 

***

### **Step 5: GitHub Commit and Push**
After confirming that the feature worked as expected, all changes were committed and pushed to GitHub.

Screenshot: "Successful commit of changes"

✅ **(Русский) "Успешный коммит изменений"**  


***


## **Conclusion**
This implementation successfully prevents desk double-booking, optimizing database queries with indexing and enhancing user feedback. The solution was tested, verified, and committed to the repository, ensuring a robust and efficient desk booking system.




