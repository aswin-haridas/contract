# Repository Guidelines

## Project structure

Contract documents software behavior in plain text. All project files live at the repository root. Start with `README.md` for the syntax and `example.rule` for the Login example. Use the testing guidance below when implementing a contract in another project. In `contract.config.json`, `workingFolders` lists source paths relative to that project’s root. The sample value `src` refers to the consuming project.

## Writing contracts

Follow the examples’ two-space indentation inside braces. Keep block names lowercase, put opening braces on the same line as the block name, and separate blocks with a blank line.

- Start with a descriptive name such as `feature Login`. For new files, prefer a matching name such as `login.rule`.
- State the user’s goal in `spec`, required behavior in `rules`, and observable outcomes in `checklist`. Include success, failure, and boundary cases.
- For file-specific guidance, use a quoted glob such as `file "src/auth/*"`, followed by `rules` and `verify` blocks. Apply the rules to matching files and perform every listed review or check.

## Local checks

This repository has no build step or automated test suite. Run these checks from the root.

- `python3 -m json.tool contract.config.json` validates JSON syntax. Review folder paths separately.
- `git diff --check` flags whitespace errors in unstaged tracked changes. Use `git diff --cached --check` for staged changes.
- `git status --short` lists changed and untracked files. Review new files directly.

Keep the README Login example identical to `example.rule`.

## Testing implementations

Clarify ambiguous or conflicting requirements first. Write tests before implementation and review assertions against the contract. Where feasible, run them and confirm missing behavior causes the expected failures. Investigate unexpected passes and unrelated failures before proceeding. Implement the required behavior, then rerun the tests, regression suite, and applicable verification checks. Check every rule and checklist item. Fix defects in the implementation. Never weaken, skip, delete, or bypass tests or change requirements to make code pass.

## Commits and pull requests

The sole commit, `Initial commit`, establishes no naming convention. Prefer focused, imperative subjects such as `Clarify Login session expiry`. In pull requests, explain the behavior affected, list checks performed, and flag anything unverified.
