# Agent Instructions: Doctrine Packages Upgrade

## Input Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| `WORK_DIR` | `/app/my-service` | Absolute path to the component root (the directory containing `composer.json`) |
| `BUILD_COMMAND` | `docker compose run --rm dev composer ci` | Exact command to validate the result after all changes |
| `TARGET_DOCTRINE_CONSTRAINT` | `^3.0` | Starting semver constraint to attempt for all `doctrine/*` packages. Default: `^3.0`. Fall back to `^2.0` if install fails |

> All file reads and writes happen inside `WORK_DIR` unless stated otherwise.
>
> **IMPORTANT**: When calling `read_file` or `write_file`, always pass **relative paths** (e.g. `composer.json`) — never pass the full absolute path. The tools automatically resolve paths relative to `WORK_DIR`.

---

## Prerequisites and Hard Stop

Check every condition below **before touching any file**. If any condition fails, stop immediately and emit a `PREREQUISITE_FAILED:` token. Do not make any file changes.

### P1 — `composer.json` is present

Read `composer.json`. If the file does not exist:

```
PREREQUISITE_FAILED: composer.json not found in WORK_DIR. Cannot proceed.
```

### P2 — At least one `doctrine/*` package is declared

Inspect the `require` section of `composer.json`. If **no** package whose name starts with `doctrine/` is found:

```
PREREQUISITE_FAILED: No doctrine/* packages found in composer.json require. Nothing to upgrade.
```

### P3 — `composer.lock` is present

Read `composer.lock`. If the file does not exist:

```
PREREQUISITE_FAILED: composer.lock not found. Run composer install first to generate a lock file before upgrading.
```

---

## Step 1 — Inventory current Doctrine packages

### 1a. Read `composer.json` and record all `doctrine/*` packages

Read `composer.json`. Build the following list:

- **`DOCTRINE_PROD`**: all keys in `require` whose name starts with `doctrine/`, along with their current constraint string.

Store this list in memory. You will use it in Step 2.

Example of what to collect (your actual list will differ):

```
DOCTRINE_PROD:
  doctrine/orm => ^2.14
  doctrine/dbal => ^3.6
```

### 1b. Read `composer.lock` and record currently installed versions

For each package in `DOCTRINE_PROD`, find its entry in `composer.lock` → `packages` array and record the currently installed `version` field.

Store these as **`INSTALLED_VERSIONS`** in memory. Example:

```
INSTALLED_VERSIONS:
  doctrine/orm => 2.17.1
  doctrine/dbal => 3.8.2
```

---

## Step 2 — Attempt Doctrine upgrade with `TARGET_DOCTRINE_CONSTRAINT`

### 2a. Build the `composer require` command

Using `DOCTRINE_PROD` from Step 1a, construct a single `composer require` command that updates all Doctrine packages at once:

```bash
composer require \
  doctrine/orm:"TARGET_DOCTRINE_CONSTRAINT" \
  doctrine/dbal:"TARGET_DOCTRINE_CONSTRAINT" \
  [... all other DOCTRINE_PROD packages with same constraint ...] \
  --no-interaction --with-all-dependencies 2>&1
```

Rules:
- Replace `TARGET_DOCTRINE_CONSTRAINT` with the actual parameter value (e.g. `^3.0`).
- Use `--with-all-dependencies` so Composer can widen constraints of other packages that block the upgrade.
- Do **not** run bare `composer update` without arguments.

### 2b. Run the upgrade command

Run the command built in 2a.

**On success** (exit code 0): record `UPGRADE_RESULT=OK`. Continue to Step 4.

**On failure** (exit code non-zero): go to Step 3 (version fallback).

---

## Step 3 — Version fallback on conflict

This step is entered only if Step 2b failed.

### 3a. Determine fallback constraint

Use the table below to select the next lower constraint:

| Attempted constraint | Fallback constraint |
|----------------------|---------------------|
| `^4.0` | `^3.0` |
| `^3.0` | `^2.0` |
| `^2.0` | _(no further fallback — stop)_ |

If the attempted constraint is `^2.0` and install failed, there is no further fallback. Emit:

```
COMPOSER_UPDATE_FAILED: All doctrine/* constraint levels exhausted. Could not find an installable combination.

Raw composer output:
<paste the complete output from the failed run_command result here>
```

Stop immediately. Do not modify any files.

### 3b. Retry with fallback constraint

Set `TARGET_DOCTRINE_CONSTRAINT` to the fallback value from 3a. Re-run the command from Step 2a with the new constraint.

