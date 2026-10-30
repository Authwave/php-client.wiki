Alongside login and logout, the client can build a link to the provider's administration pages. `getAdminUri()` returns a PSR URI object, leaving our application to render the link or redirect the browser.

## Administration

```php
$adminUri = htmlspecialchars((string)$auth->getAdminUri(), ENT_QUOTES, "UTF-8");
echo "<a href=\"$adminUri\">Open Authwave administration</a>";
```

`getAdminUri()` points to `/admin/` on the configured provider. It does not grant administrative access. The provider handles its own authentication and permission checks.

---

For the callable methods and supporting classes, see the [[API reference]].
