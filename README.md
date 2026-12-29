<div align="center">
    <br>
    <a href="https://cycle-orm.dev" target="_blank">
        <picture>
            <source media="(prefers-color-scheme: dark)" srcset="https://github.com/cycle/.github/blob/main/logo/words-vector-dark.svg?raw=true">
            <img width="50%" align="center" src="https://github.com/cycle/.github/blob/main/logo/words-vector-light.svg?raw=true" alt="CycleORM Logo">
        </picture>
    </a>
    <br>
    <br>
</div>

<div align="center">

[![Build Status](https://img.shields.io/endpoint.svg?url=https%3A%2F%2Factions-badge.atrox.dev%2Fcycle%2Fgh-actions%2Fbadge&style=flat-square)](https://github.com/cycle/gh-actions/actions)
[![Software License](https://img.shields.io/github/license/cycle/gh-actions.svg?style=flat-square&color=blue)](LICENSE.md)
[![Commits since latest release](https://img.shields.io/github/commits-since/cycle/gh-actions/latest?style=flat-square)](https://github.com/cycle/gh-actions)
[![Discord](https://img.shields.io/discord/538114875570913290?style=flat-square&logo=discord&labelColor=7289d9&logoColor=white&color=39456d)](https://discord.gg/spiralphp)
[![Twitter](https://img.shields.io/badge/-Follow-black?style=flat-square&logo=X)](https://x.com/intent/follow?screen_name=SpiralPHP)

</div>

# Shared GitHub Actions

This repository is a collection of [reusable workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows) and [composite actions](https://docs.github.com/en/actions/creating-actions/creating-a-composite-action), specifically designed for use in [cycle](https://github.com/cycle) projects.

These tools encapsulate common and repetitive tasks, allowing for easy integration into multiple projects. This approach not only reduces the need to rewrite code but also ensures standardized operations across all Cycle repositories.

<br>

## 📋 Table of Contents

- [Getting Started](#-getting-started)
- [Composite Actions](#-composite-actions)
- [Workflows](#-workflows)
  - [Auto Label and Release Management](#-auto-label-and-release-management)
  - [Code Architecture](#-code-architecture)
  - [Static Analysis](#-static-analysis)
  - [Testing](#-testing)
- [License](#-license)
- [Security Policy](#-security-policy)
- [Contributing](#-want-to-contribute)
- [Social Links](#-social-links)
- [Useful Resources](#-useful-resources)
- [Contributors](#-contributors)

<br>

## 🚀 Getting Started

To use these workflows and actions, reference them directly from your project's workflows. Detailed instructions for each are provided below.

<br>

## 💻 Composite Actions

Composite Actions are a powerful feature of GitHub Actions that allow you to create reusable actions using a combination of other actions, shell commands, or both.

This enables you to encapsulate a sequence of steps into a single action, making your workflows more modular, easier to maintain, and reducing duplication across your projects.

Composite Actions can accept inputs and use outputs, making them highly flexible and adaptable to various use cases.

Check each action's README file for detailed instructions on how to use it.

| **Action**                                                                         | **Description**                                                                                    |
|------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------|
| [`composer/get-cache-directory`](./actions/composer/get-cache-directory/README.md) | Gets the Composer cache directory path and exports it as env variable.                             |
| [`composer/get-root-version`](./actions/composer/get-root-version/README.md)       | determines the Composer root version based on the specified branch and exports it as env variable. |
| [`composer/install`](./actions/composer/install/README.md)                         | Installs dependencies with Composer based on the specified dependency level.                       |
| [`phive/install`](./actions/phive/install/README.md)                               | Install dependencies with [Phive](https://phar.io).                                                |

<br>

## 💻 Workflows

Read more about [reusing workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows).

### → Auto Label and Release Management

#### `apply-labels.yml:`

Automatically applies labels to pull requests based on modified paths.

This workflow triages pull requests and applies labels based on the paths that are modified in the pull request. This can help to categorize your pull requests and make it easier to identify the type of changes included.

To use this workflow, set up a `.github/labeler.yml` file with your configuration in your project. For more information on how to configure the labeler, see: <https://github.com/actions/labeler/blob/master/README.md>

Here is an example of how to use this workflow:

<details>
<summary><code>.github/workflows/apply-labels.yml</code></summary>

```yaml
---

on:
  pull_request:

name: 🏷️ Add labels

jobs:
  label:
    uses: cycle/gh-actions/.github/workflows/apply-labels.yml@master
    with:
      os: ubuntu-latest
    secrets:
      token: ${{ secrets.GITHUB_TOKEN }}

...
```

</details>
<details>
<summary><code>.github/labeler.yml</code></summary>

```yaml
---

"type: bug":
    - head-branch: ['^bug', '^fix', 'bug', 'fix']

"type: enhancement":
    - head-branch: ['^feature', '^feat', 'feature']

"type: documentation":
    - changed-files:
          - any-glob-to-any-file: ['assets/**/*', '.github/*', './*.md']

"type: maintenance":
    - changed-files:
          - any-glob-to-any-file: ['tests/**/*', '.github/workflows/*']

...
```

</details>

Real-world examples can be found in the [`wayofdev/laravel-package-tpl`](https://github.com/wayofdev/laravel-package-tpl/blob/master/.github/workflows/apply-labels.yml) repository.

<br>

#### `auto-merge-release.yml:`

This workflow automatically merges releases. This workflow utilizes [peter-evans/enable-pull-request-automerge](https://github.com/peter-evans/enable-pull-request-automerge) to auto-merge releases that are created by [googleapis/release-please](https://github.com/googleapis/release-please).

Here is an example of how to use this workflow:

<details>
<summary><code>.github/workflows/auto-merge-release.yml</code></summary>

```yaml
---

on:  # yamllint disable-line rule:truthy
  pull_request:

permissions:
  pull-requests: write
  contents: write

name: 🤞 Auto merge release

jobs:
  auto-merge:
    uses: cycle/gh-actions/.github/workflows/auto-merge-release.yml@master
    with:
      os: ubuntu-latest
      pull-request-number: ${{ github.event.pull_request.number }}
      actor: lotyp
      merge-method: merge
    secrets:
      # to trigger other workflows, pass PAT token instead of GITHUB_TOKEN
      token: ${{ secrets.PERSONAL_GITHUB_TOKEN }}

...
```

</details>

Real-world examples can be found in the [`wayofdev/laravel-package-tpl`](https://github.com/wayofdev/laravel-package-tpl/blob/master/.github/workflows/auto-merge-release.yml) repository.

<br>

### → Code Architecture

#### `create-arch-diagram.yml:`

This workflow leverages the [codesee-io/codesee-action](https://github.com/Codesee-io/codesee-action) action to automatically generate architecture diagrams for your codebase whenever a pull request is made.

CodeSee is an open-source tool that helps visualize your codebase and its dependencies, making it easier for new contributors to understand the project or for maintaining a clear view of your project's architecture over time.

Here is an example of how to use this workflow:

<details>
<summary><code>.github/workflows/create-arch-diagram.yml</code></summary>

```yaml
---

on:  # yamllint disable-line rule:truthy
  push:
    branches:
      - develop
  pull_request_target:
    types:
      - opened
      - synchronize
      - reopened

name: 🤖 CodeSee

permissions: read-all

jobs:
  codesee:
    uses: cycle/gh-actions/.github/workflows/create-arch-diagram.yml@master
    with:
      os: ubuntu-latest
      continue-on-error: true
    secrets:
      codesee-token: ${{ secrets.CODESEE_ARCH_DIAG_API_TOKEN }}

...
```

</details>

Real-world examples can be found in the [`wayofdev/laravel-package-tpl`](https://github.com/wayofdev/laravel-package-tpl/blob/master/.github/workflows/create-arch-diagram.yml) repository.

<br>

### → Static Analysis

#### `shellcheck.yml:`

This workflow uses [redhat-plumbers-in-action/differential-shellcheck](https://github.com/redhat-plumbers-in-action/differential-shellcheck) to run shell script analysis.

Here is an example of how to use this workflow:

<details>
<summary><code>.github/workflows/shellcheck.yml</code></summary>

```yaml
---

on:  # yamllint disable-line rule:truthy
  pull_request:

name: 🐞 Differential shell-check

permissions:
  contents: read

jobs:
  shellcheck:
    uses: cycle/gh-actions/.github/workflows/shellcheck.yml@master
    with:
      os: ubuntu-latest
      severity: warning
    secrets:
      token: ${{ secrets.GITHUB_TOKEN }}

...
```

</details>

Real-world examples can be found in the [`wayofdev/laravel-package-tpl`](https://github.com/wayofdev/laravel-package-tpl/blob/master/.github/workflows/shellcheck.yml) repository.

<br>

### → Testing

#### `testo.yml:`

Runs the tests of a Cycle package built on [Testo](https://github.com/php-testo/testo) and [`cycle/testing`](https://github.com/cycle/testing). The PHP versions and the database drivers for the whole organisation are set here, so a caller passes only what differs.

The workflow calls the package's composer scripts and never passes Testo flags of its own, so a CI run is the same command as a local one:

| Script                                 | Used by                                                  |
|----------------------------------------|----------------------------------------------------------|
| `test:unit`                            | the `unit` job, on every PHP version                     |
| `test:sqlite`                          | the `unit` job, after the Unit suite, when `sqlite` is listed |
| `test:mysql`, `test:mariadb`, `test:postgres`, `test:sqlserver`, `test:oracle`, `test:firebird` | one `server` job per driver |
| `db:up`                                | `composer db:up -- <driver>` starts the database from the compose file of `cycle/testing` |

Every job runs with `DB_REQUIRED=1`, so an unreachable database fails the run instead of skipping its tests.

The matrix:

- `unit` (Unit and SQLite): every version of `php` with `highest` dependencies, plus the lowest version with `lowest` dependencies.
- `server` (MySQL, MariaDB, Postgres, SQLServer, Oracle, Firebird): the same for `server-php`, which defaults to the lowest and the highest version of `php`. MariaDB runs only when `drivers` lists it; the package needs a `test:mariadb` script and a `cycle/testing` lower bound at the release that adds the MariaDB driver, or the `lowest` job installs one without it.
- Oracle runs only when `drivers` lists it, on the PHP versions of `oracle-php`, with `pdo_oci` (setup-php installs Oracle Instant Client). The package needs a `test:oracle` script that sets `DB_DRIVERS=oracle` (Oracle is opt-in in `cycle/testing`) and `cycle/testing` `^1.0`. An Oracle XE image connects to the `XEPDB1` service, an Oracle Free one to `FREEPDB1`.
- Firebird runs only when `drivers` lists it, on the PHP versions of `firebird-php` (8.4+ only: the driver needs `Pdo\Firebird`) with `pdo_firebird` (setup-php installs the Firebird client). The package needs a `test:firebird` script that sets `DB_DRIVERS=firebird` (Firebird is opt-in in `cycle/testing`) and a `cycle/testing` lower bound at the release that adds the Firebird driver.
- A server driver runs once on the image of the `cycle/testing` compose file, or once per image `db-images` lists for it: `{"firebird": ["firebirdsql/firebird:5", "firebirdsql/firebird:6"]}` tests Firebird 5 and 6, `{"postgres": ["postgres:15", "postgres:17"]}` two Postgres versions. With several images the job titles name the image. The deprecated `oracle-images` stands in for an `oracle` entry of `db-images`.
- With `coverage: true`, the highest PHP version with `highest` dependencies collects coverage with pcov and uploads it to Codecov with one flag per suite: `unit`, `sqlite`, `mysql`, `mariadb`, `postgres`, `sqlserver`, `oracle`, `firebird` (from the first image of a driver).

| Input                   | Default                                       | Description                                                                         |
|-------------------------|-----------------------------------------------|-------------------------------------------------------------------------------------|
| `php`                   | `["8.2","8.3","8.4","8.5","8.6"]`             | PHP versions (JSON list).                                                           |
| `server-php`            | lowest and highest of `php`                   | PHP versions (JSON list) for the server drivers.                                    |
| `drivers`               | `["sqlite","mysql","postgres","sqlserver"]`   | Drivers to test (JSON list); `mariadb`, `oracle` and `firebird` are opt-in. `[]` runs the Unit suite only. |
| `dependencies`          | `["highest","lowest"]`                        | Composer dependency versions (JSON list).                                           |
| `oracle-images`         | `[]`                                          | Deprecated, use `db-images`. Oracle images (JSON list), taken when `db-images` names none. |
| `oracle-php`            | `["8.2","8.3","8.4"]`                         | PHP versions (JSON list) for the `oracle` driver, in place of `server-php`: setup-php has no `pdo_oci` for PHP 8.5+ yet. 8.2 and 8.3 bundle their own `pdo_oci`, which differs from the PECL one of 8.4. |
| `firebird-php`          | `["8.4","8.5"]`                               | PHP versions (JSON list) for the `firebird` driver, in place of `server-php`: the driver needs PHP 8.4+. |
| `db-images`             | `{}`                                          | Images per server driver (JSON object of driver to a list of images), one job set per image. |
| `coverage`              | `false`                                       | Collect coverage and upload it to Codecov.                                          |
| `extensions`            |                                               | PHP extensions on top of `pdo`, `pdo_sqlite`, `mbstring` and the driver's PDO extension. |
| `ini-values`            | `error_reporting=E_ALL, memory_limit=-1`      | PHP ini values.                                                                     |
| `composer-root-version` |                                               | `COMPOSER_ROOT_VERSION`, for a package that a dependency requires back (`cycle/database` → `2.x-dev`). |
| `composer-options`      |                                               | Extra options for `composer update`.                                                |
| `os`                    | `ubuntu-latest`                               | Runner; a Linux one, as the databases run in Docker.                                |
| `timeout-minutes`       | `20`                                          | Timeout of each test job.                                                           |

The optional secret `CODECOV_TOKEN` reaches the workflow through `secrets: inherit`.

Here is an example of how to use this workflow:

<details>
<summary><code>.github/workflows/testing.yml</code></summary>

```yaml
---

on:  # yamllint disable-line rule:truthy
  pull_request:
  push:
    branches:
      - 2.x

name: 🧪 Tests

concurrency:
  group: ${{ github.workflow }}-${{ github.head_ref || github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read

jobs:
  testo:
    name: Testo
    uses: cycle/gh-actions/.github/workflows/testo.yml@master
    with:
      coverage: true
    secrets: inherit

...
```

</details>

A package without database tests passes `drivers: '[]'`; a package that `cycle/testing` requires back, such as `cycle/database`, passes `composer-root-version: 2.x-dev`.

Real-world example: [`cycle/testing`](https://github.com/cycle/testing/blob/1.x/.github/workflows/testing.yml).

#### `infection.yml:`

Runs mutation testing with [Infection](https://infection.github.io) through [`testo/bridge-infection`](https://github.com/php-testo/bridge-infection) and uploads the report to the [Stryker dashboard](https://dashboard.stryker-mutator.io).

The package keeps Infection in `vendor-bin/infection` (installed with `composer bin infection install`) and defines an `infect:ci` composer script; the suites, the thresholds and the report branch live in its `infection.json`. The report goes to the dashboard only on push, so a pull request never overwrites the branch report and needs no secret.

A pull request mutates only the lines it changes: it runs the `diff-script` composer script (`infect:ci-diff` by default) on a full-history checkout. That script is `infect:ci` plus `--git-diff-lines --ignore-msi-with-no-mutations`: Infection takes the base commit from the pull request event, and a diff without mutants (comments, docs) does not fail on an MSI of 0%. A package without the script runs `infect:ci` in pull requests, as before.

| Input                   | Default                                  | Description                                                    |
|-------------------------|------------------------------------------|----------------------------------------------------------------|
| `php`                   | `8.4`                                    | PHP version.                                                   |
| `coverage`              | `xdebug`                                 | Coverage driver for Infection: `xdebug` or `pcov`.             |
| `extensions`            |                                          | PHP extensions on top of `pdo`, `pdo_sqlite` and `mbstring`.   |
| `ini-values`            | `error_reporting=E_ALL, memory_limit=-1` | PHP ini values.                                                |
| `composer-root-version` |                                          | `COMPOSER_ROOT_VERSION`, as in `testo.yml`.                    |
| `composer-options`      |                                          | Extra options for `composer update`.                           |
| `os`                    | `ubuntu-latest`                          | Runner.                                                        |
| `timeout-minutes`       | `30`                                     | Timeout of the job.                                            |
| `diff-script`           | `infect:ci-diff`                         | Composer script for a pull request; empty runs `infect:ci`.    |

The optional secret `STRYKER_DASHBOARD_API_KEY` reaches the workflow through `secrets: inherit`.

<details>
<summary><code>.github/workflows/infection.yml</code></summary>

```yaml
---

on:  # yamllint disable-line rule:truthy
  pull_request:
  push:
    branches:
      - 1.x

name: 🧬 Mutation Tests

concurrency:
  group: ${{ github.workflow }}-${{ github.head_ref || github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read

jobs:
  infection:
    name: Infection
    uses: cycle/gh-actions/.github/workflows/infection.yml@master
    secrets: inherit

...
```

</details>

Real-world example: [`cycle/transaction`](https://github.com/cycle/transaction/blob/1.x/.github/workflows/infection.yml).

<br>

## 🔒 Security Policy

This project has a [security policy](.github/SECURITY.md).

<br>

## 🙌 Want to Contribute?

Thank you for considering contributing to the cycle community! We are open to all kinds of contributions. If you want to:

- 🤔 [Suggest a feature](https://github.com/cycle/gh-actions/issues/new?assignees=&labels=type%3A+enhancement&projects=&template=2-feature-request.yml&title=%5BFeature%5D%3A+)
- 🐛 [Report an issue](https://github.com/cycle/gh-actions/issues/new?assignees=&labels=type%3A+documentation%2Ctype%3A+maintenance&projects=&template=1-bug-report.yml&title=%5BBug%5D%3A+)
- 📖 [Improve documentation](https://github.com/cycle/gh-actions/issues/new?assignees=&labels=type%3A+documentation%2Ctype%3A+maintenance&projects=&template=4-docs-bug-report.yml&title=%5BDocs%5D%3A+)
- 👨‍💻 Contribute to the code

You are more than welcome. Before contributing, kindly check our [contribution guidelines](.github/CONTRIBUTING.md).

[![Conventional Commits](https://img.shields.io/badge/Conventional%20Commits-1.0.0-yellow.svg?style=for-the-badge)](https://conventionalcommits.org)

<br>

## 🌐 Social Links

- **Twitter (X):** Follow our organization [@SpiralPHP](https://x.com/intent/follow?screen_name=SpiralPHP).
- **Discord:** Join our community on [Discord](https://discord.gg/spiralphp).

<br>

## 🫡 Contributors

<a href="https://github.com/cycle/gh-actions/graphs/contributors" target="_blank"><img src="https://img.shields.io/github/contributors-anon/cycle/gh-actions?style=for-the-badge" alt="Contributors Badge"/></a>

<br>

## 🧱 Useful Resources

- [Composite Actions vs Reusable Workflows: what is the difference?](https://dev.to/n3wt0n/composite-actions-vs-reusable-workflows-what-is-the-difference-github-actions-11kd)

- [wayofdev/gh-actions](https://github.com/wayofdev/gh-actions) — Upstream repository for the shared GitHub Actions.

- [ergebnis/.github](https://github.com/ergebnis/.github) — Shareable actions of the [@ergebnis](https://github.com/ergebnis) organization.

- [skills/reusable-workflows](https://github.com/skills/reusable-workflows) — Reusable workflow examples

<br>

## 🤝 License

[![Licence](https://img.shields.io/github/license/cycle/gh-actions?style=for-the-badge&color=blue)](./LICENSE.md)

<br>
