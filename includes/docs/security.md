# Kernel security notes

## Direct HTTP access

The entire `includes/` subtree is private implementation material. The
package-level `.htaccess` denies Apache access recursively and explicitly
protects both `.htaccess` and `web.config`. The package-level `web.config`
denies all IIS users.

Nginx and Caddy do not consume directory-local access files. Their site
configuration must deny any URI path segment named `includes`:

### Nginx

```nginx
location ~ (^|/)includes(?:/|$) {
    deny all;
    return 403;
}
```

### Caddy

```caddyfile
@packageIncludes path_regexp packageIncludes (^|/)includes(?:/|$)
respond @packageIncludes 403
```

After deployment, request a known file beneath this package's `includes/`
directory and require HTTP 403 or 404. A PHP 500 response is a failure because
it proves that the server executed a directly requested implementation file.

## Application trust boundaries

- Request, cookie, header, upload, webhook, and API data are untrusted.
  `bit_sanitize_request()` drops `$eq`-style operator keys and array values
  on scalar parameters (`page[]`, `theme_id[$eq]`) before controllers run.
  `detoxify()` must recurse by reference so nested GET/POST arrays are
  actually rewritten.
- Authentication does not imply authorization.
- Content-level access can be stricter than a global package permission.
- Identifiers must be validated before use in SQL, paths, redirects, or object
  construction.
- Secrets and credentials must remain in protected configuration, never in
  templates, responses, logs, or these documents.
- File operations must use validated storage helpers and must prevent traversal.
- `admin/index.php?page=<page>` accepts only `[A-Za-z0-9_]` names and includes `<package>/admin/admin_<page>_inc.php` when that file exists; anything else is a 404. A package settings page is added as that file, never as a path in `page`.
- `TEMP_PKG_PATH` (compiled templates, caches) is named after the install (`basename` of `BIT_ROOT_PATH` plus a hash), never after the request's `Host` header, which a client sets.

## Package boundary

Does not own content semantics, users, or presentation-specific business rules.
