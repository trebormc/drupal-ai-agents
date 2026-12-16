# Drupal attack classes and dangerous defaults

Where Drupal code goes wrong beyond `|raw` and string SQL, and what core already stops so
you do not report it. Each entry was checked against core 10.6 and 11.5; the class named is
where to read it again when in doubt. Use it as a checklist on the touched code, then prove
each hit through the public surface (the `code-review` Security reviewer's evidence rule).

## Attack classes

| Class | The defect | What core already does (not a finding by itself) | Where to read |
|---|---|---|---|
| Access result cached for the wrong audience | `AccessResult::allowedIf($entity->getOwnerId() == $account->id())` with no `->cachePerUser()`, or a result that depends on the entity without `->addCacheableDependency($entity)`: the first user's answer is cached for everyone | `allowedIfHasPermission()` adds `user.permissions`; `allowedIf()` adds nothing | `Core/Access/AccessResult.php` |
| Per-user output in a shared cache | A render array whose content depends on the user, a query string or a session value, without the matching `#cache` context (`user`, `url.query_args:x`, `session`) | Render caching varies only by the contexts declared on the element and its children | `Core/Render/Renderer.php` |
| Views without the access tag | A view with "Disable SQL rewriting" on, or a base table whose views data declares no `access query tag`: listings show unpublished or restricted rows | With rewriting on, the base table's `access query tag` (node: `node_access`) is added | `views/src/Plugin/views/query/Sql.php` (`disable_sql_rewrite`) |
| Field exposure and mass assignment through REST/JSON:API | A custom entity whose access handler has no `checkFieldAccess()`: every field (internal notes, owner, status, totals) is readable by whoever can view the entity, and writable by whoever can update it, once JSON:API writes are on | Field access is `allowed` by default; JSON:API installs `read_only: true` | `Core/Entity/EntityAccessControlHandler.php` (`checkFieldAccess`), `jsonapi.settings.yml`, `user/src/UserAccessControlHandler.php` for a model |
| Entity query without access on non-node types | `accessCheck(TRUE)` on a non-node entity query only adds a tag nothing listens to | Node grants apply only to node | `code-review` Security reviewer covers it |
| XSS through Markup objects | `Markup::create($user_value)`, `new FormattableMarkup()`/`t()` with a `@`/`%` placeholder whose value is already a `MarkupInterface` built from user input, `'#children' => $value` | `@` and `%` escape strings; `:` also strips dangerous protocols; a `MarkupInterface` value passes unescaped | `Component/Render/FormattableMarkup.php` (`placeholderEscape`) |
| HTML allowed by the admin list | `'#markup' => $user_value` is filtered with the admin tag list: `<script>`, `on*` and `style` go, but links, images and layout tags stay (phishing, tracking pixels, defacement); `'#allowed_tags'` widens it | `#markup` that is not a `MarkupInterface` goes through `Xss::filter()` with `getAdminTagList()`; `#plain_text` is escaped | `Core/Render/Renderer.php` (`ensureMarkupIsSafe`), `Component/Utility/Xss.php` |
| Open redirect | `new TrustedRedirectResponse($url)` with `$url` from the request, or a `Location` header set by hand | A plain `RedirectResponse` (and `?destination=`) to an external host becomes a 400 | `Core/EventSubscriber/RedirectResponseSubscriber.php` (`checkRedirectUrl`) |
| Request-chosen query structure | `->where()`, `->addExpression()` or `->query()` with a request value inside the SQL string; `orderBy()`/`condition()` with a request-chosen field name (no injection, but sorting or filtering by any column, a password hash included, leaks it one comparison at a time) | `condition()` and `orderBy()` escape field names; `orderBy()` direction is forced to ASC/DESC; operators with `UNION`, quotes, `;` or `(` throw | `Core/Database/Query/Condition.php`, `Query/Select.php`, `Connection::escapeField()` |
| Client-side hiding mistaken for access | A field hidden with `#states`, `#type => 'hidden'` or CSS, or a button only shown to some roles, while the submit handler trusts the value | `#access => FALSE` removes the element server-side; `#type => 'value'` never reads the request | Form API |
| Upload abuse | An upload with no extension validator or a wide list; `svg` or `html` allowed for untrusted roles (served from your origin, a script inside runs as your site); a destination outside `public://`/`private://` from the request | `php`, `phar`, `pl`, `py`, `cgi`, `asp`, `js`, `htaccess`, `phtml` are renamed or refused unless `allow_insecure_uploads`; the files directory `.htaccess` disables PHP and indexes; image fields default to `png gif jpg jpeg webp` | `Core/File/FileSystemInterface.php` (`INSECURE_EXTENSIONS`), `Component/FileSecurity/FileSecurity.php` |
| Server-side request forgery | `http_client` fetching a URL from a field, a form or a query string: internal services, cloud metadata, the site's own admin | Nothing | Your code: allowlist the host, refuse private ranges |

## Dangerous defaults and settings (production)

| Check | Safe value | Why |
|---|---|---|
| `$settings['trusted_host_patterns']` | Set to the site's hosts | Empty is an error on the status report: host header poisoning in absolute URLs and password-reset mails |
| `$settings['update_free_access']` | `FALSE` (the default) | `TRUE` lets anyone run `update.php` |
| `$settings['rebuild_access']` | Unset or `FALSE` | `TRUE` lets anyone run `rebuild.php`; the status report warns |
| `$settings['skip_permissions_hardening']` | Unset | Core stops making `settings.php` and the site directory read-only |
| `$settings['hash_salt']` | Long, unique, not in the repo | It signs one-time login links, tokens and form tokens |
| `system.logging:error_level` | `hide` (the install default) | `verbose` prints backtraces with paths and arguments to visitors |
| `user.settings:register` | `admin_only` or `visitors_admin_approval` unless the site wants open sign-up | The user module's own default is `visitors` (the standard profile sets `admin_only`); with a weak `authenticated` role, open sign-up is privilege by default |
| Permissions of `anonymous` and `authenticated` | Nothing marked `restrict access: true`, no `use text format` of a format without `filter_html` | Anything given to `authenticated` is given to whoever can register |
| JSON:API `read_only` | `TRUE` unless writes are a requirement | Writes expose every field without its own field access |
| Development modules in production config | `devel`, `webprofiler`, `kint`, `stage_file_proxy`: only in a local or dev config split | They leak internals, and `devel` lets a role with its permissions run PHP |
| `$settings['file_private_path']` | Outside the web root | Inside it, only the deny-all `.htaccess` Drupal writes there protects them, and nginx ignores it |
