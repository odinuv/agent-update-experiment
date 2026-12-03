# Updating applications with Claude agents

This repository is an experiment in **delegating recurring maintenance of PHP/Symfony applications to LLM coding agents**. Instead of one large "please upgrade everything" prompt, each type of upgrade is captured as a small, self-contained instruction document — a *runbook* — that a weak model can execute deterministically.

The runbooks target PHP/Symfony services built on Keboola's public Composer packages, plus Docker, RoadRunner, PHPUnit, PHPStan, and PHP_CodeSniffer. They assume the agent has three tools: `read_file`, `write_file`, and a shell runner (`run_command`).

---

## The idea

Large upgrade prompts fail in predictable ways: the agent guesses, touches files out of scope, half-applies a change, and reports success. This experiment tests a different structure:

| Principle | How it is enforced |
|---|---|
| **One runbook = one unit of change** | A runbook only edits the files its task owns (e.g. the PHPUnit runbook may touch `tests/` but never `src/`) |
| **Fail before writing, not after** | Every runbook starts with numbered prerequisites (`P1`, `P2`, …) that hard-stop the agent before any file is touched |
| **No open-ended judgment** | Version mappings, class renames, and config fixes are explicit lookup tables; "if *condition* → *action*" rules replace "use your judgment" |
| **Failures are machine-readable** | Every failure path emits a structured token (`COMPOSER_UPDATE_FAILED:`, `BUILD_FAILED:`, …) followed by the raw command output |
| **Success is explicit and auditable** | The final step prints a `SUCCESS:` block listing every changed file and every validation that passed |
| **Scope is fenced** | Each runbook ends with `## Constraints — things you must never do` |

The agent is assumed to be a **weak model**: nothing is left to inference, and every shell command is shown verbatim with `2>&1`.

---

## Repository contents

| File | Task | Primary scope | Key inputs |
|---|---|---|---|
| `php-update-agent-instructions.md` | Bump PHP version across Composer, Dockerfile, docker-compose | `composer.json`, `Dockerfile`, `docker-compose*.yml` | `TARGET_PHP_VERSION`, `REPO_TYPE` |
| `migrate-apache-to-roadrunner.md` | Migrate an Apache-based app to RoadRunner + `php-cli` | Dockerfile, Composer, Monolog, services, `docker/` | `SKELETON_PATH` |
| `agent_instructions_symfony_upgrade.md` | Upgrade `symfony/*` to the LTS/major matching the PHP version | `composer.json`, Symfony configs, `bundles.php` | PHP detected from Dockerfile |
| `agent_instructions_doctrine_upgrade.md` | Upgrade `doctrine/*` to `^3.0` (fallback `^2.0`) and fix BC breaks | Composer, entity/repository sources | `TARGET_DOCTRINE_CONSTRAINT` |
| `agent_instructions_third_party_dep_upgrade.md` | Refresh non-Keboola/non-Symfony/non-Doctrine dependencies | `composer.lock` only | — |
| `agent_instructions_keboola_packages_upgrade.md` | Upgrade `keboola/*` packages (storage client first, then the rest) | Composer, `src/`, `tests/` | — |
| `agent-instructions-api-bundle-upgrade.md` | Upgrade `keboola/api-bundle` incl. auth/bundle wiring | Composer, `bundles.php`, `security.yaml` | — |
| `agent-instructions-phpunit-upgrade.md` | Upgrade PHPUnit and mechanically migrate test sources | Composer, `phpunit.xml*`, `bin/phpunit`, `tests/` | PHP version from Composer |
| `agent-instructions-phpstan-upgrade.md` | Upgrade PHPStan, sync `phpstan.neon`, drive baseline to green | Composer, `phpstan.neon`, baseline, source **or** tests | `FIX_TARGET`, `MAX_FIX_ITERATIONS` |
| `agent-instructions-coding-standard-upgrade.md` | Install `keboola/coding-standard`, run `phpcs`/`phpcbf` to clean | Composer, all PHP sources | `COMPOSER_COMMAND` |
| `agent generation instructions.md` | **Meta-prompt** for authoring new runbooks in the same format | — | A task description |

---

## Recommended execution order

The runbooks are independent documents, but the underlying changes are not. When applying them to one application, run them in this order:

1. **`migrate-apache-to-roadrunner.md`** — only if the Dockerfile still uses `php:*-apache`. The PHP runbook explicitly *stops* on Apache apps, so this must come first for those.
2. **`php-update-agent-instructions.md`** — establishes the PHP target that drives every later version lookup.
3. **`agent_instructions_symfony_upgrade.md`** — target Symfony major is derived from the PHP version.
4. **`agent_instructions_doctrine_upgrade.md`**
5. **`agent_instructions_third_party_dep_upgrade.md`**
6. **`agent_instructions_keboola_packages_upgrade.md`**
7. **`agent-instructions-api-bundle-upgrade.md`**
8. **`agent-instructions-phpunit-upgrade.md`**
9. **`agent-instructions-phpstan-upgrade.md`** — run twice with `FIX_TARGET=source` and `FIX_TARGET=tests`.
10. **`agent-instructions-coding-standard-upgrade.md`** — last, because `phpcbf` reformats everything the earlier steps touched.

