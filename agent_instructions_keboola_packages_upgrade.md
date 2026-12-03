# Agent Instructions: Upgrade keboola/* Packages

## Input Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| `WORK_DIR` | `/repo/example-service` | Absolute path to the component root |
| `BUILD_COMMAND` | `docker compose run --rm dev composer install` | Command used to validate the result after every composer change |
| `SKELETON_PATH` | _(Optional)_ `/path/to/skeleton` | Path to a local skeleton checkout — not used in this task |

> All file reads and writes happen inside `WORK_DIR` unless stated otherwise.
>
> **IMPORTANT**: When calling `read_file` or `write_file`, always pass **relative paths** (e.g. `composer.json`, `Dockerfile`) — never pass the full absolute path. The tools automatically resolve paths relative to `WORK_DIR`.
>
> When reading files from the skeleton, use the full path `SKELETON_PATH/<relative-path>` explicitly.

---

## Prerequisites and Hard Stop

Before touching any file, perform all checks below in order. If any check fails, stop immediately — do not modify any file — and emit the token shown.

### P1 — `composer.json` exists and is readable

Read the file `composer.json`. If the file does not exist or cannot be parsed as valid JSON:

```
PREREQUISITE_FAILED: composer.json not found or not valid JSON in WORK_DIR.
```

### P2 — `keboola/storage-api-php-client` is present in `require` or `require-dev`

Inspect the `require` and `require-dev` sections of `composer.json`. If `keboola/storage-api-php-client` is absent from both:

```
PREREQUISITE_FAILED: keboola/storage-api-php-client is not declared in composer.json require or require-dev. Nothing to upgrade.
```

### P3 — `keboola/api-bundle` must NOT be touched

Locate every occurrence of `keboola/api-bundle` in `composer.json`. Record its current constraint. This runbook does not upgrade `keboola/api-bundle` — a separate runbook covers it — so preserve the constraint exactly throughout this task.

### P4 — `composer` binary is available inside the build environment

Run BUILD_COMMAND with `composer --version` in place of `composer install` (e.g. `docker compose run --rm dev composer --version 2>&1`). If the command exits non-zero or the output does not contain `Composer`:

```
PREREQUISITE_FAILED: composer binary not reachable via BUILD_COMMAND. Verify the build environment.


Raw run_command output:
<paste the complete output here>
```

---

## Step 1 — Collect current state

### 1a. Read `composer.json`

Read `composer.json` and record:

- The full `require` section (all package names and their current version constraints).
- The full `require-dev` section.
- The `minimum-stability` and `prefer-stable` values if present.

Keep this snapshot in memory. You will compare against it after every change to verify only intended packages moved.

### 1b. Identify all `keboola/*` packages to upgrade

From the recorded `require` and `require-dev` sections, build two lists:

**Storage-client list** (upgrade first, on its own):
- `keboola/storage-api-php-client`

**Remaining list** (all other `keboola/*` packages except `keboola/api-bundle`):
- Every package whose name starts with `keboola/` that is **not** `keboola/storage-api-php-client` and **not** `keboola/api-bundle`.

If the remaining list is empty, skip Step 3 entirely and jump to Step 4.

### 1c. Determine the latest available major version of `keboola/storage-api-php-client`

Run:

```bash
<BUILD_COMMAND_PREFIX> composer show keboola/storage-api-php-client --all --format=json 2>&1
```

where `<BUILD_COMMAND_PREFIX>` is the BUILD_COMMAND with `composer install` replaced by `composer show keboola/storage-api-php-client --all --format=json`.

Parse the `versions` array from the JSON output. Identify the highest stable version (no `-alpha`, `-beta`, `-RC` suffix). Extract its major version number — call this `SAPI_LATEST_MAJOR`.

Also record `SAPI_FALLBACK_MAJOR = SAPI_LATEST_MAJOR - 1`.

If the command fails or returns no versions:

```
COMPOSER_UPDATE_FAILED: Could not retrieve version list for keboola/storage-api-php-client.

Raw run_command output:
<paste the complete output here>
```

---

## Step 2 — Upgrade `keboola/storage-api-php-client`

### 2a. Update the constraint in `composer.json`

Read `composer.json`. Find the line(s) containing `keboola/storage-api-php-client` in `require` or `require-dev`.

Replace the existing constraint with `^<SAPI_LATEST_MAJOR>.0`. Example:

Before:
```json
"keboola/storage-api-php-client": "^13.5"
```

After:
```json
"keboola/storage-api-php-client": "^18.0"
```

Preserve all other lines in `composer.json` exactly — including whitespace, key order, and all other package constraints. Do not reformat the file.

Write the updated `composer.json`.

### 2b. Run BUILD_COMMAND to attempt installation

Run:

```bash
<BUILD_COMMAND> 2>&1
```

**If exit code is 0** → continue to Step 2c.

**If exit code is non-zero**:

Inspect the output for the phrase `Your requirements could not be resolved` or `conflict`. If found, this is a version-conflict failure — proceed to Step 2e (fallback).

