# Cursor for Code Reviews

Cursor's strength for reviews is its tight IDE integration — you can review
code in context, with the full project available, and immediately act on
feedback.

## Inline review with Cmd+K

Select a block of code and use Cmd+K to ask about it:

- "Is there a bug here?"
- "What happens if `user` is null?"
- "Could this deadlock?"

This is the fastest path for spot-checking suspicious code. You see the code,
select it, and get immediate feedback.

## Chat-based review (Cmd+L)

For broader reviews, use the Chat panel. You can reference files with `@`:

```
Review @src/payments/charge.ts — this handles credit card charges.
Check for:
- double-charge scenarios
- proper error handling if the payment gateway times out
- whether refund is safe to call if charge partially succeeded
```

### Reference multiple files

```
Compare @src/api/v1/users.ts and @src/api/v2/users.ts — the v2 endpoint
is supposed to be backwards compatible. Does it break anything for
existing clients?
```

### Reference git diffs

```
Review the git diff for the last 3 commits. Focus on the database
migration and whether it's reversible.
```

## Composer for multi-file review

Cursor's Composer mode (Cmd+I) can review across files and suggest fixes
inline. This is useful when you want to both identify and fix issues in one
pass:

```
Review all changed files in this branch. For each issue you find,
propose a fix inline. Focus on error handling and null safety.
```

## Using .cursorrules for review standards

Add a `.cursorrules` file to your project root to set permanent review context:

```
When reviewing code:
- All database queries must use the query builder, never raw SQL
- API responses must follow our standard envelope format: { data, error, meta }
- New endpoints need integration tests, not just unit tests
- Flag any use of `any` type in TypeScript
```

## Review workflow in Cursor

1. **Check out the PR branch** locally
2. **Open the diff view** (Source Control panel or `git diff main...HEAD`)
3. **Select changed hunks** and use Cmd+K for quick checks
4. **Use Chat** for broader questions about the change as a whole
5. **Use Composer** if you want to propose fixes directly

## Automated agentic reviews via GitHub

Cursor offers a GitHub-integrated review bot called **Cursor Bot** that can
automatically review PRs, similar to how Claude Code's GitHub Action works.

### Setting up Cursor Bot

Cursor Bot is configured through the Cursor dashboard (not a GitHub Action
you self-host). To enable it:

1. Go to **cursor.com/settings** and connect your GitHub account
2. Select which repositories should get automated reviews
3. Configure review preferences (focus areas, verbosity, file filters)

Once enabled, Cursor Bot automatically reviews PRs when they're opened or
updated.

### How it works

- Cursor Bot reads the PR diff and surrounding file context
- It posts inline review comments directly on the PR, similar to a human
  reviewer
- It uses the same underlying models as Cursor's IDE features, so review
  quality is comparable to what you get in the editor

### Interacting with the bot

You can mention the bot in PR comments to ask follow-up questions or request
specific review angles, similar to how `@claude` works in Claude Code's
GitHub Action.

### Using .cursorrules for automated reviews

Your `.cursorrules` file is respected by the bot, so review standards you
define for the IDE also apply to automated PR reviews. This gives you
consistency between interactive and automated review.

### Cursor Bot vs Claude Code Action

| | Cursor Bot | Claude Code Action |
|---|---|---|
| Setup | Dashboard config | GitHub Actions YAML |
| Hosting | Managed by Cursor | Runs in your CI |
| Customization | Dashboard settings + .cursorrules | Prompt + CLAUDE.md, fully programmable |
| Repo context | Diff + surrounding files | Full repo checkout, can read any file |
| Interaction | PR comments | @claude mentions with full context |
| Cost model | Part of Cursor subscription | Per-token API usage |

Cursor Bot is simpler to set up. Claude Code Action gives more control and
deeper repo context. Some teams use both — Cursor Bot for fast first-pass
screening, Claude Code for deep dives on complex or security-sensitive PRs.

## Tips

- **Use `@codebase`** to let Cursor search the whole project for context. E.g.,
  "Are there other callers of this function? Will this change break them? @codebase"
- **Use `@docs`** to reference external documentation when reviewing against a
  spec or API contract.
- **Pin relevant files** in Chat so they stay in context across multiple
  questions.
- **Review tests alongside code.** Open both the implementation and test file,
  then ask "Do these tests cover the edge cases in the implementation?"
- **Use Cursor's terminal integration** to run tests on suspicious code
  immediately — don't just take the AI's word for it.
