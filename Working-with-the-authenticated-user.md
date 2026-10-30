Once authentication has completed, we can ask the client for an `AuthUser`. This gives the rest of our application a small object to work with, without passing around tokens or encrypted response data.

The examples here assume the shared `auth.php` setup from the [[Quick start guide]].

## Protecting a page

Check the login state before reading the user or producing protected content:

```php
require __DIR__ . "/auth.php";

if(!$auth->isLoggedIn()) {
	$auth->login();
}

$user = $auth->getAuthUser();
```

With the default redirect handler, an unauthenticated request ends inside `login()`. Once the visitor returns successfully, the page can continue with the restored user. If you replace the redirect handler, preserve that control flow in your integration.

Calling `getAuthUser()` while logged out throws `Authwave\NotLoggedInException`.

## Identifying a user

```php
$user = $auth->getAuthUser();
$userId = $user->id;
$email = $user->email;
```

Use the provider's user ID to associate local records with an account. An email address may change, so it is better suited to contact details and display than to identifying the owner of a database record. Treat the ID as a string.

Both properties are read-only. Updating application data does not update the provider's user record.

## Reading custom fields

```php
$displayName = $user->getData("displayName") ?? "Member";
$allFields = $user->getKvp();

echo htmlspecialchars($displayName, ENT_QUOTES, "UTF-8");
```

`getData()` returns a string or `null` when the field is absent. `getKvp()` returns the complete custom-field array. Fields are only available if the provider includes them in the authentication response's `kvp` value. The sibling provider's current login-success response supplies `id` and `email`, so do not assume extra fields will be present.

Escape user data when inserting it into HTML, just as we would any other dynamic content.

## Keeping permissions in the application

A successful login identifies the visitor. Before showing a private record or allowing a change, check that this user has the required access in our application. For example, load an order using both its order ID and the authenticated user's ID.

## Moving from older examples

Use `getAuthUser()` and the `AuthUser` type in new code. `getUser()` emits an `E_USER_DEPRECATED` notice, and `User` is a deprecated compatibility subclass of `AuthUser`.

Read identity through `$auth->getAuthUser()->id` and `$auth->getAuthUser()->email`. The current `Authenticator` does not provide the `getId()`, `getEmail()` or `getField()` convenience methods shown in some older examples.

---

Next, use [[Responding to a new authentication]] to run application code when a login completes.
