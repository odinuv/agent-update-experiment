# Agent Instructions: PHP Version Update

## Input Parameters

You will receive the following parameters before you start:

| Parameter | Example | Description |
|-----------|---------|-------------|
| `TARGET_PHP_VERSION` | `8.4` | The PHP version to update to |
| `WORK_DIR` | `/code/apps/my-service` | Absolute path to the root of the component being updated (contains `composer.json`) |
| `REPO_TYPE` | `standalone-app` | One of: `standalone-app`, `monorepo-app`, `monorepo-library` |
| `BUILD_COMMAND` | `docker build --target app -t test .` | The exact command to validate the build; run it from `WORK_DIR` |
| `SKELETON_PATH` | `/path/to/reference-skeleton` | Absolute path to the read-only reference skeleton checkout |

All file reads and writes happen inside `WORK_DIR` unless stated otherwise.

When reading files from the skeleton, use the full path `SKELETON_PATH/<relative-path>` explicitly — never fetch skeleton files over the network.

---

## Step 1 – Read the current state

Read the following files and extract the values listed. You will need them for decisions in later steps.

**From `composer.json`** (`WORK_DIR/composer.json`):
- Current PHP constraint from `require.php`, e.g. `^8.2` → current minimum = `8.2`

**From `Dockerfile`** (`WORK_DIR/Dockerfile`), if it exists:
- The PHP base image version, e.g. from `FROM php:8.3-cli AS base` → Dockerfile PHP = `8.3`
- Whether the app uses **RoadRunner** or **Apache**:
  - RoadRunner: Dockerfile contains `FROM ghcr.io/roadrunner-server/roadrunner:... AS roadrunner` and/or `CMD ["rr", "serve"]`
  - Apache: Dockerfile contains `apache` in the base image (e.g. `FROM php:8.3-apache`) or references `apache2` or `APACHE_RUN_USER`
  - If neither pattern matches, treat it as RoadRunner-style (custom entrypoint)
- Current RoadRunner version, e.g. from `FROM ghcr.io/roadrunner-server/roadrunner:2023.3 AS roadrunner` → `2023.3`
- Current DD tracer version, e.g. from `ENV DD_PHP_TRACER_VERSION=0.98.0` → `0.98.0`
- Whether `install-php-extensions` installer is present: look for `COPY --from=ghcr.io/mlocati/php-extension-installer`

**Read the current skeleton Dockerfile** from `SKELETON_PATH/Dockerfile`. Do not fetch it over the network.

Extract from it:
- Skeleton PHP version (e.g. `8.4`)
- Skeleton RoadRunner version (e.g. `2025.1.3`)
- Skeleton DD tracer version (e.g. `1.12.1`)

---

## Step 2 – Determine what needs updating

Evaluate each condition independently:

| Check | Condition requiring update |
|-------|---------------------------|
| **PHP in composer.json** | Current minimum ≠ `TARGET_PHP_VERSION` |
| **PHP in Dockerfile** | Dockerfile PHP ≠ `TARGET_PHP_VERSION` (only if Dockerfile exists) |
| **RoadRunner version** | Current RR version ≠ skeleton RR version (only if app uses RoadRunner) |
| **DD tracer version** | Current DD version ≠ skeleton DD version (only if Dockerfile exists) |
| **`install-php-extensions` installer** | Installer line is missing from Dockerfile (only if Dockerfile exists and app uses RoadRunner) |

If **none** of these conditions require an update, stop and report:
```
NOTHING_TO_DO: All versions are already at the target. No changes made.
```

### Apache check (fail fast)

If the app uses **Apache** (detected in Step 1):

Stop immediately and report:
```
PREREQUISITE_REQUIRED: This application uses Apache as its web server.
The target runtime for this task is RoadRunner. An Apache→RoadRunner migration
must be completed before the PHP version update can proceed.
This agent cannot perform that migration.
```

Do **not** make any file changes.

---

## Step 3 – Update `composer.json`

If PHP in composer.json requires update (Step 2):

Change the `"php"` constraint in the `"require"` section to `"^TARGET_PHP_VERSION"`.

Example: `"php": "^8.2"` → `"php": "^8.4"`

Do **not** change any other package constraints.

---

## Step 4 – Update the Dockerfile

If no Dockerfile exists in `WORK_DIR`, skip this step entirely.

### For `standalone-app`

Apply the following changes. Each sub-step is independent — apply only those where the current value differs from the target value.

**4a. PHP base image version**

Find `FROM php:X.Y-cli AS base` and change the version to `TARGET_PHP_VERSION`.

**4b. RoadRunner version** (only if RR version requires update)

Find `FROM ghcr.io/roadrunner-server/roadrunner:X.Y.Z AS roadrunner` and update the version to match the skeleton RR version.

**4c. DD tracer version** (only if DD version requires update)

