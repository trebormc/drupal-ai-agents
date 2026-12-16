---
name: drupal-playwright-test
description: >-
  Generates E2E test files with Playwright for Drupal 10/11. Creates persistent
  TypeScript test files in the repository for visual regression, cross-browser,
  accessibility, E2E flows and read-only smoke suites. This skill writes test code, it
  does not execute it.
  Trigger: "playwright test", "visual regression", "screenshot test",
  "cross-browser test", "accessibility e2e test", "smoke tests", or E2E flows when the
  project does not use Behat.
  Never use for service/entity logic (use drupal-kernel-test).
  Never use for simple form testing (use drupal-functional-test).
  Never use for interactive MCP browser testing (use playwright-testing skill).
allowed-tools: Bash Read Grep Glob
metadata:
  drupal-version: "10.x/11.x"
  environment: "ddev"
---

# Drupal Playwright Test

## What It Is

This skill generates persistent Playwright test files (.spec.ts) that live in the
repository. These are TypeScript files meant to run in CI or on the host machine.

**Not to be confused with the `playwright-testing` skill**, which uses Playwright MCP
tools interactively for ad-hoc browser verification without creating files.

| Skill | Purpose | Creates files | Execution |
|-------|---------|---------------|-----------|
| `drupal-playwright-test` | Persistent E2E tests in the repo | Yes (.spec.ts) | User runs on host |
| `playwright-testing` | Interactive ad-hoc verification | No | MCP tools directly |

## When to Use

- Visual regression (compare screenshots between deploys)
- Cross-browser tests (Chromium + Firefox + WebKit), when a browser difference matters
- Accessibility tests (axe-core)
- E2E flows in projects without Behat
- Read-only smoke tests of a deployed site (see "Pattern: Read-only smoke suite")

## When NOT to Use

- The project already uses Behat for E2E (use Behat for consistency)
- Logic tests (use Kernel test)
- Simple forms without JS (use Functional test)
- Specific AJAX components (use FunctionalJavascript)
- Quick browser check or screenshot (use `playwright-testing` skill)

## Prerequisites

Before generating tests, verify the project has Playwright configured:

```bash
ssh web test -f test/playwright/playwright.config.ts && echo "OK" || echo "NOT FOUND"
```

If not found, inform the user that Playwright needs to be set up on the host first.
Do NOT attempt to install Playwright or DDEV add-ons from within the container.
**Playwright installs and RUNS on the HOST machine**: you generate the test files; the USER runs `npm install` and `npx playwright test` on the host.

## Directory Structure

```
test/playwright/
├── playwright.config.ts
├── tests/
│   ├── auth.setup.ts
│   ├── homepage.spec.ts
│   ├── article.spec.ts
│   └── accessibility.spec.ts
├── fixtures/
│   └── auth.ts
├── .gitignore
└── package.json
```

`.gitignore` (reports and traces can hold private data; `.auth/` holds live sessions):

```
/playwright-report/
/test-results/
/playwright/.auth/
```

## Configuration Reference -- playwright.config.ts

Use HTTP, not HTTPS, in `baseURL` and all navigation: DDEV serves a self-signed certificate, and HTTP sidesteps it on every machine.

When the user needs a config file, generate it with these settings:

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  // Every browser context talks to ONE Drupal database: two workers can edit the same
  // node or user even with separate cookies. Raise workers only for read-only tests or
  // tests that create and delete their own uniquely named data.
  fullyParallel: false,
  workers: 1,
  forbidOnly: !!process.env.CI,
  // A retry hides an unreliable test or a real timing bug: a test that only passes on
  // retry is a finding to report, not a pass.
  retries: 0,
  reporter: [['html', { open: 'never' }], ['list']],
  use: {
    // Tests run on the HOST, where DDEV env vars are not set: set BASE_URL when
    // running (BASE_URL=http://myproject.ddev.site npx playwright test) or replace
    // the fallback with the project's HTTP URL (echo $DDEV_HTTP_URL in the container).
    baseURL: process.env.BASE_URL || 'http://myproject.ddev.site',
    // Not 'on-first-retry': with retries 0 that never records a trace.
    trace: 'retain-on-failure',
    screenshot: 'only-on-failure',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    // Add firefox / webkit only when a browser difference matters: each one multiplies
    // the run time.
  ],
});
```

## Pattern: Authentication with drush uli

Use a fixture that authenticates through a one-time login link (the standard
pattern in this ecosystem). Never hardcode credentials.

```typescript
// fixtures/auth.ts
import { test as base, expect, type Page } from '@playwright/test';
import { execSync } from 'child_process';

