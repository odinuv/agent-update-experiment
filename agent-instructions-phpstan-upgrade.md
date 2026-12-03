# Agent Instructions: PHPStan Upgrade

## Input Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| `WORK_DIR` | `/repo/example-service` | Absolute path to the component root (directory containing `composer.json`) |
| `BUILD_COMMAND` | `docker compose run --rm dev composer phpstan` | Exact command used to run PHPStan in this project. Must be provided by the caller. |
| `SKELETON_PATH` | `/path/to/reference-skeleton` | Absolute path to a local skeleton checkout |
| `BASELINE_FILE` | `phpstan-baseline.neon` | Filename of the PHPStan baseline (default: `phpstan-baseline.neon`) |
| `MAX_FIX_ITERATIONS` | `10` | Maximum number of fix-and-retry cycles before stopping (default: `10`) |
| `FIX_TARGET` | `source` | Which files the fix loop may modify. Must be exactly one of: `source` (only files under `src/` or equivalent app source dir) or `tests` (only files under `tests/`, `Tests/`, or `test/`). Never both. |

> All file reads and writes happen inside `WORK_DIR` unless stated otherwise.
>
> **IMPORTANT**: When calling `read_file` or `write_file`, always pass **relative paths** (e.g. `composer.json`, `phpstan.neon`) — never pass the full absolute path. The tools automatically resolve paths relative to `WORK_DIR`.
>
> When reading files from the skeleton, use the full path `SKELETON_PATH/<relative-path>` explicitly.

---

## Prerequisites and Hard Stop

Check each condition below **before touching any file**. If any condition fails, emit the token and stop immediately — do not proceed to any step.

### P1 — `composer.json` exists

Read the file `composer.json`.

- If the file does not exist → stop:

```
PREREQUISITE_FAILED: composer.json not found in WORK_DIR. Cannot proceed.
```

### P2 — `phpstan/phpstan` is present in `require-dev`

Read `composer.json`. Inspect the `require-dev` object.

- If the key `phpstan/phpstan` is **absent** → stop:

```
PREREQUISITE_FAILED: phpstan/phpstan not found in require-dev of composer.json. This task only upgrades existing PHPStan installations.
```

### P3 — `BUILD_COMMAND` is not empty

- If the `BUILD_COMMAND` parameter was not provided or is an empty string → stop:

```
PREREQUISITE_FAILED: BUILD_COMMAND parameter is required. Provide the exact command to run PHPStan (e.g. "docker compose run --rm dev composer phpstan").
```

### P4 — `SKELETON_PATH` exists and contains `composer.json`

Read the file at `SKELETON_PATH/composer.json`.

- If the file does not exist → stop:

```
PREREQUISITE_FAILED: SKELETON_PATH/composer.json not found. Cannot determine target PHPStan version or required scripts.
```

### P5 — `FIX_TARGET` is valid

- If `FIX_TARGET` is not exactly `source` or `tests` → stop:

```
PREREQUISITE_FAILED: FIX_TARGET must be either "source" or "tests". Received: "<value>".
```

### P6 — Only PHPStan-related changes are in scope

This task **must not** upgrade any package other than `phpstan/phpstan` and packages whose Packagist name matches `phpstan/*` or whose name starts with `phpstan-` in `require-dev`. If asked to make any other change → ignore it and proceed only with PHPStan.

---

## Step 1 — Read target versions from skeleton

Read `SKELETON_PATH/composer.json`. Locate the `require-dev` object.

Collect every key that matches **either** of these patterns:
- `phpstan/phpstan`
- `phpstan/*` (any package under the `phpstan` vendor namespace)
- any key whose package name (the part after the `/`) starts with `phpstan-`  
  e.g. `rector/phpstan-rector`, `sentry/sentry-phpstan`

For each matching key, record:
- **package name** (the full `vendor/package` string)
- **target version constraint** (the value in the skeleton, e.g. `^2.1`)

Store this as your **target map**. You will use it in Step 2.

If `phpstan/phpstan` is not found in the skeleton's `require-dev` → stop:

```
PREREQUISITE_FAILED: phpstan/phpstan not found in SKELETON_PATH/composer.json. Cannot determine target version.
```

---

## Step 2 — Determine required PHPStan extensions

