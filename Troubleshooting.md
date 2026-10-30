A login crosses the application, the browser and the provider. When something goes wrong, following those boundaries usually makes the cause easier to find.

## The session has not started

`SessionNotStartedException` means the default container could not find `$_SESSION`. Load Composer's autoloader, start the PHP session, then construct `Authenticator`. If the application manages session storage itself, pass a compatible `GT\Session\SessionContainer`.

## The provider returns but the visitor remains logged out

Check that the return endpoint constructs `Authenticator` with the actual request path and query string. Then check that the browser sent the same application session cookie and that the server can read the stored `SessionData`.

A response arriving without stored session data is removed from the URI without creating an authenticated user. A token-only session represents a login in progress, not a completed login.

## Headers have already been sent

The client can redirect from its constructor as well as from `login()` and `logout()`. Move the shared setup before HTML output, debug output and accidental whitespace. The default redirect handler ends the request, so code after the constructor may not execute on a return request.

## The response cannot be decrypted

Check that the client key belongs to this provider deployment and that the session contains the token from the same login exchange. Starting another exchange can replace that token. A changed key or lost session will prevent the original response from being used correctly.

Cipher failures can originate in the Cipher dependency. The declared `ResponseCipherDecryptionException` is not currently used to wrap failures in `Authenticator`; do not rely on catching only that type. Log failures through the application's error handling without logging client secrets or encrypted authentication URLs, and offer a fresh login.

## Login returns to an unexpected page

Call `setReturnUri()` before `login()` to request a particular route. Without an override, the PHP client requests the current URI. The provider accepts root-relative paths and absolute URLs on the deployment's configured client origin. A query-only or fragment-only login destination uses the deployment's configured return path.

If the destination is invalid or points to another origin, the provider uses the deployment's default return URI. Check the scheme, host and effective port of an absolute destination, and use `/members/` rather than `members/` for an application path. See [[Provider configuration and return URIs]] for examples.

The destination route must construct `Authenticator` before output and have access to the same application session that started login.

## A callback did not run again

Restoring a user from a session does not invoke `onAuthenticated`. The callback is also marked before execution, so a thrown exception does not cause it to be retried when the same response is processed again. See [[Responding to a new authentication]].

## Logout returns to an unexpected page

An explicit destination passed to `logout()` takes priority over `setReturnUri()`. Without either setting, the provider uses the deployment's configured client return URI with `do=logout`. A query-only destination uses the current request path. See [[Logging out]] for examples and destination precedence.

The signed-out page should display the result without calling `logout()` again. A custom redirect handler should transfer control out of the current request after the client clears its authentication state.

---

For method names, arguments and return types, see the [[API reference]].
