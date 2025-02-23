## Webhook Handling (Optional)

Configuring webhooks is an essential step in receiving real-time payment status updates from Stripe. This ensures that the system stays synchronized with payment statuses, reflecting successful or failed transactions immediately.

***

### 1. **Setting Up Stripe Webhook Listener**
Before integrating the webhook, the Stripe CLI must be used to listen for webhook events and forward them to the local application.

```sh
stripe listen --forward-to http://127.0.0.1:8000/webhook/stripe
```

_Screenshot: Stripe CLI log and webhook processing_

![Terminal showing the Stripe webhook listener active](https://github.com/MariaGena/Images/blob/main/task17.2/Terminal%20showing%20the%20Stripe%20webhook%20listener%20active.jpg?raw=true)

***

### 2. **Handling Webhook Events in Laravel**
In Laravel, a `WebhookController` was created to handle incoming webhook requests from Stripe. The controller verifies the webhook signature and processes different types of events.

```php
public function handle(Request $request)
{
    Stripe::setApiKey(env('STRIPE_SECRET'));

    // Retrieve the payload and signature from Stripe
    $payload = $request->getContent();
    $sigHeader = $request->header('Stripe-Signature');
    $endpointSecret = env('STRIPE_WEBHOOK_SECRET');

    try {
        $event = Webhook::constructEvent($payload, $sigHeader, $endpointSecret);
    } catch (\Exception $e) {
        Log::error("Webhook signature verification failed: " . $e->getMessage());
        return response()->json(['error' => 'Invalid signature'], 400);
    }

    Log::info("Webhook received: " . $event->type);

    switch ($event->type) {
        case 'payment_intent.succeeded':
            $this->handleSuccessfulPayment($event->data->object);
            break;
        case 'payment_intent.payment_failed':
            $this->handleFailedPayment($event->data->object);
            break;
    }

    return response()->json(['status' => 'success'], 200);
}
```

_Screenshot: Code editor displaying the `handle` method in `WebhookController.php`._

![Code editor displaying the handle method in StripeWebhookController.php](https://github.com/MariaGena/Images/blob/main/task17.2/Code%20editor%20displaying%20the%20handle%20method%20in%20StripeWebhookController.php%20code.jpg?raw=true)

***

### 3. **Testing Webhook Events**
Once the webhook is set up, events can be triggered using the Stripe CLI to ensure they are correctly received.

```sh
stripe trigger payment_intent.succeeded
```

If the webhook is correctly set up, the event should be logged in Laravel.

_Screenshot: Terminal displaying webhook events received from Stripe._

![Terminal displaying webhook events received from Stripe](https://github.com/MariaGena/Images/blob/main/task17.2/Terminal%20displaying%20webhook%20events%20received%20from%20Stripe.jpg?raw=true)

***

### 4. **Webhook Execution Results**
After triggering a payment event, the system logs should confirm that the webhook was processed correctly. Additionally, the database should reflect the updated payment status.

- _Screenshot: Database view in phpMyAdmin showing the `payments` table with recorded transactions._
  
![Database view in phpMyAdmin showing the payments table with recorded transactions](https://github.com/MariaGena/Images/blob/main/task17.2/Database%20view%20in%20phpMyAdmin%20showing%20the%20payments%20table%20with%20recorded%20transactions.jpg?raw=true)

- _Screenshot: Admin panel displaying updated membership payment statuses._

![Admin panel displaying updated membership payment statuses](https://github.com/MariaGena/Images/blob/main/task17.2/Admin%20panel%20displaying%20updated%20membership%20payment%20statuses.jpg?raw=true)

***

### 5. **Handling Webhook Errors**
Errors such as missing CSRF verification or incorrect webhook signing secret can prevent webhook processing. These can be debugged by:

1. Ensuring the `VerifyCsrfToken` middleware excludes the webhook route.
2. Checking the `STRIPE_WEBHOOK_SECRET` in the `.env` file.
3. Restarting the Stripe listener and Laravel server.

_Screenshot: Terminal output showing Stripe webhook errors._
_(Скриншот: Терминал с ошибками вебхуков Stripe)_

***

This setup ensures that payments are automatically updated in real-time, improving system reliability and user experience.


***


## 5. Pushing the Project to GitHub

### Steps Taken:


- Committed changes:

`git add .`

`git commit -m "Completed Stripe integration with real-time webhook handling for payment updates"

_Screenshot: Git commit_  `

![Git commit](https://github.com/MariaGena/Images/blob/main/task17.2/Git%20commit.jpg?raw=true)

- Switched to the `develop` branch:

`git checkout develop`

- Pushed changes to GitHub:

`git push origin develop`


_Screenshot: Git Push Output_  

![Git Push Output](https://github.com/MariaGena/Images/blob/main/task17.2/Git%20push%20output.jpg?raw=true)

***

## Conclusion
- Successfully implemented email notifications for membership creation and expiration reminders.
- Resolved timezone discrepancies between Laravel and MySQL.
- Pushed the project to GitHub in the `develop` branch.
