# Agent Instructions: Symfony Package Upgrade

## Input Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| `WORK_DIR` | `/repo/example-service` | Absolute path to the component root |
| `BUILD_COMMAND` | `docker compose run dev composer ci` | Command to validate the result; run from `WORK_DIR` |
| `SKELETON_PATH` | `/path/to/reference-skeleton` | Absolute path to the reference skeleton checkout (Optional) |

> All file reads and writes happen inside `WORK_DIR` unless stated otherwise.
>
> **IMPORTANT**: When calling `read_file` or `write_file`, always pass **relative paths** (e.g. `composer.json`, `config/packages/framework.yaml`) — never pass the full absolute path. The tools automatically resolve paths relative to `WORK_DIR`.
>
> When reading files from the skeleton, use the full path `SKELETON_PATH/<relative-path>` explicitly.

---

## Prerequisites and Hard Stop

Check every condition below **before touching any file**. If any condition fails, emit the token and stop immediately. Do not make any file changes.

### P1 — `composer.json` exists and is valid JSON

Read `composer.json`. If the file does not exist or cannot be parsed as JSON:

```
PREREQUISITE_FAILED: composer.json is missing or not valid JSON.
```

### P2 — At least one `symfony/*` package is present

Inspect the `require` and `require-dev` sections of `composer.json`. If no key matches the pattern `symfony/*`:

```
PREREQUISITE_FAILED: No symfony/* packages found in composer.json. Nothing to upgrade.
```

### P3 — Determine the current PHP version from the Dockerfile

Read `Dockerfile`. Find the `FROM` line that establishes the PHP base image. Extract the PHP version number and store it as `DETECTED_PHP_VERSION`.

Rules for extraction:
- Match lines of the form `FROM php:8.3-fpm-alpine`, `FROM example/php-fpm:8.4`, `FROM example/php83-ci`, or any similar pattern that contains a PHP version number.
- Extract only the **major.minor** part (e.g. `8.3`), ignoring any patch version or suffix.
- If multiple `FROM` lines exist (multi-stage build), use the one that defines the **primary runtime stage** — i.e. the stage that is not named `AS builder`, `AS ci`, `AS test`, or any other non-runtime alias. If there is exactly one `FROM` line with no alias, use that one.
- If the PHP version cannot be determined unambiguously from any `FROM` line:

```
PREREQUISITE_FAILED: Could not determine PHP version from Dockerfile. No FROM line contains an unambiguous PHP version number.
```

---

## Step 1 — Determine Target Symfony Version

Using `DETECTED_PHP_VERSION` from Prerequisite P3, apply the following lookup table **exactly**. Do not use judgment — use only this table.

> This mapping reflects the version combinations this experiment was tested against. It is not an official Symfony support matrix.

| PHP version | Primary target | Fallback target | Stop if fallback also fails |
|-------------|---------------|-----------------|----------------------------|
| 8.1 | `6.4.*` | — | Yes (6.4 is the only LTS for 8.1) |
| 8.2 | `7.4.*` | `7.3.*` | Yes |
| 8.3 | `7.4.*` | `7.3.*` | Yes |
| 8.4 | `8.0.*` | `7.4.*` | Yes |
| 8.5 or higher | `8.0.*` | `7.4.*` | Yes |

Store the primary target as `SYMFONY_TARGET` and the fallback as `SYMFONY_FALLBACK` (empty string if no fallback).

Also read the `type` field from `composer.json`. If `type` is `"library"`, set `IS_LIBRARY = true`. Otherwise set `IS_LIBRARY = false`.

Determine `SYMFONY_PREV_MAJOR` as follows — this is used only when `IS_LIBRARY = true`:

| `SYMFONY_TARGET` | `SYMFONY_PREV_MAJOR` |
|------------------|----------------------|
| `6.4.*` | — (no previous major; leave single constraint) |
| `7.x.*` (any 7.x) | `6.4` |
| `8.x.*` (any 8.x) | `7.4` |

