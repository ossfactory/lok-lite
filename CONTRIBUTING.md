# Contributing to `lok-lite`

Thanks for your interest in contributing! This document explains the process.

## Before You Start

1. **Open an issue first** for non-trivial changes. This prevents wasted
   effort if the change doesn't fit the project direction.
2. **Check existing issues and PRs** to avoid duplicates.
3. **Read the [Code of Conduct](./CODE_OF_CONDUCT.md)** (if present).

## Contributor License Agreement (CLA)

Before any contribution can be merged, you must agree to our
[Contributor License Agreement](./CLA.md).

### Why we require a CLA

This project is distributed under the **AGPL-3.0** license, but we also
offer a **commercial license** for users who cannot comply with AGPL's
network-copyleft requirements. To offer both, we need the legal right to
license your contributions under either. The CLA grants us that right
while **you retain copyright** of your contribution.

If you are uncomfortable with this arrangement, we understand — but we
will not be able to merge your contribution. You are of course free to
maintain a fork under AGPL-3.0.

### How to sign

When you open your first pull request, the CLA Assistant bot will post a
comment with a link. Click it, sign in with GitHub, and agree. Done.

### Corporate contributions

If you are contributing on behalf of your employer, please contact
`ossfactory.dev@gmail.com` to execute a Corporate CLA before submitting.

## Pull Request Process

1. Fork the repo and create your branch from `main`.
2. Add tests for any new behavior.
3. Ensure the test suite passes and linters are clean.
4. Update documentation as needed.
5. Add a changelog entry under `Unreleased` in `CHANGELOG.md`.
6. Sign the CLA (see above).
7. Open the PR against `main`. Fill out the PR template completely.

## Commit Messages

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat: add streaming support for long responses
fix: correct off-by-one in pagination
docs: clarify CLA requirements
```

## Source File Headers

All new source files should start with the AGPL header. See
[`source_header.txt`](./source_header.txt) for the boilerplate, or
copy from any existing source file.

## Questions?

- General questions: open a Discussion on GitHub
- Licensing / CLA questions: `ossfactory.dev@gmail.com`
