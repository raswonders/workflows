# Triage Sourcery AI Review

You are helping the user triage automated code review comments from Sourcery AI on a GitHub pull request.

## Steps

1. **Find the PR for the current branch**
   - Run `gh pr view --json number,url,headRefName,title` to get PR details
   - If no PR exists, fail with: "No pull request found for this branch. Create a PR first with `gh pr create`"
   - If `gh` is not authenticated, fail with: "GitHub CLI not authenticated. Run `gh auth login` to authenticate"

2. **Fetch Sourcery's review comments**
   - Fetch the PR-level review summary: `gh api repos/{owner}/{repo}/pulls/{number}/reviews --paginate`
   - Fetch inline review comments: `gh api repos/{owner}/{repo}/pulls/{number}/comments --paginate`
   - Filter to comments where the author's login contains "sourcery" (case-insensitive)
   - If the user provided an argument (e.g., `/triage-review @username`), also include comments from that reviewer

3. **Judge each comment**
   For every Sourcery comment:
   - Use `gh pr view {number} --json files` to get the list of changed files
   - Read the actual code at the referenced file and line using the Read tool
   - Examine the surrounding context (at least 10 lines before and after)
   - Classify the comment as:
     - **Fix now**: Valid issue that should be addressed (security, bugs, resource leaks, API breakage, concurrency issues, nil dereference risks, error handling problems)
     - **Optional**: Minor improvement or style preference that could be applied but isn't critical
     - **Ignore**: Nitpick that conflicts with Go idioms, redundant with existing tools (gofmt, go vet, golangci-lint), or incorrect advice

4. **Go-specific judgment criteria**
   - **Be skeptical of**: Pure formatting/style nits (gofmt handles these), naming conventions that conflict with Go idioms, micro-optimizations without proof
   - **Take seriously**: 
     - Error handling issues (unchecked errors, wrong error wrapping, missing context)
     - Nil pointer dereference risks
     - Goroutine/channel misuse (leaks, deadlocks, race conditions)
     - Resource leaks (unclosed files, connections, contexts without cancel)
     - Exported API changes that break compatibility
   - **Flag as critical**: 
     - Changes affecting serialization (struct tags, JSON field names, `omitempty`, type changes)
     - Public API signature changes
     - Breaking changes to exported types, functions, or methods

5. **Output grouped recommendations**
   Present results in this format:

   ```
   ## Sourcery Review Triage for PR #{number}: {title}

   Found {total} comments from Sourcery AI.

   ### 🔴 Fix Now ({count})
   
   - `{file}:{line}` - {one-line reason}
     Sourcery's suggestion: {brief quote}
     Recommended action: {what to do}

   ### 🟡 Optional ({count})
   
   - `{file}:{line}` - {one-line reason}

   ### ⚪ Ignore ({count})
   
   - `{file}:{line}` - {one-line reason}
   ```

6. **Wait for user confirmation**
   - Do NOT edit any code automatically
   - Ask: "Which items would you like me to apply? (Reply with numbers from 'Fix Now', or 'all fix now', or 'none')"
   - Wait for the user's response

7. **Apply confirmed changes**
   After the user confirms which changes to make:
   - Apply only the approved changes
   - Run validation: `go build ./...`
   - Run static analysis: `go vet ./...`
   - Run tests: `go test ./...`
   - Report any failures and ask if the user wants to fix them or revert the changes

## Notes

- If there are no Sourcery comments, respond: "No comments found from Sourcery AI on this PR."
- If Sourcery's summary comment exists, include a brief mention of it but focus triage effort on inline code comments
- Read the actual code context—do not judge comments based on their text alone
- When in doubt about Go idioms, err on the side of keeping existing code unless there's a clear correctness issue