For any other error, emit:

```
COMPOSER_UPDATE_FAILED: BUILD_COMMAND failed for keboola/storage-api-php-client ^<SAPI_LATEST_MAJOR>.0 with an unexpected error.

Raw run_command output:
<paste the complete output here>
```

Then stop.

### 2c. Record which packages moved in `composer.lock`

Run:

```bash
git -C "$WORK_DIR" diff -- composer.lock 2>&1
```

Scan the diff. Record every package whose resolved version changed — including any other `keboola/*` packages pulled along as transitive dependencies. This is expected: upgrading `keboola/storage-api-php-client` to a new major may force other packages to resolve to different versions. Do not fail; include the full list in the final report.

Continue to Step 2d.

### 2d. Apply source-code adaptations for `keboola/storage-api-php-client` major upgrade

Search all `.php` files recursively under `src/` and `tests/` inside `WORK_DIR` for the patterns in the lookup table below. For each match found, apply the substitution shown.

**SAPI client known rename lookup table:**

| Pattern to find (exact string) | Replace with |
|-------------------------------|--------------|
| `StorageTokenAuth` | `StorageApiTokenAuth` |
| `getBranchClientIfAvailable(` | `getBranchClient(` |
| `getTableAndFileStorageClient(` | — *(check: if this method is already present in the new client; if the method no longer exists in the new major, replace with `getTableStorageClient(` only if that method exists, otherwise flag as `MANUAL_REVIEW_REQUIRED`)* |
| URL path substring `branch/default/components/` in string literals inside test files | `components/` *(remove the `branch/default/` prefix only in string literals used as expected URL paths in assertions)* |

Decision rule for each find: if the pattern is found in a file → apply the substitution → write the file. If not found → do nothing to that file.

Do not modify any file outside `src/` and `tests/`. Do not modify `.github/`, `config/`, `bin/`, `docker/`, or any non-`.php` file.

If any pattern triggers a `MANUAL_REVIEW_REQUIRED` condition (method no longer exists in either form), emit on its own line:

```
MANUAL_REVIEW_REQUIRED: <filename>:<line> — method getTableAndFileStorageClient() has no direct replacement in keboola/storage-api-php-client ^<SAPI_LATEST_MAJOR>.0. Human review needed.
```

Then continue — do not stop.

### 2e. Fallback: retry with `^<SAPI_FALLBACK_MAJOR>.0`

Revert `composer.json` to the snapshot from Step 1a (restore the original constraint for `keboola/storage-api-php-client`). Then apply a new constraint of `^<SAPI_FALLBACK_MAJOR>.0` and repeat Step 2b.

**If exit code is 0** → continue to Step 2c (using `SAPI_FALLBACK_MAJOR` as the installed version).

**If exit code is non-zero**:

```
COMPOSER_UPDATE_FAILED: keboola/storage-api-php-client could not be installed at ^<SAPI_LATEST_MAJOR>.0 or ^<SAPI_FALLBACK_MAJOR>.0. Both attempts failed.

Raw run_command output (fallback attempt):
<paste the complete output here>
```

Then stop. Do not attempt any further fallback.

---

## Step 3 — Upgrade remaining `keboola/*` packages

Work through the **remaining list** compiled in Step 1b. Process all packages in a **single `composer require` invocation** — do not call composer once per package.

### 3a. Determine the latest available major version for each remaining package

For each package `PKG` in the remaining list, run:

```bash
<BUILD_COMMAND_PREFIX> composer show <PKG> --all --format=json 2>&1
```

Parse the highest stable version and record `PKG_LATEST_MAJOR` and `PKG_FALLBACK_MAJOR = PKG_LATEST_MAJOR - 1`.

If a package cannot be queried (command fails), skip it and note it in the final report as `SKIPPED_VERSION_LOOKUP`.

### 3b. Compose the constraint update set

For every package in the remaining list (excluding those that failed version lookup), prepare a new constraint of `^<PKG_LATEST_MAJOR>.0`.

Check if the package appears in `require` or `require-dev` in `composer.json` and note which section.

### 3c. Update constraints in `composer.json`

Read `composer.json`. For each package in the remaining list, replace its current constraint with `^<PKG_LATEST_MAJOR>.0`. Update only the constraint value — preserve key order, whitespace, and all other packages.

Write the updated `composer.json`.

### 3d. Run BUILD_COMMAND

Run:

```bash
<BUILD_COMMAND> 2>&1
```

**If exit code is 0** → continue to Step 3f.

**If exit code is non-zero and output contains `Your requirements could not be resolved` or `conflict`** → proceed to Step 3e (fallback).

**If exit code is non-zero for any other reason**, emit:

```
COMPOSER_UPDATE_FAILED: BUILD_COMMAND failed after updating remaining keboola/* packages to latest major with an unexpected error.

Raw run_command output:
<paste the complete output here>
```

Then stop.

### 3e. Fallback: downgrade conflicting packages to `N-1`

