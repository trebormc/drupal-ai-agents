---
name: drupal-kernel-test
description: >-
  Generates Kernel tests for Drupal 10/11 using KernelTestBase. Use this skill
  when the code interacts with container services, entities, database,
  configuration, plugins, hooks, migrations, event subscribers, or any
  Drupal API that does not require rendering HTML in a browser. This is the most
  used and recommended test type by the Drupal community for custom modules.
  Trigger: "kernel test", "service test", "entity test", "migration test",
  "plugin test", "CRUD test", "access test", or when the code uses
  the service container but does not need UI.
  Never use for HTML rendering verification (use drupal-functional-test).
  Never use for JavaScript interactions (use drupal-functionaljs-test).
  Never use for pure PHP logic without Drupal dependencies (use Unit test from drupal-testing skill).
allowed-tools: Bash Read Grep Glob
metadata:
  drupal-version: "10.x/11.x"
  environment: "ddev"
---

# Drupal Kernel Test

## What It Is

A Kernel test partially boots the Drupal kernel: service container,
database (the one in `SIMPLETEST_DB`), entity system, configuration and hooks.
There is NO web server or browser.

Speed: 1-10 seconds per test (vs 10-120s for Functional).

This is the default test for custom modules. If in doubt between Kernel and Functional,
choose Kernel. Only upgrade to Functional when you need to verify rendered HTML output.

## When to Use

- Custom services that use entity storage, database, config, or the container
- Entity CRUD (create, read, update, delete)
- Database queries (entity queries, select queries)
- Access logic and permissions (without verifying UI)
- Plugin managers with real discovery
- Event subscribers
- Hook implementations
- Token replacement
- Migrations (migrate API)
- Field types, formatters, widgets (logic, not rendering)
- Form submit/validate handlers (handler logic, not the rendered form)
- Queue workers
- Cron hooks

## When NOT to Use

- Need to verify rendered HTML -> Functional
- Need to submit forms via UI -> Functional
- Need JavaScript -> FunctionalJavascript
- Pure PHP logic without Drupal dependencies -> Unit

## Base Template

```php
<?php
declare(strict_types=1);

namespace Drupal\Tests\MODULE\Kernel;

use Drupal\KernelTests\KernelTestBase;
use PHPUnit\Framework\Attributes\RunTestsInSeparateProcesses;

/**
 * Tests DESCRIPTION.
 *
 * @group MODULE
 */
#[RunTestsInSeparateProcesses] // Required on Drupal 11.3+, harmless on 10.x.
class NameTest extends KernelTestBase {

  /**
   * Required modules. List dependencies BEFORE the module under test
   * (modules install in array order). Only the strictly necessary ones --
   * each extra module slows things down.
   */
  protected static $modules = [
    'system',
    'user',
    // dependencies...
    'MODULE',
  ];

  protected function setUp(): void {
    parent::setUp();
    $this->installEntitySchema('user');
    $this->installConfig(['system', 'MODULE']);
  }

  public function testSomething(): void {
    $service = $this->container->get('MODULE.my_service');
    // assertions...
  }

}
```

## Setup Methods -- What to Use for What

### installEntitySchema('entity_type_id')

Installs DB tables for a content entity. Required before doing CRUD
with that entity. DO NOT use for config entities (they have no tables).

```php
$this->installEntitySchema('user');
$this->installEntitySchema('node');
$this->installEntitySchema('taxonomy_term');
```

### installConfig(['module_name'])

Imports default config (`config/install/` and `config/optional/`) from modules.
Needed when your code reads configuration.

```php
$this->installConfig(['system', 'node', 'filter', 'my_module']);
```

### installSchema('module', ['table'])

Installs tables defined in `hook_schema()`. Only for custom tables, not for entities.

```php
$this->installSchema('my_module', ['my_module_tracking']);
```

Some core entities need a companion table installed separately. **Saving a `node`
requires the `node_access` table** or it throws "Base table or view not found:
node_access":

