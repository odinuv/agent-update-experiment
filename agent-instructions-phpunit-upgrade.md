# Agent Instructions: PHPUnit Upgrade

## Input Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| `WORK_DIR` | `/home/user/repos/my-service` | Absolute path to the component root |
| `BUILD_COMMAND` | `docker compose run --rm dev composer phpunit` | Exact command to run the test suite |
| `SKELETON_PATH` | `/home/user/repos/reference-skeleton` | Path to a local skeleton checkout |

> All file reads and writes happen inside `WORK_DIR` unless stated otherwise.
>
> **IMPORTANT**: When calling `read_file` or `write_file`, always pass **relative paths** (e.g. `composer.json`, `phpunit.xml.dist`) — never pass the full absolute path. The tools automatically resolve paths relative to `WORK_DIR`.
>
> When reading files from the skeleton, use the full path `SKELETON_PATH/<relative-path>` explicitly.

---

## Prerequisites and Hard Stop

Run these checks **before touching any file**. If any check fails, stop immediately and emit `PREREQUISITE_FAILED:` with a human-readable explanation. Make no file changes.

### P1 — composer.json is present and contains phpunit/phpunit

Read `composer.json`. Parse the JSON.

- if the key `require-dev.phpunit/phpunit` does not exist → `PREREQUISITE_FAILED: phpunit/phpunit is not listed in require-dev in composer.json. This task only upgrades existing PHPUnit installs.`

### P2 — PHP version is readable

Read `composer.json`. Locate the `require.php` field.

- if the field is absent → `PREREQUISITE_FAILED: Could not determine PHP version constraint from composer.json require.php. Cannot determine target PHPUnit major version.`

Parse the **minimum** PHP version from the constraint (e.g. `^8.2` → `8.2`, `>=8.1` → `8.1`). Call this `PHP_MIN`.

Map `PHP_MIN` to the allowed PHPUnit **maximum major** using this exact table:

| PHP_MIN starts with | Max PHPUnit major | Target constraint |
|---------------------|-------------------|-------------------|
| `8.1` | 10 | `^10.5` |
| `8.2` | 11 | `^11.5` |
| `8.3` | 12 | `^12.3` |
| `8.4` or higher | 13 | `^13.0` |

> This mapping reflects the version combinations this experiment was tested against. It is not an official PHPUnit support matrix.

Store this as `TARGET_CONSTRAINT` and `TARGET_MAJOR` (the integer, e.g. `11`). Use it in all subsequent steps.

### P3 — Tests pass before any change

Run the test suite **exactly once** using `BUILD_COMMAND`:

```bash
<BUILD_COMMAND> 2>&1
```

- if exit code is **0** → proceed
- if exit code is **non-zero** → stop immediately:

```
PREREQUISITE_FAILED: Tests fail before any changes are made. The test suite must be green before upgrading PHPUnit.

Raw command output:
<paste full output here>
```

---

## Step 1 — Update composer.json

Read `composer.json`. Apply **only** the following changes, leaving everything else untouched.

### 1a. Update phpunit/phpunit constraint

In `require-dev`, change the value of `phpunit/phpunit` to `TARGET_CONSTRAINT`.

Before (example):
```json
"phpunit/phpunit": "^9.6"
```

After (example when TARGET_CONSTRAINT is `^11.5`):
```json
"phpunit/phpunit": "^11.5"
```

### 1b. Remove sempro/phpunit-pretty-print if present

In `require-dev`, if the key `sempro/phpunit-pretty-print` exists, **remove that entire key-value line**.

### 1c. Update brianium/paratest if present

In `require-dev`, if the key `brianium/paratest` exists, update its constraint to the compatible version for `TARGET_MAJOR` using this exact table:

| TARGET_MAJOR | paratest constraint |
|--------------|-------------------|
| 10 | `^7.3` |
| 11 | `^7.4` |
| 12 | `^7.6` |
| 13 | `^8.0` |

### 1d. What to preserve

Preserve the entire structure and all other fields of `composer.json` exactly as they are: key ordering, whitespace style, trailing newline, all other `require`, `require-dev`, `scripts`, `config`, `extra` entries.

Write the updated file back to `composer.json`.

---

## Step 2 — Run composer update

Run the following command from inside `WORK_DIR`.

