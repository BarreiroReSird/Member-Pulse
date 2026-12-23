<!--
File: CONTRIBUTING.md
Author: BarreiroReSird
Contributors: BarreiroReSird
Summary: Contribution guidelines for Member-Pulse: language rules, mandatory file headers, and engineering expectations.
-->

# Contributing to Member-Pulse

Thank you for your interest in contributing. This document describes the
project's rules and expectations for contributions. Development has not
started yet; these rules apply to all work once it begins.

## Language

Write all code, comments, tests, and documentation in English. This includes
identifiers, prose, and inline comments. Do not use any other language in
tracked files.

## File headers

Start every file in this repository with an HTML comment header block in the
following exact order:

```html
<!--
File: <file name>
Author: <original author>
Contributors: <all contributors, including the original author>
Summary: <one-line summary of the file>
-->
```

The `Author` field names the original author of the file. The `Contributors`
field lists every person who has contributed to the file, and the original
author's name must always appear inside `Contributors`, even when others have
contributed. List GitHub profile usernames, not real names. For example, a
file originally written by NullVex and later updated by GrimBolt-77 and
SirLobster3000 uses this header:

```html
<!--
File: dues_service.py
Author: NullVex
Contributors: NullVex, GrimBolt-77, SirLobster3000
Summary: FIFO allocation of payments to outstanding dues.
-->
```

Rules and exceptions:

- The root `README.md` is the only file exempt from the header block.
- If line 1 of a file type is reserved for another purpose (for example, a
  shebang line in executable scripts), leave exactly one blank line between
  that reserved line and the header comment.
- When a file gains a new contributor, append their name to the
  `Contributors` line; the original author must always remain listed.
- JSON files cannot carry comments, so headers are not applied to them; keep
  their keys clear on their own.

## Engineering expectations

### Tests

- Write small, real integration tests that exercise actual behavior against
  the real components (for example, the database), not mocks of your own code.
- Keep tests deterministic and repeatable, with no dependence on external
  services or secrets.

### Data safety

- Never perform hard deletes on member or financial records. Use soft delete
  or reversal mechanisms (see [DECISIONS.md](DECISIONS.md)).
- Never commit secrets, credentials, tokens, or real member data.
- Never commit local database dumps or exports. Database state stays local.

### General

- Keep changes focused and small; avoid unrelated refactors in the same
  change.
- Follow the existing code style and conventions of the file or module you are
  editing.
- All contributions are subject to human review before acceptance.

## Local setup outline (planned)

The planned local environment will use PostgreSQL in Docker Compose:

- A `docker-compose.yml` (or equivalent) will define a single PostgreSQL
  service.
- A persistent named volume will store database data across restarts.
- Environment configuration will require zero secrets; all settings will be
  safe defaults suitable for local development.
- No real member data will be used anywhere in the local setup; seed with
  synthetic data only.
