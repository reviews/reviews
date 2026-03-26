# Claude Code for Code Reviews

Claude Code (CLI and IDE extensions) is particularly strong for reviews because
of its large context window, tool use, and ability to read entire files and
repositories rather than just diffs.

## Basic review workflow

```bash
# Review the current branch against main
claude "review the changes on this branch against main. focus on correctness and edge cases."

# Review a specific PR
claude "review PR #42 — it adds retry logic to our payment processor. check for idempotency issues."

# Review staged changes before committing
claude "review my staged changes. anything concerning?"
```

Claude Code can run `git diff`, read referenced files, and follow imports — so
it can understand context beyond the diff itself.

## Effective review prompts

### Targeted review

```
Review the changes in src/auth/ on this branch. This is a migration from
session-based auth to JWTs. I'm specifically worried about:
- token expiration edge cases
- whether the refresh flow is correct
- any places where we might accept an expired token
```

### Architecture review

```
Read through the new caching layer in src/cache/. The design doc said we'd
use write-through caching with TTL-based invalidation. Does the implementation
match that? Are there any consistency issues?
```

### Security review

```
Review this PR for security issues. It adds a file upload endpoint.
Check for: path traversal, file type validation, size limits, and
whether uploaded files could be executed.
```

### Pre-merge checklist

```
Review this branch against main. For each file changed, check:
1. Are error cases handled?
2. Are there any resource leaks?
3. Could any of these changes break existing callers?
4. Are the new tests actually testing the right behavior?
```

## Using CLAUDE.md for review standards

Add review guidelines to your project's `CLAUDE.md` so they're automatically
applied:

```markdown
# Code review standards

When reviewing code in this project:
- Flag any SQL query that doesn't use parameterized queries
- Check that all new API endpoints have rate limiting
- Verify error responses don't leak internal details
- All public functions should have tests
```

This way, every `claude "review this PR"` automatically applies your team's
standards.

## Reviewing with full repo context

One of Claude Code's key strengths: it can read files beyond the diff.

```
Review the changes to UserService.ts. Also read the tests and the
UserRepository it depends on — I want to know if the changes are
consistent with how the rest of the data layer works.
```

```
This PR changes the retry logic in api_client.py. Read the existing
error handling patterns in the codebase and tell me if this change
is consistent with them, or if it introduces a new pattern.
```

## Reviewing for specific audiences

```
I'm about to send this PR to [senior engineer who cares about performance].
Review it from a performance perspective — what questions will they ask?
```

```
Review this as if you were an on-call engineer seeing this code for the
first time during an incident. Is it understandable? Are the error messages
helpful? Could you debug a failure?
```

## Automated agentic reviews via GitHub Actions

Claude Code can run as a fully autonomous reviewer on every PR using GitHub
Actions. It checks out the repo, reads the diff with full repo context, and
posts review comments directly on the PR — no human in the loop needed for the
first pass.

### Using the official GitHub Action

Anthropic publishes a GitHub Action for this:

```yaml
name: Claude Code Review
on:
  pull_request:
    types: [opened, synchronize, reopened]
  issue_comment:
    types: [created]

jobs:
  claude-review:
    if: |
      (github.event_name == 'pull_request') ||
      (github.event_name == 'issue_comment' && contains(github.event.comment.body, '@claude'))
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
      issues: write
    steps:
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

This gives you:

- **Automatic review on every PR** — Claude reviews the diff when a PR is
  opened or updated.
- **@claude mentions** — anyone can comment `@claude` on the PR to ask
  follow-up questions, request a deeper review, or ask Claude to look at
  something specific.
- **Full repo context** — unlike diff-only tools, Claude Code checks out the
  repo and can read any file, follow imports, and check callers.

### Customizing the review with a prompt

Use the `direct_prompt` or `claude_md` inputs to control what the agent focuses
on:

```yaml
- uses: anthropics/claude-code-action@v1
  with:
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
    direct_prompt: |
      Review this PR. Focus on:
      1. Correctness — does the code do what the PR description says?
      2. Error handling — what happens when things fail?
      3. Security — any injection, auth bypass, or data leak vectors?
      Skip style nits. Only flag issues you'd block a PR for.
```

Or point to a dedicated review config:

```yaml
- uses: anthropics/claude-code-action@v1
  with:
    anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
    claude_md: .github/claude-review.md
```

Where `.github/claude-review.md` contains your team's review standards. This
keeps review instructions out of the workflow YAML and easy to update.

### Using CLAUDE.md for consistent standards

Your project's `CLAUDE.md` is automatically picked up by the action. This means
any review standards you define there apply to both interactive Claude Code
sessions and automated CI reviews:

```markdown
# Review standards

- All new API endpoints must have rate limiting
- Database queries must use parameterized queries
- Error responses must not leak stack traces or internal paths
- Changes to the payments module require extra scrutiny for idempotency
```

### Triggering on specific events

You can scope when the review runs:

```yaml
on:
  pull_request:
    types: [opened, synchronize]
    paths:
      - 'src/auth/**'
      - 'src/payments/**'
```

This limits automated reviews to security-sensitive paths, reducing noise and
cost.

### How @claude mentions work

Once the action is configured with the `issue_comment` trigger, anyone on the
team can interact with Claude directly on the PR:

- `@claude is this change backwards compatible with v2 clients?`
- `@claude check if there are other callers of this function that might break`
- `@claude review the migration for data loss scenarios`

Claude responds as a PR comment with full repo context, making it a
collaborative reviewer rather than a fire-and-forget bot.

### Practical considerations

- **Cost.** Each review consumes API tokens proportional to the diff size plus
  any files Claude reads for context. Scoping to specific paths helps.
- **Noise.** Tune your prompt aggressively to reduce false positives. A noisy
  bot that nobody reads is worse than no bot.
- **Don't make it a required check.** AI review should be informational. Blocking
  merges on it will frustrate the team when it false-positives.
- **Combine with human review.** The ideal workflow: Claude does the first pass,
  human reviewers focus on design and business logic. Claude catches the things
  humans skim past; humans catch the things Claude can't reason about.

## Tips

- **Read the full file first.** Ask Claude to read the full file, not just the
  diff. Diffs without context miss issues at the boundaries.
- **Use follow-ups.** If Claude flags something interesting, drill in: "Walk me
  through exactly how that race condition would manifest."
- **Ask for severity.** "Which of these findings would you block a PR for, and
  which are nice-to-haves?" helps you prioritize.
- **Compare approaches.** "The PR implements X. Would Y have been better? What
  are the tradeoffs?" is a great prompt for design review.
- **Batch related files.** Instead of reviewing files one by one, review
  related files together so Claude can check cross-file consistency.
