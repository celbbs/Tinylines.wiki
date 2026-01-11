_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# Team Standards for Development

- A concise summary of the most important working rules for your team, especially as they apply to development. Should cover:
  - Team Communication Standards – Concise summary of 461 policy. Update if necessary.
  - Coding Standards – language/style guides, linting, formatting, comments, etc.
  - Testing Plan & How to Run Tests – What you test (unit, integration, manual checks), test data, and how to run everything.
  - Branching & Release – git flow, versioning, tagging, release checklist.
  - Coding Review – when and how is code reviewed, using pull-requests, formal review sessions, pair-programming, etc.
  - CI/CD – policy and pipeline overview, who builds what and when, what runs where.

## Team Communication Standards (461 policy summary)
- Primary channel: Discord
- Response expectations: At least 3x a week, preferably every other day
- Meeting cadence: TBD
- Decision capture: All decisions recorded in the wiki Decision Log.

## Coding Standards
- Languages & style guides: Flutter/Dart
- Formatting: Dart style guide.
- Linting: TBD
- Commenting & documentation: TBD
- Static analysis: TBD

## Testing Plan & How to Run Tests
### What we test
- Unit tests: TBD
- Integration tests: Feature flows like “add journal entry,” “cloud sync,” “on this day” logic
- Manual checks / smoke tests: App launch, navigation, offline/online sync.

### Test data
- Seed data strategy: Include sample journal entries in a JSON fixture for dev/test environments.
- Fixtures strategy: TBD
- Sensitive data policy: No real user data, only test data in repo.

### How to run tests
```bash
# unit
TBD

# integration
TBD

# full suite
TBD
```

## Branching & Release
- Branch model (e.g., trunk-based or GitFlow): TBD
- Branch naming: TBD
- Versioning/tagging: TBD
- Release checklist:
  - [ ] Build
  - [ ] Lint/format
  - [ ] Test suite
  - [ ] Demo script updated
  - [ ] Release notes updated

## Coding Review
- PR required: TBD
- Required approvals: TBD
- Review checklist: correctness, tests, security, maintainability
- When pair-programming is used: TBD

## CI/CD
- Pipeline triggers: TBD
- Stages: build → lint → test → package → deploy (if any)
- Environments: dev/staging/prod (if any)
- Ownership: TBD

