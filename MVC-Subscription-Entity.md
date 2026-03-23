## Subscription Entity – Field Explanation

### Relationships
* UserId: Links the subscription to a specific user
* SubscriptionTypeId: Defines the plan (e.g., Monthly, Premium)

### Price
* Store the price _at the time of purchase_   (Prices may change later, so storing the historical value ensures consistency.)

### Dates
* Created: When the subscription started
* Expires: When the subscription ends
> Used for:
>   * Access control (premium vs non-premium content)
>   * Azure Functions (expiry reminders, automation)

### PaymentComplete
Indicates whether the payment was successfully completed

> Used for:
>   * Handling failed payments
>   * Supporting future integrations (e.g., Stripe)

### IsActive (optional)
* Indicates whether the subscription is currently active
> Instead of recalculating every time:
> IsActive = Expires > DateTime.UtcNow && PaymentComplete;

***

Summary

Each field ensures that the system can:
* Track who owns a subscription
* Identify the correct subscription plan
* Handle pricing changes over time
* Control access to premium content
* Support automation (emails, expiry handling, analytics)