**If brianium/paratest was NOT present:**
```bash
composer update phpunit/phpunit --with "phpunit/phpunit:TARGET_CONSTRAINT" --with-dependencies 2>&1
```

**If brianium/paratest WAS present** (use the new constraint from step 1c, e.g. `^7.4`):
```bash
composer update phpunit/phpunit brianium/paratest --with "phpunit/phpunit:TARGET_CONSTRAINT" --with "brianium/paratest:PARATEST_CONSTRAINT" --with-dependencies 2>&1
```

- if exit code is **0** → continue to Step 3
- if exit code is **non-zero**:

```
COMPOSER_UPDATE_FAILED: composer update failed.

Raw composer output:
<paste full output here>
```

Do **not** attempt any automatic fix. Stop and report.

---

## Step 3 — Update phpunit.xml.dist (or phpunit.xml)

### 3a. Detect which file to edit

Check if `phpunit.xml` exists. If yes, use `phpunit.xml` as `PHPUNIT_XML_FILE`. Otherwise use `phpunit.xml.dist`.

If neither file exists → skip this entire step (Step 3).

### 3b. Read skeleton phpunit.xml.dist

Read `SKELETON_PATH/phpunit.xml.dist`.

Find the value of `xsi:noNamespaceSchemaLocation` in the skeleton file. It will contain a version number, e.g.:
```
https://schema.phpunit.de/12.0/phpunit.xsd
```

Extract the major version number from this URL. Call it `SKELETON_PHPUNIT_MAJOR` (e.g. `12`).

### 3c. Decide whether to update from skeleton

If `SKELETON_PHPUNIT_MAJOR` equals `TARGET_MAJOR` → proceed to step 3d (full skeleton-based update).

If `SKELETON_PHPUNIT_MAJOR` does **not** equal `TARGET_MAJOR` → go to step 3e (attribute-only update). Do **not** use the skeleton content as a base.

### 3d. Full skeleton-based update (when versions match)

Read the application's `PHPUNIT_XML_FILE`. Identify whether `brianium/paratest` is configured in it (i.e. whether a `<extensions>` block referencing `ParaTest` or `Brianium` exists). Save a boolean `HAS_PARATEST`.

Take the **full content** of `SKELETON_PATH/phpunit.xml.dist` as the new base.

Apply these modifications to the skeleton content before writing:

