_Owner: TBD | Last updated: 2026-03-04 | Status: Draft_

# Start Here
This wiki is for the TinyLines application.
<table>
  <tr>
    <td>

## About TinyLines:
Frequent personal journaling supports emotional well being, mindfulness, and routine awareness, yet many individuals lack the time or motivation to maintain traditional journaling habits. Existing journaling tools often require too much effort, leading users to abandon the habit. TinyLines is a mobile application designed to remove these barriers by offering a fast, minimal effort journaling approach that supports short text entries, mood tracking, and optional photo memories. The system incorporates features such as daily reminders and an “On This Day” view to promote consistency and user reflection. Design considerations and technologies are discussed in this document, including data models, notification scheduling, and user centered interfaces that encourage frequent engagement without overwhelming the user.


## Wiki pages
- [Project Overview & Goals](<Project Overview & Goals>)
  - A one-page summary of the problem, who benefits, and what “success” looks like (a short demo checklist works well). This anchors the team and gives graders a clear lens for evaluation.
- [Team Standards for Development](<Team Standards for Development>)
  - A concise summary of the most important working rules for your team, especially as they apply to development. Should cover:
    - Team Communication Standards – Concise summary of 461 policy. Update if necessary.
    - Coding Standards – language/style guides, linting, formatting, comments, etc.
    - Testing Plan & How to Run Tests – What you test (unit, integration, manual checks), test data, and how to run everything.
    - Branching & Release – git flow, versioning, tagging, release checklist.
    - Coding Review – when and how is code reviewed, using pull-requests, formal review sessions, pair-programming, etc.
    - CI/CD – policy and pipeline overview, who builds what and when, what runs where.
- [Requirements & Scope](<Requirements & Scope>)
  - Your key project requirements in condensed form. Include any important user stories, features or detailed specifications, metrics (e.g., responsiveness, reliability, projected number of users), project risks, plus links to important resources (Requirements Doc). Keeps the project feasible and ties testing back to intent.
- [System Design (with diagrams)](<System Design (with diagrams)>)
  - The big picture: main parts, how they talk, data flow, key assumptions, and links to important resources (Design Doc). Builds a shared mental model so teammates and reviewers can follow your design.
- [Developer Setup & Project Conventions](<Developer Setup & Project Conventions>)
  - Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”
- [Decision Log (short design notes)](<Decision Log (short design notes)>)
  - Small entries with: the question, options, the choice, and why (date + owner). Prevents re-hashing old debates and shows your reasoning to graders.
- [Release Plan & Notes (milestones/demos)](<Release Plan & Notes (milestones - demos)>)
  - For each milestone: what’s new, how to try it, and known issues. Helps you plan demos, communicate change, and track progress over the term.
- [Handoff, Reflection, and Future Work](<Handoff, Reflection, and Future Work>)
  - Limits of the current build, “if we had two more weeks,” and tips for the next team. Shows thoughtful reflection and sets up continuity.

## Recommended pages
- [Demo Scripts](<Demo Scripts>) – step-by-step flows for sprint demos & final presentation.
- [User Guide](<User Guide>) – user guide and walkthrough.
- [Handoff & Future Work](<Handoff & Future Work>) – known gaps, next steps, wishlist, lessons learned.
- [Licenses & Credits](<Licenses & Credits>) – third-party deps, licenses, attributions.
- [FAQ](<FAQ>) – The beginnings of a knowledge base.

## Demo checklist (definition of success)
- [ ] User can register a new account with email and password
- [ ] User can sign in to an existing account
- [x] User can create a journal entry for today
- [x] User can attach a photo to a journal entry
- [x] Entry is saved and appears in the Recent Entries list
- [x] Calendar shows dots on days with entries
- [x] Tapping a past date opens that day's entry
- [x] On This Day screen shows past entries for today's date
- [x] Settings page opens and notification toggle works
- [x] Daily reminder notification is scheduled
- [ ] User can sign out
