# Reef

Reef (pronounced /riːf/) is a programming language project. The design is
being worked out in the open; no usable compiler or standard library exists
yet.

This repository currently holds the project's governance documents, templates,
and continuous-integration scaffolding. Language design is discussed in
[RFCs](docs/rfcs/README.md) and recorded in the repository.

## Status

Pre-alpha, pre-design. Nothing is stable, and nothing here is a released
artifact. See [GOVERNANCE.md](GOVERNANCE.md) for how decisions are made and how
the project is run.

## Repository rules

- [CONTRIBUTING.md](CONTRIBUTING.md): workflow, commit and pull-request rules.
- [GOVERNANCE.md](GOVERNANCE.md): roles, decision making, and release process.
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): expected behavior.
- [SECURITY.md](SECURITY.md): how to report security issues.
- [docs/STANDARDS.md](docs/STANDARDS.md): standards and conventions this
  repository adopts.

## Building and testing

Builds and tests run in GitHub Actions, not on developer machines. See the
workflow in [.github/workflows/ci.yml](.github/workflows/ci.yml).

## License

Apache License 2.0. See [LICENSE](LICENSE).
