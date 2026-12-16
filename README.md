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
| `coverage` | `true` | Collect Linux coverage and publish it to Coveralls. |
| `sanitizers` | `true` | Run separate Linux ASan with leak detection and UBSan jobs for the project and its dependencies. |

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

`ci-test.yml` calls the local `ci.yml` with its defaults to exercise the sample
project on pushes and pull requests.

When migrating a project to `ci.yml`, update any branch protection rules that
refer to the previous check names.
