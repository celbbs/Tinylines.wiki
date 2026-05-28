_Owner: TBD | Last updated: 2026-03-04 | Status: Draft_

# Start Here
This wiki is for the TinyLines application.
<table>
  <tr>
    <td>

## About TinyLines:
Frequent personal journaling supports emotional well being, mindfulness, and routine awareness, yet many individuals lack the time or motivation to maintain traditional journaling habits. Existing journaling tools often require too much effort, leading users to abandon the habit. TinyLines is a mobile application designed to remove these barriers by offering a fast, minimal effort journaling approach that supports short text entries, mood tracking, and optional photo memories. The system incorporates features such as daily reminders and an “On This Day” view to promote consistency and user reflection. Design considerations and technologies are discussed in this document, including data models, notification scheduling, and user centered interfaces that encourage frequent engagement without overwhelming the user.

- User Guide: https://docs.google.com/document/d/1rSkxKiNm9QAWi4VGoBYakIxXO1dR7Nx61I0uoSWfWr0/edit?usp=sharing


## Wiki pages
- [Project Overview & Goals](https://github.com/celbbs/Tinylines/wiki/Project%20Overview%20&%20Goals)
  - A one-page summary of the app, who benefits, and what "success" looks like.
- [Team Standards for Development](https://github.com/celbbs/Tinylines/wiki/Team%20Standards%20for%20Development)
  - A concise summary of the most important working rules for our team, especially as they apply to development. Covers:
    - Team Communication Standards – Concise summary of 461 course policy.
    - Coding Standards – language/style guides, linting, formatting, comments, etc.
    - Testing Plan & How to Run Tests – What we test (unit, integration, manual checks), test data, and how to run everything.
    - Branching & Release – git flow, versioning, tagging, release checklist.
    - Coding Review – when and how is code reviewed, using pull-requests, formal review sessions, pair-programming, etc.
    - CI/CD – policy and pipeline overview, who builds what and when, what runs where.
- [Requirements & Scope](https://github.com/celbbs/Tinylines/wiki/Requirements%20&%20Scope)
  - Our key project requirements in condensed form. Includes any important user stories, features or detailed specifications, metrics (e.g., responsiveness, reliability, projected number of users), project risks, plus links to important resources (Requirements Doc).
- [System Design (with diagrams)](https://github.com/celbbs/Tinylines/wiki/System%20Design%20(with%20diagrams))
  - The big picture: main parts, how they talk, data flow, key assumptions, and links to important resources (Design Doc).
- [Developer Setup & Project Conventions](https://github.com/celbbs/Tinylines/wiki/Developer%20Setup%20&%20Project%20Conventions)
  - Step-by-step: how to get the code, set it up, run it, and where things live in the repo.
  - For each milestone: what's new, how to try it, and known issues.
- [Handoff, Reflection, and Future Work](https://github.com/celbbs/Tinylines/wiki/Handoff,%20Reflection,%20and%20Future%20Work)
  - Limits of the current build, "if we had two more weeks," etc.
- [Ethics, Accessibility, & Inclusive Design](https://github.com/celbbs/Tinylines/wiki/Ethics,%20Accessibility,%20&%20Inclusive%20Design)
  - Our approach to building responsibly: privacy considerations, accessible UI patterns, and inclusive design decisions.
- [Data Model & Schemas](https://github.com/celbbs/Tinylines/wiki/Data%20Model%20&%20Schemas)
  - Firestore collections, document schemas, field types, and how local storage maps to the cloud data model.
- [How it Works](https://github.com/celbbs/Tinylines/wiki/How%20it%20Works)
  - A plain-language walkthrough of the app's core flows: auth, entry creation, photo handling, sync, and notifications.
- [Glossary](https://github.com/celbbs/Tinylines/wiki/Glossary)
  - Definitions for key terms used across the codebase and documentation.
- [FAQ](https://github.com/celbbs/Tinylines/wiki/FAQ)
  - Common questions about setup, usage, and known limitations.
- [User Guide](https://github.com/celbbs/Tinylines/wiki/User%20Guide)
  - Step-by-step instructions for end users: creating entries, attaching photos, managing settings, and more.

## TBD pages
- [Decision Log (short design notes)](<Decision Log (short design notes)>) – small entries with: the question, options, the choice, and why (date + owner).
- [Release Plan & Notes (milestones/demos)](<Release Plan & Notes (milestones - demos)>) – for each milestone: what's new, how to try it, and known issues.
- [Demo Scripts](<Demo Scripts>) – step-by-step flows for sprint demos & final presentation.
- [Licenses & Credits](<Licenses & Credits>) – third-party deps, licenses, attributions.

## Demo checklist (definition of success)
- [x] User can register a new account with email and password
- [ ] User can sign in to an existing account
- [x] User can create a journal entry for today
- [x] User can attach a photo to a journal entry
- [x] Entry is saved and appears in the Recent Entries list
- [x] Calendar shows dots on days with entries
- [x] Tapping a past date opens that day's entry
- [x] On This Day screen shows past entries for today's date
- [x] Settings page opens and notification toggle works
- [x] Daily reminder notification is scheduled
- [x] User can sign out
