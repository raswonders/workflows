# workflows

Reusable Cursor workflows and custom commands for development automation.

## What is this?

This repository contains reusable [Cursor](https://cursor.sh) custom slash commands and workflows that can be copied into other projects or used globally across all your Cursor projects.

Cursor custom commands are defined in `.cursor/commands/*.md` files. Each file becomes a slash command (e.g., `/triage-review`) that you can invoke in Cursor Agent to run a specific automated workflow.

## Available Commands

### `/triage-review` - Triage Sourcery AI Reviews

Automates the process of reviewing and triaging [Sourcery AI](https://sourcery.ai) bot comments on GitHub pull requests in Go projects.

#### What it does

When you run `/triage-review` on a PR branch, Cursor Agent will:

1. Find the GitHub PR for your current branch
2. Fetch all review comments from the Sourcery AI bot
3. Read the actual code at each comment location
4. Judge each comment as:
   - **Fix now**: Valid issues (bugs, security, resource leaks, API breakage, concurrency problems)
   - **Optional**: Minor improvements that aren't critical
   - **Ignore**: Style nitpicks, redundant suggestions, or incorrect advice
5. Apply Go-specific judgment (skeptical of style nits that gofmt/go vet/golangci-lint handle, serious about error handling, nil safety, goroutine leaks, and exported API changes)
6. Present a grouped summary with file:line references and recommended actions
7. Wait for your confirmation before making any code changes
8. Apply only the changes you approve, then run `go build`, `go vet`, and `go test`

#### Prerequisites

- [GitHub CLI](https://cli.github.com/) installed and authenticated (`gh auth login`)
- [Sourcery AI](https://sourcery.ai) installed on your GitHub repository
- A Go project with an open pull request that Sourcery has reviewed

#### Installation

**Per-project installation:**

Copy the command file into your project:

```bash
mkdir -p .cursor/commands
cp /path/to/workflows/.cursor/commands/triage-review.md .cursor/commands/
```

Or clone this repo and copy the file:

```bash
git clone https://github.com/{owner}/workflows.git
cp workflows/.cursor/commands/triage-review.md .cursor/commands/
```

**Global installation (all projects):**

If Cursor supports global commands (verify in [Cursor documentation](https://docs.cursor.com)), you can install to `~/.cursor/commands/`:

```bash
mkdir -p ~/.cursor/commands
cp .cursor/commands/triage-review.md ~/.cursor/commands/
```

> **Note**: Global command support depends on your Cursor version. Check the official documentation to confirm this feature is available.

#### Usage

1. Open a pull request in your Go project
2. Wait for Sourcery AI to post its review
3. In Cursor, switch to the PR branch
4. Open Cursor Agent (Cmd+K or Ctrl+K)
5. Type `/triage-review` and press Enter
6. Review the grouped recommendations
7. When prompted, tell Cursor which fixes to apply (e.g., "apply all fix now items" or "apply items 1, 3, and 5")
8. Cursor will apply the changes and run tests

You can also include other reviewers: `/triage-review @username`

#### Example Output

```
## Sourcery Review Triage for PR #123: Add user authentication

Found 8 comments from Sourcery AI.

### 🔴 Fix Now (3)

- `auth/token.go:45` - Unchecked error from jwt.Parse could cause nil dereference
  Sourcery's suggestion: "Add error handling for Parse result"
  Recommended action: Add error check and return error to caller

- `server/handler.go:89` - Context not canceled, potential goroutine leak
  Sourcery's suggestion: "Use context with cancel"
  Recommended action: Create context with cancel and defer cancel()

### 🟡 Optional (3)

- `models/user.go:12` - Variable name could be more descriptive

### ⚪ Ignore (2)

- `main.go:5` - Blank line suggestion (gofmt already handles this)
```

## Contributing

Feel free to submit pull requests with additional commands or improvements to existing ones.

## License

MIT
