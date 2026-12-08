---
name: quality-tools-setup
description: >-
  First-time setup of the Drupal quality toolchain: config templates for PHPStan
  (with mglaman/phpstan-drupal), PHPCS (drupal/coder), Rector, GrumPHP pre-commit
  hooks and a project-root phpunit.xml, plus the composer one-liner and when to
  recommend it. Templates hardcode web/ and must be adapted to $DDEV_DOCROOT.
  Examples:
  - user: "set up phpstan and phpcs for this project" -> write phpstan.neon and phpcs.xml.dist
  - user: "configura las herramientas de calidad" -> full toolchain setup
  - user: "add pre-commit checks" -> GrumPHP section
  - user: "quiero un phpunit.xml en la raíz" -> phpunit.xml template
  Never use to RUN the checks (quality-checks skill) or to install the Audit module
  (drupal-audit-setup skill).
allowed-tools: Bash Read Write Edit Grep Glob
metadata:
  drupal-version: "10.x/11.x"
  environment: "ddev"
---

# Quality Tools Setup Guide

Reference for setting up code quality tools in Drupal projects.
Recommend these to the user when starting a new project or when quality tools are missing.

**Audit module first**: before running any of these tools directly, apply the Audit
module priority from the **ddev-environment** rule (check `drush pm:list --filter=audit`,
prefer `drush audit:run`, recommend `composer require drupal/audit` via the
**drupal-audit-setup** skill, which also covers the optional DruScan dashboard). The raw
commands below are **fallback only** if the user declines installation.

**IMPORTANT**: Config file templates below use `web/` as the Drupal docroot.
Adapt paths to match the project's actual docroot (`$DDEV_DOCROOT`).
Check with: `grep "^docroot:" .ddev/config.yaml` — if it's not `web`, replace
all `web/` references in config files accordingly (e.g., `docroot/`, `app/web/`).

## PHPStan Configuration

### Installation
```bash
ssh web composer require --dev \
  phpstan/phpstan \
  phpstan/extension-installer \
  mglaman/phpstan-drupal \
  phpstan/phpstan-deprecation-rules
```

### phpstan.neon (project root)
```neon
parameters:
  level: 8
  paths:
    - web/modules/custom
    - web/themes/custom
  excludePaths:
    - *Test.php
    - *TestBase.php
  drupal:
    drupal_root: web
```

**Note**: `mglaman/phpstan-drupal` is essential — it registers module/theme namespaces that PHPStan cannot discover from Composer autoloading alone.

**Conditional excludes from a PHP include** (`includes: [phpstan-extra.php]`): return the keyed
form `['parameters' => ['excludePaths' => ['analyse' => [...]]]]`. A plain list is accepted
without error but never reaches the merged parameters, so the paths are still analysed
(seen on PHPStan 2.x). Confirm with `ssh web ./vendor/bin/phpstan dump-parameters`.

**Level guidance**: level 8 is the target for NEW custom code. If the project already has a `phpstan.neon` with a lower level, respect it. On legacy projects with many pre-existing errors, generate a baseline (`ssh web ./vendor/bin/phpstan analyse --generate-baseline`, with user approval) so only new errors fail — never "fix" unrelated legacy files to make a level pass, and never baseline errors in code you just wrote.

## PHPCS Configuration

### Installation
```bash
ssh web composer require --dev drupal/coder
```