Record the current versions of all `symfony/*` packages from `composer.json` (both `require` and `require-dev`). Store this as `ORIGINAL_SYMFONY_CONSTRAINTS` — you will need it to restore state if both attempts fail.

---

## Step 2 — Update `composer.json` Symfony Constraints

Read `composer.json`. For every key in `require` and `require-dev` that matches the pattern `symfony/*`, replace its version constraint using the rule below. Do not touch any other key.

**Rules:**
- Replace the version constraint value only. Do not change the key name.
- Do not touch any key that does not match `symfony/*`.
- Do not reorder, reformat, or add/remove any other keys.
- Do not touch `minimum-stability` or `prefer-stable`.

**If `IS_LIBRARY = false` (application):**

Set the constraint to `^SYMFONY_TARGET` (e.g. `^7.4`).

Example — `SYMFONY_TARGET` is `7.4`:

Before:
```json
"require": {
    "symfony/console": "^6.4",
    "symfony/framework-bundle": "^6.4",
    "monolog/monolog": "^3.0"
},
"require-dev": {
    "symfony/phpunit-bridge": "^6.4"
}
```

After:
```json
"require": {
    "symfony/console": "^7.4",
    "symfony/framework-bundle": "^7.4",
    "monolog/monolog": "^3.0"
},
"require-dev": {
    "symfony/phpunit-bridge": "^7.4"
}
```

**If `IS_LIBRARY = true` (library):**

Set the constraint to `^SYMFONY_TARGET|^SYMFONY_PREV_MAJOR` (e.g. `^7.4|^6.4`).

If `SYMFONY_PREV_MAJOR` is `—` (no previous major, i.e. target is `6.4.*`), use the single constraint `^6.4` — no pipe expression.

Example — `SYMFONY_TARGET` is `7.4`, `SYMFONY_PREV_MAJOR` is `6.4`:

Before:
```json
"require": {
    "symfony/console": "^6.4",
    "symfony/framework-bundle": "^6.4",
    "monolog/monolog": "^3.0"
},
"require-dev": {
    "symfony/phpunit-bridge": "^6.4"
}
```

After:
```json
"require": {
    "symfony/console": "^7.4|^6.4",
    "symfony/framework-bundle": "^7.4|^6.4",
    "monolog/monolog": "^3.0"
},
"require-dev": {
    "symfony/phpunit-bridge": "^7.4|^6.4"
}
```

Write the updated content back to `composer.json`.

---

## Step 3 — Run `composer update` for Symfony Packages

Run:
```bash
composer update 'symfony/*' --with-all-dependencies --no-interaction 2>&1
```

### 3a. If the command exits with code 0 (success):

Proceed to Step 4.

### 3b. If the command exits with a non-zero code:

Inspect the output for conflict messages. A conflict message contains phrases like `your requirements could not be resolved`, `conflict`, or `does not match`.

**If a conflict is detected AND `SYMFONY_FALLBACK` is not empty:**

Restore `composer.json` to its state before Step 2 (re-apply `ORIGINAL_SYMFONY_CONSTRAINTS`). Then set `SYMFONY_TARGET = SYMFONY_FALLBACK` and `SYMFONY_FALLBACK = ""`. Return to Step 2 and repeat with the fallback version.

**If a conflict is detected AND `SYMFONY_FALLBACK` is empty** (fallback already exhausted, or no fallback exists):

Restore `composer.json` to its pre-Step-2 state. Emit:

```
COMPOSER_UPDATE_FAILED: Symfony upgrade failed for both primary and fallback targets. Manual conflict resolution required.

Raw composer output:
<paste the complete output from the run_command result here>
```

Stop. Make no further changes.

**If the failure is not a conflict** (e.g. network error, invalid `composer.json`):

Do not restore `composer.json`. Emit:

```
COMPOSER_UPDATE_FAILED: composer update exited with a non-conflict error.

Raw composer output:
<paste the complete output from the run_command result here>
```

Stop.

---

## Step 4 — Run Build Command (First Attempt)

