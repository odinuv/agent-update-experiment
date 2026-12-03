# Agent Instructions: Third-Party Dependency Upgrade

## Input Parameters

| Parameter | Example | Description |
|-----------|---------|-------------|
| `WORK_DIR` | `/repo/example-service` | Absolute path to the component root (where `composer.json` lives) |
| `BUILD_COMMAND` | `docker build -t app-test .` | Command used to validate the built image after update |
| `SKELETON_PATH` | *(Optional — not used by this task)* | Path to the local skeleton checkout; not referenced in this task |

> All file reads and writes happen inside `WORK_DIR` unless stated otherwise.
>
> **IMPORTANT**: When calling `read_file` or `write_file`, always pass **relative paths** (e.g. `composer.json`, `Dockerfile`) — never pass the full absolute path. The tools automatically resolve paths relative to `WORK_DIR`.
>
> When reading files from the skeleton, use the full path `SKELETON_PATH/<relative-path>` explicitly.

---

## Prerequisites and Hard Stop

Before touching any file, perform the following check. If it fails, stop immediately and emit the token shown — do **not** proceed to any step.

### P1 — `composer.json` exists

Read the file `composer.json`.  
If the file does not exist:

```
PREREQUISITE_FAILED: composer.json not found in WORK_DIR. Cannot proceed.
```

---

## Step 1 — Run `composer update` excluding protected vendor groups

Run the following command from `WORK_DIR`:

```bash
composer update \
  --no-interaction \
  --with-all-dependencies \
  $(composer show --name-only 2>/dev/null \
    | grep -v '^keboola/' \
    | grep -v '^symfony/' \
    | grep -v '^doctrine/' \
    | tr '\n' ' ') \
  2>&1
```

**What this does:** Updates only packages that are *not* in the `keboola/*`, `symfony/*`, or `doctrine/*` namespaces. All transitive dependencies of those packages are updated as well, subject to the version constraints already present in `composer.json`. Packages in the excluded namespaces may still receive patch or minor updates if their existing `composer.json` constraints allow it — this is expected and fine.

**What this must NOT do:**
- Must not modify `composer.json` — only `composer.lock` is expected to change.
- Must not modify any PHP source file, Dockerfile, or configuration file.

**On success** (exit code 0, output contains `Lock file operations` or `Nothing to install, update or remove`): continue to Step 2.

**On failure** (non-zero exit code):

Check the output for the following known unrecoverable error pattern:

> `requires PHP extension <ext> * -> the requested PHP extension <ext> is missing from your system`

If this pattern is present: this is a genuine platform mismatch between the host environment and the project's requirements. Do **not** attempt to work around it with `--ignore-platform-reqs` or any other flag. Emit:

```
COMPOSER_UPDATE_FAILED: composer update failed due to a missing PHP extension. This is a real platform issue that must be resolved before the update can proceed.
```

Raw composer output:
<paste the complete output from the run_command result here>

For any other non-zero exit:

```
COMPOSER_UPDATE_FAILED: composer update exited with a non-zero exit code.
```

Raw composer output:
<paste the complete output from the run_command result here>

---

## Step 2 — Run `composer outdated` and capture the report

Run:

```bash
composer outdated --no-interaction --direct 2>&1
```

This lists all **direct** dependencies (from `require` and `require-dev`) that have newer versions available than what is currently allowed by the version constraints in `composer.json`.

Capture the full output. It will be included verbatim in the final success report.

**Note on exit code:** `composer outdated` exits with a non-zero code when outdated packages are found. This is normal and expected. Only treat it as a failure if the output contains `[RuntimeException]` or `[InvalidArgumentException]` instead of a package list.

If the output contains `[RuntimeException]` or `[InvalidArgumentException]`:

```
COMPOSER_OUTDATED_FAILED: composer outdated returned an unexpected error.
```

Raw composer output:
<paste the complete output from the run_command result here>

**Filtering for the report:** From the full output, identify any lines where the package name starts with `keboola/`, `symfony/`, or `doctrine/`. These are managed by separate dedicated tasks and must be listed separately in the final report as out-of-scope, not as action items.

---

## Step 3 — Build validation

Run the `BUILD_COMMAND` exactly as specified in the input parameters:

```bash
<BUILD_COMMAND> 2>&1
```

**On success** (exit code 0): continue to Step 4.

**On failure** (non-zero exit code): emit the following and stop. Do **not** attempt to modify any file (including `Dockerfile`, `php.ini`, or any configuration file) to work around the failure.

```
DOCKER_BUILD_FAILED: Build validation failed after composer update.
```

Raw build output:
<paste the complete output from the run_command result here>

---

## Step 4 — Final Success Report

Emit the following block, filling in all placeholders:

```
SUCCESS: Third-party dependency upgrade complete.
Files changed: composer.lock
composer update: OK
Build validation: OK

--- composer outdated (direct dependencies, post-update) ---
<paste the full raw output of `composer outdated --no-interaction --direct` here>

--- Packages skipped (out of scope for this task) ---
The following outdated packages belong to excluded vendor groups and must be handled by their respective dedicated tasks:
<list each keboola/*, symfony/*, doctrine/* line from the composer outdated output here, or write "None detected" if none appeared>
```

---

## Constraints — things you must never do

- Do not make any changes if a prerequisite check fails — report and stop immediately.
- Do not run `composer update` without arguments; always pass the explicit package list that excludes `keboola/*`, `symfony/*`, and `doctrine/*`.
- Do not modify `composer.json` — only `composer.lock` should change as a result of this task.
- Do not modify `Dockerfile`, `php.ini`, or any infrastructure or configuration file under any circumstances, including build failures.
- Do not modify `.github/` workflows, CI configs, or test source files.
- Do not modify any `src/` or `tests/` PHP source files — this task touches only `composer.lock`.
- Do not use `--ignore-platform-reqs` or any other flag to bypass platform requirement errors — report them as failures.
- Do not remove or add entries to `bundles.php`, `services.yaml`, or any Symfony configuration file.
- Do not attempt any self-correction or retry on build failures — report and stop.
