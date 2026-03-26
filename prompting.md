# Prompting Techniques for AI Code Reviews

The quality of AI review feedback is directly proportional to the quality of
your prompt. This guide covers patterns that consistently produce useful output.

## The anatomy of a good review prompt

```
[Context] — what the code does and why it exists
[Scope] — what specifically to review
[Concerns] — what you're worried about
[Constraints] — things the reviewer should know
```

### Example

```
Context: This PR adds a background job that syncs user profiles from our
identity provider to our local database. It runs every 5 minutes.

Scope: Review the sync logic in src/jobs/profile_sync.rs, specifically
the upsert behavior and error handling.

Concerns: I'm worried about what happens when the identity provider
returns partial data — will we overwrite good local data with nulls?

Constraints: We can't change the identity provider's API. We need to
handle their inconsistencies on our side.
```

## Prompt patterns

### The "what could go wrong" prompt

```
Assume this code is deployed to production handling 10k requests/second.
What fails first? What's the blast radius?
```

Good for: performance review, capacity planning, reliability.

### The "adversarial user" prompt

```
You are a malicious user trying to exploit this endpoint. What attack
vectors do you see? Consider injection, auth bypass, rate limiting,
and data exfiltration.
```

Good for: security review.

### The "new hire" prompt

```
Imagine you're an engineer who just joined the team and you're on-call.
This code breaks at 3am. Can you understand what it does, what went
wrong, and how to fix it from reading the code and error messages alone?
```

Good for: readability, observability, operability.

### The "diff review" prompt

```
Here's the diff. For each changed function:
1. What was the intent of the change?
2. Does the change achieve that intent correctly?
3. What could break as a result of this change?
4. Are the tests sufficient?

Only flag issues you're confident about. Skip style nits.
```

Good for: general PR review with low noise.

### The "spec compliance" prompt

```
The spec says: [paste relevant section]

Does this implementation conform to the spec? List any deviations,
including edge cases the spec mentions that the code doesn't handle.
```

Good for: reviewing against requirements or RFCs.

### The "blast radius" prompt

```
This change modifies [function/module]. Find all callers and consumers
of this code. For each one, could this change break them? List the
specific scenarios.
```

Good for: assessing the impact of a refactor.

## Controlling output quality

### Reduce noise

```
Only flag issues that would cause a bug in production or a security
vulnerability. Skip style suggestions, naming opinions, and minor
improvements.
```

### Get structured output

```
For each issue found, provide:
- Severity: critical / warning / nit
- Location: file and line
- Issue: one-sentence description
- Why: why this is a problem
- Fix: suggested fix (if obvious)
```

### Force specificity

```
Don't say "this might have a race condition." Say exactly which two
threads/goroutines/tasks could interleave, what shared state they
access, and what the incorrect outcome would be.
```

### Get prioritized feedback

```
Review this change and give me your top 3 concerns, ranked by severity.
I'd rather have 3 real issues than 15 maybes.
```

## Multi-pass review strategy

For important changes, run multiple focused passes rather than one broad one:

1. **Correctness pass** — "Does this code do what it's supposed to do?"
2. **Error handling pass** — "What happens when things fail?"
3. **Security pass** — "Can this be exploited?"
4. **Performance pass** — "Will this scale? Any hot paths?"
5. **Operability pass** — "Can we monitor, debug, and rollback this?"

Each pass with a targeted prompt will find more issues than a single
"review everything" prompt.
