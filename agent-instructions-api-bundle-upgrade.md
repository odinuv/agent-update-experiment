# Agent Instructions: Upgrade keboola/api-bundle

## Input Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| `WORK_DIR` | `/srv/app` | Absolute path to the application root (where `composer.json` lives) |
| `BUILD_COMMAND` | `docker compose run dev composer ci` | Command that runs the full test/CI suite; must exit 0 for success |
| `SKELETON_PATH` | *(not used)* | Not applicable — no skeleton files are copied in this task |

> All file reads and writes happen inside `WORK_DIR` unless stated otherwise.
>
> **IMPORTANT**: When calling `read_file` or `write_file`, always pass **relative paths** (e.g. `composer.json`, `config/bundles.php`) — never pass the full absolute path. The tools automatically resolve paths relative to `WORK_DIR`.
>
> When reading files from the skeleton, use the full path `SKELETON_PATH/<relative-path>` explicitly.

---

## Prerequisites and Hard Stop

Check every condition below before touching any file. If any condition fails, stop immediately, make no changes, and emit the `PREREQUISITE_FAILED:` token.

### P1 — Confirm this is an application, not a library

Read `composer.json`. Extract the value of the top-level `type` field.

- If `type` is `"project"` → this is an application; continue.
- If `type` is `"library"`, is absent, or is any other value → **stop**.

```
PREREQUISITE_FAILED: composer.json "type" is not "project". This task only applies to Symfony applications, not libraries. No changes made.
```

### P2 — Confirm keboola/api-bundle is already a direct dependency

Read `composer.json`. Check whether `keboola/api-bundle` appears in the `require` block (not only in `require-dev`).

- If found → continue.
- If not found → **stop**.

```
PREREQUISITE_FAILED: keboola/api-bundle is not listed in composer.json "require". Nothing to upgrade.
```

### P3 — Record the currently installed version

Read `composer.lock`. Find the entry whose `"name"` is `"keboola/api-bundle"`. Extract its `"version"` field and store it as `CURRENT_VERSION` for use in later steps.

- If the entry is found → continue.
- If `composer.lock` does not exist or the entry is missing → **stop**.

```
PREREQUISITE_FAILED: keboola/api-bundle is not present in composer.lock. Run "composer install" first so the lockfile reflects the current state.
```

### P4 — Determine the current PHP version from the Dockerfile

Read `Dockerfile`. Find the `FROM` line that establishes the PHP base image. Extract the PHP version number (e.g. `8.2`, `8.3`, `8.4`). Store it as `PHP_VERSION`.

Rules for extraction:
- Match lines like `FROM php:8.3-fpm-alpine`, `FROM example/php-fpm:8.4`, `FROM example/php83-ci`, or similar.
- Extract only the major.minor part (e.g. `8.3`), ignoring patch version.
- If multiple `FROM` lines exist (multi-stage), use the one that is **not** a `AS builder` or `AS ci` stage — use the primary runtime stage.
- If the PHP version cannot be determined unambiguously → **stop**.

```
PREREQUISITE_FAILED: Could not determine PHP version from Dockerfile. Inspect the file manually and re-run.
```

### P5 — Confirm config/bundles.php exists (required for bundle registration check)

Read `config/bundles.php`.

- If the file exists → continue.
- If it does not exist → **stop**.

```
PREREQUISITE_FAILED: config/bundles.php not found. This does not appear to be a standard Symfony application layout. No changes made.
```

---

## Step 1 — Resolve the latest compatible version of keboola/api-bundle

Run the following command. It does **not** modify any file.

```bash
composer show keboola/api-bundle --all 2>&1
```

- Read the `versions` line from the output.
- The target version is the **highest stable release** (no `-alpha`, `-beta`, `-RC` suffix) listed.
- Store it as `TARGET_VERSION`.

### Decision: is an upgrade needed?

- If `TARGET_VERSION` == `CURRENT_VERSION` → emit the following and **stop**:

```
SUCCESS: keboola/api-bundle upgrade complete.
Files changed: none
composer update: SKIPPED — already at latest version TARGET_VERSION
Build validation: SKIPPED
```

- If `TARGET_VERSION` > `CURRENT_VERSION` (semver) → continue to Step 2.

---

## Step 2 — Update the constraint and install

Determine the correct caret constraint from `TARGET_VERSION`:
- If `TARGET_VERSION` is `3.x.y` → constraint is `^3.0`
- If `TARGET_VERSION` is `2.x.y` → constraint is `^2.0`
- If `TARGET_VERSION` is `1.x.y` → constraint is `^1.0`
- For any other major version X → constraint is `^X.0`

Run:

```bash
composer require keboola/api-bundle:<constraint> --with-all-dependencies 2>&1
```

where `<constraint>` is substituted with the value determined above (e.g. `composer require keboola/api-bundle:^3.0 --with-all-dependencies`).