// `username` is an existing account name (--name takes a user, not a role).
// Without it, drush uli logs in as user 1.
export async function drupalLogin(page: Page, username?: string): Promise<void> {
  // Runs on the host: go through `ddev drush` (drush itself lives in the web container).
  const uri = process.env.BASE_URL || 'http://myproject.ddev.site';
  const cmd = username
    ? `ddev drush uli --name=${username} --uri=${uri}`
    : `ddev drush uli --uri=${uri}`;
  const loginUrl = execSync(cmd, { encoding: 'utf-8' }).trim()
    .replace('https://', 'http://');
  await page.goto(loginUrl);
  // A one-time login link lands on the account edit form.
  await expect(page).toHaveURL(/\/user\/\d+\/edit/);
}

export const test = base.extend({
  authenticatedPage: async ({ page }, use) => {
    await drupalLogin(page);
    await use(page);
  },
});

export { expect };
```

**Note**: `drush uli` generates a one-time login link. No passwords in test code.

### Sign in once per role (faster suites)

A `drush uli` per test is slow. A setup project signs each role in once and saves the
session; tests reuse it with `storageState`. Only for tests that do not log out, change
their own account or depend on per-session server state: those keep the fixture above.

```typescript
// tests/auth.setup.ts
import { test as setup } from '@playwright/test';
import { drupalLogin } from '../fixtures/auth';

// Existing accounts, one per role the suite needs.
for (const [role, username] of [['editor', 'qa_editor']] as const) {
  setup(`sign in as ${role}`, async ({ page }) => {
    await drupalLogin(page, username);
    await page.context().storageState({ path: `playwright/.auth/${role}.json` });
  });
}
```

```typescript
// playwright.config.ts, projects:
{ name: 'setup', testMatch: /auth\.setup\.ts/ },
{ name: 'chromium', use: { ...devices['Desktop Chrome'] }, dependencies: ['setup'] },

// In a spec that runs as the editor:
test.use({ storageState: 'playwright/.auth/editor.json' });
```

## Pattern: E2E Flow with owned test data

A test that writes owns its data: a name unique to the run, and a cleanup in the fixture
teardown, which runs even when the test fails. Without it a failed run leaves content that
makes the next run fail or pass for the wrong reason.

```typescript
// fixtures/content.ts
import { execSync } from 'child_process';
import { test as base, expect } from './auth';

export const test = base.extend<{ createdNodes: number[] }>({
  createdNodes: async ({}, use) => {
    const nids: number[] = [];
    await use(nids);
    // Teardown: runs after the test, passed or failed. `entity:delete node` WITHOUT ids
    // deletes EVERY node: only ever call it with a non-empty list of real ids.
    const ids = nids.filter((n) => Number.isInteger(n) && n > 0);
    if (ids.length) execSync(`ddev drush entity:delete node ${ids.join(',')}`);
  },
});

export { expect };
```

```typescript
import { test, expect } from '../fixtures/content';

test.describe('Article creation', () => {
  test('editor creates and publishes article', async ({ authenticatedPage: page, createdNodes }) => {
    const title = `E2E article ${Date.now()}`;
    await page.goto('/node/add/article');
    await page.getByLabel('Title', { exact: true }).fill(title);
    await page.getByLabel('Published').check();
    await page.getByRole('button', { name: 'Save' }).click();

    await expect(page.getByRole('heading', { name: title, exact: true })).toBeVisible();
    const nid = page.url().match(/\/node\/(\d+)/)?.[1];
    expect(nid, 'node id in the URL after saving').toBeTruthy();
    createdNodes.push(Number(nid));
  });

  test('anonymous cannot create articles', async ({ page }) => {
    // Core answers 403 here; it only redirects to /user/login when a module
    // such as r4032login is installed. Assert what THIS site does.
    const response = await page.goto('/node/add/article');
    expect(response?.status()).toBe(403);
  });
});
```

The node URL is `/node/N` only without a path alias; with pathauto, read the id from the
edit link or the status message instead.

## Pattern: Read-only smoke suite

A suite that can run after any deploy, production included, because it writes nothing.
Tag its tests `@smoke` and keep them to these rules:

- Nothing that creates, edits or deletes users, content or config. No form submissions
  that save.
- Existing accounts only, signed in as above (one per role the site has); anonymous first,
  since most visitors are anonymous.
- No hard-coded content paths: find sample pages by navigation from the home page (one or
  two levels, one or two pages per page type) so the suite works on every environment's
  content.
- Structure and status checks: the page answers 200, the main heading, menus and
  conditional fields are there, no PHP error text. Screenshots belong to visual
  regression, not here.
- A browser only where the check needs JavaScript; a request (`request.get`) is enough for
  status codes and headers, and much faster.

```typescript
import { test, expect } from '@playwright/test';

