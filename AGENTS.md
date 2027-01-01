# AGENTS.md

A minimal Docker image wrapping [pwgen](https://linux.die.net/man/1/pwgen)
(pinned to `~2.08`), based on Alpine.

## Build / Run Commands

```bash
docker build -t pwgen .
docker run -i --rm pwgen              # generate passwords
docker run -i --rm pwgen -h           # usage
docker run -i --rm pwgen -sync 25     # 25-char secure, symbol-free password
```

## Code Style

- Dockerfile uses `RUN set -ex` and `COPY --link` for cache-friendly layers.
- Pin the `pwgen` apk package version explicitly (`pwgen=~2.08`).
- Pre-commit hooks (`.pre-commit-config.yaml`): gitleaks, markdownlint-cli2,
  zizmor, standard hygiene checks (trailing whitespace, EOF fixer). zizmor is
  the GitHub Actions workflow linter; actionlint isn't used because it rejects
  GitHub's `$/` self-repository `uses:` syntax
  ([rhysd/actionlint#711](https://github.com/rhysd/actionlint/issues/711)).
- Markdown lint rules in `.markdownlint.json`.

## CI/CD

- `docker-publish.yml`: builds the image, tests it, and pushes to Docker Hub
  (`chorrell/pwgen`) and GHCR (`ghcr.io/chorrell/pwgen`) on merge to `main`,
  with provenance attestations in both. It calls the shared
  [chorrell/workflows](https://github.com/chorrell/workflows) `docker-publish`
  workflow; GHCR uses `GITHUB_TOKEN`, so the `pwgen` package must grant this
  repo write access (Package settings → Manage Actions access).
- `shellcheck.yml`: lints shell scripts on PRs (shared `shell-lint` workflow).
- `dependabot-automerge.yml`: merges the monthly `tooling` PR from Dependabot
  after the required checks pass, if every update is minor or patch. A
  maintainer merges the base image PR (`monthly-batch`) by hand, because an
  automatic merge does not start `docker-publish.yml`.

## Contributing

1. Branch from `main`.
2. Run `prek run --all-files` before committing.
3. Verify locally: `docker build -t pwgen . && docker run -i --rm pwgen -h`.
4. Open a PR; CI runs the build/test and shellcheck workflows.
