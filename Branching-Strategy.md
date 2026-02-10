Git Branching Strategy
Our workflow utilizes three primary tiers of branches to manage the lifecycle of a feature from conception to production.

1. Branch Hierarchy
main: The source of truth. This branch contains stable, production-ready code. No one commits directly to main.

feature/the-feature-being-worked-on: These are shared branches used for specific tasks or user stories. They originate from main and serve as the staging ground for a feature before it is finalized.

dev/developer-name: Individual sandboxes. These branches allow developers to save their work-in-progress to the remote server without affecting the shared feature branches or the main codebase.

2. The PR, Review, and Merge Workflow
To maintain code quality, we follow a strict Pull Request (PR) process:

Development: A developer works in their personal dev/ branch. Once a task is ready for internal team review, they open a PR into the relevant feature/ branch.

Peer Review: At least one other team member must review the code. This ensures consistency and catches potential bugs early.

Integration: Once the feature is complete and tested within the feature/ branch, a final PR is opened to merge the feature/ branch into main.

Cleanup: After a successful merge into main, the feature/ branch and associated dev/ branches are deleted to keep the repository clean.