This single command updates `composer.json` and `composer.lock` atomically.

**On success** (exit code 0): continue to Step 3.

---

**On failure** (non-zero exit code):

```
COMPOSER_UPDATE_FAILED: composer require keboola/api-bundle:<constraint> --with-all-dependencies exited with a non-zero code.

Raw composer output:
<paste the complete output from the run_command result here>
```

Stop. Do not proceed.

---

## Step 3 — Detect the major version jump and determine required config changes

Read `composer.lock` again. Find the installed version of `keboola/api-bundle`. Store it as `INSTALLED_VERSION`.

Compute `PREVIOUS_MAJOR` = major part of `CURRENT_VERSION` (from Prerequisite P3).
Compute `INSTALLED_MAJOR` = major part of `INSTALLED_VERSION`.

Use the following lookup table to know which config changes are required:

| Transition | bundles.php: add KeboolaApiBundle | bundles.php: add ValinorBundle | security.yaml: switch to attribute_authenticator | services.yaml: remove old guard/token authenticator wiring | Source: rename StorageTokenAuth → StorageApiTokenAuth |
|---|---|---|---|---|---|
| 0.x → 1.x | Yes | No | No | No | No |
| any → 1.x | Yes | No | No | No | No |
| 1.x → 2.x | No | No | No | No | No |
| 1.x → 3.x | No | Yes | Yes | Yes | Yes |
| 2.x → 3.x | No | Yes | Yes | Yes | No |
| already 3.x | No | Check | Check | Check | No |

Apply the rules for the `PREVIOUS_MAJOR → INSTALLED_MAJOR` row. Carry the boolean flags forward into subsequent steps.

**Special rule — "already 3.x"**: If `PREVIOUS_MAJOR` == 3 and `INSTALLED_MAJOR` == 3, it is a minor/patch bump. In this case:
- Skip Steps 4, 5, and 6.
- Go directly to Step 7 (run validation).

---

## Step 4 — Update config/bundles.php

Read `config/bundles.php`.

### 4a. Add KeboolaApiBundle (only if flag is Yes from Step 3)

Check whether `Keboola\ApiBundle\KeboolaApiBundle::class` is already registered.

- If already present → skip 5a.
- If not present → add the following line inside the return array. Place it after the last existing `Keboola\` bundle entry, or at the end of the array if none exist:

```php
Keboola\ApiBundle\KeboolaApiBundle::class => ['all' => true],
```

### 4b. Add ValinorBundle (only if flag is Yes from Step 3)

Check whether `CuyZ\ValinorBundle\ValinorBundle::class` is already registered.

- If already present → skip 5b.
- If not present → add the following line directly after the `KeboolaApiBundle` line:

```php
CuyZ\ValinorBundle\ValinorBundle::class => ['all' => true],
```

**Preserve**: all other existing entries, their exact order, and all PHP syntax (commas, brackets, `use` statements if any). Do not reformat the file.

Example of the relevant section after both additions:

```php
Keboola\ApiBundle\KeboolaApiBundle::class => ['all' => true],
CuyZ\ValinorBundle\ValinorBundle::class => ['all' => true],
```

---

## Step 5 — Update config/packages/security.yaml (only if flag is Yes from Step 3)

Read `config/packages/security.yaml`.

This step replaces the authentication mechanism with the attribute-based authenticator provided by `keboola/api-bundle` >= 3.0. The key change is: whatever custom authenticator, guard, or token listener previously handled `X-StorageApi-Token` authentication must be replaced by the bundle's `keboola.api_bundle.security.attribute_authenticator`.

### 5a. Locate the existing firewall block

Find the `firewalls:` key. There will be one or more named firewall entries beneath it (e.g. `main:`, `api:`, `attribute:`).

### 5b. Identify the primary authenticated firewall

The primary firewall is the one that previously handled token-based authentication. It is typically named `main` or `api`. It is **not** the `dev` firewall (which usually just has `security: false`).

### 5c. Replace the authenticator configuration

Remove the following kinds of entries from the primary firewall if they exist:
- `guard:` block with any `authenticators:` list
- `custom_authenticators:` pointing to a non-bundle service (e.g. `App\Security\TokenAuthenticator`)
- `token_extractors:` or `access_token:` blocks pointing to custom listeners

Add or replace with:

```yaml
security:
  firewalls:
    <name_of_primary_firewall>:
      lazy: true
      stateless: true
      custom_authenticators:
        - keboola.api_bundle.security.attribute_authenticator