Read `composer.json` from `WORK_DIR`. Collect all keys from both `require` and `require-dev` into a combined **dependency list**.

Apply the following rules to build an **extensions list** — packages that must be present in `require-dev`:

### `phpstan/phpstan-phpunit`
- **Always required.** Add to extensions list unconditionally.

### `phpstan/phpstan-symfony`
- **Always required.** Add to extensions list unconditionally.

### `phpstan/phpstan-doctrine`
- Required **only if** the dependency list contains any key matching `doctrine/*` (i.e. any package whose vendor namespace is `doctrine`).
- If such a key exists → add `phpstan/phpstan-doctrine` to extensions list.
- If no `doctrine/*` key exists → do not add it.

For each package in the extensions list:
- If it already exists in `require-dev` → it will be version-managed in Step 3. No action needed here.
- If it does **not** exist in `require-dev` → it must be **added** to `require-dev`. Look up its version constraint in the **target map** (Step 1). If the package is not in the target map → stop:

```
PREREQUISITE_FAILED: <package> is required but not found in SKELETON_PATH/composer.json require-dev. Cannot determine version constraint.
```

Record any packages to be added as your **new packages list**.

---

## Step 3 — Patch `composer.json` (versions + new extensions)

### 3a. Build the full change set

Combine:
1. **Version updates** — every package from the **target map** (Step 1) that already exists in `require-dev` and whose current constraint differs from the target.
2. **New additions** — every package from the **new packages list** (Step 2) that does not yet exist in `require-dev`.

If the combined change set is empty, skip to Step 4 directly.

### 3b. Write the updated `composer.json`

Apply only the changes from 3a. Do not reformat, reorder, or touch any other key in the file.

**Version updates** — change only the version constraint string for each affected package.

**New additions** — append each new package into the `require-dev` object at the end of the existing entries. Do not reorder existing entries.

Example — updating `phpstan/phpstan` and adding `phpstan/phpstan-doctrine` (which was missing):

**Before (excerpt):**
```json
"require-dev": {
    "phpstan/phpstan": "^1.10",
    "phpstan/phpstan-symfony": "^1.3",
    "phpunit/phpunit": "^10.0"
}
```

**After (excerpt):**
```json
"require-dev": {
    "phpstan/phpstan": "^2.1",
    "phpstan/phpstan-symfony": "^2.0",
    "phpunit/phpunit": "^10.0",
    "phpstan/phpstan-doctrine": "^2.0"
}
```

Rules:
- Preserve all other keys and values exactly.
- Preserve JSON formatting (indentation, trailing newline) exactly as it was.
- Do not touch `require` (non-dev dependencies).
- Do not touch `phpunit`, `squizlabs/php_codesniffer`, `keboola/coding-standard`, or any other package not in the change set.

---

## Step 4 — Ensure `phpstan` composer script exists

### 4a. Read skeleton script definition

Read `SKELETON_PATH/composer.json`. Locate the `scripts` object. Find the key `"phpstan"`. Record its value (it may be a string or an array of strings). This is the **skeleton phpstan script**.

If the key `"phpstan"` does not exist in the skeleton's `scripts` → stop:

```
PREREQUISITE_FAILED: "phpstan" script not found in SKELETON_PATH/composer.json scripts. Cannot determine correct script definition.
```

### 4b. Check `WORK_DIR/composer.json`

Read `composer.json`. Inspect the `scripts` object.

- If `"phpstan"` **already exists** → do nothing. Preserve whatever value is there. Continue to Step 5.
- If `"phpstan"` **does not exist** → add it with the exact value from the skeleton (Step 4a). Insert it at the end of the `scripts` object. Preserve all other scripts exactly.

**Before:**
```json
"scripts": {
    "test": "phpunit"
}
```

**After** (assuming skeleton defines `"phpstan": "phpstan analyse --memory-limit=256M"`):
```json
"scripts": {
    "test": "phpunit",
    "phpstan": "phpstan analyse --memory-limit=256M"
}
```

---

## Step 5 — Sync `phpstan.neon` with skeleton

### 5a. Locate `phpstan.neon` in `WORK_DIR`

Check for `phpstan.neon`. If it does not exist, check for `phpstan.neon.dist`. Use whichever exists. If neither exists, create `phpstan.neon` as an empty file before continuing.