```php
$this->installEntitySchema('node');
$this->installSchema('node', ['node_access']);
```

### Container Access

```php
$entityTypeManager = $this->container->get('entity_type.manager');
$configFactory = $this->container->get('config.factory');
$myService = $this->container->get('my_module.calculator');
```

## Pattern: Custom Service Test

```php
<?php
declare(strict_types=1);

namespace Drupal\Tests\my_module\Kernel\Service;

use Drupal\KernelTests\KernelTestBase;
use Drupal\node\Entity\Node;
use Drupal\node\Entity\NodeType;
use Drupal\my_module\Service\ArticleAnalyzer;

/**
 * @coversDefaultClass \Drupal\my_module\Service\ArticleAnalyzer
 * @group my_module
 */
class ArticleAnalyzerTest extends KernelTestBase {

  protected static $modules = [
    'system', 'user', 'node', 'field', 'text', 'filter', 'my_module',
  ];

  protected ArticleAnalyzer $analyzer;

  protected function setUp(): void {
    parent::setUp();
    $this->installEntitySchema('user');
    $this->installEntitySchema('node');
    $this->installSchema('node', ['node_access']);
    $this->installConfig(['system', 'node', 'filter', 'my_module']);

    NodeType::create(['type' => 'article', 'name' => 'Article'])->save();
    $this->analyzer = $this->container->get('my_module.article_analyzer');
  }

  /**
   * @covers ::analyze
   */
  public function testAnalyzePublishedArticle(): void {
    $node = Node::create([
      'type' => 'article',
      'title' => 'Test Article',
      'status' => 1,
    ]);
    $node->save();

    $result = $this->analyzer->analyze($node);

    $this->assertSame('published', $result->getStatus());
    $this->assertGreaterThan(0, $result->getWordCount());
  }

  /**
   * @covers ::analyze
   */
  public function testAnalyzeThrowsOnInvalidBundle(): void {
    $this->expectException(\InvalidArgumentException::class);

    NodeType::create(['type' => 'page', 'name' => 'Page'])->save();
    $node = Node::create(['type' => 'page', 'title' => 'Not article']);
    $node->save();

    $this->analyzer->analyze($node);
  }

}
```

## Pattern: Entity CRUD Test

```php
public function testCreateAndLoadEntity(): void {
  $node = Node::create([
    'type' => 'article',
    'title' => 'My article',
    'status' => 0,
  ]);
  $node->save();

  // Reload from DB to verify real persistence
  $loaded = Node::load($node->id());
  $this->assertNotNull($loaded);
  $this->assertSame('My article', $loaded->getTitle());
  $this->assertFalse((bool) $loaded->isPublished());
}

public function testUpdateEntity(): void {
  $node = Node::create(['type' => 'article', 'title' => 'Original']);
  $node->save();

  $node->setTitle('Updated');
  $node->save();

  $loaded = Node::load($node->id());
  $this->assertSame('Updated', $loaded->getTitle());
}

public function testDeleteEntity(): void {
  $node = Node::create(['type' => 'article', 'title' => 'To delete']);
  $node->save();
  $nid = $node->id();

  $node->delete();
  $this->assertNull(Node::load($nid));
}
```

## Pattern: Access and Permissions Test

```php
use Drupal\user\Entity\User;
use Drupal\user\Entity\Role;

public function testAccessCheck(): void {
  // The first user saved becomes uid 1, which passes every permission check.
  // Burn it so the users under test are ordinary accounts.
  User::create(['name' => 'root', 'status' => 1])->save();

  $user_without_permission = User::create(['name' => 'no_access', 'status' => 1]);
  $user_without_permission->save();

  $role = Role::create([
    'id' => 'my_role',
    'label' => 'My Role',
  ]);
  $role->grantPermission('access my_module reports');
  $role->save();

  $user_with_permission = User::create(['name' => 'with_access', 'status' => 1]);
  $user_with_permission->addRole('my_role');
  $user_with_permission->save();

  $checker = $this->container->get('my_module.access_checker');
  $this->assertFalse($checker->canViewReports($user_without_permission));
  $this->assertTrue($checker->canViewReports($user_with_permission));
}
```

