# **Project Report: Advanced Logic & Desk Availability**

## **Objective**

The goal of this task was to implement logic that prevents double booking of desks by checking availability before creating a new membership. This involved optimizing database queries, improving user feedback, and ensuring efficient execution through indexing.



***


## **Steps**

### 1. Database Optimization – Adding Indexes**
To optimize search queries for desk availability, an index was added to the `memberships` table for the columns `desk_id`, `start_date`, and `end_date`.

- A migration file was created and modified to include indexing.
- The migration was executed to apply the changes.

_Screenshot: "Migration execution result"_  
 
![Migration file code](https://github.com/MariaGena/Images/blob/main/task11/Migration%20file%20code.jpg?raw=true)

![Migration execution result](https://github.com/MariaGena/Images/blob/main/task11/Migration%20execution%20result.jpg?raw=true)

***

### **2. Desk Availability Check in Controller**
The `store` method in `MembershipController` was updated to check if a desk is already booked during the requested period before creating a new membership.

- The `exists()` method was used for an optimized query.
- If a booking conflict is detected, an error message is returned.

_Screenshot: "Desk availability check logic in the controller"_ 

![Desk availability check logic in the controller](https://github.com/MariaGena/Images/blob/main/task11/Desk%20availability%20check%20logic%20in%20the%20controller.jpg?raw=true)

---

### **3. UI Feedback for Booking Conflicts**

A validation error message was added to the `create.blade.php` template to inform users if they attempt to book an occupied desk.

- The error message dynamically appears when a user selects an unavailable desk.

_Screenshot: "UI error when selecting an occupied desk"_
 
![Create form before UI error when selecting an occupied desk](https://github.com/MariaGena/Images/blob/main/task11/Create%20form%20before%20UI%20error%20when%20selecting%20an%20occupied%20desk.jpg?raw=true)

![UI error when selecting an occupied desk](https://github.com/MariaGena/Images/blob/main/task11/UI%20error%20when%20selecting%20an%20occupied%20desk.jpg?raw=true)

***

### **4. Testing the Logic in Tinker**
To verify the correctness of the desk availability check, test data was inserted into the database, and queries were run using Laravel Tinker.

- A test booking was created.
- A conflicting booking attempt was checked using the same query logic as in the controller.

_Screenshot: "Testing desk availability logic via Tinker"_   





***

### **5. GitHub Commit and Push**
After confirming that the feature worked as expected, all changes were committed and pushed to GitHub.

Screenshot: "Successful commit of changes"  

![Successful commit of changes](https://github.com/MariaGena/Images/blob/main/task11/Successful%20commit%20of%20changes.jpg?raw=true)

***


## **Conclusion**
This implementation successfully prevents desk double-booking, optimizing database queries with indexing and enhancing user feedback. The solution was tested, verified, and committed to the repository, ensuring a robust and efficient desk booking system.




