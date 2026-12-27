# Changelog

Notable changes to this repository, newest first.

## Unreleased

- Add the proprietary license notice, contributing guide, security policy and this changelog.

## 2026-12-27

- Standardise README and add getting started guide and system diagram

## 2026-12-23

- Write the company name as SOCCENTRIC
- Switch license from MIT to AGPL-3.0, with a production license option

## 2026-12-06

- Replace Rust WebConfig with the C++17/Drogon baseline from Zion-Configuration

## 2026-12-04

- build: cargo runs in a Docker build container by default (no sudo)
- ci: install docker-buildx for BuildKit builds [skip ci]
- ci: set up Basecamp pipeline for a clean runner [skip ci]

## 2026-12-03

- Remove .github folder [skip ci]
- Add Basecamp pipeline [skip ci]

## 2026-12-02

- fix(vendor): restore missing vendored crate files
- docs: describe the Docker-based default make target
- build: make the Docker build the default make target

## 2026-12-01

- Initial public release of Arches-Configuration
