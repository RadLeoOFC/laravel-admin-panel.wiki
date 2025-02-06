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

***


### 3. Advanced Queries: Optimizing Desk Availability Checks

#### Indexing Strategy

To speed up the query checking for desk availability, an index was created on the `desk_id`, `start_date`, and `end_date` columns. This significantly improves the performance of `WHERE` conditions filtering by date ranges.

#### Why Indexing Helps?
- **Speeds up search queries**: The database can locate records faster instead of scanning the entire table.
- **Optimizes `WHERE` conditions**: Queries involving date ranges benefit from indexed searches rather than full-table scans.

To verify that the index is being used correctly, the `EXPLAIN` statement was executed in MySQL for a simple query filtering by `start_date`.

_Screenshot: EXPLAIN SELECT * FROM memberships WHERE start_date execution result_  


![EXPLAIN SELECT FROM memberships WHERE start_date command result](https://github.com/MariaGena/Images/blob/main/task11/EXPLAIN%20SELECT%20%20FROM%20memberships%20WHERE%20start_date.jpg?raw=true)  

Additionally, a more complex query filtering by both `start_date` and `end_date` was executed to observe index performance when checking overlapping dates.

_Screenshot: EXPLAIN SELECT * FROM memberships WHERE start_date = '2025-02-01' AND end_date = '2025-02-21' execution result._  


![Comand result   EXPLAIN SELECT FROM memberships WHERE start_date = '2025-02-01' AND end_date = '2025-02-21' ](https://github.com/MariaGena/Images/blob/main/task11/EXPLAIN%20SELECT%20%20FROM%20memberships%20WHERE%20start_date%20=%20'2025-02-01'%20AND%20end_date%20=%20'2025-02-21';.jpg?raw=true)


#### Alternative Query Optimization
Instead of using `get()` to fetch all records, the `exists()` method was used:

```php
    // Check if the selected desk is already booked in the requested period
    $existing = Membership::where('desk_id', $request->desk_id)
    -   >whereDate('start_date', '<=', $request->end_date)
       ->whereDate('end_date', '>=', $request->start_date)
       ->get(); // Retrieve all conflicting bookings
```

This prevents unnecessary data retrieval and improves performance when handling large datasets.




***


### **4. UI Feedback for Booking Conflicts**

A validation error message was added to the `create.blade.php` template to inform users if they attempt to book an occupied desk.

- The error message dynamically appears when a user selects an unavailable desk.

_Screenshot: "UI error when selecting an occupied desk"_
 
![Create form before UI error when selecting an occupied desk](https://github.com/MariaGena/Images/blob/main/task11/Create%20form%20before%20UI%20error%20when%20selecting%20an%20occupied%20desk.jpg?raw=true)

![UI error when selecting an occupied desk](https://github.com/MariaGena/Images/blob/main/task11/UI%20error%20when%20selecting%20an%20occupied%20desk.jpg?raw=true)



***

### **5. GitHub Commit and Push**
After confirming that the feature worked as expected, all changes were committed and pushed to GitHub.

Screenshot: "Successful commit of changes"  

![Successful commit of changes](https://github.com/MariaGena/Images/blob/main/task11/Successful%20commit%20of%20changes.jpg?raw=true)

***


## **Conclusion**
This implementation successfully prevents desk double-booking, optimizing database queries with indexing and enhancing user feedback. The solution was tested, verified, and committed to the repository, ensuring a robust and efficient desk booking system.




