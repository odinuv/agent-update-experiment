# Agent Instructions: Migrate Symfony Application from Apache to RoadRunner

## Prerequisites and Hard Stop

Before doing anything else, open `Dockerfile` and check the `FROM` line of the `base` stage.

- If it contains `php:X.Y-apache` → continue with these instructions.
- If it does NOT contain `-apache` → **stop immediately** and report: "This service does not use Apache. Migration skipped."
- If there is no `Dockerfile` at all → **stop immediately** and report: "No Dockerfile found. This does not appear to be an application."

Extract the PHP version from the current `FROM php:X.Y-apache` line (e.g. `8.2`). Then read the PHP version from `<SKELETON_PATH>/Dockerfile`. If the two versions do not match → **stop immediately** and report: "PHP version mismatch: application uses PHP X.Y, skeleton requires PHP A.B. Manual review needed before migration."

---

## Context

These instructions migrate a Symfony application from Apache (`php-apache` Docker image) to RoadRunner (`php-cli` + RoadRunner server). The target layout is defined by a reference skeleton checkout. Its local path on disk will be provided as `<SKELETON_PATH>` on input. Read files from it directly when the instructions say so.

You will change these files:
- `Dockerfile`
- `composer.json`
- `config/packages/monolog.yaml`
- `config/services.yaml`
- `docker/php.ini`

You will create these new files:
- `docker/.rr.yaml`
- `docker/.rr.dev.yaml`
- `config/packages/nyholm_psr7.yaml`
- `src/Roadrunner/LogsHandlerFactory.php`
- `src/Roadrunner/RoadrunnerLogsHandler.php`
- `bin/app-entrypoint.sh` (only if it does not already exist)

You will delete these files:
- `docker/apache2/ports.conf`
- `docker/apache2/sites-enabled/app.conf`
- `docker/apache2/` directory (if empty after deletes above)
- `config/routes/framework.yaml`

---

## Step 1 — Read the Skeleton's Current State

Read the following files from the skeleton directory provided on input (referred to below as `<SKELETON_PATH>`) and keep them in memory:

- `Dockerfile`
- `composer.json`
- `docker/.rr.yaml`
- `docker/.rr.dev.yaml`
- `docker/php.ini`
- `bin/app-entrypoint.sh`
- `config/packages/monolog.yaml`
- `config/packages/nyholm_psr7.yaml`
- `config/services.yaml`
- `src/Roadrunner/LogsHandlerFactory.php`
- `src/Roadrunner/RoadrunnerLogsHandler.php`

---

## Step 2 — Update Dockerfile

### 2a. Add RoadRunner build stage

At the very top of the file, before the existing `FROM` line, insert a new stage that copies the RoadRunner binary. Use the exact image tag from the skeleton Dockerfile at `<SKELETON_PATH>/Dockerfile`:

```dockerfile
FROM ghcr.io/roadrunner-server/roadrunner:<SKELETON_VERSION> AS roadrunner
```

### 2b. Change the base PHP image

Change the `base` stage FROM line from:
```dockerfile
FROM php:X.Y-apache AS base
```
To:
```dockerfile
FROM php:X.Y-cli AS base
```

Keep the same PHP version (`X.Y`) that is already in the application's Dockerfile. Only the image variant changes from `-apache` to `-cli`.

### 2c. Update ENV variables

Remove these lines (Apache-specific):
```
ENV APACHE_RUN_USER=...
ENV APACHE_RUN_GROUP=...
```

Update `DD_PHP_TRACER_VERSION` to the value in `<SKELETON_PATH>/Dockerfile`.

Add the following lines (copy from `<SKELETON_PATH>`, preserve the `$APP_USER_NAME` etc. references as-is):
```dockerfile
ENV APP_USER_NAME=$APP_USER_NAME
ENV APP_USER_UID=$APP_USER_UID
ENV APP_USER_GID=$APP_USER_GID
```

Add the php-extension-installer COPY line immediately after the ENV block (copy from `<SKELETON_PATH>`):
```dockerfile
COPY --from=ghcr.io/mlocati/php-extension-installer /usr/bin/install-php-extensions /usr/local/bin/
```

### 2d. Add `jq` to apt-get install

In the `apt-get install` block, add `jq` to the list of packages.

### 2e. Replace PHP extension installation and composer install

Remove the old block:
```dockerfile
RUN docker-php-ext-install sockets pdo_mysql pcntl \
 && curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin/ --filename=composer
```

Replace with a call to `install-php-extensions` that installs `@composer` plus all extensions that were in the old block. Append `sockets` if it was not already listed (RoadRunner requires it). Example:

```dockerfile
&& install-php-extensions @composer pdo_mysql pcntl sockets
```

Use the format from `<SKELETON_PATH>/Dockerfile` for this line (it is chained with `&&` as part of the `apt-get` RUN block). **Do not add or remove any PHP extensions beyond adding `sockets`.**

### 2f. Remove Apache configuration block

Delete the entire block:
```dockerfile
RUN a2enmod rewrite \
 && a2enmod brotli \
 ...
 && rm -rf /etc/apache2/sites-enabled \
 && pecl config-set php_ini /usr/local/etc/php.ini
COPY ./docker/apache2 /etc/apache2/
```

### 2g. Add RoadRunner installation

