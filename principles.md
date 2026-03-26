# Principles of AI-Assisted Code Review

## AI reviews augment humans, they don't replace them

AI is good at catching certain classes of issues quickly and consistently:
surface-level bugs, style violations, missing error handling, obvious security
issues. Humans are still better at evaluating design decisions, understanding
business context, and judging whether code solves the right problem.

Use AI to handle the mechanical layer so human reviewers can focus on the
high-value stuff.

## Give context, get better reviews

The single biggest lever for review quality is context. A prompt that says
"review this diff" will produce generic feedback. A prompt that says "review
this diff — it's a rate limiter for our public API, we've had issues with
Redis connection exhaustion under load" will produce targeted, useful feedback.

What to include:

- **What the change does** — one sentence is enough
- **Why it exists** — the motivation, ticket, or incident
- **What you're worried about** — "I'm not sure the locking is right here"
- **Constraints** — "this needs to be backwards compatible with v2 clients"

## Be specific about what you want

"Review this code" is a bad prompt. The AI will spray generic observations
across every dimension: style, naming, performance, security, error handling.
Most of it will be noise.

Better: ask for a specific kind of review.

- "Check this for concurrency bugs"
- "Are there any SQL injection vectors here?"
- "Does this handle all the edge cases in the spec?"
- "Review this for memory leaks or resource cleanup issues"
- "What happens if the upstream service is down?"

You can always run multiple focused passes rather than one broad one.

## Treat AI feedback as a second opinion, not a verdict

AI tools will sometimes:

- Flag correct code as buggy
- Miss real bugs entirely
- Suggest "improvements" that make code worse
- Hallucinate APIs, functions, or behaviors that don't exist
- Confidently explain why wrong code is right

Always verify suggestions before acting on them. If the AI says "this will
deadlock under X conditions," think through whether X can actually happen in
your system. If it suggests a fix, read the fix — don't just apply it.

## Iterate — don't one-shot

The first pass of AI review feedback is usually a mix of useful and useless.
That's fine. The workflow is:

1. Run a broad first pass
2. Dismiss the noise
3. Dig deeper on anything interesting ("explain why you think this race
   condition is possible — walk through the exact sequence of events")
4. Ask follow-up questions on the findings that matter

This iterative approach consistently produces better results than trying to
craft a single perfect prompt.

## Know the failure modes

AI reviews tend to be:

- **Over-cautious** — flagging theoretical issues that can't happen in practice
- **Style-fixated** — suggesting naming/formatting changes that don't matter
- **Context-blind** — not understanding why something is done a certain way
- **Anchored to common patterns** — flagging unusual-but-correct code as wrong

Calibrate your trust accordingly. After a few sessions with a given tool,
you'll develop intuition for when it's right and when it's hallucinating.

## Use the right tool for the right job

| Task | Best tool |
|------|-----------|
| Quick scan of a small diff | Copilot Chat, Cursor inline |
| Deep review of complex logic | Claude Code (long context, can read full files) |
| Security-focused review | Claude Code or Cursor with targeted prompts |
| Automated checks on every PR | CI-integrated tools (see [Workflows](workflows.md)) |
| Understanding unfamiliar code | Any tool — "explain what this does and why" |