Each document is also usable standalone: it re-derives the current state from the repository instead of trusting prior steps.

---

## Anatomy of a runbook

Every document follows the same contract:

1. **Input Parameters** — a table of `Parameter | Example | Description`, always including `WORK_DIR` and `BUILD_COMMAND`, usually `SKELETON_PATH`.
2. **Prerequisites and Hard Stop** — numbered checks (`P1`, `P2`, …). A failure emits `PREREQUISITE_FAILED: <reason>` and makes **no** file changes.
3. **Numbered steps** — `## Step N — <Name>` with `### Na.` sub-steps, before/after code blocks, explicit "preserve this" notes, and decision tables instead of judgment calls.
4. **Error tokens** — any command step defines success and failure paths; failure prints the token on its own line, then the full raw output.
5. **Final success report** — a `SUCCESS:` block with the list of changed files and validation results.
6. **Constraints** — hard prohibitions, repeated at the end so they survive long contexts.

### Shared path convention

All reads/writes use **paths relative to `WORK_DIR`** (e.g. `composer.json`), never absolute paths, because the tools resolve relative to the working directory. Skeleton files are the exception and are always addressed as `SKELETON_PATH/<relative-path>`.

### Token vocabulary

| Token | Meaning |
|---|---|
| `SUCCESS:` | Task complete, build/tests green |
| `PREREQUISITE_FAILED:` | A pre-check failed; nothing was touched |
| `NOTHING_TO_DO:` | Versions already at target |
| `PREREQUISITE_REQUIRED:` | A blocking prerequisite task must run first (e.g. Apache→RoadRunner) |
| `COMPOSER_UPDATE_FAILED:` | Dependency resolution failed; human or package agent needed |
| `DOCKER_BUILD_FAILED:` / `BUILD_FAILED:` | Validation build failed after the change |
| `PHPUNIT_UPGRADE_TESTS_FAILED:` | Tests red after the PHPUnit migration |
| `PHPCS_FIX_LIMIT_EXCEEDED:` | Style loop hit an unrecognized error or its iteration cap |
| `MANUAL_REVIEW_REQUIRED` / `WARNING:` | Non-fatal item the agent could not resolve mechanically |

A runner (human or orchestrator) can therefore gate the pipeline purely on the first line of the agent's report.

---

## How to run a runbook

Give the agent the document **and** a concrete parameter block in the same turn, for example:

```text
Follow the instructions in agent_instructions_symfony_upgrade.md.

WORK_DIR=/repo/example-service
BUILD_COMMAND=docker compose run --rm dev composer ci
SKELETON_PATH=/path/to/reference-skeleton
```

The agent should report with one of the tokens above. Nothing is committed or pushed — all runbooks leave changes as uncommitted working-tree modifications for review.

---

## Invariants shared by all runbooks

- Never run `composer update` without explicit package arguments (the third-party runbook passes an explicit, filtered package list).
- Never modify `.github/` workflows, CI configuration, or infrastructure files unless the task owns them.
- Never modify test sources except in the PHPUnit / PHPStan(`FIX_TARGET=tests`) / keboola-packages tasks.
- Preserve application-specific Dockerfile lines that the skeleton does not contain.
- Stop at the first hard stop; do not "fix forward".
- Do not commit, push, or open a pull request.

---

## Authoring a new runbook

`agent generation instructions.md` is the meta-prompt used to produce these documents. It defines the required section order, the parameter table, the prerequisite/token pattern, the success report, and the content rules (exhaustive "do not change" notes, `SKELETON_PATH` references instead of URLs, `if <condition> → <action>` decision rules, one fix-and-retry allowance).

To add a task, supply it with a task description covering:

- the extra input parameters,
- the conditions that must be hard stops,
- the shell commands and their order,
- which files come from the skeleton vs. are only read in the app,
- what counts as success or failure for each command.

---

## Known limitations

- **Skeleton drift** — several runbooks read target versions from `SKELETON_PATH`. If the skeleton moves ahead of what an app can adopt, the agent will propose an untested target; the fallback rules only cover Symfony, Doctrine, and keboola packages.
- **Weak-model assumptions** — the documents are verbose on purpose. A stronger model can follow them, but they are not optimized for token cost.
- **No shared state** — runbooks do not pass variables to each other. Ordering and re-derivation from the repository are the only coordination mechanism.
- **Build-as-definition-of-done** — most tasks validate with a build or `composer ci`, not application behavior; a green build is not proof of behavioral correctness.
- **Token parsing is external** — the documents emit tokens, but nothing in this repo consumes them; wiring them into a pipeline is left to the caller.

---

## Status

The runbooks are draft artifacts of the experiment and have not yet been validated end-to-end against a real application matrix. Treat them as hypotheses about how much structure a weak agent needs, and record where an agent still guessed.
