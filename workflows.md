# AI Review Workflows

End-to-end workflows for integrating AI reviews into your development process.

## Workflow 1: Pre-push self-review

Review your own code before it hits PR. Catches the easy stuff early.

```bash
# Stage your changes, then:
claude "review my staged changes. flag anything that would get called out in PR review."

# Or in Cursor: select changed files, Cmd+L
# "Review these changes before I push. Focus on correctness."
```

**When to use:** Every time, before pushing. Takes 30 seconds and often saves a
round-trip with reviewers.

## Workflow 2: First-pass PR triage

When you're assigned to review a PR, use AI to do a first pass before you
read it yourself.

```bash
claude "review PR #123. give me a summary of the changes and flag the
top 3 things I should look closely at as a human reviewer."
```

This helps you:
- Understand the PR faster
- Know where to focus your attention
- Catch mechanical issues so you can focus on design

**When to use:** Large PRs (>300 lines), PRs in unfamiliar areas.

## Workflow 3: CI-integrated review

Run AI review automatically on every PR using GitHub Actions or similar.

### Claude Code in CI (GitHub Actions)

```yaml
name: AI Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  ai-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Run Claude Code review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          npm install -g @anthropic-ai/claude-code
          claude -p "Review the diff between origin/main and HEAD.
            Post findings as a structured list with severity levels.
            Only flag issues that are bugs, security problems, or
            correctness concerns. Skip style nits." \
            --output-format json > review.json

      - name: Post review comments
        # Use a script to parse review.json and post as PR comments
        run: ./scripts/post-review-comments.sh
```

### Considerations for CI review

- **Cost control.** Set a max token budget or only run on certain file patterns.
- **Noise management.** Be aggressive about filtering output — a noisy bot
  review that nobody reads is worse than no review.
- **Don't block on it.** AI review should be informational, not a required
  check. False positives will slow down your team.
- **Rotate the prompt.** Different PRs benefit from different review angles.
  Consider varying the focus (security, performance, correctness) based on
  which files changed.

## Workflow 4: Deep review for critical changes

For high-risk changes (auth, payments, data migrations), do a multi-pass
review.

```bash
# Pass 1: correctness
claude "review the changes on this branch. focus exclusively on
correctness — does the code do what it's supposed to do?"

# Pass 2: failure modes
claude "now review the same changes, but focus on failure modes.
what happens when dependencies are down, data is malformed, or
operations are interrupted halfway through?"

# Pass 3: security
claude "final pass — review for security issues. this touches
user authentication, so check for auth bypass, token handling,
and privilege escalation."
```

**When to use:** Changes to auth, payments, data pipelines, security-critical
paths. Worth the extra 5 minutes.

## Workflow 5: Review unfamiliar code

When reviewing a PR in a part of the codebase you don't know well:

```bash
# Step 1: understand the area
claude "explain the architecture of src/billing/. what are the key
abstractions, how does data flow, and what are the invariants?"

# Step 2: understand the change
claude "now review PR #456 in the context of that architecture.
does the change fit the existing patterns? does it violate any
of the invariants you identified?"
```

**When to use:** You're reviewing code outside your usual area, or onboarding
to a new codebase.

## Workflow 6: Post-incident review

After an incident, use AI to review the fix and related code:

```bash
claude "we had an incident where the payment queue backed up because
of a deadlock in the consumer. the fix is on this branch. review it
and also check: are there other similar patterns in the codebase that
could have the same issue?"
```

This catches both "is the fix correct" and "are there other instances of the
same bug" in one pass.