In place of the removed Apache block, add (copy from `<SKELETON_PATH>`):
```dockerfile
# install roadrunner
COPY --from=roadrunner /usr/bin/rr /usr/local/bin/rr
COPY docker/.rr.yaml /code/
```

### 2h. Update CMD

Change:
```dockerfile
CMD ["apache2-foreground"]
```
To:
```dockerfile
CMD ["rr", "serve"]
```

The `ENTRYPOINT` line remains unchanged.

### 2i. Update the dev stage

In the `FROM base AS dev` stage:

Replace:
```dockerfile
RUN pecl install xdebug \
 && docker-php-ext-enable xdebug
```
With:
```dockerfile
RUN install-php-extensions xdebug
```

Add a CMD override after `USER $APP_USER_NAME`:
```dockerfile
CMD ["rr", "serve", "-c", "docker/.rr.dev.yaml", "-w", "."]
```

---

## Step 3 — Check `bin/app-entrypoint.sh`

If the file `bin/app-entrypoint.sh` exists in the target service → leave it untouched.

If it does NOT exist → copy it exactly from `<SKELETON_PATH>`.

---

## Step 4 — Add RoadRunner Config Files

Create `docker/.rr.yaml` by copying the file exactly from `<SKELETON_PATH>`.

Create `docker/.rr.dev.yaml` by copying the file exactly from `<SKELETON_PATH>`.

---

## Step 5 — Update composer.json (targeted changes only)

Make only these changes. Do not touch anything else in `composer.json` — do not update Symfony, PHPUnit, PHPStan, or any other existing packages.

### 5a. Add new required packages

In the `require` section, add the following two packages. Use the exact version constraints from `<SKELETON_PATH>/composer.json`:

- `roadrunner-php/app-logger`
- `runtime/roadrunner-symfony-nyholm`

### 5b. Update `keboola/cors` constraint

Update `keboola/cors` to the version constraint used in the skeleton (check `<SKELETON_PATH>/composer.json` for the current value).

### 5c. Add `@post-install-cmd` to the `ci` script

In `scripts.ci`, add `"@post-install-cmd"` as the second item (after `@composer validate`), if it is not already present.

---

## Step 6 — Run composer update (targeted)

Run:
```bash
composer update roadrunner-php/app-logger runtime/roadrunner-symfony-nyholm keboola/cors --with-dependencies
```

This updates only the packages added or changed in Step 5. **Do not run `composer update` without arguments** — that would update everything, which is out of scope for this task.

---

## Step 7 — Add nyholm_psr7 Config

Create `config/packages/nyholm_psr7.yaml` by copying the file exactly from `<SKELETON_PATH>`.

---

## Step 8 — Update Monolog Configuration

Open `config/packages/monolog.yaml` and apply the following changes. Use `<SKELETON_PATH>/config/packages/monolog.yaml` as reference for exact YAML formatting.

### In `when@dev` handler `main`

Change `type: stream` / `path: php://stdout` to:
```yaml
type: service
id: app.main_logs_handler
```

### In `when@test` handler `main`

Apply the same change as above.

### In `when@prod` handler `stdout`

Replace:
```yaml
type: stream
path: php://stdout
formatter: monolog.formatter.json
```
With:
```yaml
type: service
id: app.main_logs_handler
```

Also add `messenger` to the channel filter lists where `security` appears. Use `<SKELETON_PATH>/config/packages/monolog.yaml` as the exact reference for which filter lines to update.

---

## Step 9 — Update services.yaml

Add the following service definitions at the end of `config/services.yaml`. Copy exactly from `<SKELETON_PATH>/config/services.yaml`:

```yaml
    app.main_logs_handler.factory:
        class: App\Roadrunner\LogsHandlerFactory
        arguments:
            $appRuntime: '%env(default::APP_RUNTIME)%'

    app.main_logs_handler:
        class: Monolog\Handler\AbstractProcessingHandler
        factory: ['@app.main_logs_handler.factory', 'createHandler']
        calls:
            - ['setFormatter', ['@monolog.formatter.json']]
```

Keep the `App\Roadrunner` namespace for these classes. Do not change it.

---

## Step 10 — Add RoadRunner Source Classes

### 10a. `src/Roadrunner/LogsHandlerFactory.php`

Copy from `<SKELETON_PATH>` exactly. Keep the `App\Roadrunner` namespace as-is.

### 10b. `src/Roadrunner/RoadrunnerLogsHandler.php`

Copy from `<SKELETON_PATH>` exactly. Keep the `App\Roadrunner` namespace as-is.

---

## Step 11 — Update docker/php.ini

Remove the following line if present (this directive was removed in PHP 8.4):

```ini
session.sid_bits_per_character = 5
```

Make no other changes to `php.ini`.

---

## Step 12 — Remove Apache Config Files and Routes

Delete:
- `docker/apache2/ports.conf`
- `docker/apache2/sites-enabled/app.conf`
- `docker/apache2/` (if the directory is now empty)
- `config/routes/framework.yaml`

Add `.git/` to `.dockerignore` if it is not already listed there.

---

## Step 13 — Verify

Run the test command provided by the calling system and report the result.

If the build fails, diagnose as follows before giving up:
- **Unknown PHP ini directive** → remove that directive from `docker/php.ini`.
- **Missing PHP extension** → you missed an extension in Step 2e; add it to the `install-php-extensions` line.
- **Composer dependency conflict** → run `composer update` again with the failing package appended.

Do not run application-level tests. A successful build is the definition of done for this task.