**On success** (exit code 0): record `UPGRADE_RESULT=OK`. Proceed to Step 4.

**On failure** (exit code non-zero): repeat Step 3a/3b one more level down. If no further fallback exists, emit `COMPOSER_UPDATE_FAILED` as above and stop.

---

## Step 4 — Inspect what changed and identify required source fixes

### 4a. Read updated `composer.lock` and determine new Doctrine versions

For each package in `DOCTRINE_PROD`, find the new `version` in the updated `composer.lock`. Compare against `INSTALLED_VERSIONS` from Step 1b.

Produce a list **`VERSION_DELTAS`**:

```
VERSION_DELTAS:
  doctrine/orm: 2.17.1 → 3.2.0   (MAJOR bump)
  doctrine/dbal: 3.8.2 → 3.9.1   (minor bump)
```

A **MAJOR bump** means the leading digit of the new version is greater than the leading digit of the old version.

### 4b. Check for known DBAL 3→4 BC breaks (if applicable)

If `doctrine/dbal` had a MAJOR bump **and** the new major version is `4`:

Read all PHP files under `src/` recursively. For each file, check for the following patterns and apply the stated replacement:

| Deprecated pattern | Replacement |
|---|---|
| `->fetchAll(` on a DBAL `Result` object | Replace with `->fetchAllAssociative(` |
| `->fetchArray(` on a DBAL `Result` object | Replace with `->fetchNumeric(` |
| `$connection->exec(` | Replace with `$connection->executeStatement(` |
| `AbstractPlatform::getXxxTypeDeclarationSQL` removed method calls | Do **not** auto-fix; add filename to `REVIEW_NEEDED` list |

For each file where a replacement is made, record the filename in **`SOURCE_FIXES`**.

If `doctrine/dbal` did not have a MAJOR bump to 4, skip this sub-step entirely.

### 4c. Check for known ORM 2→3 BC breaks (if applicable)

If `doctrine/orm` had a MAJOR bump **and** the new major version is `3`:

Read all PHP files under `src/` recursively. For each file, check for the following patterns:

| Deprecated pattern | Action |
|---|---|
| `$em->merge(` | Do **not** auto-fix; add filename to `REVIEW_NEEDED` list with note: "`merge()` removed in ORM 3" |
| `$em->clear($entityClass)` with a class name argument | Replace with `$em->clear()` (remove the argument); ORM 3 only supports full clear |
| Files containing `@ORM\Entity`, `@ORM\Column`, or other `@ORM\` annotation blocks in doc-comments | Convert all `@ORM\*` annotations in the file to PHP 8 `#[ORM\*]` attributes — see annotation conversion rules in Step 4e |

For each file where a replacement is made, record the filename in **`SOURCE_FIXES`**.

If `doctrine/orm` did not have a MAJOR bump to 3, skip this sub-step entirely.

### 4d. Check for ORM 3→4 BC breaks (if applicable)

If `doctrine/orm` had a MAJOR bump **and** the new major version is `4`:

Read all PHP files under `src/` recursively. For each file, check for the following patterns:

| Pattern | Action |
|---|---|
| Any `@ORM\*` annotation (doc-comment style, not PHP 8 `#[ORM\*]` attribute) | Convert all `@ORM\*` annotations in the file to PHP 8 `#[ORM\*]` attributes — see annotation conversion rules in Step 4e |
| `$em->getRepository(SomeEntity::class)` where `SomeEntity` has no `#[Entity(repositoryClass: ...)]` attribute | Add filename to `REVIEW_NEEDED` list with note: "Verify repository wiring for ORM 4" |

If `doctrine/orm` did not have a MAJOR bump to 4, skip this sub-step entirely.

---

### 4e. Annotation to PHP 8 attribute conversion rules

Apply these rules to every file identified as needing annotation conversion in Step 4c or 4d.

**Required `use` statement**: ensure the file contains `use Doctrine\ORM\Mapping as ORM;` at the top. If it is already present, leave it unchanged. If it is absent, add it after the last existing `use` statement in the file.

**Conversion table** — for each annotation found in a doc-comment block, replace the entire doc-comment entry with the corresponding PHP 8 attribute placed immediately above the class, property, or method it annotates:

