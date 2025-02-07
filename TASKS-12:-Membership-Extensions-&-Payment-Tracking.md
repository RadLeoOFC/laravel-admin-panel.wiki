# **Membership Extension & Payment Tracking Implementation Report**

## **Objective**
The objective of this task was to allow users to extend their membership (renew) and track payments within the existing `memberships` table without creating a separate `payments` table.

---

## **Steps**

### **1. Database Migration Update**
A new migration file was created to add payment-related columns (`amount_paid`, `payment_status`, `payment_method`, and `transaction_reference`) to the `memberships` table.

**Migration Execution Command:**

`php artisan make:migration add_payment_fields_to_memberships_table --table=memberships`

**Executed Migration:**

`php artisan migrate`

_Screenshot: Successful migration execution._

![Successful migration execution](https://github.com/MariaGena/Images/blob/main/task12/Successful%20migration%20execution.jpg?raw=true)

***

### 2. Model Update

- The Membership model was updated to include the new fields in the $fillable array to allow mass assignment.

_Screenshot: Updated Membership model._

![Updated Membership model](https://github.com/MariaGena/Images/blob/main/task12/Updated%20Membership%20model.jpg?raw=true)


***


### 3. Adding the Membership Extension Button

- A button was added in the `index.blade.php` file to allow users to extend their membership.

```php
<form action="{{ route('memberships.extend', $membership->id) }}" method="POST">
    @csrf
    <button type="submit" class="btn btn-primary">Продлить членство</button>
</form>
```

_Screenshot: Membership extension button on the page._

![Membership extension button on the page](https://github.com/MariaGena/Images/blob/main/task12/Membership%20extension%20button%20on%20the%20page.jpg?raw=true)


***


### 4. Routing Update

- A new route was added in routes/web.php to handle the membership extension request.

```php
Route::post('/memberships/{id}/extend', [MembershipController::class, 'extend'])->name('memberships.extend');
```
_Screenshot: Updated routes file_

![Updated routes file](https://github.com/MariaGena/Images/blob/main/task12/Updated%20%20routes%20file.jpg?raw=true)

***

### 5. Membership Extension Logic

A method extend was added to the `MembershipController` to update the membership expiration date when the user clicks the "Extend Membership" button.

```php
 public function extend(Request $request, $id)
 {
    $membership = Membership::findOrFail($id);

    // Extend membership for another period (e.g., 1 month)
    $membership->end_date = \Carbon\Carbon::parse($membership->end_date)->addMonth();
    $membership->payment_status = 'pending'; // Mark payment as pending until paid
    $membership->save();

    return redirect()->back()->with('success', 'Membership extended successfully!');
}
```

_Screenshot: Membership extension method code_

![Membership extension method code](https://github.com/MariaGena/Images/blob/main/task12/Membership%20extension%20method%20code.jpg?raw=true)

***


### 6. Payment Tracking Implementation

A method u`pdatePaymentStatus` was added to `MembershipController` to update payment-related details.

```php
public function updatePaymentStatus(Request $request, $id)
{
    $membership = Membership::findOrFail($id);

    $membership->amount_paid = $request->amount_paid;
    $membership->payment_status = $request->payment_status;
    $membership->payment_method = $request->payment_method;
    $membership->transaction_reference = $request->transaction_reference;
    $membership->save();

    return redirect()->back()->with('success', 'Payment details updated successfully!');
}
```

_Screenshot: Payment status update method code_

![Payment status update method code](https://github.com/MariaGena/Images/blob/main/task12/Payment%20status%20update%20method%20code.jpg?raw=true)

A corresponding route was added:

```php
Route::post('/memberships/{id}/update-payment', [MembershipController::class, 'updatePaymentStatus'])->name('memberships.updatePayment');
```

![Updated routes file](https://github.com/MariaGena/Images/blob/main/task12/Updated%20routes%20file.jpg?raw=true)


***

### 7. Payment Update Form

A new form was added to allow users to update payment details.

```php
<!-- Payment Update Form -->
<form action="{{ route('memberships.updatePayment', $membership->id) }}" method="POST" class="mt-2">
     @csrf
     <div class="input-group input-group-sm">
          <input type="number" name="amount_paid" placeholder="Amount" class="form-control" required>
          <select name="payment_status" class="form-select">
              <option value="pending" {{ $membership->payment_status == 'pending' ? 'selected' : '' }}>Pending</option>
              <option value="paid" {{ $membership->payment_status == 'paid' ? 'selected' : '' }}>Paid</option>
              <option value="failed" {{ $membership->payment_status == 'failed' ? 'selected' : '' }}>Failed</option>
          </select>
          <input type="text" name="payment_method" placeholder="Payment Method" class="form-control">
          <input type="text" name="transaction_reference" placeholder="Transaction Ref" class="form-control">
          <button type="submit" class="btn btn-success">Update</button>
      </div>
</form>
```

_Screenshot: Payment update form_

![Payment update form](https://github.com/MariaGena/Images/blob/main/task12/Payment%20update%20form.jpg?raw=true)

***


### 8. GitHub Commit

All changes were committed and pushed to the repository.

`git add .`

`git commit -m "Added membership extension and payment tracking"`

`git push origin develop`


_Screenshot: Successful commit of changes_

![Successful commit log in terminal](https://github.com/MariaGena/Images/blob/main/task12/Successful%20commit%20log%20in%20terminal.jpg?raw=true)

***

## 3. Conclusion

The membership extension and payment tracking functionality has been successfully implemented. Users can now extend their membership with a simple button click. Payment details, including amount, status, method, and transaction reference, are stored directly in the memberships table. The implemented solution ensures seamless tracking of membership renewals and payments.

This implementation improves user experience and administrative tracking by keeping all relevant payment data associated with the user's membership record.