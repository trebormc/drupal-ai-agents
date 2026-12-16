---
description: Drupal configuration management — export, import, config_split, schema
paths:
  - "**/config/sync/**/*.yml"
  - "**/config/install/**/*.yml"
  - "**/config/schema/**/*.yml"
---

# Configuration Management

## Rules

- **Always export after changes**: `ssh web drush cex -y`
- **Never hand-edit `config/sync/`** — change active config (admin UI or drush), then export. Module `config/install`, `config/optional` and `config/schema` are source files and are written by hand
- **Use config_split** for environment-specific config (dev modules, performance settings)
- **Validate schema** — ensure `.schema.yml` exists for custom config

## Exporting Only Your Change

`drush cex` exports ALL active config, including drift that predates your task:

1. Run `ssh web drush config:status` BEFORE changing anything and keep the list.
2. After `cex`, compare `git status` with that list. Do not restore files with git
   (blocked by default): list every file that changed outside your task in your summary
   as "pre-existing config drift, exclude from the commit".
3. Read the export for unexpected keys, on multilingual sites above all. Drush runs in the
   default language, so a config ENTITY loaded and saved from a script writes that
   language's overrides into the base config. Edit raw data instead:
   `\Drupal::configFactory()->getEditable($name)->set(...)->save()`, and
   `\Drupal::languageManager()->getLanguageConfigOverride($langcode, $name)` for translations.
4. `drush locale:update` can rewrite active config whose `langcode` is not `en`: run
   `config:status` right after it. See "Multilingual sites" below.

## Previewing an import

There is no dry run for `config:import`. `echo n | ssh web drush cim` does NOT cancel:
without a tty the confirmation is skipped and it imports. Preview with
`ssh web drush config:status` (`--state=Different`), or `drush cim --no` (prints the change
list, answers no).

`cim --partial` only protects active config that is missing from sync. It still imports
sync's `core.extension` (so it uninstalls every module sync does not list) and runs no import
transformers (so `config_split` modules look removed). To import a few objects, use
`drush cim --partial --source=<dir>` with a directory holding only those files and no
`core.extension`.

## Multilingual sites: locale rewrites config

Locale syncs interface translations and config both ways. The check for every row below
is `config:status` before and after, plus a diff of customized `locales_target` rows when
interface strings matter.

| Symptom | Cause | Do this, not that |
|---|---|---|
| After `drush en`, `drush updb` or `drush locale:update`, `cex` changes unrelated files (metatag defaults, webform, views labels, `language/*` overrides); updb prints "N configuration objects updated" | Every module install/update and every `locale:update` runs locale's config translation refresh over ALL config; `locale:update` also re-imports every project | `config:status` right after; export only your task's files. Never put `locale:update` in a plan just to ship a few strings. To add one language use `locale:update --langcodes=xx` (touches only that language) |
| After restoring that drift with `cim`, shared strings ("Submit", "See more", language names) lose their customized interface translations | Importing config makes `LocaleConfigSubscriber` store the config value as the interface translation | Diff customized `locales_target` rows before/after any `cim` that follows a locale operation; restore rows via `locale.storage` (`findTranslation()->setString()->save()`), not with another `cim`. Restoring drift through the raw `config.storage` (write sync data) fires no config events |
| `config:status` goes dirty right after `locale:update` on a clean site | Overrides identical to their source string are never saved as customized translations (`LocaleConfigSubscriber::saveCustomizedTranslation()`), so locale's update deletes them (`LocaleConfigManager::updateConfigTranslations()`) | A deploy that runs `locale:update` needs a final `drush cim -y` and a clean `config:status` |
| A translated list (sequence) is shifted by one item, or an override meant to add an item replaces one | Overrides merge into base config BY INDEX (`NestedArray::mergeDeepArray(..., TRUE)` in `Config::setOverriddenData()`), and locale maps sequence translations by index against the module's `config/install` | Keep active order identical to `config/install` order; an override can only replace index N, never append |
| Links to an entity show no language prefix (`/node/5` instead of `/ca/node/5`) | Its langcode is `zxx` (Not applicable). `LanguageNegotiationUrl::processOutbound()` treats only `und` as "use the current language"; `zxx` is not a configurable language, so the path is left unprefixed | Use `und` for language-neutral content that must follow the page language |
| Translated menu link titles never appear, whatever `.po` or config override you ship | `menu_link_content` titles are content entity translations, not interface strings or config | Translate them as content (entity translation); a deploy script that writes them overwrites editors' changes on every run |
| `language.entity.und` / `zxx` show up in `cex` after adding a language | `ConfigurableLanguage::postSave()` calls `updateLockedLanguageWeights()` | Expected; commit the re-weighted locked languages with the new language |
| Bulk-translating "translatable" schema strings mangles values (schema.org type `Place`, date `pattern`, pathauto `pattern`, webform option keys, tokens) | Translatable in schema does not mean human text | Review metatag `tags.*`, patterns, option KEYS and token/Twig values by hand. `locale.default.config.storage` is a private service; use `locale.config_manager->isSupported($name)` to tell module-shipped config from site config |
| Unrelated `'1'` → `1` diffs after a scripted `getEditable()->save()` | `Config::save()` casts values through typed config | Expected normalisation; check the diff is type-only before committing it |

## Commands

```bash
# Export config
ssh web drush cex -y

# Import config
ssh web drush cim -y

# Check status (pending changes)
ssh web drush config:status
```

## Config Split

- `config/sync/` — shared across all environments
- `config/split/dev/` — dev-only (devel, webprofiler)
- `config/split/prod/` — production-only (aggregation, caching)

## Deploy order after a merge

`drush updb -y` → `drush cim -y` → `drush cr` → check one new route's status code with `curl`. A new
module enabled by `cim` is not routable until the cache rebuild (its routes answer 404),
and update hooks that queue batches (locale imports) need `updb` before you test the UI.