| Doc-comment annotation | PHP 8 attribute |
|---|---|
| `@ORM\Entity` | `#[ORM\Entity]` |
| `@ORM\Entity(repositoryClass="Foo\Bar")` | `#[ORM\Entity(repositoryClass: Foo\Bar::class)]` |
| `@ORM\Table(name="foo")` | `#[ORM\Table(name: 'foo')]` |
| `@ORM\Column(type="string", length=255, nullable=false)` | `#[ORM\Column(type: 'string', length: 255, nullable: false)]` |
| `@ORM\Column(type="integer")` | `#[ORM\Column(type: 'integer')]` |
| `@ORM\Column(type="boolean")` | `#[ORM\Column(type: 'boolean')]` |
| `@ORM\Column(type="datetime")` | `#[ORM\Column(type: 'datetime')]` |
| `@ORM\Column(type="text", nullable=true)` | `#[ORM\Column(type: 'text', nullable: true)]` |
| `@ORM\Id` | `#[ORM\Id]` |
| `@ORM\GeneratedValue` | `#[ORM\GeneratedValue]` |
| `@ORM\GeneratedValue(strategy="AUTO")` | `#[ORM\GeneratedValue(strategy: 'AUTO')]` |
| `@ORM\ManyToOne(targetEntity="Foo\Bar")` | `#[ORM\ManyToOne(targetEntity: Foo\Bar::class)]` |
| `@ORM\ManyToOne(targetEntity="Foo\Bar", inversedBy="items")` | `#[ORM\ManyToOne(targetEntity: Foo\Bar::class, inversedBy: 'items')]` |
| `@ORM\OneToMany(targetEntity="Foo\Bar", mappedBy="parent")` | `#[ORM\OneToMany(targetEntity: Foo\Bar::class, mappedBy: 'parent')]` |
| `@ORM\OneToOne(targetEntity="Foo\Bar")` | `#[ORM\OneToOne(targetEntity: Foo\Bar::class)]` |
| `@ORM\ManyToMany(targetEntity="Foo\Bar")` | `#[ORM\ManyToMany(targetEntity: Foo\Bar::class)]` |
| `@ORM\JoinColumn(name="foo_id", referencedColumnName="id", nullable=false)` | `#[ORM\JoinColumn(name: 'foo_id', referencedColumnName: 'id', nullable: false)]` |
| `@ORM\JoinTable(name="foo_bar")` | `#[ORM\JoinTable(name: 'foo_bar')]` |
| `@ORM\Index(name="idx_foo", columns={"foo"})` | `#[ORM\Index(name: 'idx_foo', columns: ['foo'])]` |
| `@ORM\UniqueConstraint(name="uq_foo", columns={"foo"})` | `#[ORM\UniqueConstraint(name: 'uq_foo', columns: ['foo'])]` |
| `@ORM\HasLifecycleCallbacks` | `#[ORM\HasLifecycleCallbacks]` |
| `@ORM\PrePersist` | `#[ORM\PrePersist]` |
| `@ORM\PostPersist` | `#[ORM\PostPersist]` |
| `@ORM\PreUpdate` | `#[ORM\PreUpdate]` |
| `@ORM\PostUpdate` | `#[ORM\PostUpdate]` |
| `@ORM\PreRemove` | `#[ORM\PreRemove]` |
| `@ORM\PostRemove` | `#[ORM\PostRemove]` |
| `@ORM\Embedded(class="Foo\Bar")` | `#[ORM\Embedded(class: Foo\Bar::class)]` |
| `@ORM\InheritanceType("SINGLE_TABLE")` | `#[ORM\InheritanceType('SINGLE_TABLE')]` |
| `@ORM\DiscriminatorColumn(name="type", type="string")` | `#[ORM\DiscriminatorColumn(name: 'type', type: 'string')]` |
| `@ORM\DiscriminatorMap({"foo": "Foo\Bar"})` | `#[ORM\DiscriminatorMap(['foo' => Foo\Bar::class])]` |

**General substitution rules** (apply when the exact annotation is not in the table above):
- Named annotation attributes `key="value"` → `key: 'value'` (string values).
- Named annotation attributes `key=true` / `key=false` → `key: true` / `key: false` (booleans, no quotes).
- Named annotation attributes `key=123` → `key: 123` (integers, no quotes).
- Array values `columns={"a","b"}` → `columns: ['a', 'b']`.
- Class references written as strings `targetEntity="Foo\Bar"` → `targetEntity: Foo\Bar::class`.
- The entire doc-comment block (`/** ... */`) for the annotated element is removed. Its non-ORM tags (e.g. `@var`, `@param`, `@return`) must be preserved in a separate doc-comment block immediately above the PHP 8 attributes.

