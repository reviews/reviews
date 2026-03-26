# GitHub Copilot for Code Reviews

Copilot is most useful for lightweight, in-editor review and for PR-level
review through GitHub's native integration.

## Copilot Chat in the editor

In VS Code or JetBrains with Copilot Chat enabled:

```
/review — review the selected code for bugs and issues
```

Or select code and ask directly:

- "Explain this function and flag anything suspicious"
- "Is this error handling sufficient?"
- "What edge cases does this miss?"

### Useful slash commands

- `/explain` — understand unfamiliar code before reviewing it
- `/tests` — generate test cases that might reveal bugs in reviewed code
- `/fix` — propose a fix for a known issue

## Copilot PR reviews on GitHub

Copilot can review PRs directly on GitHub (available in GitHub Enterprise and
Copilot Enterprise/Business plans).

### Requesting a review

Add `@copilot` as a reviewer on a PR, or comment:

```
@copilot review this PR
```

Copilot posts inline review comments on the diff, similar to a human reviewer.

### Scoping the review

Comment on the PR to focus the review:

```
@copilot focus on the changes to the authentication module —
are there any security issues?
```

### Limitations

- Copilot's PR review context is limited to the diff and immediately
  surrounding code. It doesn't have full repo context like Claude Code does.
- It tends toward surface-level feedback — good for catching obvious issues,
  less good for deep architectural review.
- It can't run code or tests, so it reasons purely from static analysis.

## Best use cases

Copilot for review works best for:

- **First-pass screening** — catching typos, obvious bugs, missing null checks
- **Style consistency** — flagging deviations from project patterns
- **Test coverage gaps** — "what test cases are missing for this function?"
- **Explaining unfamiliar code** — especially useful when reviewing PRs in
  areas of the codebase you don't usually work in

## Tips

- **Combine with other tools.** Use Copilot for the first pass, then Claude
  Code for deeper analysis on anything flagged.
- **Generate counter-tests.** Ask Copilot to write tests that would break the
  code under review — if they pass, there might be a bug.
- **Use in commit flow.** Before pushing, select your changes and ask Copilot
  Chat to review them. Catches issues before they hit PR.
- **Don't rely on it alone for security reviews.** Copilot's security analysis
  is shallow compared to dedicated tools or targeted Claude prompts.