1. Set `<server name="SYMFONY_PHPUNIT_VERSION" value="TARGET_MAJOR"/>` if this element exists.
2. Remove `printerClass` attribute from the `<phpunit>` element if present (shouldn't be in skeleton, but guard for it).
3. Re-add paratest `<extensions>` block if `HAS_PARATEST` is true — copy it from the original application file verbatim, placed before `</phpunit>`.

Write the result to `PHPUNIT_XML_FILE`.

### 3e. Attribute-only update (when skeleton version does not match)

Read `PHPUNIT_XML_FILE`. Apply only these targeted changes:

1. Update `xsi:noNamespaceSchemaLocation` to `https://schema.phpunit.de/TARGET_MAJOR.0/phpunit.xsd`
2. Update the version number in the XML comment on line 1 if it references a phpunit docs URL — change only the version number to `TARGET_MAJOR.0`
3. Update `<server name="SYMFONY_PHPUNIT_VERSION" value="..."/>` to `TARGET_MAJOR` if present
4. Remove `printerClass="..."` attribute from the `<phpunit>` element if present
5. Remove any `<listener>` block whose class contains `Sempro` or `PHPUnitPrettyPrinter`
6. Remove any `<extension>` block whose class contains `Sempro` or `PHPUnitPrettyPrinter`
7. If `TARGET_MAJOR >= 10` and a `<coverage ...>` element exists as a direct child of `<phpunit>` — replace it with a `<source>` block: move the `<include>` and `<exclude>` children into `<source>` unchanged; remove the `<coverage>` wrapper and coverage-specific attributes such as `processUncoveredFiles`.

Preserve everything else exactly: whitespace, comments, testsuites, php server entries, paratest configuration.

Write the modified content back to `PHPUNIT_XML_FILE`.

---

## Step 4 — Update bin/phpunit if present

Read `bin/phpunit`.

If the file does **not** exist → skip this step.

If `TARGET_MAJOR >= 10` and the file contains `PHPUnit\TextUI\Command::main()`, replace the inner `if` block:

Before:
```php
if (is_file(dirname(__DIR__).'/vendor/phpunit/phpunit/phpunit')) {
    define('PHPUNIT_COMPOSER_INSTALL', dirname(__DIR__).'/vendor/autoload.php');
    require PHPUNIT_COMPOSER_INSTALL;
    PHPUnit\TextUI\Command::main();
```

After:
```php
if (is_file(dirname(__DIR__).'/vendor/phpunit/phpunit/phpunit')) {
    require dirname(__DIR__).'/vendor/phpunit/phpunit/phpunit';
```

Preserve all other lines exactly. If the file already uses the `require dirname(...)` form → no change needed.

---

## Step 5 — Migrate test source files

Scan all `.php` files under `tests/` recursively. For each file, apply **all** applicable transformations from the sub-steps below. Preserve all other content exactly — indentation, blank lines, comments unrelated to the patterns.

Do **not** modify files under `src/` or any other directory outside `tests/`.

If a transformation is ambiguous or would produce a syntax error, skip that specific occurrence and emit a `WARNING:` note at the end of this step. Do not stop the overall task.

---

### 5a. Convert @dataProvider annotations to #[DataProvider] attributes (TARGET_MAJOR >= 10)

For every `/** @dataProvider <name> */` docblock immediately before a test method:

1. Remove the entire comment block (the `/**`, ` * @dataProvider ...`, and ` */` lines).
2. Add `#[DataProvider('<name>')]` on the line immediately before the `public function` declaration.
3. Add `use PHPUnit\Framework\Attributes\DataProvider;` to the file's use block if not already present.

If the docblock also contains other annotations (e.g. `@param`), keep those lines as a separate docblock and remove only the `@dataProvider` line.

Before:
```php
/**
 * @dataProvider validDataProvider
 */
public function testSomething(...): void
```

After:
```php
#[DataProvider('validDataProvider')]
public function testSomething(...): void
```

---

### 5b. Make data provider methods static (TARGET_MAJOR >= 10)

PHPUnit 10+ requires data provider methods to be `static`. For every non-static `public function` whose name appears in a `#[DataProvider('...')]` attribute or `@dataProvider` annotation anywhere in any `.php` file under `tests/`, add the `static` modifier:

```php
public function myProvider(): iterable   →   public static function myProvider(): iterable
```

If already `static` → no change.

---

### 5c. Convert @dataProvider referencing an external class (TARGET_MAJOR >= 10)

For every `@dataProvider \Full\ClassName::methodName` annotation (fully-qualified class in the docblock):

1. Remove the annotation line from the docblock.
2. Add `#[DataProviderExternal(ClassName::class, 'methodName')]` before the method.
3. Add `use PHPUnit\Framework\Attributes\DataProviderExternal;` to the use block if not present.
4. Add `use Full\ClassName;` import if not already present.

---

### 5d. Make private/protected helpers static when called from a static provider (TARGET_MAJOR >= 10)

If a `private function` or `protected function` in a test class is called directly from a `static` data provider method (identified in step 5b), add `static` to that helper. Apply recursively: if the now-static helper calls another non-static method in the same class, make that one static too.

Only apply to methods that are *directly called* from a static context in the same class. Do not blindly make all private methods static.

---

### 5e. Replace removed invocation-matcher method (TARGET_MAJOR >= 10)

Replace all occurrences in test files:

```php
$anyVariable->getInvocationCount()
```
→
```php
$anyVariable->numberOfInvocations()
```

---

### 5f. Replace removed TestCase instance method getName() (TARGET_MAJOR >= 10)

Inside test classes, replace:

```php
$this->getName()
```
→
```php
$this->name()
```

---

### 5g. Replace onConsecutiveCalls / onConsecutiveCallsArguments (TARGET_MAJOR >= 10)

`$this->onConsecutiveCalls(...)` was removed. Replace it with `$this->willReturnOnConsecutiveCalls(...)` chained directly on the mock expectation, **or** replace the entire `->will($this->onConsecutiveCalls(...))` call with `->willReturnOnConsecutiveCalls(...)`.

**Pattern A** — `->will($this->onConsecutiveCalls(v1, v2, ...))`:

Before:
```php
$mock->method('foo')->will($this->onConsecutiveCalls($val1, $val2, $val3));
```

After:
```php
$mock->method('foo')->willReturnOnConsecutiveCalls($val1, $val2, $val3);
```

**Pattern B** — standalone assignment of `$this->onConsecutiveCalls`:

If `$this->onConsecutiveCalls(...)` appears as a standalone expression assigned to a variable or passed to another method, replace the call with `$this->willReturnOnConsecutiveCalls(...)` — but only when inside a method-chain context where the replacement is unambiguous. If the context is unclear, skip and emit a `WARNING:`.

---

### 5h. Fix mock builder method call context: $this->once() → self::once() (TARGET_MAJOR >= 10)

PHPUnit 10+ deprecates calling mock-builder constraint methods as instance methods. Replace `$this->` with `self::` for the following methods when they appear as arguments to `->expects(...)`, `->with(...)`, `->willReturn*(...)`, or other mock-builder chain methods:

| Replace | With |
|---------|------|
| `$this->once()` | `self::once()` |
| `$this->never()` | `self::never()` |
| `$this->any()` | `self::any()` |
| `$this->atLeastOnce()` | `self::atLeastOnce()` |
| `$this->atMost(n)` | `self::atMost(n)` |
| `$this->exactly(n)` | `self::exactly(n)` |
| `$this->equalTo(v)` | `self::equalTo(v)` |
| `$this->returnValue(v)` | `self::returnValue(v)` |
| `$this->returnArgument(n)` | `self::returnArgument(n)` |
| `$this->returnSelf()` | `self::returnSelf()` |
| `$this->returnCallback(fn)` | `self::returnCallback(fn)` |
| `$this->throwException(e)` | `self::throwException(e)` |
| `$this->anything()` | `self::anything()` |
| `$this->isNull()` | `self::isNull()` |
| `$this->isTrue()` | `self::isTrue()` |
| `$this->isFalse()` | `self::isFalse()` |
| `$this->callback(fn)` | `self::callback(fn)` |
| `$this->identicalTo(v)` | `self::identicalTo(v)` |
| `$this->stringContains(s)` | `self::stringContains(s)` |
| `$this->arrayHasKey(k)` | `self::arrayHasKey(k)` |
| `$this->containsOnly(t)` | `self::containsOnly(t)` |
| `$this->logicalAnd(...)` | `self::logicalAnd(...)` |
| `$this->logicalOr(...)` | `self::logicalOr(...)` |
| `$this->logicalNot(c)` | `self::logicalNot(c)` |

**Decision rule:** only replace `$this->X()` calls where `X` is one of the methods listed in the table above AND the call is clearly within a mock builder chain (i.e. it appears as an argument to `->expects(...)`, `->with(...)`, `->will(...)`, `->willReturn*(...)`, or as a standalone argument to one of the `assertXxx` methods). Do **not** replace `$this->` calls that happen to share a name with a test method defined in the same class.

---

### 5i. Fix assertion method call context: $this->assertXxx → self::assertXxx (TARGET_MAJOR >= 10)

PHPUnit 10+ issues deprecation warnings for `$this->assert*` calls. Replace `$this->` with `self::` for assertion methods. The complete list of assertion methods is long; apply this rule to any method matching the pattern `$this->assert[A-Z]...()` where the method name starts with `assert` followed by an uppercase letter.

Examples:
```php
$this->assertEquals(...)     →  self::assertEquals(...)
$this->assertSame(...)       →  self::assertSame(...)
$this->assertNull(...)       →  self::assertNull(...)
$this->assertCount(...)      →  self::assertCount(...)
$this->assertArrayHasKey(...)→  self::assertArrayHasKey(...)
$this->assertStringContainsString(...) → self::assertStringContainsString(...)
```

Also replace these lifecycle/control methods when called as `$this->`:
```php
$this->fail(...)               →  self::fail(...)
$this->markTestSkipped(...)    →  self::markTestSkipped(...)
$this->markTestIncomplete(...) →  self::markTestIncomplete(...)
```

**Decision rule:** only replace `$this->assertXxx(...)` or `$this->fail(...)`/`$this->markTest*(...)` calls where the method being called is a PHPUnit-inherited assertion (i.e. not a method defined in the same test class with the same name). If in doubt, check: if the class defines its own method with that name → do **not** replace. Otherwise → replace.

Do **not** replace `$this->expect*(...)` calls (e.g. `$this->expectException(...)`) — those are intentionally instance methods in PHPUnit and should remain as `$this->`.

---

### 5j. Replace deprecated/removed assertion methods (TARGET_MAJOR >= 10)

Replace these specific removed or renamed assertion method calls:

| Old call | New call |
|----------|----------|
| `assertContains($str, $str2)` where both args are strings | `assertStringContainsString($str, $str2)` |
| `assertNotContains($str, $str2)` where both args are strings | `assertStringNotContainsString($str, $str2)` |
| `assertRegExp($pattern, $str)` | `assertMatchesRegularExpression($pattern, $str)` |
| `assertNotRegExp($pattern, $str)` | `assertDoesNotMatchRegularExpression($pattern, $str)` |
| `expectExceptionMessageRegExp($pattern)` | `expectExceptionMessageMatches($pattern)` |
| `assertArraySubset($sub, $arr)` | *(no direct replacement — flag with `WARNING:` for manual review)* |

**Decision rule for assertContains:** if the first argument is a string literal or a variable whose name suggests a string (e.g. `$message`, `$str`, `$text`, `$html`), and the second argument is also a string — apply the replacement. If either argument is clearly an array or iterable, do **not** replace.

---

### 5k. What NOT to change in test files

- Do not rename test methods or data provider methods.
- Do not change test logic, fixture setup, or assertion values.
- Do not modify files outside `tests/`.
- Do not replace `$this->expect*()` calls (`expectException`, `expectExceptionMessage`, `expectExceptionCode`, `expectExceptionMessageMatches`) — these remain as `$this->` in PHPUnit 10+.
- Do not replace `$this->createMock()`, `$this->getMockBuilder()`, `$this->getMockForAbstractClass()` — these are intentionally instance methods and must remain as `$this->`.

---

## Step 6 — Run tests after the update

Run the test suite using `BUILD_COMMAND`:

```bash
<BUILD_COMMAND> 2>&1
```

- if exit code is **0** → proceed to Step 7 (Final Report)
- if exit code is **non-zero**:

```
PHPUNIT_UPGRADE_TESTS_FAILED: Tests fail after PHPUnit upgrade. Manual intervention required.

Raw command output:
<paste full output here>
```

Stop and report. Do not attempt further automatic fixes.

---

## Step 7 — Final Success Report

```
SUCCESS: PHPUnit upgrade complete.
Files changed: composer.json, composer.lock, <PHPUNIT_XML_FILE>[, bin/phpunit][, tests/path/to/File.php ...]
composer update: OK
Build validation: OK
```

List every file that was actually modified. Omit `bin/phpunit` if it was not changed. List each modified test file by its relative path under `WORK_DIR`.

Also list any `WARNING:` items emitted during Step 5 (skipped ambiguous transformations).

---

## Constraints — things you must never do

- Do not make any changes if a prerequisite check fails — report and stop immediately.
- Do not run `composer update` without arguments (always pass the specific package name(s)).
- Do not run `composer update --with-all-dependencies` (use `--with-dependencies` only).
- Do not upgrade any package other than `phpunit/phpunit`, `brianium/paratest` (if present), and their transitive dependencies resolved by `--with-dependencies`.
- Do not modify files under `src/`.
- Do not modify `.github/` workflows, CI configs, or any non-PHP files other than `composer.json`, `phpunit.xml.dist`, `phpunit.xml`, and `bin/phpunit`.
- Do not replace `PHPUNIT_XML_FILE` from skeleton if `SKELETON_PHPUNIT_MAJOR` does not equal `TARGET_MAJOR`.
- Do not remove `sempro/phpunit-pretty-print` from `composer.json` without also removing its references from `PHPUNIT_XML_FILE`, and vice versa.
- Do not guess the paratest constraint — use only the exact table in Step 1c.
- Do not guess the target PHPUnit constraint — use only the exact table in Prerequisite P2.
- Do not rename, add, or remove test methods — only apply the mechanical transformations listed in Step 5.
- Do not replace `$this->createMock()`, `$this->getMockBuilder()`, `$this->expect*()` — these must remain as instance method calls.
- Do not apply Step 5 transformations to files outside `tests/`.