Run `BUILD_COMMAND` from `WORK_DIR`:
```bash
BUILD_COMMAND 2>&1
```

### 4a. If the command exits with code 0:

Proceed directly to Step 7 (Final Report). Steps 5 and 6 are skipped.

### 4b. If the command exits with a non-zero code:

Capture the full output. Proceed to Step 5.

---

## Step 5 — Diagnose and Apply Mechanical Symfony Fixes

This step is only reached if the build failed in Step 4. You will attempt to fix errors that are directly caused by the Symfony version change. Apply only fixes for errors that appear explicitly in the build output. Do not apply fixes speculatively.

Work through the sub-steps below in order. After completing all applicable sub-steps, proceed to Step 6.

### 5a. Removed or renamed Symfony classes and interfaces

Scan the build output for lines matching `Class "Symfony\…" not found`, `Interface "Symfony\…" not found`, or `Call to undefined method Symfony\…`.

For each such error, look up the old fully-qualified class name in the table below and replace it with the new name **in every `.php` source file inside `WORK_DIR/src/`**.

| Old class (removed/renamed) | New class |
|-----------------------------|-----------|
| `Symfony\Component\HttpKernel\Event\GetResponseEvent` | `Symfony\Component\HttpKernel\Event\RequestEvent` |
| `Symfony\Component\HttpKernel\Event\GetResponseForExceptionEvent` | `Symfony\Component\HttpKernel\Event\ExceptionEvent` |
| `Symfony\Component\HttpKernel\Event\GetResponseForControllerResultEvent` | `Symfony\Component\HttpKernel\Event\ViewEvent` |
| `Symfony\Component\HttpKernel\Event\FilterControllerEvent` | `Symfony\Component\HttpKernel\Event\ControllerEvent` |
| `Symfony\Component\HttpKernel\Event\FilterResponseEvent` | `Symfony\Component\HttpKernel\Event\ResponseEvent` |
| `Symfony\Component\HttpKernel\Event\PostResponseEvent` | `Symfony\Component\HttpKernel\Event\TerminateEvent` |
| `Symfony\Component\Security\Core\Exception\AuthenticationCredentialsNotFoundException` | `Symfony\Component\Security\Core\Exception\MissingTokenException` |
| `Symfony\Component\Security\Core\Authentication\Token\PreAuthenticatedToken` (constructor signature) | See Symfony 6+ migration guide |
| `Symfony\Component\Validator\ConstraintViolationInterface` | unchanged — if missing, check `symfony/validator` is in `composer.json` |

If a class name appears in the build output but is **not** in the table above, do not guess a replacement. Record it and include it in the final failure report.

**Preserve:** all logic, method bodies, visibility modifiers, docblocks, and non-Symfony imports.

### 5b. Removed or renamed Symfony YAML configuration keys

Scan the build output for lines containing `Unrecognized option`, `Invalid configuration`, `The child node … does not exist`, or `The "…" option does not exist`.

For each such error, read the affected config file (it is named in the error output). Apply only the fix from the table below that matches the error exactly. Do not apply any fix not listed here.

Also consult the skeleton files listed below **as reference** — read the skeleton file and compare the structure to the app file. If the skeleton uses a different key for the same logical setting, update the app file to use the skeleton's key. Do not copy the skeleton file wholesale; only adopt structural differences that resolve the reported error.

Skeleton reference files (read from `SKELETON_PATH/<path>` if `SKELETON_PATH` is set):
- `config/packages/framework.yaml`
- `config/packages/messenger.yaml`
- `config/packages/doctrine.yaml`
- `config/packages/monolog.yaml`
- `config/packages/routing.yaml`
- `config/packages/cache.yaml`

Known key changes by Symfony version:

**Symfony 6.x → 7.x (`framework.yaml`)**

`framework.session` nested keys were flattened in Symfony 6.0 and the old nesting was removed in 7.0. If the error references `framework.session`:

