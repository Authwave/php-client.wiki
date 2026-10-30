The client key, provider host and return location describe one application deployment. Keeping those settings together makes it easier to move from local development to a deployed application.

## Choosing the provider

The default host is `login.authwave.com`. To use a self-hosted provider, supply `authwaveHost`:

```php
$auth = new Authwave\Authenticator(
	clientKey: $clientKey,
	currentUriPath: $_SERVER["REQUEST_URI"],
	authwaveHost: "https://login.example.com",
);
```

Use the client key issued by that provider for the intended deployment. The client splits it at the final underscore into the deployment ID and shared secret.

`authwaveHost` describes the provider's authority: scheme, host and optional port. A path prefix is discarded when the provider URI is normalised, so these URI builders do not support mounting the provider under a path such as `/authwave/`.

## Local development

A local provider can use HTTP:

```php
$auth = new Authwave\Authenticator(
	clientKey: $clientKey,
	currentUriPath: $_SERVER["REQUEST_URI"],
	authwaveHost: "http://localhost:8081",
);
```

HTTPS is required for other hosts except the additional literal `127.0.0.127` allowed by the current implementation. In particular, `http://127.0.0.1` is not covered by that exception. An unsupported scheme raises `Authwave\InsecureProtocolException` when a provider URI is built.

## Current URI and return URI

`currentUriPath` tells the constructor where this request arrived. It must retain the query string so the client can recognise an authentication response and remove it afterwards.

The requested return URI initially has the same value. Change it before starting an outgoing flow:

```php
$auth->setReturnUri("/members/");
$auth->login();
```

Changing this value affects subsequently generated login, logout and profile URIs. It does not change the current request or the constructor's response processing.

## What the provider receives

The URI builder sends the requested return value as hexadecimal text in the `u` query parameter. It also sends `d` for the deployment identifier, `c` for the encrypted request and `i` for its initialisation vector.

That does not guarantee that any supplied return path will be honoured. The sibling provider's current login-success handler starts from the deployment's configured client return URI, with an optional `returnQuery` from its login session. Configure the deployment's return URI correctly and verify the round trip with your provider version before depending on dynamic destinations.

Use application-controlled return paths. If a destination comes from a request parameter, validate it against the routes our application allows before passing it on.

---

Next, see [[Sessions and redirects]] for integrating the client into an existing application.
