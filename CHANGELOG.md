<!--
File: CHANGELOG.md
Author: BarreiroReSird
Contributors: BarreiroReSird
Summary: Release history for Member-Pulse; initial entry covers the repository documentation baseline.
-->

# Changelog

All notable changes to this project are documented in this file. The format
follows Keep a Changelog, and this project adheres to Semantic Versioning.

## [0.1.0] - 2026-12-23

### Added

- Repository documentation baseline: `README.md`, `CONTRIBUTING.md`,
  `DECISIONS.md`, `LOG.md`, and this `CHANGELOG.md`.
- Architecture decision records that cover PostgreSQL in Docker Compose, the
  Angular frontend and .NET backend monorepo stack, local
  authentication with mandatory TOTP for privileged roles, RBAC roles,
  FIFO dues with credit remainder, fee change preservation, member billing
  exemptions, discounts, and plans, manual reversals, dual member IDs,
  port and adapter ingestion with `event_time` idempotency,
  `needs_recheck` replay handling and dispatch blocking, the human email
  approval queue, and environment restricted API documentation.
- Black box operational log template with initial baseline entries.

### Notes

- This release contains documentation only. No application code exists yet.
- There is no license file in this repository; all rights are reserved.
  Contributions are welcome under review (see `CONTRIBUTING.md`).
