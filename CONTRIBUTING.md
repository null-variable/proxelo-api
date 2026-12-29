# Contributing to proxelo-api

**Direct pushes to `main` are forbidden.** Every change, including documentation
and releases, must go through a pull request.

**Enable auto-merge on every PR** once it is ready for review. All required
CI/CD checks must pass on the latest PR commit before merging. Never bypass
a failed, missing, skipped, or pending required check.

**All releases must go through [Release Please](.github/workflows/release-please.yml).**
Tag the merged release PR commit to start the
[release workflow](.github/workflows/release.yml).

## Start a change

Create a `feat/<name>`, `fix/<name>`, or `chore/<name>` branch from the
latest `main` in your fork or this repository. Make related commits on that
branch, then open one PR for the whole task. Do not open a separate PR for
each small change.

## Change the protocol

Edit the definitions in [proto/](proto/).
The [control plane](https://github.com/null-variable/proxelo) produces snapshots
and the [proxy](https://github.com/null-variable/proxelo-proxy) consumes them.
Describe how each side behaves when the other still uses the previous schema.

- Preserve existing field numbers, names, types, and meanings. Give each new
  field an unused number and document the behavior when it is absent.
- Put incompatible changes in a new versioned package. See the
  [compatibility policy](README.md#compatibility).
- Generate Go bindings with Buf and commit the changes under [gen/go/](gen/go/).
  Never edit generated files by hand. Rust generates bindings at build time;
  check [rust/build.rs](rust/build.rs) when adding a new entry point.

## Check your work

With Docker, run these commands from the repository root:

```sh
docker compose run --rm generate
docker compose run --rm check
git status --short gen/go
```

Review new files as well as changes to tracked bindings. For a native setup,
follow [Development](README.md#development). Run the Rust tests with
`cargo test` in `rust/`. For serialization changes, extend the
[round-trip test](rust/tests/roundtrip.rs).

## Submit the PR

Push your branch and open a PR targeting `main`. Use a
[Conventional Commit](https://www.conventionalcommits.org/) title such as
`feat: add a snapshot field for route timeouts`. Include test results,
link consumer PRs, and explain any required rollout order.

The [CI workflow](.github/workflows/ci.yml) checks Buf compatibility against
the PR base, checks generated Go code, and builds the Rust crate. The
`validate` check requires all three jobs to pass. After pushing changes,
wait for fresh results and address review feedback before merging.

The Go module and Rust crate share a release tag. Leave version bumps to
the release PR so both publish at the same version.
