# Agent Instructions: Upgrade Keboola Coding Standard

## Input Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| `WORK_DIR` | `/repo/example-service` | Absolute path to the component root (directory containing `composer.json`) |
| `BUILD_COMMAND` | `composer phpcs 2>&1` | Command used to validate the final result — must exit 0 with no reported errors |
| `COMPOSER_COMMAND` | `composer` or `docker compose run --rm dev composer` | The prefix used to invoke composer. Every composer invocation in these instructions must use this prefix exactly. |
| `SKELETON_PATH` | `/path/to/reference-skeleton` | Absolute path to a local skeleton checkout, used to look up canonical script definitions |

> All file reads and writes happen inside `WORK_DIR` unless stated otherwise.
>
> **IMPORTANT**: When calling `read_file` or `write_file`, always pass **relative paths** (e.g. `composer.json`, `src/Foo.php`) — never pass the full absolute path. The tools automatically resolve paths relative to `WORK_DIR`.
>
> When reading files from the skeleton, use the full path `SKELETON_PATH/<relative-path>` explicitly.

---

## Prerequisites and Hard Stop

Before touching any file, perform **all** of the following checks in order. If any check fails, stop immediately and emit the token shown — make no file changes whatsoever.

**P1.** Read `composer.json` from `WORK_DIR`. Verify the file exists and is valid JSON.

→ If the file does not exist or cannot be parsed:

```
PREREQUISITE_FAILED: composer.json not found or not valid JSON in WORK_DIR.
```

**P2.** Read `SKELETON_PATH/composer.json`. Verify the file exists and contains both a `scripts.phpcs` key and a `scripts.phpcbf` key.

→ If the skeleton file is missing or either key is absent:

```
PREREQUISITE_FAILED: Skeleton composer.json not found or missing scripts.phpcs / scripts.phpcbf keys at SKELETON_PATH.
```

---

## Step 1 — Update or install `keboola/coding-standard` in `require-dev`

Read `composer.json` from `WORK_DIR`.

### 1a. Determine the target version constraint

Read the `require-dev` section of `SKELETON_PATH/composer.json`.
Find the value of the `keboola/coding-standard` key. As of the current skeleton this is `">=16.0"`.
Use exactly this value as `TARGET_CONSTRAINT`.

### 1b. Check whether the package is already present

Inspect `require-dev` in the application's `composer.json`:

- **If `keboola/coding-standard` is absent** → it must be installed. Proceed to Step 1c.
- **If `keboola/coding-standard` is already present with constraint equal to `TARGET_CONSTRAINT`** → skip to Step 2 (no change needed).
- **If `keboola/coding-standard` is already present but with a different constraint** → it must be updated. Proceed to Step 1c.

### 1c. Run composer require to install or update the package

Construct the command by taking `COMPOSER_COMMAND` and appending the arguments. For example:
- If `COMPOSER_COMMAND` is `composer` → run `composer require --dev --no-interaction "keboola/coding-standard:TARGET_CONSTRAINT" 2>&1`
- If `COMPOSER_COMMAND` is `docker compose run --rm dev composer` → run `docker compose run --rm dev composer require --dev --no-interaction "keboola/coding-standard:TARGET_CONSTRAINT" 2>&1`

Replace `TARGET_CONSTRAINT` with the literal value determined in Step 1a (e.g. `>=16.0`).

```bash
COMPOSER_COMMAND require --dev --no-interaction "keboola/coding-standard:TARGET_CONSTRAINT" 2>&1
```

- **On success (exit code 0)**: continue to Step 2.
- **On failure (non-zero exit code)**:

```
COMPOSER_UPDATE_FAILED: composer require keboola/coding-standard failed.

Raw composer output:
<paste the complete output from the run_command result here>
```

---

## Step 2 — Ensure `dealerdirect/phpcodesniffer-composer-installer` is in `allow-plugins`

Read `composer.json` from `WORK_DIR`. Inspect the `config.allow-plugins` object.

- **If `"dealerdirect/phpcodesniffer-composer-installer": true` is already present** → skip to Step 3.
- **If it is absent** → add it now.

Locate the `config` section. If `config.allow-plugins` already exists, add the key into it. If `allow-plugins` does not exist at all, create it inside `config`.

**Before** (example — `allow-plugins` missing entirely):
```json
"config": {
    "optimize-autoloader": true,
    "sort-packages": true
}
```

**After**:
```json
"config": {
    "optimize-autoloader": true,
    "sort-packages": true,
    "allow-plugins": {
        "dealerdirect/phpcodesniffer-composer-installer": true
    }
}
```