Read the conflict output carefully. Identify which specific package(s) are named in the conflict message — these are the packages that need downgrading.

Decision rule: for each conflicting package `PKG` named in the error output → change its constraint in `composer.json` from `^<PKG_LATEST_MAJOR>.0` to `^<PKG_FALLBACK_MAJOR>.0`. Leave all non-conflicting packages at their `N` constraint.

Write the updated `composer.json` and run BUILD_COMMAND again:

```bash
<BUILD_COMMAND> 2>&1
```

**If exit code is 0** → continue to Step 3f.

**If exit code is non-zero**:

```
COMPOSER_UPDATE_FAILED: Remaining keboola/* packages could not be installed even after downgrading conflicting packages to N-1.

Raw run_command output (fallback attempt):
<paste the complete output here>
```

Then stop. Do not attempt any further fallback.

### 3f. Apply source-code adaptations for remaining package upgrades

Search all `.php` files recursively under `src/` and `tests/` for the patterns in the lookup table below. Apply each substitution found. The same file-scoping rules as Step 2d apply.

**Remaining keboola/* packages known rename lookup table:**

| Package (context) | Pattern to find | Replace with |
|-------------------|----------------|--------------|
| Any package | Error message string literals in test assertions that exactly match old API error messages surfaced in the build output | Update only if the new error message is unambiguously stated in the build output; otherwise flag as `MANUAL_REVIEW_REQUIRED` |
| `keboola/staging-provider` or `keboola/input-mapping` or `keboola/output-mapping` | `getTableAndFileStorageClient(` | Same decision rule as Step 2d |

Decision rule: if a `MANUAL_REVIEW_REQUIRED` condition is triggered → emit the token, then continue to the next file. Do not stop.

Format:

```
MANUAL_REVIEW_REQUIRED: <filename>:<line> — <description of what broke and why automatic fix was not applied>.
```

---

## Step 4 — Final build validation

Run BUILD_COMMAND one final time to confirm the complete state installs cleanly:

```bash
<BUILD_COMMAND> 2>&1
```

**If exit code is 0** → proceed to Step 5.

**If exit code is non-zero**:

```
COMPOSER_UPDATE_FAILED: Final validation build failed after all package upgrades were applied.

Raw run_command output:
<paste the complete output here>
```

Then stop.

---

## Step 5 — Verify `keboola/api-bundle` was not touched

Read `composer.json`. Find the constraint for `keboola/api-bundle` (if present). Compare it to the value recorded in Prerequisite P3.

If the constraint has changed from the original:

```
PREREQUISITE_FAILED: keboola/api-bundle constraint was unintentionally modified. Original: "<original>". Current: "<current>". Revert this change manually before committing.
```

Then stop.

If the constraint is unchanged (or the package was never present) → continue.

---

## Step 6 — Emit success report

Collect the following:

1. Every file modified by this task (all `composer.json`, `composer.lock`, and `.php` source files changed in Steps 2d and 3f).
2. The final resolved version of `keboola/storage-api-php-client` (read from `composer.lock`).
3. The final resolved versions of every other upgraded `keboola/*` package (read from `composer.lock`).
4. Any `MANUAL_REVIEW_REQUIRED` tokens emitted during the run.
5. Any packages that were installed at `N-1` (fallback) rather than `N`.

Emit:

```
SUCCESS: Upgrade keboola/* packages complete.
Files changed: <list every file modified, created, or deleted>
composer update: OK
Build validation: OK

Versions resolved:
  keboola/storage-api-php-client: <resolved version from composer.lock>
  <other upgraded packages and their resolved versions, one per line>

Packages installed at fallback (N-1):
  <list any packages that fell back, or "none">

Manual review required:
  <list all MANUAL_REVIEW_REQUIRED items emitted, or "none">
```

---

## Constraints — things you must never do

- Do not make any changes if a prerequisite check fails — report and stop immediately.
- Do not run `composer update` without arguments. All composer operations must target specific packages or use `composer install` (via BUILD_COMMAND) to validate the lockfile.
- Do not modify `keboola/api-bundle`'s constraint in `composer.json` under any circumstances.
- Do not modify `.github/` workflows, CI configs, or any file outside `WORK_DIR`.
- Do not modify `phpstan.neon`, `phpstan.neon.dist`, or any PHPStan baseline or configuration file.
- Do not modify `phpunit.xml`, `phpunit.xml.dist`, or any PHPUnit configuration file.
- Do not attempt more than one fallback level (N-1) per package or group. If N-1 also fails, stop and report.
- Do not rename or substitute a method/class unless the exact mapping is listed in the lookup tables in Steps 2d or 3f. If no mapping exists, emit `MANUAL_REVIEW_REQUIRED` and continue.
- Do not modify any file outside `src/` and `tests/` when applying source-code adaptations.
- Do not reformat or reorder keys in `composer.json`. Change only the version constraint values.
- Do not commit, push, or open a pull request. Leave all changes as uncommitted working-tree modifications.
