---
title: 'CI guardian: one npm package for CI checks on GitLab and GitHub'
description: 'How I moved lint, tests, security scans and an AI code review into one npm package that GitLab CI and GitHub Actions both run.'
pubDate: '2026-12-02'
heroImage: '../../assets/ci-guardian-logo.svg'
---

I kept copying the same CI checks between repositories: lint, tests, secret and dependency scans. Each copy drifted.

Using both GitLab and GitHub made it worse: their YAML differs, so every check existed twice. At one point GitHub ran trivy 0.70.0 while GitLab ran 0.74.0, so one repository could get a different vulnerability verdict depending on where it was hosted.

CI guardian is my fix: one npm package, `@ci-guardian/ai-pipeline`, that holds every check. GitLab and GitHub only call it.

## What it is

One command, `ai-pipeline`, with a subcommand per check:

- `lint-python`, `test-python` for Python
- `lint-ts`, `test-ts` for TypeScript and JavaScript
- `secrets`, `sast`, `dependencies` for security, over the whole repository
- `review-prepare`, `review-agent`, `review-post`: an optional AI review that leaves one comment on a merge request or pull request

Tool versions live in one file inside the package, `versions.env`: ruff 0.16.6, semgrep 1.176.1, gitleaks 8.30.1, trivy 0.74.0, plus pinned Claude Code and Codex CLIs. Pin the package and you've pinned every tool. The current release is 0.4.0, MIT licensed.

## Install

You need Node 18 or newer and access to the npm registry:

```bash
npx @ci-guardian/ai-pipeline@0.4.0 --help
```

The same commands reproduce a red CI job on a laptop:

```bash
npx @ci-guardian/ai-pipeline@0.4.0 lint-python   # in a Python project
npx @ci-guardian/ai-pipeline@0.4.0 test-ts       # in a TypeScript project
npx @ci-guardian/ai-pipeline@0.4.0 secrets       # from the repository root
```

Settings are environment variables: `FAIL_ON_LINT=false` reports lint findings without failing, `COVERAGE_THRESHOLD=80` gates Python coverage. In CI, plan on Linux runners; the security commands download Linux builds of gitleaks and trivy when they aren't installed.

## Quick start: GitHub Actions

For a Python repository, save this as `.github/workflows/ci.yml`:

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  python:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0
      - uses: actions/setup-python@a26af69be951a213d495a4c3e4e4022e16d87065 # v5.6.0
        with:
          python-version: "3.12"
      - run: npx --yes @ci-guardian/ai-pipeline@0.4.0 lint-python
      - run: npx --yes @ci-guardian/ai-pipeline@0.4.0 test-python

  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0
      - uses: actions/setup-python@a26af69be951a213d495a4c3e4e4022e16d87065 # v5.6.0
        with:
          python-version: "3.12"
      - run: npx --yes @ci-guardian/ai-pipeline@0.4.0 secrets
      - if: ${{ !cancelled() }}
        run: npx --yes @ci-guardian/ai-pipeline@0.4.0 sast
      - if: ${{ !cancelled() }}
        run: npx --yes @ci-guardian/ai-pipeline@0.4.0 dependencies
```

`!cancelled()` stops a semgrep finding from hiding a vulnerable dependency. The actions are pinned to commit SHAs because semgrep's `p/default` rules flag an action pinned only by tag. For TypeScript, add `actions/setup-node` and call `lint-ts` and `test-ts`.

## Quick start: GitLab CI

GitLab runs each check in the tool's own image, most without Node, so one job fetches the package in `.pre` and passes it on as an artifact. The scripts are POSIX `sh` and run in each image as is.

```yaml
variables:
  AI_PIPELINE_VERSION: "0.4.0"

stages: [lint, test, security]

ai-pipeline:
  stage: .pre
  image: node:20
  script:
    - mv "$(npm pack --silent --ignore-scripts "@ci-guardian/ai-pipeline@$AI_PIPELINE_VERSION")" .ai-pipeline.tgz
  artifacts:
    paths: [.ai-pipeline.tgz]
    expire_in: 1 day

.aip:
  before_script:
    - export AIP_DIR="/tmp/ai-pipeline-$CI_JOB_ID"
    - mkdir -p "$AIP_DIR" && tar -xzf .ai-pipeline.tgz -C "$AIP_DIR" && rm -f .ai-pipeline.tgz
    - export AIP="$AIP_DIR/package/bin/ai-pipeline"

lint:python:
  extends: .aip
  stage: lint
  image: python:3.12
  script: ['"$AIP" lint-python']

test:python:
  extends: .aip
  stage: test
  image: python:3.12
  script: ['"$AIP" test-python']

security:secrets:
  extends: .aip
  stage: security
  image: { name: "zricethezav/gitleaks:v8.30.1", entrypoint: [""] }
  script: ['"$AIP" secrets']

