_Owner: TBD | Last updated: 2026-03-11 | Status: Alpha_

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
- Linting: none
- Commenting & documentation: no strict requirement for docstrings, but inline comments to give "why" explanations where useful
- Static analysis: none

## Testing Plan & How to Run Tests
### What we test
- Unit tests: Any isolated, functional unit of code.
- Integration tests: Feature flows like “add journal entry,” “cloud sync,” “on this day” logic
- Manual checks / smoke tests: App launch, navigation, offline/online sync.

### Test data
No dev or test environment as it is overkill for the Firebase setup. Local tests rely on mocked and stubbed dependencies.

### How to run tests
Change into the `Tinylines/` directory, then:
```bash
flutter test
```
This command will run the entire test suite. Add the `--verbose` tag if needed. 

## Branching & Release
- Branch model (e.g., trunk-based or GitFlow): trunk-based. Primary repository lives in "main" trunk while individual changes are made in either developer-specific branches or in feature specific branches.
- Branch naming: `feature/the-feature-being-worked-on` or `dev/myname`

See [[Branching Strategy]] for more details.

## Coding Review
- PR required: Yes
- Required approvals: At least one approval from a member of the development team
- Review checklist: correctness, tests, security, maintainability

## CI/CD
None at this time.

