_Owner: TBD | Last updated: 2026-01-12 | Status: Draft_

# Team Standards for Development

- A concise summary of the most important working rules for our team, especially as they apply to development.
  - Team Communication Standards – Concise summary of 461 policy. 
  - Coding Standards – language/style guides, linting, formatting, comments, etc.
  - Testing Plan & How to Run Tests – What you test (unit, integration, manual checks), test data, and how to run everything.
  - Branching & Release – git flow, versioning, tagging, release checklist.
  - Coding Review – when and how is code reviewed, using pull-requests, formal review sessions, pair-programming, etc.
  - CI/CD – policy and pipeline overview, who builds what and when, what runs where.

## Team Communication Standards (461 policy summary)
- Primary channel: Discord
- Response expectations: At least 3x a week, preferably every other day
- Meeting cadence: Weekly, asynchronous check-ins via Discord.
- Decision capture: All decisions recorded in the wiki Decision Log.

## Coding Standards
- Languages & style guides: Flutter/Dart
- Formatting: Dart style guide.
- Linting: TBD
- Commenting & documentation: TBD
- Static analysis: TBD

## Testing Plan & How to Run Tests
### What we test
- Unit tests: Any isolated, functional unit of code.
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
- Branch model (e.g., trunk-based or GitFlow): trunk-based. Primary repository lives in "main" trunk while individual changes are made in either developer-specific branches or in feature specific branches.
- Branch naming: `feature/the-feature-being-worked-on` or `dev/myname`
- Versioning/tagging: None at this time.
- Release checklist:
  - [ ] Build
  - [ ] Lint/format
  - [ ] Test suite
  - [ ] Demo script updated
  - [ ] Release notes updated

See [[Branching Strategy]] for more details.

## Coding Review
- PR required: Yes
- Required approvals: At least one approval from a member of the development team
- Review checklist: correctness, tests, security, maintainability
- When pair-programming is used: As needed

## CI/CD
- Pipeline triggers: TBD
- Stages: build → lint → test → package → deploy (if any)
- Environments: dev/staging/prod (if any)
- Ownership: TBD