```

**Preserve**:
- The firewall's name (do not rename it).
- The `pattern:` key if it exists.
- The `dev` firewall entry unchanged.
- Any `access_control:` rules — do not touch them.
- Any `providers:` section at the top level — do not touch it.
- Any `password_hashers:` section — do not touch it.
- YAML indentation style of the file (2-space or 4-space — match what is already used).

### 5d. Ensure enable_authenticator_manager is not set to false

If the file contains `enable_authenticator_manager: false`, remove that line. If it is absent or set to `true`, leave it as is. (Symfony 6+ uses the new authenticator system by default; the old setting is not valid in Symfony 7.)

---

## Step 6 — Search for source-level renames (only if flag is Yes from Step 3 for rename)

This step applies only when transitioning from major version 1.x to 3.x (i.e. `PREVIOUS_MAJOR` == 1 and `INSTALLED_MAJOR` == 3).

### 6a. Search for old class name StorageTokenAuth

Run:

```bash
grep -r "StorageTokenAuth" src/ 2>&1
```

- If output is empty → skip 6b and 6c.
- If any matches are found → continue.

### 6b. Search for old namespace import

Run:

```bash
grep -r "Keboola\\\\ApiBundle\\\\Attribute\\\\StorageTokenAuth" src/ 2>&1
```

### 6c. Apply renames

For every `.php` file that contains `StorageTokenAuth`:

1. Replace every occurrence of:
   ```
   Keboola\ApiBundle\Attribute\StorageTokenAuth
   ```
   with:
   ```
   Keboola\ApiBundle\Attribute\StorageApiTokenAuth
   ```

2. Replace every occurrence of the attribute usage:
   ```
   #[StorageTokenAuth
   ```
   with:
   ```
   #[StorageApiTokenAuth
   ```

**Preserve**: All other code in each file. Do not reformat, re-indent, or otherwise touch lines that are not being renamed.

After completing all replacements, verify no remaining occurrences:

```bash
grep -r "StorageTokenAuth" src/ 2>&1
```

- If output is empty → continue.
- If occurrences remain → emit:

```
RENAME_INCOMPLETE: One or more occurrences of StorageTokenAuth could not be replaced automatically.

Raw grep output:
<paste the complete output here>
```

Stop. Do not proceed to Step 7.

---

## Step 7 — Run the build/validation command

Run `BUILD_COMMAND` exactly as supplied. Capture all output.

**On success** (exit code 0): continue to Step 8.

**On failure** (non-zero exit code):

Attempt one self-correction only if the failure output contains one of the following known fixable patterns:

| Pattern in output | Fix to attempt |
|---|---|
| `enable_authenticator_manager` is not a valid config key | Remove the line `enable_authenticator_manager:` from `config/packages/security.yaml` and re-run `BUILD_COMMAND`. |
| `Service "Keboola\ApiBundle\Attribute\ManageApiTokenAuth" not found` | This means `keboola/kbc-manage-api-php-client` is missing. Run `composer require keboola/kbc-manage-api-php-client` and re-run `BUILD_COMMAND`. |
| `Service "Keboola\ApiBundle\Attribute\StorageApiTokenAuth" not found` | This means `keboola/storage-api-php-client` is missing. Run `composer require keboola/storage-api-php-client` and re-run `BUILD_COMMAND`. |
| `ValinorBundle` class not found | Run `composer require cuyz/valinor-bundle` and re-run `BUILD_COMMAND`. |

If none of the above patterns match, or if the re-run after the fix also fails → emit:

```
BUILD_FAILED: BUILD_COMMAND exited with a non-zero code.

Raw command output:
<paste the complete output from the run_command result here>
```

Stop. Do not proceed.

---

## Step 8 — Emit the final success report

```
SUCCESS: keboola/api-bundle upgrade complete.
Files changed:
  - composer.json (version constraint updated)
  - composer.lock (regenerated by composer update)
  - config/bundles.php (bundle registrations updated, if applicable)
  - config/packages/security.yaml (firewall reconfigured, if applicable)
  - src/**/*.php (StorageTokenAuth renamed to StorageApiTokenAuth, if applicable)
composer update: OK
Build validation: OK
```

List only the files that were actually modified. If a file was checked but not changed, omit it from the list.

---

## Constraints — things you must never do

- Do not make any changes if a prerequisite check fails — report and stop immediately.
- Do not run `composer update` without arguments (i.e. never run bare `composer update` or bare `composer require`); always pin the package and constraint explicitly.
- Do not modify `.github/` workflows, CI configs (`*.yml` files in `.github/` or `bitbucket-pipelines.yml`), or any file under `tests/`.
- Do not rename or restructure the Symfony firewall (keep the firewall name that already exists).
- Do not touch `access_control:` or `providers:` sections in `security.yaml`.
- Do not reformat, re-indent, or beautify any file beyond the specific lines being changed.
- Do not attempt this task if the `composer.json` `type` is not `"project"`.
- Do not apply security.yaml or bundles.php changes if they are not required by the version transition table in Step 3.
- Do not apply the `StorageTokenAuth` → `StorageApiTokenAuth` rename unless the transition is from major version 1 to major version 3.
- Do not attempt more than one self-correction per failed build command.
