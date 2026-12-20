<!--
Thanks for contributing to CosmosVote!
Fill in the sections below and tick every checklist item that applies.
Delete sections that do not apply to your change, but do not delete the
checklist itself — reviewers use it to keep reviews consistent.
-->

## What

<!-- What does this PR change? Keep it to one issue or feature. -->

## Why

<!-- Why is this change needed? Link the issue it addresses. -->

Closes #

## How to test

<!-- Exact commands or steps a reviewer can run to verify this change. -->

## Code review checklist

Reviewers: please confirm each applicable item before approving.
Authors: self-review your diff against this list before requesting review.

### General

- [ ] The PR is focused on one issue or feature, with no unrelated changes
- [ ] Tests are added or updated for the changed behaviour (bug fixes include a regression test)
- [ ] `make fmt`, `make lint`, `make test`, and `make build` pass locally
- [ ] Documentation is updated where behaviour, APIs, or setup steps changed
- [ ] `CHANGELOG.md` is updated under `[Unreleased]` where the change is user-visible
- [ ] No hardcoded secrets, private keys, tokens, or credentials are introduced
- [ ] Error handling is explicit: failures return typed errors instead of panicking or being silently ignored
- [ ] New dependencies are justified and licence-compatible with Apache 2.0

### Smart contracts (`contracts/`)

- [ ] Gas / instruction cost of changed entry points is considered and does not regress without justification (see `docs/gas-budgeting.md`)
- [ ] Authorization checks (`require_auth`) cover every state-changing path
- [ ] Events are emitted for relevant state changes
- [ ] Storage schema changes go through the storage helpers and are backward-compatible or migrated

### Backend and services (`backend/`, `keeper-service/`, `notification-service/`, `monitoring/`)

- [ ] New configuration is documented in `.env.example` and `docs/environment-variables.md`
- [ ] External inputs are validated before use, and errors do not leak internal details to clients
- [ ] Retries, timeouts, and idempotency are handled for network or chain calls

### Frontend (`frontend/`)

- [ ] Accessibility: interactive elements are keyboard-reachable, labelled for screen readers, and do not rely on colour alone
- [ ] `npm run lint` and `npm run type-check` pass in `frontend/`
- [ ] Loading, empty, and error states are handled for new UI

### Docs and tooling (`docs/`, `scripts/`, `infra/`, `.github/`)

- [ ] Links, commands, and file paths in changed docs resolve against the current tree
- [ ] CI or script changes fail loudly on error instead of silently passing
