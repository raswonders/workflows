# workflows

Reusable Cursor workflows and custom commands.

## What is this?

This repository holds reusable [Cursor](https://cursor.com) custom slash commands. Copy a command into another repo, or install it globally if your Cursor version supports that.

Cursor reads custom commands from `.cursor/commands/*.md`. The file body is the prompt Cursor Agent runs when you type the command (for example `/triage-review`).

## Available commands

### `/triage-review`

Triage [Sourcery AI](https://sourcery.ai) review comments on the GitHub pull request for the current branch. It works in any repo and is tuned for TypeScript.

#### What it does

1. Finds the pull request for the current branch (`gh pr view`).
2. Fetches Sourcery's PR-level review and inline comments. An optional argument can include other reviewers (`/triage-review @username`).
3. Opens the code at each comment and judges it as:
   - **Fix now**: correctness, error handling, null/undefined, async or concurrency, security, resource leaks, or public API and serialization changes.
   - **Optional**: a reasonable improvement that is not required.
   - **Ignore**: a style nit the project's formatter or linter already enforces (Prettier, ESLint, Biome, and similar), a suggestion that fights existing conventions, or advice that is wrong.
4. In TypeScript, rejects suggestions that weaken types with `any` or non-null assertions without a reason, and flags changes to exported types.
5. Prints a compact list with `file:line` and a suggested change. It does not edit code until you confirm which items to apply.
6. After you confirm, applies only those items, then runs the checks this repo already defines (typecheck, lint, and test scripts via the lockfile's package manager, or the checks the repo documents).

#### Prerequisites

- [GitHub CLI](https://cli.github.com/) installed and authenticated (`gh auth login`)
- Sourcery installed on the target repository
- An open pull request that Sourcery has reviewed

#### Install

**One repo:**

```bash
mkdir -p .cursor/commands
cp /path/to/workflows/.cursor/commands/triage-review.md .cursor/commands/
```

**Every project on your machine:**

Cursor also loads user-level commands from `~/.cursor/commands/` (same markdown format). Copy the file there to use `/triage-review` without adding it to each repo:

```bash
mkdir -p ~/.cursor/commands
cp .cursor/commands/triage-review.md ~/.cursor/commands/
```

Project commands in `.cursor/commands/` are what you commit and share. User-level commands stay on your machine.

#### Use

1. Open a pull request and wait for Sourcery's review.
2. Check out that branch in Cursor.
3. In Agent, run `/triage-review`.
4. Confirm which items to apply. The agent edits only those, then runs the project's own checks.

#### Example

```
## Sourcery Review Triage for PR #123: Add session refresh

Found 6 comments from Sourcery AI.

### Fix now (2)

- `src/auth/session.ts:45` — refresh() ignores a rejected fetch, so a failed refresh looks successful
  Suggested change: await the response, check response.ok, and throw on failure

- `src/api/client.ts:88` — exported Session type drops expiresAt, which changes the JSON clients already parse
  Suggested change: keep expiresAt on the exported type and the serialized object

### Optional (2)

- `src/auth/session.ts:18` — name tokenValue is clearer than tv

### Ignore (2)

- `src/auth/session.ts:3` — import order nit; ESLint already enforces this
- `src/auth/session.ts:60` — suggestion replaces a typed error with `any`
```

## Contributing

Pull requests for new commands or improvements are welcome.

## License

MIT
