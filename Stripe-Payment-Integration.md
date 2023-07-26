## Requirements

Before you start integrating Stripe payments, make sure you have the following:

- The Stripe PHP library (`vendor/autoload.php`) is required. Install it using Composer.

```php
require_once('vendor/autoload.php');
```

* The User class is used for user management.

```php
use App\User;
```

* Start the session at the beginning of the script.
```php
session_start();
```
## Stripe API Keys
Replace the placeholders with your Stripe API keys:

```php
$stripeSecretKey = 'sk_test_Your_Secret_Key';
$stripePublicKey = 'pk_test_Your_Public_Key';

\Stripe\Stripe::setApiKey($stripeSecretKey);
```

* If the user is already premium, redirect them to the index page.

```php
$is_premium = $_SESSION['is_premium'];
if ($is_premium) {
    header("location: index.php");
    exit;
}
```

* When the payment form is submitted, get the Stripe.js token and create a charge.
```php
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Get the payment token from the submitted form (Stripe.js token)
    $token = $_POST['stripeToken'];

    try {
        // Create a charge using the token
        $charge = \Stripe\Charge::create([
            'amount' => 1999,
            'currency' => 'usd',
            'source' => $token,
            'description' => 'To do ap one-time payment',
        ]);

        // Payment successful, update user status and redirect
        session_start();
        $user_id = $_SESSION['user_id'];
        $user = new User();
        $user->set_premium($user_id);
        $_SESSION['is_premium'] = 1;
        header("Location: index.php");
        exit;
    } catch (\Stripe\Exception\CardException $e) {
        // Payment failed due to card error
        $_SESSION['card_error'] = 'Card declined: ' . $e->getMessage();
    } catch (Exception $e) {
        // Other error occurred
        $_SESSION['card_error'] = 'Error: ' . $e->getMessage();
    }
}
```

## Payment Form
Include the Stripe.js library and create the payment form.
```php
<!DOCTYPE html>
<html>
<head>
    <title>Stripe Payment Integration</title>
    <?php include_once 'partials/styles.php' ?>
    <!-- Include Stripe.js library -->
    <script src="https://js.stripe.com/v3/"></script>
</head>
<body>

<div class="bg-gray-100">
<!-- Rest of the HTML -->
</div>

<?php include_once 'partials/scripts.php' ?>

<script>
    // Stripe.js code for handling payment
    // ...
</script>
</body>
</html>
```

Remember to replace the placeholders with your actual Stripe API keys and customize the HTML and CSS as needed.