**Before** (example — `allow-plugins` present but key missing):
```json
"config": {
    "allow-plugins": {
        "symfony/flex": true
    }
}
```

**After**:
```json
"config": {
    "allow-plugins": {
        "dealerdirect/phpcodesniffer-composer-installer": true,
        "symfony/flex": true
    }
}
```

Preserve all other keys in `config` and all other top-level sections of `composer.json` exactly as they are.

After writing the updated `composer.json`, run:

```bash
COMPOSER_COMMAND install --no-interaction 2>&1
```

- **On success (exit code 0)**: continue to Step 3.
- **On failure**:

```
COMPOSER_UPDATE_FAILED: composer install failed after allow-plugins update.

Raw composer output:
<paste the complete output from the run_command result here>
```

---

## Step 3 — Ensure `phpcs` and `phpcbf` scripts are defined in `composer.json`

Read `SKELETON_PATH/composer.json`. Extract the exact string values of:
- `scripts.phpcs` → call this `SKELETON_PHPCS`
- `scripts.phpcbf` → call this `SKELETON_PHPCBF`

As of the current skeleton these are:
```
"phpcs":  "phpcs --extensions=php src tests"
"phpcbf": "phpcbf --extensions=php src tests"
```

Use the skeleton values as the canonical definition. Do not use any other variant even if the application currently has different flags.

Read `composer.json` from `WORK_DIR`. Inspect the `scripts` section.

### 3a. Handle `phpcs` script

- **If `scripts.phpcs` is present with value equal to `SKELETON_PHPCS`** → no change needed for this key.
- **If `scripts.phpcs` is absent** → add it with value `SKELETON_PHPCS`.
- **If `scripts.phpcs` is present but with a different value** → replace the value with `SKELETON_PHPCS`.

### 3b. Handle `phpcbf` script

Apply the same three-way logic as 3a, using `SKELETON_PHPCBF`.

### 3c. Write the updated `composer.json`

Preserve all other keys in `scripts` and all other top-level sections exactly as they are. Do not reorder keys. Do not reformat sections that were not changed.

**Before** (example — no `phpcs`/`phpcbf` in scripts):
```json
"scripts": {
    "phpstan": "phpstan analyse --no-progress",
    "phpunit": "phpunit"
}
```

**After**:
```json
"scripts": {
    "phpcs": "phpcs --extensions=php src tests",
    "phpcbf": "phpcbf --extensions=php src tests",
    "phpstan": "phpstan analyse --no-progress",
    "phpunit": "phpunit"
}
```

**Before** (example — scripts present but with wrong flags):
```json
"scripts": {
    "phpcs": "phpcs -n --ignore=vendor --extensions=php .",
    "phpcbf": "phpcbf -n --ignore=vendor --extensions=php ."
}
```

**After**:
```json
"scripts": {
    "phpcs": "phpcs --extensions=php src tests",
    "phpcbf": "phpcbf --extensions=php src tests"
}
```

---

## Step 4 — Run `phpcbf` to auto-fix style violations

Run:

```bash
COMPOSER_COMMAND phpcbf 2>&1
```

`phpcbf` exits with code 1 when it fixes at least one file and with code 0 when nothing needed fixing. **Both exit codes 0 and 1 are considered success** for this step. Any other exit code (2 or higher) is a failure.

- **On exit code 0 or 1**: continue to Step 5.
- **On exit code 2 or higher**:

```
PHPCBF_FAILED: composer phpcbf exited with an unexpected error code.

Raw phpcbf output:
<paste the complete output from the run_command result here>
```

---

## Step 5 — Iterative fix loop: run `phpcs`, fix remaining violations manually, repeat

This step repeats until `composer phpcs` exits with code 0 and reports no errors, or until the iteration limit is reached.

**Iteration limit: 10.** If `composer phpcs` still reports errors after 10 iterations, stop immediately and emit:

```
PHPCS_FIX_LIMIT_EXCEEDED: composer phpcs still reports errors after 10 fix iterations. Manual intervention required.

Remaining phpcs output:
<paste the complete output from the last composer phpcs run here>
```

### For each iteration:

**5a.** Run:

```bash
COMPOSER_COMMAND phpcs 2>&1
```

- **If exit code 0 and output contains no errors** → all violations are resolved. Proceed to Step 6.
- **If exit code is non-zero or output reports errors** → continue to Step 5b.
- **If the command itself fails to execute** (e.g. binary not found, fatal PHP error):