security:sast:
  extends: .aip
  stage: security
  image: semgrep/semgrep:1.176.1
  script: ['"$AIP" sast']

security:dependencies:
  extends: .aip
  stage: security
  image: { name: "aquasec/trivy:0.74.0", entrypoint: [""] }
  script: ['"$AIP" dependencies']
```

The package is unpacked outside the checkout, so no scanner reads the pipeline's own files.

## What the checks do

- **Python lint:** `ruff check` and `ruff format --check`. Both run before the job fails, and each failure prints the command that fixes it.
- **Python tests:** installs the project from `uv.lock`, `requirements.txt` or `pyproject.toml`, then runs pytest with coverage and writes JUnit and Cobertura reports. No tests yet is a warning, not a failure.
- **TypeScript lint:** Biome, the project's `lint` script, or ESLint, then `tsc --noEmit` when the project uses TypeScript.
- **TypeScript tests:** the project's `test` script, with the package manager its lockfile names.
- **Security:** gitleaks for committed secrets, semgrep for risky code, trivy for vulnerable dependencies and infrastructure misconfiguration. Trivy fails only on HIGH and CRITICAL findings that have a fix. Downloaded binaries are checked against their release checksums.

## The AI review

The review is off by default and never blocks a merge. Claude Code (the default) or Codex reads the diff and leaves one comment, rewritten on each push. Later reviews look only at what changed and mark each earlier finding as resolved or still open. That state lives in a hidden HTML comment inside the review, so nothing is stored elsewhere.

The rules:

- Merge request and pull request pipelines only, never forks.
- The agent is read-only: Claude gets `Read`, `Grep` and `Glob`, Codex runs with `--sandbox read-only`. It runs as its own user with an environment built from scratch, so the token that posts the comment is out of its reach.
- Project-specific instructions go in `.gitlab/ai-review.md` or `.github/ai-review.md`, read from the target branch, so a merge request can't rewrite its own review rules.
- Diffs over 2,000 lines are skipped by default, with a comment saying so. A failed review still posts a comment, so silence never passes for a clean review.

It needs a provider credential (`CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY` for Claude, `CODEX_API_KEY` or `CODEX_AUTH_JSON` for Codex) and a way to comment: on GitHub, `GITHUB_TOKEN` with `pull-requests: write`; on GitLab, `AI_REVIEW_GITLAB_TOKEN`, a bot token with the Reporter role, which can comment but can't push or merge. Wiring it by hand takes more setup than the checks; the README on npm lists the settings.

One limit: anyone who can push a branch can read the credentials by editing that branch's pipeline YAML. Only enable the review where everyone with push access is trusted with the project's secrets.

## How it works

`bin/ai-pipeline` loads `versions.env` and runs one shell script per command, in POSIX `sh` because the gitleaks and trivy images are Alpine, with no bash. The review is three small Node programs, one per step. On GitHub, findings become pull request annotations; on GitLab, ruff also writes a Code Quality report.

In my own repositories, a GitLab CI/CD component and a GitHub reusable workflow call the package like the snippets above, adding language detection for repositories with several projects and, since 0.4.0, download caching (the commands use whatever directory `AIP_CACHE` names). Those wrappers aren't public yet, so the quick starts call the package directly.

## Design decisions and lessons

**Why one npm package.** I wanted one central place, both forges, the same checks and versions, and version pinning. Research found a hard constraint: GitLab and GitHub can't share CI code natively. GitHub's `uses:` only resolves a GitHub repository, a local path or a Docker image, and a GitLab component only works on its own instance. I compared a mirror repository, a clone stub with a deploy token, a private registry package, a container image and a tarball; none met every requirement. A public npm package needs no credentials on the consumer side and runs from any CI system or a laptop.

**Keep the YAML thin.** Logic in YAML meant a copy per forge, which is how GitHub fell behind on trivy. Now a fix lands on both at once.

**One version file, checked by tests.** GitLab resolves `image:` tags before any job can read a file, so its wrapper keeps a copy of the versions. The test suite fails until every copy matches. Tags are never moved; upgrading is changing one number.

**An AI reviewer shouldn't gate merges.** In my first real pull request test, the review caught a bug I'd planted, and in the same run suggested a change that would have been wrong. That test also showed my docs recommended `secrets: inherit`, which semgrep flags, and that a semgrep failure skipped trivy on GitHub. Both are fixed in 0.4.0.

**npm publishing has sharp edges.** Publishing without two-factor authentication fails with `E403`. The first publish under a scope needs an npm organization of that name, or `E404 Scope not found`. An expired login also showed up as `E404`.

## What's next

- Automatic publishing on release. It's built but switched off, so I publish by hand.
- Confirming GitLab cache hits; I've only verified caching on GitHub.
- Linux runners only, for now.

## Links

- npm: [@ci-guardian/ai-pipeline](https://www.npmjs.com/package/@ci-guardian/ai-pipeline)
