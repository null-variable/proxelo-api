Use a `feat/<name>`, `fix/<name>`, or `chore/<name>` branch. Group related commits into one PR. Do not open a separate PR for each small change.

## Change

<!-- Identify the affected package, messages, fields, or RPCs and explain why they need to change. -->

Related issue or PR:

## Compatibility

<!-- How do older readers handle the new messages? What do new readers do when a field is absent? Link the control plane and proxy changes. -->

## How to verify

<!-- Include commands and results for Buf, generated Go code, and Rust. Note any checks you could not run. -->

## Before merging

<!-- Mark inapplicable development items N/A. The CI/CD requirement always applies. -->

- [ ] Existing field numbers and meanings are preserved within each package version.
- [ ] I regenerated and reviewed affected Go bindings and checked the Rust bindings.
- [ ] All required CI/CD checks, including `validate`, passed on the latest PR commit.

Direct pushes to `main` are forbidden. Merge through this PR only.