Before (Symfony 6):
```yaml
framework:
    session:
        handler_id: ~
        cookie_secure: auto
        cookie_samesite: lax
        storage_factory_id: session.storage.factory.native
```

After (Symfony 7):
```yaml
framework:
    session:
        handler_id: ~
        cookie_secure: auto
        cookie_samesite: lax
```

Remove `storage_factory_id` if present and flagged as unrecognized.

**`framework.php_errors` `log_level` removed in Symfony 7**

If the error references `framework.php_errors.log_level` as unrecognized: remove that key from `framework.yaml`.

**`messenger` transport DSN `doctrine://` renamed to `sync://` or replaced**

If the error references an unrecognized `doctrine` transport: check the messenger.yaml file. If `doctrine://default` is the DSN and Doctrine is not installed, replace with `sync://`. Otherwise leave it — the fix belongs to a Doctrine upgrade, not Symfony.

**Preserve:** all other keys and values in the config file not mentioned in the error output.

### 5c. Missing or mis-registered bundles in `bundles.php`

Scan the build output for lines containing `Bundle … not found`, `Class … not found` where the class is a Bundle class, or `has not been registered`.

For each such error:
1. Read `config/bundles.php`.
2. If the bundle class named in the error is present but the bundle was removed in the new Symfony version, remove that line.
3. If the bundle class named in the error is absent and the error says it is required, add it. Use the environment array `['all' => true]` unless another environment pattern is already the convention in the file.
4. Do not reorder existing lines beyond what is required to insert the new entry.

**Preserve:** all other bundle registrations and the file's opening `<?php` and `return [` / `];` structure.

---

## Step 6 — Run Build Command (Second Attempt)

Run `BUILD_COMMAND` from `WORK_DIR` again:
```bash
BUILD_COMMAND 2>&1
```

### 6a. If the command exits with code 0:

Proceed to Step 7 (Final Report).

### 6b. If the command exits with a non-zero code:

Emit:

```
BUILD_FAILED: Build still failing after applying mechanical Symfony fixes. Manual intervention required.

Unfixed errors (classes/keys not in agent lookup tables):
<list any class names or config keys from Step 5 that were not in the lookup tables>

Raw build output:
<paste the complete output from the run_command result here>
```

Stop. Do not revert `composer.json` or `composer.lock` — the dependency update itself succeeded and should be preserved for a human to continue from.

---

## Step 7 — Final Success Report

Collect the list of all files that were modified or created during this run. Include `composer.json` and `composer.lock` always (they were updated in Step 3). Include any source or config files changed in Step 5.

Emit:

```
SUCCESS: Symfony upgrade complete.
Files changed:
- composer.json
- composer.lock
- <any additional files modified in Step 5, one per line>
Symfony target: <SYMFONY_TARGET actually installed>
composer update: OK
Build validation: OK
```

---

## Constraints — things you must never do

- Do not make any changes if any prerequisite check (P1–P3) fails — emit the token and stop immediately.
- Do not run `composer update` without the `symfony/*` argument.
- Do not run `composer update` without `--with-all-dependencies`.
- Do not modify `.github/` workflows, CI configs, or test source files (`tests/`, `phpunit.xml`, `phpunit.xml.dist`, `.phpunit.result.cache`).
- Do not modify `Dockerfile`, `docker-compose.yml`, `php.ini`, or any other infrastructure/container configuration file.
- Do not touch `minimum-stability` or `prefer-stable` in `composer.json`.
- Do not apply source-level fixes speculatively — only fix errors that appear explicitly in the build output.
- Do not rename or replace non-Symfony classes (e.g. `keboola/*` class renames). Those are out of scope.
- Do not copy skeleton config files wholesale — use them as structural reference only.
- Do not attempt more than one fallback version. If both primary and fallback fail, stop and report.
- Do not leave `composer.json` in a modified state if `composer update` fails — restore it to `ORIGINAL_SYMFONY_CONSTRAINTS`.
- For libraries (`IS_LIBRARY = true`), always write the dual-major constraint (`^NEW|^PREV`), never a single-major constraint.
