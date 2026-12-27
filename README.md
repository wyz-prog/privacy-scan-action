# privacy-scan-action

[![npm version](https://img.shields.io/npm/v/privacy-scan.svg)](https://www.npmjs.com/package/privacy-scan)
[![npm license](https://img.shields.io/npm/l/privacy-scan.svg)](LICENSE)

Scan tracked files for secrets and personal data before they reach a remote.

This repository is the **GitHub Action wrapper**. The scanner itself is the npm package [`privacy-scan`](https://www.npmjs.com/package/privacy-scan). The action only exists so the scanner can be listed on the GitHub Marketplace — there is no second implementation here.

![demo](https://raw.githubusercontent.com/wyz-prog/qq-bridge-toolkit/main/packages/privacy-scan/demo.svg)

## Usage

```yaml
name: privacy
on: [push, pull_request]

jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: wyz-prog/privacy-scan-action@v0.1.0
```

With a baseline, so that hits you already have do not fail the build:

```yaml
      - uses: wyz-prog/privacy-scan-action@v0.1.0
        with:
          baseline: .privacy-baseline.json
```

## Inputs

| input | description | default |
|---|---|---|
| `root` | Directory to scan, relative to the workspace. | `.` |
| `baseline` | Baseline file that lets existing hits through and blocks only new ones. | empty |

## Outputs

Exit code only. `0` means clean; any non-zero exit means at least one file needs attention.

## What it catches

- Your own username appearing in tracked files.
- Your home directory path.
- Group and team numbers that identify an internal org.
- Credential-shaped strings that were committed by accident.

## Output language

The scanner prints its messages in Chinese today. An English output mode is planned. The **exit code is language-independent**, so CI gating works the same either way.

## When you already use gitleaks

`gitleaks` is a mature secret scanner and it is a better fit if you only need credential detection. `privacy-scan` is narrower and different: it focuses on *personal* data — username, home directory, group numbers — that a secret scanner does not consider a secret at all. It is normal to run both.

## Part of a set of six

`privacy-scan` ships alongside five other zero-config gates for Git and test hygiene. `npx git-guards` runs five of them in one command. The whole set lives at [wyz-prog/qq-bridge-toolkit](https://github.com/wyz-prog/qq-bridge-toolkit).

Each tool works on its own. Using them together is optional.

## License

MIT — see [LICENSE](LICENSE).
