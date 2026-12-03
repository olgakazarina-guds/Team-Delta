# Security Policy

## Supported versions

LMS Converter is pre-1.0. Security fixes are applied to the current development branch until a supported-release policy is published.

## Reporting a vulnerability

Do not open a public issue for a security vulnerability.

Use GitHub's private vulnerability reporting for the repository:

https://github.com/olgakazarina-guds/Team-Delta/security/advisories/new

If private reporting is unavailable, contact the repository maintainers directly and include:

- a description of the issue
- affected versions or commits
- reproduction steps or a minimal sanitized proof of concept
- potential impact
- any suggested remediation

Do not include real student data, credentials, or institution-confidential course content in a report.

## Scope

Security-sensitive areas include:

- archive extraction and path containment
- XML parsing and entity handling
- uploaded file handling and temporary storage
- output path containment
- report rendering and HTML escaping
- authentication, authorization, and job ownership
- dependency and supply-chain integrity
- container image hardening, runtime isolation, and SBOM accuracy

## Container image scanning

Every CI and release build scans the container image with Trivy. The gate fails
on fixed `HIGH` or `CRITICAL` vulnerabilities in operating-system packages or
language libraries. Unfixed findings are excluded from the blocking gate because
no patched package is available.

The runtime image applies the current Debian bookworm security updates during
the build, while the base image remains digest-pinned. Rebuild without the Docker
layer cache when applying security updates promptly.

Exceptions are tracked in `.trivyignore.yaml`. Each exception must include the
finding ID, a justification and owner in the statement, and an `expired_at`
date. Expired exceptions must be removed or renewed with a documented review
before merge.

## Disclosure

Maintainers will acknowledge a report as soon as practical, investigate, and coordinate a fix and disclosure timeline with the reporter.