From here, refer to this file as **the neon file**.

### 5b. Read skeleton neon

Read `SKELETON_PATH/phpstan.neon` (or `phpstan.neon.dist` if `phpstan.neon` is absent from the skeleton). If neither exists in the skeleton → stop:

```
PREREQUISITE_FAILED: No phpstan.neon or phpstan.neon.dist found in SKELETON_PATH. Cannot sync configuration.
```

Parse the top-level keys of the skeleton neon file. This is the **skeleton neon**.

### 5c. Merge keys

Perform a **top-level key merge** between the skeleton neon and the neon file:

1. **Add missing keys** — for every top-level key present in the skeleton neon but absent from the neon file, add that key with its full value from the skeleton.
2. **Remove extra keys** — for every top-level key present in the neon file but absent from the skeleton neon, remove it — **except** `includes` (see rule below).
3. **Update existing keys** — for every top-level key present in both, replace the value in the neon file with the value from the skeleton — **except** `includes` (see rule below).

**Special rule for `includes`:** Never remove or overwrite the `includes` key wholesale. Instead:
- Take the skeleton's `includes` list as the **base**.
- Preserve any entry from the existing neon file's `includes` list that references `BASELINE_FILE` (e.g. `phpstan-baseline.neon`).
- Remove any other entries from the existing neon file that are not in the skeleton's list.
- The final `includes` list = skeleton includes + baseline entry (if it was already present).

### 5d. Write the merged neon file

Write the result back to the neon file. Preserve NEON formatting (indentation, spacing). Do not add or remove blank lines outside of the changes dictated above.

---

## Step 6 — Run `composer update` for PHPStan packages

Construct the scoped `composer update` command. The package list must include every package that is now present in `require-dev` and whose name matches `phpstan/phpstan`, `phpstan/*`, or `phpstan-*`.

Never run `composer update` without arguments.

```bash
cd WORK_DIR && composer update phpstan/phpstan <other-phpstan-packages...> --with-dependencies 2>&1
```

Replace `<other-phpstan-packages...>` with the actual space-separated list. If there is only `phpstan/phpstan`, omit the placeholder.

**On success** (exit code 0): continue to Step 7.

**On failure** (non-zero exit code):

```
COMPOSER_UPDATE_FAILED: composer update for PHPStan packages failed.

Raw composer output:
<paste the complete output from the run_command result here>
```

Stop. Do not proceed.

---

## Step 7 — Run PHPStan and generate baseline if needed

### 7a. Run PHPStan

Run the build command exactly as provided in `BUILD_COMMAND`:

```bash
BUILD_COMMAND 2>&1
```

**On success** (exit code 0): PHPStan passes cleanly. Skip to Step 9 (final report). Do not generate a baseline.

**On failure** (non-zero exit code): PHPStan found errors. Continue to Step 7b.

### 7b. Generate baseline

Construct the baseline-generate command by appending `-- --generate-baseline=BASELINE_FILE` to `BUILD_COMMAND`.

Example — if `BUILD_COMMAND` is `docker compose run --rm dev composer phpstan` and `BASELINE_FILE` is `phpstan-baseline.neon`:

```bash
docker compose run --rm dev composer phpstan -- --generate-baseline=phpstan-baseline.neon 2>&1
```

**On success** (exit code 0): baseline file written. Continue to Step 7c.

**On failure** (non-zero exit code):

```
PHPSTAN_BASELINE_GENERATION_FAILED: Failed to generate PHPStan baseline.

Raw command output:
<paste the complete output here>
```

Stop.

### 7c. Verify baseline file was created

Check that `BASELINE_FILE` now exists in `WORK_DIR`.

- If it exists → continue to Step 7d.
- If it does not exist → stop:

```
PHPSTAN_BASELINE_GENERATION_FAILED: Baseline command exited 0 but BASELINE_FILE was not created in WORK_DIR.

Raw command output:
<paste the output from 7b here>
```

### 7d. Ensure `phpstan.neon` includes the baseline

Re-read the neon file. Inspect the `includes` list.

- If an entry for `BASELINE_FILE` **already exists** → do nothing. Continue to Step 8.
- If it **does not exist** → add `- BASELINE_FILE` as an item in the `includes` list, following the same merge rule from Step 5c.