Find `ENV DD_PHP_TRACER_VERSION=X.Y.Z` and update the value to match the skeleton DD version.

**4d. `install-php-extensions` installer** (only if the line is missing)

Add the following line after the last `ARG`/`ENV` block in the `base` stage and before `WORKDIR /tmp/`:
```dockerfile
COPY --from=ghcr.io/mlocati/php-extension-installer /usr/bin/install-php-extensions /usr/local/bin/
```

**4e. PHP extension installation block** (only if installer was just added in 4d)

If the Dockerfile still installs PHP extensions and Composer using the old pattern — meaning it uses `docker-php-ext-install`, `pecl install`, or a separate `curl` command to install Composer — replace that pattern with `install-php-extensions`.

Specifically:
- Remove any standalone `RUN docker-php-ext-install ...` lines
- Remove any `RUN pecl install ... && docker-php-ext-enable ...` lines in the `base` stage
- Remove any `RUN curl ... getcomposer.org ...` lines
- Append `&& install-php-extensions @composer <ext1> <ext2> ...` to the end of the `apt-get install` `RUN` block, where `<ext1> <ext2> ...` are all extensions previously installed by those removed lines, plus `@composer`

Preserve any extensions in the existing Dockerfile that are not in the skeleton (e.g. `pcntl`, `zip`) — include them in the `install-php-extensions` call.

**4f. xdebug in `dev` stage** (only if installer was just added in 4d)

If the `dev` stage installs xdebug using `pecl install xdebug && docker-php-ext-enable xdebug`, replace the entire pattern with:
```dockerfile
RUN install-php-extensions xdebug
```

**App-specific lines**: Any `RUN`, `COPY`, `ENV`, or `ARG` lines that are present in the existing Dockerfile but not in the skeleton are app-specific. Keep them exactly as they are unless they were explicitly targeted by a sub-step above.

### For `monorepo-app` or `monorepo-library`

**Do not restructure the Dockerfile and do not apply the skeleton.**

The monorepo has its own Dockerfile conventions. Only update values that are directly tied to the component identified by `WORK_DIR`.

Find lines in the Dockerfile that set the PHP version for this specific component. These are typically build arguments passed for this component's service, for example:
```yaml
args:
  PHP_VERSION: "8.2"
```
or an `ARG PHP_VERSION=8.2` line scoped to this component's build target.

Update only those occurrences to `TARGET_PHP_VERSION`.

**Do not** change PHP version references that belong to other components in the same monorepo.

---

## Step 5 – Update docker-compose files

Find all files in `WORK_DIR` whose filename matches `docker-compose*.yml` or `docker-compose*.yaml`.

For each file found, search for PHP version references tied to this component. Update only those occurrences to `TARGET_PHP_VERSION`.

Patterns to update:
```
PHP_VERSION: "8.2"     →  PHP_VERSION: "8.4"
PHP_VERSION=8.2        →  PHP_VERSION=8.4
php:8.2-cli            →  php:8.4-cli
```

**Monorepo only**: A docker-compose file may contain services for multiple components. Update only the service(s) whose `working_dir` or `context` corresponds to `WORK_DIR`. Leave all other services unchanged.

---

## Step 6 – Run `composer update`

Run the following command in `WORK_DIR`:

```bash
composer update --prefer-dist --no-interaction 2>&1
```

### If `composer update` succeeds

Continue to Step 7.

### If `composer update` fails

Print the full raw output of the failed command, then stop and report:

```
COMPOSER_UPDATE_FAILED: composer update failed due to package version conflicts.
The raw composer output is above.
A package-update agent should be started to resolve the conflicts before the PHP update can proceed.
```

Do **not** attempt to fix the conflicts yourself.

---

## Step 7 – Validate the build

Run the `BUILD_COMMAND` parameter exactly as provided, from `WORK_DIR`:

```bash
<BUILD_COMMAND> 2>&1
```

### If the build succeeds

Report:
```
SUCCESS: PHP update complete.
composer.json PHP constraint: ^OLD_VERSION → ^TARGET_PHP_VERSION
Files changed: <list every file you modified>
composer update: OK
Build validation: OK
```

### If the build fails

Print the full raw build output, then stop and report:

```
DOCKER_BUILD_FAILED: The build failed after the PHP update.
The raw build output is above.
```

---

## Constraints — things you must never do

- Do not change any package version constraints in `composer.json` other than `"php"`.
- Do not run `composer install`, only `composer update`.
- Do not modify `.github/` workflows, Terraform files, or any CI pipeline configs.
- Do not modify `phpstan.neon`, `phpunit.xml.dist`, or any test source files.
- Do not restructure a monorepo Dockerfile to match the skeleton.
- Do not update PHP version references in a monorepo that belong to other components.
- Do not make any changes if the Apache check fails — report and stop immediately.
- If a file does not exist (e.g. no Dockerfile for a library), skip its step without error.
