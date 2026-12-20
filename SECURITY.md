# Security Policy

## Supported versions

Reef is pre-alpha research work. No release is supported for production use.
Security fixes are prepared only for the `main` branch unless a release
notice states otherwise.

## Reporting a vulnerability

Do not open a public issue, discussion, or pull request for a suspected
vulnerability.

Report it privately using GitHub's **Report a vulnerability** form on the
Security tab of this repository (GitHub private vulnerability reporting). If
that form is unavailable, contact the owner privately through GitHub
([lvyunqi](https://github.com/lvyunqi)) and ask for a private reporting
channel before sharing details.

Include the affected component or commit, a description of the impact, and
steps to reproduce if known. Reports are handled by the owner, who
acknowledges receipt on a best-effort basis. Please allow time for
investigation before any public disclosure.

## In scope

- Compiler and toolchain defects that make a program written in safe Reef
  violate the language's safety guarantees, once such a specification exists.
- Vulnerabilities in CI workflows, scripts, or repository configuration that
  could be triggered by a contributor or by a pull request.
- Supply-chain weaknesses in released build artifacts.

## Out of scope

- Findings from automated scanners that have no demonstrated impact.
- Social engineering or physical attacks.
- Behavior of pre-existing third-party tools and services, which should be
  reported to their maintainers.