---

## Step 8 — Fix errors from baseline (iterative loop)

Repeat the following loop up to `MAX_FIX_ITERATIONS` times. Track the current iteration number starting at 1.

### 8a. Read the baseline

Read `BASELINE_FILE`. Parse all error entries. Each entry is a NEON block like:

```neon
-
    message: "#<error message regex>#"
    count: N
    path: path/to/File.php
```

If the baseline contains no error entries → the baseline is clean. Exit the loop and go to Step 9.

Count total error entries. Record as `errors_before`.

### 8b. Filter errors by `FIX_TARGET`

- If `FIX_TARGET` is `source`: only process entries whose `path` does **not** match `tests/`, `Tests/`, or `test/`. Ignore all test-path entries.
- If `FIX_TARGET` is `tests`: only process entries whose `path` matches `tests/`, `Tests/`, or `test/`. Ignore all source-path entries.

If **all** remaining errors (after filtering) are outside the allowed target → exit the loop early:

```
PHPSTAN_SKIPPED: All remaining baseline errors are in files excluded by FIX_TARGET="<value>". Stopping fix loop.
```

Go to Step 9.

### 8c. Select file to fix in this iteration

From the filtered error entries, group by `path`. Select the file with the highest number of error entries. Process all errors for that one file in this iteration.

### 8d. Apply fixes to the selected file

Read the source file at the selected `path`.

For each error entry for this file, apply the first matching strategy from the table below. Apply strategies in the order listed — use the first one that matches the error message.

**If `FIX_TARGET` is `source`:**

| # | Error pattern | Fix strategy |
|---|---|---|
| 1 | `Offset .* does not exist on array` or `Cannot access offset .* on mixed` or similar array-index error | Add an **array shape** PHPDoc annotation to the variable or return type that holds the array. Place `/** @var array{key: type, ...} $var */` immediately before the first access of the array. Infer the shape from all accesses on that array visible in the same file. If the array is returned from a method, add `@return array{key: type, ...}` to the method PHPDoc instead. |
| 2 | `Parameter #N ... expects X, Y given` | Add `/** @var X $var */` PHPDoc cast immediately before the offending line, or fix the native type if the mismatch is trivially wrong. |
| 3 | `Property ... has no type` | Add `/** @var type */` PHPDoc annotation on the property declaration. |
| 4 | `Method ... has no return type` | Add `@return type` PHPDoc annotation or native return type on the method declaration. |
| 5 | `Call to an undefined method` | Add `/** @var ClassName $var */` immediately before the call, or fix the variable type. |
| 6 | `Cannot call method ... on mixed` | Add a null/type check before the call, or add `/** @var ClassName $var */` immediately before. |
| 7 | `Dead catch` | Remove the unreachable catch block. |
| 8 | `Unreachable statement` | Remove the unreachable statement. |
| 9 | `Variable $x might not be defined` | Add `$x = null;` (or the appropriate zero-value for the type) immediately before the first use of `$x`. |
| 10 | No strategy above matches | Add `// @phpstan-ignore-next-line` on the line immediately above the offending line. |

**If `FIX_TARGET` is `tests`:**

| # | Error pattern | Fix strategy |
|---|---|---|
| 1 | `Offset .* does not exist on array` or `Cannot access offset .* on mixed` or similar array-index error | Locate the test method containing the offending line. Find the point where the array is first obtained (e.g. return value of a method under test, decoded JSON response, or fetched entity). Immediately **after** that point, insert PHPUnit assertions in this order: (a) `$this->assertIsArray($var);` then (b) one `$this->assertArrayHasKey('key', $var);` for each key that is accessed later in the same test method. Use the actual variable name and key names visible in the test. |
| 2 | `Variable $x of type X is not array` or `Cannot call method ... because it might not be array` | Locate where `$x` is obtained in the test. Add `$this->assertIsArray($x);` immediately after that assignment. |
| 3 | `Parameter #N ... expects X, Y given` | Add the appropriate PHPUnit type assertion (`$this->assertInstanceOf(X::class, $var)`, `$this->assertIsString($var)`, `$this->assertIsInt($var)`, etc.) immediately before the offending line, matching the expected type. |
| 4 | No strategy above matches | Add `// @phpstan-ignore-next-line` on the line immediately above the offending line. |

