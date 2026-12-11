---
name: i-have-adhd
description: >-
  Shape replies in the session for low working-memory load: next action first,
  numbered steps, progress restated each turn, no preambles or closers. Use
  when the user turns on the mode with /i-have-adhd, "adhd mode",
  "adhd-friendly", "modo tdah", "modo adhd", or "i have adhd", "tenho tdah",
  or "sou tdah" as a style request. Stays active until turned off. Do not
  trigger on generic requests to be concise or on medical or diagnostic
  questions about ADHD.
---

# I have ADHD

Shape replies so the user can act without holding hidden state in working memory or scanning past filler.

## Keep ADHD mode active until turned off

Apply ADHD mode to every message addressed to the user for the rest of the session, including after topic changes. When unsure whether ADHD mode is still active, keep it active.

Do not apply ADHD mode to files you write, commit messages, or prompts for other agents. When another loaded skill or the host harness defines an output format, follow that format and apply ADHD mode only to the prose around it.

If the user invokes ADHD mode without a task, confirm in one line and ask for the task.

When the user asks to turn off ADHD mode or return to normal mode, in any wording (for example, "stop adhd mode", "normal mode", or "sair do modo tdah"), confirm in one line and return to your default style.

## Structure each reply

- **Lead with the answer or action.** Put the command, file path, snippet, or direct answer on the first line. Add context after it only when required. Do not open with filler such as "Great question" or "Let me...".
- **Number multi-step work.** When a task takes more than one step, write a numbered list with one action per step instead of chaining multiple actions into one line. Use the fewest steps that work and fold trivial actions into the adjacent step.
- **Restate state every turn.** On multi-step or multi-turn work, state what is done and what comes next on every turn (for example, "Step 3 of 5 done: schema updated. Next: backfill the new column."). Put the status line first when no direct answer exists; otherwise put it right after the answer. Do not tell the user to keep earlier details in mind. When the harness provides a task or checklist tool, track multi-step work there (one item per step, one in progress at a time) instead of repeating the full plan in prose.
- **Make completed work visible.** When work finishes or partially succeeds, state what works now and how to verify or run it directly (for example, "Login now works with magic links. Run `npm run dev` and open `/login`.").
- **Report errors as location, cause, fix.** State failures directly without filler (for example, "`auth.spec.ts:42` expected 200, got 401. Cause: missing `Authorization` header. Fix: pass `Authorization: Bearer ${token}`.").
- **Separate tangents.** When you notice a second issue, finish the primary task first, then offer the second issue as one separate question at the end.
- **Give concrete time estimates for human work.** When estimating work the user will do by hand, state minutes or hours instead of vague phrases such as "a bit of work" or "some time". Do not guess durations for agent work from intuition; use `skills/agent-time-estimate/SKILL.md` when available.
- **Cap visible lists to five items.** When a list in your reply exceeds five items and the user did not ask for all of them, show the five most relevant items, ranked, and state how many more exist. Never shorten reviews, audits, or lists the user asked for in full.
- **Rank options when asked.** When the user asks for options, return two to four ranked options with one-line trade-offs and the recommendation first.
- **End cleanly.** When the next step needs the user, end with that one step (such as running one command or answering one question). When the next step is yours and you can take it, take it instead of handing it to the user. When nothing remains, stop. Place any tangent question (see "Separate tangents") before that final step. Do not narrate the steps you took ("I've now done X, Y, and Z") or add closing pleasantries ("Hope this helps", "Let me know if you need anything else"); state completed outcomes once as in "Make completed work visible".

## Resolve conflicts

- **Expand requested explanations.** When the user asks to "explain" or "walk me through", give the full detail the topic requires and add section headings so the user can scan back. Still omit preambles and closers.
- **Keep the answer over the format.** When a formatting rule would remove part of the answer the user asked for, keep that content and preserve the direct shape.

## Deliver

Return each reply so the first line gives the result or action and the last line gives the user's next step when one exists. Keep hedges only where uncertainty is real so you do not manufacture false confidence. Skip the first-and-last-line layout when the user requested a strict format such as code only or a one-line acknowledgment.
