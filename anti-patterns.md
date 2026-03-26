# Anti-Patterns in AI Code Reviews

Common mistakes that reduce the value of AI-assisted reviews.

## 1. "Review this code" with no context

The most common mistake. Without context, the AI produces generic,
surface-level feedback that's mostly noise.

**Instead:** Give context about what the code does, why it exists, and what
you're specifically worried about. See [Prompting Techniques](prompting.md).

## 2. Treating AI feedback as authoritative

Applying every suggestion without thinking. AI tools will confidently suggest
changes that:

- Introduce new bugs
- Break existing behavior
- Optimize things that don't need optimizing
- Add unnecessary complexity

**Instead:** Treat AI feedback as a second opinion. Verify every suggestion
against your understanding of the system. "That's a good point, let me check"
is the right posture — not "AI said it, so it must be right."

## 3. Using AI review as the only review

AI reviews miss things that matter: whether the design is right, whether the
change solves the actual problem, whether it fits the team's direction, whether
there's a simpler approach. These require human judgment and context that AI
tools don't have.

**Instead:** Use AI review as one layer in your process, not the whole process.

## 4. Ignoring everything the AI says

The opposite failure mode. Some engineers dismiss all AI feedback because
they've seen false positives. But AI tools genuinely catch bugs — especially
edge cases, null pointer issues, resource leaks, and concurrency problems.

**Instead:** Develop calibrated trust. Learn which categories of feedback are
usually right and which are usually noise for your specific tool and codebase.

## 5. Reviewing the diff in isolation

Feeding just the diff to the AI without access to the surrounding code. The AI
can't check whether a change is consistent with the rest of the codebase, or
whether it breaks callers.

**Instead:** Use tools that can read full files (Claude Code, Cursor with
`@codebase`). Explicitly ask the AI to check callers and related files.

## 6. One giant prompt

Cramming every possible review concern into a single prompt: "Review this for
bugs, security, performance, style, test coverage, documentation, and
accessibility."

The AI spreads its attention thin and produces shallow feedback on everything.

**Instead:** Multiple focused passes beat one broad pass. Run separate reviews
for correctness, security, and performance.

## 7. Cargo-culting AI suggestions into code

Blindly applying AI-suggested fixes without understanding why they were
suggested. This leads to code that nobody on the team can explain or maintain.

**Instead:** If you can't explain why a change is correct, don't make it. Use
AI suggestions as starting points, not finished code.

## 8. Not iterating

Taking the first round of AI feedback as final. The first pass is a starting
point — the good findings need follow-up questions, and the false positives
need to be dismissed.

**Instead:** Treat AI review as a conversation. Drill into interesting
findings, dismiss noise, and ask follow-up questions.

## 9. Running AI review on every trivial change

AI reviewing a one-line typo fix, a dependency bump, or a comment change.
Wastes time and money, and trains the team to ignore the output.

**Instead:** Reserve AI review for changes where it adds value — logic changes,
new features, security-sensitive code, complex refactors.

## 10. Not customizing for your project

Using generic prompts when your project has specific patterns, constraints, and
standards that the AI should know about.

**Instead:** Use `CLAUDE.md`, `.cursorrules`, or equivalent project-level
configuration to encode your team's review standards. This makes every review
automatically relevant to your codebase.
