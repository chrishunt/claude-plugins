# jig workflow

The jig plugin is installed. Follow its workflow for every change, in every repo, unless the user or the repo's CLAUDE.md says otherwise.

- Before any change that edits files, follow `jig:design-first`.
- Once the user confirms the design, before the first file edit in a git repo, follow `jig:start-work`. Never change files on the main checkout. The yes covers committing, pushing, opening the PR, and reviewing it: check back only once it's open and reviewed.
- When designing, building, or reviewing an app, tool, or service, follow `jig:build-principles`.
- Before creating a PR or editing its title or description, load `jig:pr-style`.
- After opening a PR for finished work, or pushing new non-trivial commits to one already reviewed (other than `jig:review-pr`'s own fixes), run `jig:review-pr`.
- When the approved design is a stack of PRs, build the whole stack before checking back. For each PR in order: `jig:start-work` on the previous PR's branch, build, open the PR, run `jig:review-pr`, then start the next. Stop early only when `jig:review-pr` says to, or the work needs something materially different from the design. Then send one report: each PR in order with its link and title, under it the non-empty sections of its review report, and, if the stack stopped early, where and why.
- When the user asks to merge a PR, follow `jig:ship`. After a PR merges any other way, run `jig:cleanup-work` on its branch.