## Pattern: Configuration Test

```php
public function testDefaultConfig(): void {
  $config = $this->config('my_module.settings');
  $this->assertSame(10, $config->get('max_items'));
  $this->assertTrue($config->get('cache_enabled'));
}

public function testConfigChange(): void {
  $config = $this->config('my_module.settings');
  $config->set('max_items', 50)->save();

  $service = $this->container->get('my_module.listing');
  $this->assertSame(50, $service->getMaxItems());
}
```

## Pattern: Event Subscriber Test

```php
public function testEventSubscriber(): void {
  $node = Node::create(['type' => 'article', 'title' => 'Test', 'status' => 1]);
  $node->save();

  $event = new ArticlePublishedEvent($node);
  $dispatcher = $this->container->get('event_dispatcher');
  $dispatcher->dispatch($event, ArticlePublishedEvent::EVENT_NAME);

  $this->assertTrue($event->wasProcessed());
}
```

## Pattern: Auxiliary Test Module

When you need routes, services, or config that only exist for the test:

```yaml
# tests/modules/my_module_test/my_module_test.info.yml
name: 'My Module Test'
type: module
core_version_requirement: ^10 || ^11
package: Testing
dependencies:
  - my_module:my_module
hidden: true
```

In the test:
```php
protected static $modules = ['my_module', 'my_module_test'];
```

## Useful Core Traits

```php
use Drupal\Tests\node\Traits\NodeCreationTrait;
use Drupal\Tests\user\Traits\UserCreationTrait;
use Drupal\Tests\node\Traits\ContentTypeCreationTrait;
use Drupal\Tests\Traits\Core\CronRunTrait;

class MyTest extends KernelTestBase {
  use NodeCreationTrait;
  use UserCreationTrait;
  use ContentTypeCreationTrait;
  use CronRunTrait;
}
```

## Anti-Patterns

1. Do not install unnecessary modules in `$modules`. Each one adds time.
2. Do not use `installEntitySchema()` for config entities. They have no tables.
3. Do not use `enableModules()` in setUp(). Use the `$modules` property.
4. Do not assert on whole-page HTML (blocks, theme regions, forms in a request). That is a Functional test. Rendering ONE render array of your own (`#theme`, `#type`) through `$this->render()` to check its markup is fine — see the pattern below.
5. Do not create unnecessary fixtures. Only what the test needs.
6. Do not forget to reload entities. After modifying, use `Entity::load($id)` to verify persisted state.

## Pattern: Rendering a #theme in a kernel test

`KernelTestBase::render()` needs an active theme, which the fixture does not install:

```php
protected function setUp(): void {
  parent::setUp();
  $this->container->get('theme_installer')->install(['stark']);
  $this->config('system.theme')->set('default', 'stark')->save();
}

$html = (string) $this->render($build);
// Twig autoescapes: JSON or code inside <pre> arrives as &quot;...&quot;.
$this->assertStringContainsString('&quot;type&quot;: &quot;remote&quot;', $html);
```

Without the theme the render throws or returns nothing; without the escaping note the
assertion on `"type": "remote"` fails against correct output.

## Fixture fidelity: create fields with the production settings

A kernel fixture that creates a field with looser settings than `config/sync` lets a
corruption pass green. Seen in practice: a `datetime` field created without
`datetime_type: date` accepted a timestamp and an ISO datetime in the test, while the
real field stores `Y-m-d` and ended up with garbage.

- Read the real `field.storage.*.yml` before writing `FieldStorageConfig::create()` and
  copy its `type` and `settings` (`datetime_type`, `target_type`, `max_length`, ...).
- For dates use `DateTimeItemInterface::DATE_STORAGE_FORMAT` and assert a round trip
  (write `2026-11-05`, read `2026-11-05`), not the value you wrote.