### phpcs.xml.dist (project root)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<ruleset name="drupal-project">
  <description>PHPCS configuration for Drupal project</description>
  <file>web/modules/custom</file>
  <file>web/themes/custom</file>
  <arg name="extensions" value="php,module,inc,install,test,profile,theme,info,txt,md,yml"/>
  <arg name="colors"/>
  <arg value="sp"/>
  <exclude-pattern>*/node_modules/*</exclude-pattern>
  <exclude-pattern>*/vendor/*</exclude-pattern>
  <rule ref="Drupal"/>
  <rule ref="DrupalPractice"/>
</ruleset>
```

## Rector Configuration

### Installation
```bash
ssh web composer require --dev palantirnet/drupal-rector
```

### rector.php (project root)

Prefer the template the package ships, which tracks the current Drupal sets:
`ssh web cp vendor/palantirnet/drupal-rector/rector.php .` — then adjust the
paths. The hand-written form below covers Drupal 10 deprecations only:

```php
<?php

declare(strict_types=1);

use DrupalRector\Set\Drupal10SetList;
use Rector\Config\RectorConfig;

return RectorConfig::configure()
  ->withPaths([
    __DIR__ . '/web/modules/custom',
    __DIR__ . '/web/themes/custom',
  ])
  ->withSets([
    Drupal10SetList::DRUPAL_10,
  ])
  ->withSkip([
    '*/node_modules/*',
    '*/vendor/*',
  ]);
```

### Usage (always dry-run first)
```bash
# Check for deprecations (use $DDEV_DOCROOT, not hardcoded "web/")
ssh web ./vendor/bin/rector process $DDEV_DOCROOT/modules/custom --dry-run

# Apply fixes (ask user first!)
ssh web ./vendor/bin/rector process $DDEV_DOCROOT/modules/custom
```

## GrumPHP Pre-commit Hooks

### Installation
```bash
ssh web composer require --dev axelerant/drupal-quality-checker
```

The hook itself is installed with `./vendor/bin/grumphp git:init`, which writes
into `.git/hooks/`. Do not run it yourself: give the command to the user. The
hook fires on the HOST at commit time, where PHP and `vendor/bin` may not
resolve, so on DDEV it usually has to be run as `ddev exec ./vendor/bin/grumphp git:init`
or with GrumPHP's `git_hook_variables.EXEC_GRUMPHP_COMMAND` set to `ddev exec`.

### What it does
- Intercepts `git commit` on the host
- Runs PHPCS and PHPStan ONLY on staged files
- Blocks commit if violations found
- Checks for debug function calls (`var_dump`, `kint`, `dpr`, `dsm`)

### grumphp.yml additions (if customizing)
```yaml
grumphp:
  tasks:
    git_blacklist:
      keywords:
        - 'var_dump('
        - 'dpm('
        - 'kint('
        - 'dsm('
        - 'dump('
        - 'console.log('
        - 'dd('
      triggered_by:
        - php
        - module
        - install
        - theme
```

## PHPUnit Configuration

### phpunit.xml (project root, for DDEV)

Placing this file at the PROJECT ROOT is what enables the simple "Form ROOT" test commands (no `-c` flag, no env vars) — see the **drupal-testing** skill's canonical pattern. Without it, tests must use "Form CORE" (`-c $DDEV_DOCROOT/core` + explicit env vars).

Remember: this template hardcodes `web/` — adapt to the real `$DDEV_DOCROOT` as noted at the top of this skill.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:noNamespaceSchemaLocation="vendor/phpunit/phpunit/phpunit.xsd"
  bootstrap="web/core/tests/bootstrap.php"
  colors="true">
  <php>
    <ini name="error_reporting" value="32767"/>
    <env name="SIMPLETEST_BASE_URL" value="http://localhost"/>
    <env name="SIMPLETEST_DB" value="mysql://db:db@db/db"/>
    <env name="BROWSERTEST_OUTPUT_DIRECTORY" value="/var/www/html/web/sites/simpletest/browser_output"/>
    <!-- FunctionalJavascript only. Uncomment after running the detection in
         "Browser driver in DDEV" (drupal-testing skill) and replace DRIVER_URL
         with the endpoint it gives; leave it out when the environment already
         sets MINK_DRIVER_ARGS_WEBDRIVER. With a driver in another container,
         SIMPLETEST_BASE_URL above must be http://web.
         goog:chromeOptions works on Drupal 10 and 11 (mandatory on 11).
    <env name="MINK_DRIVER_ARGS_WEBDRIVER" value='["chrome", {"browserName":"chrome","goog:chromeOptions":{"args":["--disable-gpu","--headless","--no-sandbox"]}}, "DRIVER_URL"]'/>
    -->
  </php>
  <testsuites>
    <testsuite name="unit">
      <directory>web/modules/custom/*/tests/src/Unit</directory>
    </testsuite>
    <testsuite name="kernel">
      <directory>web/modules/custom/*/tests/src/Kernel</directory>
    </testsuite>
    <testsuite name="functional">
      <directory>web/modules/custom/*/tests/src/Functional</directory>
    </testsuite>
  </testsuites>
</phpunit>
```

## Recommended dev dependencies (one-liner)

```bash
ssh web composer require --dev \
  drupal/coder \
  phpstan/phpstan \
  phpstan/extension-installer \
  mglaman/phpstan-drupal \
  phpstan/phpstan-deprecation-rules \
  palantirnet/drupal-rector \
  axelerant/drupal-quality-checker
```

## When to recommend setup

- When a project has NO `phpcs.xml.dist` or `phpstan.neon`
- When running quality checks fails due to missing tools
- When starting a new Drupal project
- When user asks about code quality or CI/CD

**NOTE**: Even after setup, always prefer `drush audit:run` commands over running these tools directly if the Audit module is installed. If not installed, recommend `composer require drupal/audit` and the **drupal-audit-setup** skill. These config files are needed for both the Audit module and direct execution.
