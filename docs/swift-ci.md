# Shared CI for Swift packages

Every Swift package in this account uses the same three workflows. The logic lives here, in
`.github/workflows/`, and each package keeps three thin caller files with the same names and
workflow names as before (`Swift`, `Format Swift files`, `Deploy DocC`), so run history and
badges keep working.

| Shared workflow | Caller file in each package | What it does |
| --- | --- | --- |
| `swift-package-build.yml` | `.github/workflows/swift.yml` | `swift build` and `swift test` on macOS, and optionally Linux and Windows |
| `swift-format-lint.yml` | `.github/workflows/format.yml` | swift-format lint of all Swift files, using `.swift-format` when present |
| `swift-docc.yml` | `.github/workflows/docc.yml` | DocC build on every run, GitHub Pages deploy on the default branch only |

Callers use `@main`, so a change merged here reaches every package on its next run.

## Caller files

`.github/workflows/swift.yml`

```yaml
name: Swift

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  build:
    uses: KC-2001MS/KC-2001MS/.github/workflows/swift-package-build.yml@main
    # with:
    #   linux: true
    #   windows: true
```

`.github/workflows/format.yml`

```yaml
name: Format Swift files

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  lint:
    uses: KC-2001MS/KC-2001MS/.github/workflows/swift-format-lint.yml@main
```

`.github/workflows/docc.yml`

```yaml
name: Deploy DocC

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

# The deploy job needs pages and id-token, so the caller has to grant them.
permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  docc:
    uses: KC-2001MS/KC-2001MS/.github/workflows/swift-docc.yml@main
    with:
      targets: MyPackage
      # hosting-base-path: MyPackage   # defaults to the repository name
      # deploy: false                  # for repositories without GitHub Pages
```

## Inputs

`swift-package-build.yml`

| Input | Default | Notes |
| --- | --- | --- |
| `macos` | `true` | |
| `linux` | `false` | Runs in the `linux-swift-image` container |
| `windows` | `false` | |
| `macos-runner` | `macos-latest` | |
| `xcode-version` | `latest-stable` | Passed to `maxim-lobanov/setup-xcode` |
| `linux-swift-image` | `swift:latest` | |
| `windows-swift-version` | `6.4.2` | |
| `swift-flags` | empty | Added to `swift build` and `swift test` |

Tests run only when the package has a `Tests` directory.

`swift-docc.yml`

| Input | Default | Notes |
| --- | --- | --- |
| `targets` | required | Space-separated; more than one builds combined documentation |
| `hosting-base-path` | repository name | |
| `deploy` | `true` | Set `false` where GitHub Pages is not enabled |
| `macos-runner` | `macos-latest` | |
| `xcode-version` | `latest-stable` | |

## Packages that keep their own workflow

A package whose CI needs steps that do not fit these inputs (for example a system service started
before the tests) keeps its own `swift.yml` and still uses the shared format and DocC workflows.
