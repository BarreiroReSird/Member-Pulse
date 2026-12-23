# Member-Pulse

Member-Pulse is a planned multi-association web application for member, dues,
and correspondence management across multiple independent associations from a
single deployment. It is intended to be built as a responsive
progressive web app (PWA) targeting Windows, macOS, iPadOS, iOS, and Android,
including installable, offline-capable experiences on each platform.

**Status:** development has not started yet. This repository currently contains
documentation only; no application code exists at this time.

## Motivation

Member-Pulse is planned in response to difficulties reported by a local club
in its membership administration. The club described problems with
membership dues records, payment proofs submitted by members, and payment
confirmations. These tasks were handled manually, which was slow and prone to
error.

The project aims to address these problems with a dedicated tool for the full
membership lifecycle: a member directory, dues and payment records, payment
proof storage, and member communications through a human reviewed approval
process.

## Planned features

- Member directory with dual member identifiers
- FIFO dues tracking with credit remainder support
- Port and adapter ingestion of external events with idempotent processing
- Human approval queue for outbound email with subject and body editing
- Role based access control (owner/admin, treasurer, reviewer, viewer)
- Mandatory two factor authentication (TOTP) for privileged roles

## Responsive parity

The admin interface will have full feature parity on mobile and desktop. The
same features will be available on every supported platform; only the layout
will adapt responsively to screen size and input method.

## Planned architecture

The planned stack is an Angular frontend, built as a responsive progressive
web app, and a .NET (ASP.NET Core) backend, both living inside a single
monorepo. The intended architecture is described in
[DECISIONS.md](DECISIONS.md), which records accepted design decisions ahead of
implementation.

## License

There is no license file in this repository. All rights are reserved. Code and
documentation are provided for internal use; contributions are welcome and will
be reviewed before acceptance (see [CONTRIBUTING.md](CONTRIBUTING.md)).

## Local setup (planned)

The planned local environment will run PostgreSQL in Docker Compose with a
persistent named volume, use zero secrets, and contain no real member data.
Exact setup steps will be documented once development begins; see
[CONTRIBUTING.md](CONTRIBUTING.md) for the current outline.

## Documentation

- [CONTRIBUTING.md](CONTRIBUTING.md): contribution rules and planned local setup
- [DECISIONS.md](DECISIONS.md): architecture decision records
- [LOG.md](LOG.md): operational log template and baseline entries
- [CHANGELOG.md](CHANGELOG.md): release history

## AI assistance

Minor portions of this repository's documentation were drafted with assistance
from automated tools and reviewed by a human maintainer before inclusion. All
content remains subject to human review and approval.