**Placement rule**: each PHP 8 attribute goes on its own line immediately above the class, property, or method declaration it annotates. Multiple attributes stack vertically:

```php
// Before
/**
 * @ORM\Column(type="string", length=255, nullable=false)
 * @ORM\Id
 */
private string $id;

// After
#[ORM\Id]
#[ORM\Column(type: 'string', length: 255, nullable: false)]
private string $id;
```

**Unknown annotation**: if an `@ORM\*` annotation is encountered that does not appear in the table above and cannot be converted using the general rules, do **not** guess. Add the filename to `REVIEW_NEEDED` with note: "Unknown ORM annotation: `@ORM\<AnnotationName>`" and leave the entire doc-comment block unchanged for that element only.

---

## Step 5 — Apply source fixes

For each file recorded in `SOURCE_FIXES` during Step 4:

1. Read the file.
2. Apply the replacement exactly as specified in the matching table row from Step 4b or 4c.
3. Write the modified content back to the same relative path.
4. Preserve all other code in the file unchanged — do not reformat, rename variables, or alter logic outside the specific pattern being fixed.
5. After writing, re-read the file and verify that the deprecated pattern no longer appears in it. If it still appears, apply the replacement again and re-read once more. If it still appears after a second attempt, add the filename to `REVIEW_NEEDED` with note: "Auto-fix did not fully remove deprecated pattern" and move on.

If `SOURCE_FIXES` is empty, skip this step entirely and proceed to Step 6.

---

## Step 6 — Run build validation

Run `BUILD_COMMAND`:

```bash
<BUILD_COMMAND> 2>&1
```

**On success** (exit code 0): proceed to Step 7.

**On failure** (exit code non-zero): attempt one self-correction from Step 6a before reporting failure.

### 6a. Self-correction: attempt one known fix before reporting failure

Inspect the raw output for the following known fixable patterns. Apply at most **one** fix, then retry `BUILD_COMMAND` once.

| Error pattern in output | Fix to attempt |
|---|---|
| `Class "Doctrine\ORM\EntityManager" not found` or any Doctrine autoload failure | Run `composer dump-autoload 2>&1` then retry BUILD_COMMAND |
| `Call to undefined method …::fetchAll(` | Apply the DBAL 4 `fetchAll` → `fetchAllAssociative` replacement from Step 4b to the specific file named in the error, then retry BUILD_COMMAND |
| `Call to undefined method …::exec(` | Apply the `exec` → `executeStatement` replacement from Step 4b to the specific file named in the error, then retry BUILD_COMMAND |

If no pattern above matches the error output → do not attempt any fix. Emit failure below immediately.

**If retry succeeds** (exit code 0): proceed to Step 7.

**If retry fails**, or **if no known fix applied**: emit:

```
DOCKER_BUILD_FAILED: Build validation failed after doctrine/* upgrade.

Raw build output:
<paste the complete output from the run_command result here>
```

Stop immediately. Do not make any further changes.

---

## Step 7 — Final success report

Emit the following block, filling in the actual values:

```
SUCCESS: Doctrine packages upgrade complete.
Files changed:
  - composer.json
  - composer.lock
  [list every file in SOURCE_FIXES, one per line, prefixed with "  - "]
Composer update: OK
Build validation: OK
Doctrine version deltas:
  [paste VERSION_DELTAS list from Step 4a, one package per line]
Fallback used: [YES — final constraint was <value> | NO — TARGET_DOCTRINE_CONSTRAINT used as-is]
REVIEW_NEEDED items: [list each file and note from REVIEW_NEEDED list, or NONE]
```

---

## Constraints — things you must never do

- Do not make any changes if a prerequisite check fails — emit `PREREQUISITE_FAILED:` and stop immediately.
- Do not run `composer update` without arguments.
- Do not modify files under `.github/`, any CI pipeline config (`.yml` files inside `.github/` or `ci/`), or any test source files (files under `tests/`).
- Do not modify `Dockerfile`, `docker-compose.yml`, or any other container build file under any circumstance.
- Do not downgrade or remove non-Doctrine packages manually — allow Composer to resolve them automatically via `--with-all-dependencies`.
- Do not attempt more than two constraint fallback levels (e.g. starting at `^3.0`, only one fallback to `^2.0` is permitted).
- Do not infer or guess a fix for a build error not listed in Step 6a — emit `DOCKER_BUILD_FAILED:` and stop.
- Do not commit, push, or open a pull request — leave that to the human operator.
