# Shared C project workflows

Use one caller per project in `.github/workflows/ci.yml`. Replace the separate
test and coverage callers to avoid running the same checks twice.

```yaml
name: CI

on:
  push:
    branches: [main]
    paths-ignore: ['**.md']
  pull_request:
    branches: [main]
    paths-ignore: ['**.md']
  workflow_dispatch:

permissions:
  contents: read

jobs:
  ci:
    uses: cgware/workflows/.github/workflows/ci.yml@main
```

The three jobs run independently. Set these boolean inputs under
`jobs.ci.with` to change the defaults.

| Input | Default | Effect when enabled |
| --- | --- | --- |
| `test` | `true` | Run Linux Make and CMake tests and Windows CMake tests for x64 and x86 in Debug and Release. |
| `coverage` | `true` | Collect line, function, and branch coverage on Linux and publish it to Coveralls. |
| `sanitizers` | `true` | Run ASan with leak detection and UBSan with both Make and CMake on Linux. |

The jobs use the published cgware/build CLI. Projects with custom checks can
disable a shared job and define their own job alongside the caller.

```yaml
jobs:
  ci:
    uses: cgware/workflows/.github/workflows/ci.yml@main
    with:
      coverage: false
```

## Maintaining CI

All job definitions live in `ci.yml`. The test matrix runs Make and CMake on
Linux and CMake on Windows. The coverage and sanitizer jobs reuse the Linux
installation step. Each runner installs the released CLI outside the checkout
and adds it to `PATH`.

The coverage job runs `build -t cov`. The sanitizer matrix uses the CLI's
built-in `ASan` and `UBSan` configurations to build and test the project and
its dependencies. To reproduce a sanitizer job locally, run
`build -g M -c ASan -t "all test"` or `build -g C -c UBSan -t "all test"`.

`ci-test.yml` calls the local `ci.yml` with its defaults to exercise the sample
project on pushes and pull requests.

When migrating a project to `ci.yml`, update any branch protection rules that
refer to the previous check names.

## Dependency updates

Dependabot checks GitHub Actions weekly and groups version updates into one
pull request. This includes major versions.

After the sample project passes CI, a separate workflow waits for all reported
checks on the Dependabot pull request to succeed. It squash-merges only the
tested commit into `main`. Failed, skipped, or cancelled checks leave the pull
request open. The merge job never checks out pull request code.

The repository must allow squash merges and grant the merge job write access
to repository contents. Existing branch rules still apply. The shared
`ci.yml` workflow has no merge permissions.
