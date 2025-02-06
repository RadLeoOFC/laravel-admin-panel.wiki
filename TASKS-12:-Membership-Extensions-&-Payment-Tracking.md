# **Membership Extension & Payment Tracking Implementation Report**

## **Objective**
The objective of this task was to allow users to extend their membership (renew) and track payments within the existing `memberships` table without creating a separate `payments` table.

---

## **Stepsd**

### **1. Database Migration Update**
A new migration file was created to add payment-related columns (`amount_paid`, `payment_status`, `payment_method`, and `transaction_reference`) to the `memberships` table.

**Migration Execution Command:**

`php artisan make:migration add_payment_fields_to_memberships_table --table=memberships`

**Executed Migration:**

`php artisan migrate`

📷 _Screenshot: Successful migration execution._



***

### 2. Model Update

- The Membership model was updated to include the new fields in the $fillable array to allow mass assignment.

📷 _Screenshot: Updated Membership model._




***


### 3. Adding the Membership Extension Button

- A button was added in the `index.blade.php` file to allow users to extend their membership.

```php
<form action="{{ route('memberships.extend', $membership->id) }}" method="POST">
    @csrf
    <button type="submit" class="btn btn-primary">Продлить членство</button>
</form>
```

📷 _Screenshot: Membership extension button on the page._




***


### 4. Routing Update

- A new route was added in routes/web.php to handle the membership extension request.

```php
Route::post('/memberships/{id}/extend', [MembershipController::class, 'extend'])->name('memberships.extend');
```
📷 _Screenshot: Updated routes file_


***

### 5. Membership Extension Logic

A method extend was added to the `MembershipController` to update the membership expiration date when the user clicks the "Extend Membership" button.

```php
public function extend(Request $request, $id)
{
    $membership = Membership::findOrFail($id);

    // Extend membership for another period (e.g., 1 year)
    $membership->end_date = now()->addYear();
    $membership->payment_status = 'pending'; // Mark payment as pending until paid
    $membership->save();

    return redirect()->back()->with('success', 'Membership extended successfully!');
}
```

📷 _Screenshot: Membership extension method code_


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

📷 _Screenshot: Payment status update method code_

A corresponding route was added:

```php
Route::post('/memberships/{id}/update-payment', [MembershipController::class, 'updatePaymentStatus'])->name('memberships.updatePayment');
```



***

### 7. Payment Update Form

A new form was added to allow users to update payment details.