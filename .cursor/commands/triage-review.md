# Triage Sourcery AI Review

Triage automated review comments from Sourcery AI on the GitHub pull request for the current branch. Do not edit code until the user confirms which items to apply.

## Steps

1. **Find the PR for the current branch**
   - Run `gh pr view --json number,url,headRefName,title`.
   - If `gh` is not authenticated, stop and say: "GitHub CLI is not authenticated. Run `gh auth login`."
   - If there is no pull request for this branch, stop and say: "No pull request found for this branch. Create one with `gh pr create`."

2. **Fetch Sourcery's comments**
   - Resolve `{owner}/{repo}` from `gh repo view --json nameWithOwner`.
   - PR-level reviews and summary: `gh api repos/{owner}/{repo}/pulls/{number}/reviews --paginate` (or `gh pr view --comments`).
   - Inline review comments: `gh api repos/{owner}/{repo}/pulls/{number}/comments --paginate`.
   - Keep comments whose author login contains `sourcery` (case-insensitive).
   - If the user passed extra reviewers (for example `/triage-review @username`), include those authors too.

3. **Judge each comment against the code**
   For every kept comment:
   - Open the file and line it references (plus surrounding context). Do not judge from the comment text alone.
   - Classify it as:
     - **Fix now**: a real correctness, safety, or compatibility problem.
     - **Optional**: a reasonable improvement that is not required.
     - **Ignore**: a style nit, something the project's formatter or linter already enforces, advice that conflicts with existing conventions, or advice that is wrong.

4. **Judgment criteria**
   Take these seriously:
   - Correctness bugs
   - Error handling (swallowed errors, missing context, wrong control flow on failure)
   - Null and undefined handling
   - Async and concurrency issues (unhandled rejections, races, missing cancellation, leaked work)
   - Security issues
   - Resource leaks (unclosed handles, listeners, timers, connections)
   - Public API or serialization changes (exported signatures, response shapes, field names, optional vs required fields)

   Be skeptical of:
   - Pure style or formatting nits that the repo's formatter or linter already enforces (Prettier, ESLint, Biome, or whatever this repo uses)
   - Suggestions that conflict with the repo's existing conventions
   - Micro-optimizations with no evidence

   In TypeScript (and typed JS):
   - Do not accept a suggestion that weakens types with `any`, `as any`, or a non-null assertion (`!`) unless there is a concrete reason in the code
   - Flag changes to exported types, function signatures, and serialized shapes as compatibility risks

5. **Output a compact grouped list**

   ```
   ## Sourcery Review Triage for PR #{number}: {title}

   Found {total} comments from Sourcery AI.

   ### Fix now ({count})

   - `{file}:{line}` — {one-line reason grounded in the code}
     Suggested change: {what to do}

   ### Optional ({count})

   - `{file}:{line}` — {one-line reason}
     Suggested change: {what to do}

   ### Ignore ({count})

   - `{file}:{line}` — {one-line reason}
   ```

   Mention the PR-level summary briefly if one exists. Focus the list on inline comments. If there are no matching comments, say so and stop.

6. **Wait for confirmation**
   - Do not edit any code.
   - Ask which items to apply (for example "all fix now", specific items, or "none") and wait.

7. **Apply only what was confirmed, then verify**
   - Apply only the approved items.
   - Detect the project's checks and run only what exists:
     - Package manager from the lockfile: `pnpm-lock.yaml` → pnpm, `yarn.lock` → yarn, `bun.lock` or `bun.lockb` → bun, `package-lock.json` → npm. If none of these exist, use whatever the repo documents.
     - From `package.json` scripts, run typecheck when present (a `typecheck` script, or `tsc --noEmit` if that is how the repo typechecks), then lint, then test. Use the detected package manager (`pnpm run …`, `yarn …`, `bun run …`, or `npm run …`).
     - If `package.json` has no such scripts, run the checks the README or other project docs describe. If none are documented, say so and skip verification.
   - Report failures and ask whether to fix them or revert the applied changes.

## Notes

- If there are no Sourcery comments, respond: "No comments found from Sourcery AI on this PR."
- Prefer keeping existing code when a comment is only stylistic or fights the repo's conventions.