- Permissions: a test user with `bypass node access` hides missing access checks. Use a
  non-admin fixture (uid 1 bypasses everything) for every "forbidden" assertion.

## Running Tests

First pick the config form ONCE per session: `ssh web test -f phpunit.xml && echo "ROOT" || echo "CORE"`

```bash
# Form ROOT (project phpunit.xml exists — it already sets SIMPLETEST_DB):
ssh web ./vendor/bin/phpunit $DDEV_DOCROOT/modules/custom/MODULE/tests/src/Kernel
ssh web ./vendor/bin/phpunit --filter testName $DDEV_DOCROOT/modules/custom/MODULE/tests/src/Kernel

# Form CORE (no project phpunit.xml — pass env vars explicitly):
ssh web env SIMPLETEST_DB=mysql://db:db@db/db SIMPLETEST_BASE_URL=http://localhost \
  ./vendor/bin/phpunit -c $DDEV_DOCROOT/core $DDEV_DOCROOT/modules/custom/MODULE/tests/src/Kernel
```

Never use `-c core` alone and never rely on `--testsuite` — see the **drupal-testing** skill for the full canonical pattern. Do not `export` env vars in the agent container (they would not reach the web container via SSH) — pass them inline with `env` as shown.

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| "Unknown entity type X" | Schema not installed or module missing | Add `$this->installEntitySchema('X')` in setUp() AND the providing module to `$modules` |
| "Base table or view not found: node_access" | Saving a node needs the node_access table | Add `$this->installSchema('node', ['node_access'])` in setUp() (alongside `installEntitySchema('node')`) |
| "Base table or view not found" | Missing schema install | Add the matching `installSchema()` / `installEntitySchema()` call in setUp() |
| "Service not found" | Providing module not enabled | Add the module that defines the service to `$modules` |
| `Class not found` | Stale autoloader or wrong namespace | `ssh web composer dump-autoload`; verify namespace matches directory path |
| "Could not connect to database" | SIMPLETEST_DB not set | Use Form CORE with explicit env vars (above) |
| `$this->render()` returns empty or throws about the theme | No active theme in the fixture | Install `stark` and set `system.theme` default in setUp() (pattern above) |
| A mock set with `$this->container->set()` is silently replaced by the real service (results look like inverted logic) | Saving languages/config/modules rebuilds the container, which drops hand-set services | Swap the service in the auxiliary test module's `ServiceProviderBase::alter()` (`setClass()` + `setArguments([])`); it survives every rebuild |
| "Cannot add field '..._property_data.content_translation_source': table doesn't exist" | `content_translation.manager->setEnabled()` ran before `installEntitySchema()` | `installEntitySchema()` first, then `setEnabled()` and `clearCachedFieldDefinitions()` |
| Menu-link code green in the test, but production links stored as `internal:/alias` are skipped as unrouted | `MenuLinkContent` freezes `base:alias` when the link is unrouted at save time; `Url::fromUri('internal:/alias')` built AFTER the alias exists comes back routed, so the test never hits that branch | Build the `internal:` Url before creating the alias and assert `isRouted()` is FALSE first |
| A post_update hook "never runs" in a module-install test | Core marks existing post_updates as run when the module is installed | Test the behaviour through the mechanism that runs on install (e.g. `interface translation` keys, `hook_install`), not the post_update |

## Before blaming your code

When a kernel test fails during unrelated work, rule out the environment BEFORE debugging logic:

- **Diff-check against HEAD first.** Confirm the failure is yours, not pre-existing: `git show HEAD:path/to/File.php` and compare against the working tree. Pre-existing failures (missing config-schema keys, wrong analyzer weights, environment-specific fixtures) need their own task — do not chase them mid-change.
- **Verify fixture directories exist.** If `setUp()` references a fixtures path (e.g. `tests/fixtures/...`) and the test "detects 0 results", the fixture files were probably never committed. Run `ls` on the path before assuming the code under test is broken.