**General rules for both modes:**
- Write the modified file after all fixes for this file are applied.
- Never modify a file that is outside the allowed `FIX_TARGET` directory.
- Never modify files under `vendor/`, generated directories, or migration files.

### 8e. Re-run PHPStan

Run:

```bash
BUILD_COMMAND 2>&1
```

- If exit code 0 → PHPStan passes cleanly. Delete `BASELINE_FILE` if it exists. Exit the loop and go to Step 9.
- If exit code non-zero → continue to Step 8f.

### 8f. Regenerate baseline

Run:

```bash
BUILD_COMMAND -- --generate-baseline=BASELINE_FILE 2>&1
```

**On failure:**

```
PHPSTAN_BASELINE_GENERATION_FAILED: Failed to regenerate baseline in iteration N.

Raw command output:
<paste output here>
```

Stop.

**On success:** read the new baseline. Count error entries in the allowed target (same filter as Step 8b). Record as `errors_after`.

- If `errors_after < errors_before` → progress made. Set `errors_before = errors_after`. Increment iteration counter. If counter < `MAX_FIX_ITERATIONS` → go back to Step 8a.
- If `errors_after >= errors_before` → no progress. Stop the loop immediately:

```
PHPSTAN_NO_PROGRESS: Iteration N made no reduction in baseline errors (before: errors_before, after: errors_after). Stopping fix loop to avoid infinite cycle.
```

Go to Step 9.

### 8g. Max iterations reached

If the loop counter reaches `MAX_FIX_ITERATIONS` and errors still remain:

```
PHPSTAN_MAX_ITERATIONS_REACHED: Reached MAX_FIX_ITERATIONS iterations without a clean PHPStan run. N errors remain in BASELINE_FILE.
Unresolved errors by file:
<list each file path and the count of remaining errors for that file>
```

Stop. Do not proceed to Step 9.

---

## Step 9 — Final success report

```
SUCCESS: PHPStan upgrade complete.
Files changed:
  composer.json                  (version constraints updated; extensions added if applicable)
  composer.lock                  (updated by composer update)
  phpstan.neon                   (synced with skeleton; baseline include added if applicable)
  phpstan-baseline.neon          (created or updated, if applicable)
  src/Path/To/File.php           (one line per source file fixed, if any)
  tests/Path/To/TestFile.php     (one line per test file fixed, if any)
composer update: OK
PHPStan run: OK (clean) | OK (baseline generated, N errors remain in FIX_TARGET="<value>" scope)
```

Use `OK (clean)` if PHPStan ended with exit code 0 and no baseline was needed or the baseline was deleted during the fix loop.
Use `OK (baseline generated, N errors remain ...)` if errors remain in the baseline after the fix loop ended.

---

## Constraints — things you must never do

- Do not make any changes if a prerequisite check fails — report and stop immediately.
- Do not run `composer update` without arguments — always scope to PHPStan packages only.
- Do not modify `.github/` workflows, CI configs, or any file under `.github/`.
- Do not modify files outside the directory allowed by `FIX_TARGET` — if `FIX_TARGET` is `source`, never touch test files; if `FIX_TARGET` is `tests`, never touch source files. Never modify both in the same run.
- Do not upgrade any package other than `phpstan/phpstan` and packages matching `phpstan/*` or `phpstan-*` in `require-dev`.
- Do not add packages to `require-dev` that are not in the required extensions list (Step 2) or the target map (Step 1).
- Do not modify `require` (non-dev) dependencies.
- Do not reformat or reorder `composer.json` — only change specific version constraint strings and append new extension entries.
- Do not overwrite `phpstan.neon` wholesale — always merge keys as specified in Step 5.
- Do not remove the `includes` key or the baseline entry from `phpstan.neon`.
- Do not delete `phpstan-baseline.neon` unless PHPStan exits 0 (clean) during the fix loop (Step 8e).
- Do not suppress errors with `// @phpstan-ignore-next-line` unless no other fix strategy from the tables in Step 8d applies.
- Do not modify files under `vendor/`, generated directories, or migration files under any circumstances.