```
PHPCS_FAILED: composer phpcs could not be executed.

Raw phpcs output:
<paste the complete output here>
```

**5b.** Parse the `phpcs` output. Each reported violation has the form:

```
FILE: path/to/File.php
----------------------------------------------------------------------
FOUND N ERROR(S) AFFECTING N LINE(S)
----------------------------------------------------------------------
  LINE | SEVERITY | MESSAGE
----------------------------------------------------------------------
```

For each error, look up the matching fix rule in the table below and apply it. All rules are purely formal — they require no business logic knowledge.

**Fix rules:**

| Error keyword / pattern | Fix action |
|---|---|
| `Spaces must be used to indent` / `Tabs must be used to indent` | Re-indent using spaces, 4 per level |
| `Expected 1 space after ...` / `Expected 0 spaces ...` | Add or remove the space exactly as the message states |
| `Expected 1 blank line` / `Expected 0 blank lines` / `No blank lines allowed` | Add or remove blank lines exactly as the message states |
| `Trailing comma required` / `Missing trailing comma in ...` | Add a trailing comma after the last element |
| `Comma not allowed after last value in single-line` | Remove the trailing comma |
| `Opening brace should be on the same line` | Move `{` to the end of the preceding line |
| `Closing brace must be on a line by itself` | Move `}` to its own line |
| `Unused use statement` | Remove the entire `use` line |
| `use` statements not alphabetically ordered | Sort all `use` statements in the file alphabetically |
| `Multiple use statements per line` | Split combined use statements into one per line |
| `Space found after opening bracket` / `Space found before closing bracket` | Remove the space |
| `Line exceeds N characters` | Break the line — wrap long argument/parameter lists at commas; do not alter logic |
| `Property ... does not have a type hint` / `Method ... has no return type hint` | Add the type hint; infer the type from constructor assignments, docblocks, or return statements in the same file. If the type cannot be determined from the file, use `mixed` |
| `Visibility must be declared on method` / `on property` | Add `public`, `protected`, or `private`. Infer from context (if the method overrides a parent method or is referenced publicly, use `public`). If it cannot be determined, use `public` |
| `String ... does not require double quotes` | Replace `"..."` with `'...'` where there is no variable interpolation |
| `Concat operator` spacing | Add exactly one space on each side of `.` |
| `Doc comment` format / alignment errors | Fix docblock formatting (align `*`, remove extra spaces) exactly as described in the error |

**If an error pattern is not matched by any row in the table above**, do not attempt a guess. Stop and emit:

```
PHPCS_FIX_LIMIT_EXCEEDED: Unrecognised PHPCS error pattern — manual intervention required.

Unrecognised error:
<paste the exact error line here>

Full phpcs output:
<paste the complete phpcs output here>
```

After applying all fixes for this iteration, run `COMPOSER_COMMAND phpcbf 2>&1` once (exit codes 0 and 1 are both acceptable), then return to Step 5a.

**Files that may be modified in this step:** any `.php` file inside `src/` or `tests/` reported by `phpcs`. Do not modify files under `vendor/`, `.github/`, or `azure-pipelines.yml`.

---

## Step 6 — Final validation

Run:

```bash
COMPOSER_COMMAND phpcs 2>&1
```

- **On exit code 0 with no errors**: proceed to the success report.
- **On any error**: this should not happen at this point — if it does, return to Step 5 (this counts against the iteration limit).

---

## Final Success Report

```
SUCCESS: Upgrade Keboola Coding Standard complete.
Files changed:
  composer.json
  <list every other file modified, created, or deleted — one per line>
composer require: OK
composer phpcs: OK
```

---

## Constraints — things you must never do

- Do not make any changes if a prerequisite check fails — report `PREREQUISITE_FAILED:` and stop immediately.
- Do not run `composer update` without arguments.
- Do not modify any file under `.github/`, `azure-pipelines.yml`, or any file under `vendor/`.
- Do not add `squizlabs/php_codesniffer` explicitly to `require-dev` — it is a transitive dependency of `keboola/coding-standard` and must not be listed directly.
- Do not alter the logic, behaviour, or structure of any PHP file beyond what is strictly required to resolve the PHPCS violation on the reported line.
- Do not reformat or reorder sections of `composer.json` that were not changed by this task.
- Do not exceed 10 fix iterations — if the limit is reached, emit `PHPCS_FIX_LIMIT_EXCEEDED:` and stop.
- Do not attempt to fix a PHPCS error pattern that is not listed in the fix rules table — emit `PHPCS_FIX_LIMIT_EXCEEDED:` with the unrecognised pattern and stop.
