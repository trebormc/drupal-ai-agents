---
description: Translation (i18n) contract — English source strings ALWAYS, wrapped in Drupal translation functions (t/$this->t, |t/trans, Drupal.t) in PHP, Twig, and JavaScript; literal strings and placeholders only
---

# Translations (i18n)

**The contract: source strings are ALWAYS English.** Drupal's translation layer renders
every other language. The English string is the lookup key for `.po` files,
localize.drupal.org, and interface translation — a non-English source string breaks that
chain and mixes languages in the UI forever.

## The leak this rule exists to stop

The conversation language is NOT the code language. When the user (talking in Spanish)
asks for a button labeled "Gestión de usuarios":

```php
// WRONG — conversation language leaked into the source string:
'#title' => $this->t('Gestión de usuarios'),

// RIGHT — English source; the Spanish label arrives via translation:
'#title' => $this->t('User management'),
```

Translate the requested text to English for the source string, and tell the user their
original wording is the TRANSLATION — offer to register it (interface translation UI at
`/admin/config/regional/translate`, or a `.po` file / config translation for shipped
config). Never silently drop the user's wording; never put it in the source.

## PHP

- Classes: `$this->t()` (via `StringTranslationTrait` or injected `string_translation`).
  Procedural code (`.module`, `.install`): global `t()`. Plugin definitions: PHP
  attributes with `new TranslatableMarkup('...')` (core form since 10.2, the only form
  for new code on 11); `@Translation("...")` only in plugins that still use
  annotations. No DI available (rare): `new TranslatableMarkup()`.
- **Literal strings only** inside `t()` — never variables, never concatenation, never
  interpolation. Extraction tools and translators need the complete literal:

```php
// WRONG — untranslatable and unextractable:
$this->t('Delete ' . $type);
$this->t($message);

// RIGHT — placeholders:
$this->t('Delete @type', ['@type' => $type]);
```

- Placeholders: `@var` (escaped), `%var` (escaped + emphasized), `:var` (URLs). The D7
  `!var` does not exist in D10/11.
- Counts: `$this->formatPlural($count, '1 item', '@count items')` — never an `if` on
  the number.
- **Do NOT translate**: exception messages, logger/watchdog messages (pass the English
  string with placeholders straight to the logger — dblog translates at display time),
  machine names, CSS classes, array keys, config keys.
- YAML (`.info.yml`, `.routing.yml` titles, `.permissions.yml`, `.links.menu.yml`):
  plain English strings, NO `t()` — Drupal translates these keys automatically.

## Twig

```twig
{{ 'User management'|t }}
{{ 'Delete @type'|t({'@type': type}) }}
{% trans %}1 item{% plural count %}@count items{% endtrans %}
```

- `|t` on every user-facing literal. NEVER `|t` on a variable (`{{ title|t }}`) — the
  content is not a literal key; if the value needs translating it must be translated
  where it is defined.

## JavaScript

```javascript
const label = Drupal.t('User management');
const msg = Drupal.t('Delete @type', {'@type': type});
const items = Drupal.formatPlural(count, '1 item', '@count items');
```

Same rules: English literals, placeholders, no concatenation. Requires the library to
depend on `core/drupal`.

## Shipping translations with a custom module

When a module must arrive translated (a site whose default language is not English):

- Ship `translations/<module>.<langcode>.po` with ONLY the module's own strings. Do not
  include generic core msgids ("Name", "Status", "Save", "Never") without `msgctxt`:
  they overwrite the site-wide translation of those strings on import.
- Declare the file in `<module>.info.yml` so `locale` imports it on install, when the
  language is added, and on `locale:check` / `locale:update`:

```yaml
'interface translation project': mymodule
'interface translation server pattern': modules/custom/mymodule/translations/%project.%language.po
```

- A `hook_post_update_NAME()` does NOT run on fresh installs (core records every existing
  post_update as already applied when the module is installed) — use it only to queue the
  locale update for already-installed sites, never as the only import path.
- Keep the source strings English; verify the translation live (`drush updb` / `drush
  locale:update`, then load the page as the translated language), not only by counting
  msgids.

## Config

- Shipped config (`config/install/`): English values; translations go in
  `config/optional/language/` or via config translation.
- Schema: human-readable strings use type `label` (translatable), not `string` — see
  the **config-management** skill.
- Locale rewrites translated config on `drush en`, `updb`, `locale:update` and `cim`: see
  "Multilingual sites" in the config-management rule before any of them.

## Adding a language and verifying translations

- `drush locale:update` fails with "destination directory 'translations://' is not
  properly configured": create `sites/default/files/translations` (writable) and rerun.
- English overrides when English is not the default language: locale never generates
  `language/en`. Call `\Drupal::service('locale.config_manager')->updateConfigTranslations($names, ['en'])`
  (shipped config only); site-built config needs hand-written overrides.
- Admin config-entity list pages load entities override-free
  (`ConfigEntityListBuilder::load()`); check a translated label on a form or page such as
  `/xx/node/add`, not on the admin list.
- Drush fakes `HTTP_ACCEPT_LANGUAGE: en` and never aligns the config-override language
  with the interface language, so `drush cr` on a multilingual site can warm caches keyed
  by language (`entity_bundle_field_definitions:*:xx`) with another language's config.
  Symptom: labels in the wrong language right after a CLI cache rebuild. Check with
  `drush php:eval 'print \Drupal::languageManager()->getCurrentLanguage()->getId() . " " . \Drupal::languageManager()->getConfigOverrideLanguage()->getId();'`;
  if they differ, do not trust the first page after `drush cr`: delete the
  `cache_discovery` rows ending in `:xx` (a web request rebuilds them correctly) and reload.

## Detection — audit generated or existing code

```bash
# Non-English (accented/ñ/¿¡) source strings inside t()/Drupal.t() — PHP and JS:
grep -rnP "(->t\(|[^a-zA-Z]t\(|Drupal\.t\()\s*['\"][^'\"]*[áéíóúñüç¿¡àèìòù]" \
  $DDEV_DOCROOT/modules/custom/ $DDEV_DOCROOT/themes/custom/ 2>/dev/null

# Same, for Twig (the literal comes BEFORE the |t filter):
grep -rnP "['\"][^'\"]*[áéíóúñüç¿¡àèìòù][^'\"]*['\"]\s*\|\s*t" \
  $DDEV_DOCROOT/modules/custom/ $DDEV_DOCROOT/themes/custom/ 2>/dev/null

# Variables or concatenation inside t():
grep -rnP "(->t|[^a-zA-Z]t|Drupal\.t)\(\s*(\\\$|['\"][^'\"]*['\"]\s*\.)" \
  $DDEV_DOCROOT/modules/custom/ 2>/dev/null
```

These greps are heuristics (they catch accented characters, not all languages) — a hit
on YOUR changed code must be fixed before presenting the work; a clean run does not
replace reading your strings.