test('@smoke home page and main menu', async ({ page }) => {
  const response = await page.goto('/');
  expect(response?.status()).toBe(200);
  await expect(page.getByRole('navigation').first()).toBeVisible();
  await expect(page.locator('body')).not.toContainText(/Fatal error|Warning:|Exception/);
});

test('@smoke sitemap answers', async ({ request }) => {
  expect((await request.get('/sitemap.xml')).status()).toBe(200);
});
```

Run it alone with `npx playwright test --grep @smoke`. On an environment that is not the
local DDEV site, the project decides how `drush uli` reaches it (a drush alias or SSH); do
not assume local `ddev drush`.

## Pattern: Visual Regression

```typescript
import { test, expect } from '@playwright/test';

test.describe('Visual regression', () => {
  test('homepage', async ({ page }) => {
    await page.goto('/');
    await page.waitForLoadState('networkidle');
    await expect(page).toHaveScreenshot('homepage.png', {
      maxDiffPixelRatio: 0.01,
      fullPage: true,
    });
  });

  test('article page', async ({ page }) => {
    await page.goto('/node/1');
    await page.waitForLoadState('networkidle');
    const content = page.locator('.node--type-article');
    await expect(content).toHaveScreenshot('article.png');
  });

  test('mobile header', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 812 });
    await page.goto('/');
    await page.waitForLoadState('networkidle');
    await expect(page.locator('header')).toHaveScreenshot('header-mobile.png');
  });
});
```

Baseline update command (for user reference): `npx playwright test --update-snapshots`.
Accepting a new baseline can accept a regression: review the image diff before updating.

## Pattern: Accessibility with axe-core

```typescript
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('homepage accessibility', async ({ page }) => {
  await page.goto('/');
  const results = await new AxeBuilder({ page })
    .withTags(['wcag2a', 'wcag2aa'])
    .analyze();
  expect(results.violations).toEqual([]);
});
```

Requires `@axe-core/playwright` as a dev dependency in `test/playwright/`. Scan the states
that matter too (an open dialog, a form showing validation errors), not only the page as
it loads.

## Pattern: AJAX (Native Auto-Waiting)

```typescript
import { test, expect } from '../fixtures/auth';

test('dependent select updates options', async ({ authenticatedPage: page }) => {
  await page.goto('/node/add/article');
  await page.getByLabel('Country').selectOption('ES');

  // Playwright waits automatically -- no waitForAjax needed
  const citySelect = page.getByLabel('City');
  await expect(citySelect).toBeVisible();
  await expect(citySelect).toContainText('Madrid');
});
```

## Anti-Patterns

1. **No `page.waitForTimeout()`**. Playwright has auto-waiting built in.
2. **No fragile CSS selectors**. Prefer `getByRole()`, `getByLabel()`, `getByText()`.
3. **No hardcoded credentials**. Use `drush uli` via the auth fixture.
4. **No business logic testing**. Playwright is for user flows, not service logic.
5. **No HTTPS URLs**. Always HTTP in DDEV environments.
6. **No forgotten baselines**. Commit screenshot baselines to the repo.
7. **No parallel writers on one database.** `fullyParallel` and several workers only for
   read-only tests or tests with owned, uniquely named data.
8. **No retries as a fix.** A test that passes only on retry is reported as flaky.
9. **No green by weakening.** Fixing a failing test never means loosening its assertion,
   changing the expected status, or `test.skip()`; see the **drupal-testing** rule.

## Running Tests (User Reference)

These commands run on the host machine, not from within the AI container:

```bash
# All tests
cd test/playwright && npx playwright test

# Single file
cd test/playwright && npx playwright test tests/homepage.spec.ts

# Read-only smoke suite
cd test/playwright && npx playwright test --grep @smoke

# Update visual baselines
cd test/playwright && npx playwright test --update-snapshots

# Inspect a failure: the trace of each failed test is under test-results/
cd test/playwright && npx playwright show-trace test-results/<test>/trace.zip
```

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `ERR_CERT_*` / certificate errors | HTTPS URL used | baseURL and all navigation must be `http://` |
| Connection refused | Wrong project name in baseURL | Use the real site name (`echo $DDEV_SITENAME` → `http://<name>.ddev.site`) |
| Auth fixture fails | `drush uli` returned HTTPS URL | The fixture must replace `https://` with `http://` before `page.goto()` |
| `npx: command not found` inside container | Tests run on the HOST | Ask the user to run them on the host machine |
| A test passes alone and fails in the suite, or fails at random | Tests share the Drupal database: one changed what another reads, or left data behind | `workers: 1`, unique names, cleanup in fixture teardown |
| No trace for a failed test | `trace: 'on-first-retry'` with `retries: 0` | `trace: 'retain-on-failure'` |
