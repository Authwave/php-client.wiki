When someone signs out, we want the application to forget their identity and the provider to finish its own session work. `logout()` handles the application's authentication state first, then sends the browser to the provider with an encrypted logout request.

The examples here use the shared `auth.php` setup from the [[Quick start guide]].

## Adding a logout action

After the application's normal POST and CSRF checks, call `logout()` before sending any output:

```php
<?php
require __DIR__ . "/auth.php";

$auth->logout("/signed-out");
```

The client removes its stored authentication data and clears the user held by the current authenticator. Other session data, such as a shopping basket or display preferences, stays available.

The provider receives the deployment ID and an encrypted `action=logout` message containing the destination. It clears its session and sends the browser back to the application. A relative path such as `/signed-out` is resolved against the deployment's configured client URI.

Our signed-out page can show a confirmation and a link back to the application. It should display that result without starting another logout request.

## Choosing the return destination

We can pass a destination directly to `logout()`, or configure one beforehand:

```php
$auth->setReturnUri("/signed-out?source=authwave");
$auth->logout();
```

The client chooses the destination in this order:

1. An explicit destination passed to `logout()`.
2. A return URI configured with `setReturnUri()`.
3. The provider's default return location for the deployment.

An explicit argument takes priority even when we have configured a return URI:

```php
$auth->setReturnUri("/members/");
$auth->logout("/signed-out");
```

Here the browser returns to `/signed-out`. When neither destination is supplied, the provider returns to the deployment's configured client URI with `do=logout` in its query string. The application's authentication data has already been cleared; no additional logout call is needed on that return request.

Keep destinations under application control. If a destination comes from request data, validate it against the routes and origins our application allows.

## URI objects and query strings

`logout()` also accepts a PSR URI object:

```php
use GT\Http\Uri;

$auth->logout(new Uri("https://app.example.com/signed-out"));
```

A string beginning with `?` replaces the query string on the current request URI:

```php
$auth->logout("?signed-out=1");
```

For a current request at `/account?tab=security`, this requests `/account?signed-out=1`. The query-only form uses the current request URI, even if a different return URI has been configured.

## Session state and redirects

The default redirect handler sends a `303` response and ends the request. A custom handler runs after the client's stored and in-memory authentication data has been cleared, so `isLoggedIn()` is already `false` and `getAuthUser()` throws `NotLoggedInException`.

A framework redirect handler should transfer control out of the current request. See [[Sessions and redirects]] for the handler contract.

Clearing only application session data locally does not clear the provider's session. Use `logout()` when the sign-out action should also visit the provider.

## Development users

A user whose email equals `Authenticator::FAKE_EMAIL` is logged out locally: `logout()` clears the stored authentication and in-memory user, then returns without redirecting. The calling code can render a response or choose its own destination.

A fake user created with another email follows the ordinary provider logout flow. See [[Development and testing]] for creating development users.

---

Continue with [[Provider links]] for the other provider URI helpers.
