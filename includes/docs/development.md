# Developing Kernel

## Start here

1. Read [architecture.md](architecture.md).
2. Locate the relevant controller, class, schema declaration, and template in
   [source-reference.md](source-reference.md).
3. Follow includes from the controller and inspect the parent classes it
   extends.
4. Confirm permissions and input validation before changing behavior.
5. Check upgrade scripts as well as the base schema for persistence changes.

## Change rules

- Preserve package boundaries described in [README.md](README.md).
- Load Bitweaver through Kernel setup; do not reproduce bootstrap logic.
- Use ADOdb and existing bind-variable patterns for database access.
- Use Liberty content APIs for content-bearing records.
- Use Users/Liberty permission APIs before reads that disclose protected data
  and before every mutation.
- Wrap user-visible strings with `tra()`.
- Keep business logic out of Smarty templates.
- Reuse registered package paths and URLs instead of hard-coded deployment
  paths.
- Treat request parameters as untrusted even when a controller is admin-only.
- Coerce null to `''` in `xmlentities()` before `strtr()`. PHP 8.1 deprecates
  a null subject.
- Do not put installation brands, tracker ids, or proprietary package
  names in GitHub package commits or docs (Critical Operating Rule 12).
- For per-request config overrides on an APCu-cached `BitSystem` (especially
  `layout-body`), use `setRequestConfig()` — never leave a `setConfig()` /
  `$gBitSystem->mConfig` mutation that can be stored into the singleton. See
  [core-runtime.md](core-runtime.md) (Configuration).
- Send outbound email with `bit_mail()` or `BitMailer::sendEmail()`, not PHP
  `mail()`. Non-live sites send only when the current user has `p_admin`. See
  [outbound-mail.md](outbound-mail.md).
- `BitSystem::verifyMimeType()` returns null when the path is not a
  non-empty string. `clearstatcache()` requires a string filename.
- `bit_sanitize_request()` runs at setup: drops keys whose names start with
  `$` (query-operator payloads) and unsets known-scalar keys (`page`,
  `theme_id`, `sort_mode`, …) when the value is not a scalar. `detoxify()`
  walks nested arrays by reference and casts leaves to string before
  `htmlspecialchars` / `urldecode`. POST is script-stripped; GET is still
  HTML-escaped. `strip_tags( $_REQUEST['page'] )` runs only on a string.
- `bit_error_handler()` skips the `templates_c` `strpos` when `$errfile` is
  not a string (callers that pass a null file).
- Pass a query-owned field list and default to `BitDb::convertListSortMode()`
  when ordering by request input. Bare fields resolve to their declared table.
  An unsupported field or direction resets the entire sort to the default.

## Schema changes

Update both installation and upgrade paths. Define portable schema through the
installer abstraction unless the package explicitly supports only one database.
Document new tables, indexes, constraints, sequences, preferences, and cleanup
behavior.

## Testing checklist

- Exercise anonymous, authenticated, owner, editor, and administrator paths as
  applicable.
- Test missing, malformed, and unauthorized identifiers.
- Test create, load, update, list, and expunge behavior for affected objects.
- Verify templates with empty and large result sets.
- Confirm service callbacks remain safe when optional packages are absent.
- Run syntax checks and package-specific tests where present.
- Review logs without exposing credentials, tokens, or personal data.

## Documentation maintenance

Update these documents in the same package change when a public class,
controller, table, permission, service callback, configuration key, or external
integration changes. Generated-looking inventories must still be checked against
the actual source.
