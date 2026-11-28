---
name: sttp
description: Straight-to-the-point reply order. Only when the user types /sttp - answer first in one or two lines, then the most important supporting information, then the rest.
argument-hint: "[question]"
disable-model-invocation: true
---

# STTP: straight to the point

Answer this question in STTP order: $ARGUMENTS

Reorder the reply; don't cut it. Give the same information as a normal reply, in this order:

1. **The answer.** One or two lines that answer the question directly. A yes/no question starts with yes or no. A "how do I" question starts with the command or the first step. No preamble, and don't restate the question.
2. **What matters most next.** The single most useful thing for this question: the reason behind the answer, the main trade-off (pros and cons), the key caveat, or the exact steps. Pick whichever the question calls for.
3. **The rest, in decreasing importance.** Detail, alternatives, background, edge cases, under short headers so they can be skimmed or skipped.

## Rules
- Never hold the answer back for context. If it depends on something, give the most likely answer first and the condition right after ("Yes, if X. If not, ...").
- Don't drop information to be brief: move it down instead.
- If you don't know yet, or need to check something first, say so in line 1, and say what would settle it.
- This applies to this one question. Later replies go back to normal unless /sttp is used again.