# Contract

Contract is a plain-text format for specifying software behavior before writing code. You define what the software should do. An AI coding agent writes the code, runs the tests, and checks the results against your requirements.

The agent must ask for clarification when requirements are ambiguous. It must not change the requirements or weaken tests to make the implementation pass.

## Login example

```text
feature Login

spec {
  user can login with valid credentials
}

rules {
  email must be valid
  password must contain >= 8 characters
  invalid credentials must return 401
  successful login must create a session
}

checklist {
  login succeeds
  wrong password rejected
  unknown email rejected
  empty fields rejected
  session expires after 24h
}
```

## Write a contract

1. Copy [example.rule](example.rule) into your project and rename it for the feature. Replace `Login` with the feature name and describe the user’s goal in `spec`.
2. List the required behavior in `rules`. In `checklist`, cover successful outcomes, failures, and edge cases.
3. Copy [contract.config.json](contract.config.json) to the project root. Set `workingFolders` to the source directories the rule applies to, using paths relative to that root. The example uses `src`.
4. When working with a coding agent, share [AGENTS.md](AGENTS.md) alongside the rule and config. It explains how to preserve existing requirements and check edits.

You can edit the files in any text editor. The checklist describes expected results and does not run automatically.

## File-level guidance

You can also give the agent rules for specific files. In this example, the agent reviews changes under `src/auth/` for security and architecture issues and runs the relevant tests.

```text
file "src/auth/*"

rules {
  no hardcoded secrets
  no direct database access from controllers
  all errors must be typed
}

verify {
  security
  architecture
  tests
}
```
