# Contributing

Thanks for your interest in improving this role! This guide covers how to set
up a development environment, run the linters and formatters, and execute the
test suite locally so your changes match what CI expects.

## Ways to contribute

- **Report bugs** or request features by opening an [issue](https://github.com/sebdanielsson/ansible-role-xcaddy/issues).
- **Submit changes** via a pull request from a topic branch (see [Pull requests](#pull-requests)).

## Prerequisites

- **Python**, in the version pinned in [`.python-version`](.python-version)
- **[uv](https://docs.astral.sh/uv/)** for managing the Python environment and dependencies
- **Docker** — required by Molecule to spin up test containers
- **[Go](https://go.dev/)** (optional) — only needed to run `yamlfmt` the same way CI does

## Development environment

### 1. Clone the repository

```sh
git clone https://github.com/sebdanielsson/ansible-role-xcaddy.git
cd ansible-role-xcaddy
```

### 2. Create and activate a virtual environment

`uv` reads `.python-version` and provisions the correct interpreter automatically.

```sh
uv venv
source .venv/bin/activate
```

### 3. Install Python dependencies

```sh
uv pip install -r requirements.txt
```

This installs `ansible-core`, `molecule`, the Molecule Docker plugin, and the
`docker` SDK — all pinned in [`requirements.txt`](requirements.txt).

### 4. Install the required Ansible collections

```sh
ansible-galaxy collection install -r requirements.yml
```

### 5. Verify the installation

```sh
ansible --version
ansible-lint --version
molecule --version
```

## Linting

CI runs `ansible-lint`, `yamlfmt`, `markdownlint-cli2` and `zizmor`; run the linters before pushing.
`ansible-lint` and `yamlfmt` are covered below. Run the other two like this:

- `npx markdownlint-cli2 "**/*.md" "#CHANGELOG.md" "#.ansible" "#.venv"` (needs [Node.js](https://nodejs.org/))
- `uvx zizmor --offline .github`

The versions CI uses are pinned in [`ci.yml`](.github/workflows/ci.yml).

### ansible-lint

The role targets the **production** profile with zero findings.

```sh
ansible-lint
```

Configuration lives in [`.ansible-lint`](.ansible-lint).

### YAML

`yamllint` rules are defined in [`.yamllint.yaml`](.yamllint.yaml):

```sh
yamllint .
```

CI additionally enforces YAML *formatting* with `yamlfmt` (see below).

## Formatting

YAML is formatted with [`yamlfmt`](https://github.com/google/yamlfmt), configured
in [`.yamlfmt.yaml`](.yamlfmt.yaml). CI runs it in lint-only mode and fails if any
file is not formatted.

Check formatting (matches CI):

```sh
go run github.com/google/yamlfmt/cmd/yamlfmt@v0.21.0 -conf .yamlfmt.yaml -lint
```

Apply formatting in place:

```sh
go run github.com/google/yamlfmt/cmd/yamlfmt@v0.21.0 -conf .yamlfmt.yaml
```

> If you have `yamlfmt` installed on your `PATH`, you can call it directly
> instead of via `go run`.

Markdown is linted with `markdownlint-cli2` against [`.markdownlint.json`](.markdownlint.json),
and CI enforces it. Editors with markdownlint support pick up the same configuration.

## Testing

Tests use [Molecule](https://ansible.readthedocs.io/projects/molecule/) with the
Docker driver. The default scenario lives in [`molecule/default/`](molecule/default/).

Run the full test sequence (create → converge → verify → uninstall → verify → destroy):

```sh
molecule test
```

While iterating, it is faster to converge and verify against a persistent
container instead of recreating it each time:

```sh
molecule converge   # apply the role
molecule verify     # run the assertions in verify.yml
molecule login      # shell into the test container for debugging
molecule destroy    # tear the container down when done
```

### Testing against different distributions

CI runs the suite across Debian, Ubuntu, Fedora, and RHEL (UBI). Locally you can
target a specific image with the same environment variables CI uses (defaults to
`ubuntu:latest`):

```sh
MOLECULE_DOCKER_IMAGE=debian MOLECULE_DOCKER_TAG=13 molecule test
MOLECULE_DOCKER_IMAGE=fedora MOLECULE_DOCKER_TAG=45 molecule test
MOLECULE_DOCKER_IMAGE=redhat/ubi10 MOLECULE_DOCKER_TAG=latest molecule test
```

### What the tests cover

- **`converge.yml`** drives the role through staged scenarios that assert build
  idempotency (initial build → no-op re-run → rebuild on version change).
- **`verify.yml`** asserts the resulting state: binary, version, modules, config,
  service status, and HTTP response.
- **`absent.yml`** uninstalls, and **`verify_absent.yml`** asserts that the Caddy and xcaddy binaries,
  the systemd unit, the config and data directories, and the `caddy` user and group are gone. The Go
  toolchain stays installed on purpose, as other applications may use it.

When adding a feature, extend `converge.yml` and/or `verify.yml` so the behaviour
is covered.

## Commit messages

Commits on `main` must follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
— the version number and changelog are derived from them (see [Releases](#releases)).
PRs are squash-merged, so it is the **PR title** that ends up on `main` and has to
conform. CI enforces this
([`Lint PR` workflow](.github/workflows/lint-pr.yml)); edit the title and the check re-runs.

| Type | Effect on the next release |
| --- | --- |
| `feat: ...` | minor bump, listed under *Features* |
| `fix: ...` | patch bump, listed under *Bug Fixes* |
| `feat!: ...` or a `BREAKING CHANGE:` footer | major bump |
| `docs:`, `chore:`, `ci:`, `test:`, `refactor:` | no release |

## Pull requests

1. Create a topic branch off `main` (e.g. `feat/...`, `fix/...`, `docs/...`).
2. Make your change, keeping it focused and idempotent.
3. Run the linters, formatter, and `molecule test` locally.
4. Document new variables in [`README.md`](README.md) and the `defaults/main.yml`
   comments.
5. Open a PR against `main`, titled as a conventional commit. CI must pass before merge.

## Releases

Releases are automated with [Release Please](https://github.com/googleapis/release-please).
Every push to `main` updates a standing **release PR** that bumps the version and
[`CHANGELOG.md`](CHANGELOG.md) based on the conventional commits since the last release.

Merging that PR is the release: it tags the commit, publishes the GitHub release, and
imports the role to [Ansible Galaxy](https://galaxy.ansible.com/) — all in the
[`Release Please` workflow](.github/workflows/release-please.yml). Maintainers merge the
release PR; nobody creates tags by hand.

To force a specific version, add a `Release-As: 1.2.3` footer to a commit on `main`.
