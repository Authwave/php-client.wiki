During development, we often want to check what our application does after authentication without visiting the provider each time. The client supports a local fake login and replaceable session and redirect handlers.

## A local fake login

After the usual client setup, a development-only script can call:

```php
$auth->fakeLogin("development-user");
```

This stores synthetic user data and redirects to `/` with an encrypted response. The next request processes that response through the constructor and then removes the response parameter with another redirect.

The default email is `fakelogin@authwave.com`. We can supply another address and a plain destination path:

```php
$auth->fakeLogin(
	"development-user",
	email: "developer@example.test",
	redirectTo: "/members/",
);
```

Use a destination without an existing query string: the current implementation appends its own `?` and response parameter rather than merging query values. The current authenticator's in-memory user is not refreshed by `fakeLogin()` itself; the redirected request completes that work.

> [!WARNING]
> `fakeLogin()` bypasses the provider entirely. Keep the calling script restricted to local development; never expose a route that lets a production visitor choose their own identity.

A custom email also changes logout behaviour: only the default fake email takes the local logout branch described in [[Logging out]].

## Recording redirects in a test

A test can use a small handler that records the URI instead of sending headers:

```php
use Authwave\RedirectHandler;
use Psr\Http\Message\UriInterface;

class RecordingRedirectHandler extends RedirectHandler {
	public ?UriInterface $destination = null;

	public function redirect(UriInterface $uri, int $code = 303):void {
		$this->destination = $uri;
	}
}
```

Pass it to `Authenticator` through `redirectHandler`. Unlike the default handler, this implementation returns normally, so use it in tests where subsequent execution is controlled.

## Running the repository checks

From the client repository, install its development dependencies and run the configured checks:

```bash
composer install
composer test
```

The `test` script runs PHPUnit, PHPStan, PHP_CodeSniffer and PHPMD. To run only the unit tests:

```bash
composer phpunit
```

The unit tests cover client-side behaviour with controlled sessions and redirects. They do not establish that a particular provider deployment completes login, logout or profile changes. Exercise those browser flows against the provider version used by the application as well.

---

If a login is not completing, continue with [[Troubleshooting]].
