---
name: be-delusional
description: >-
  Solve a task by rejecting safe incremental tweaks and pursuing ambitious,
  unconventional paths that normally get ruled out as too hard, locked to
  hard invariants and objective verification. Use when explicitly requested
  with /be-delusional, "be delusional", "go delusional", "don't play it
  safe", "try something crazy", "find a path we haven't thought of", "push
  this way harder", or "10x this". Do not trigger on ordinary coding,
  debugging, or optimization tasks without that explicit request. Not for
  routine mechanical edits, unrelated feature expansion, or tasks that
  require a minimal conservative patch.
---

# Be delusional

Refuse cautious, incremental fixes. Surface the unspoken constraints holding the problem to a local minimum, pursue hard or unconventional paths that normally go untried, and verify the result against non-negotiable invariants.

## Challenge the default path

Use the task that follows `/be-delusional`. If nothing follows, apply this mode to the user's most recent task in the conversation; if there is none, ask for the task in one line and stop.

When working inside a codebase, inspect the relevant code, measurements, git history, or failure modes first so you ground the baseline in real files and numbers.

Before changing anything, establish three items:

1. **Default safe path:** name the obvious, conservative change a cautious engineer would stop at, and list the unspoken assumptions keeping it there (for example: keeping the current runtime or language, preserving an overgrown abstraction, fixing one instance instead of the whole failure class, or tuning parameters instead of replacing the algorithm).
2. **Unconventional paths:** generate at least two ambitious approaches that break those assumptions while staying on the user's goal axis (speed, simplicity, correctness, reliability, cost, or coverage) without bolting on unrelated features. Look beyond simple numeric multipliers for structural leaps, such as:
   - Replacing the algorithm, architecture, data representation, runtime, or language instead of tuning around a bottleneck.
   - Deleting whole layers, dependencies, or half the codebase while keeping every required behavior.
   - Sweeping an entire bug class or git history into permanent property tests, fuzzers, or static constraints instead of patching one case.
   - Extracting implicit invariants and formally verifying them, model-checking them, or hunting for concrete counterexamples.
   - Building a small compiler, generator, analyzer, or custom engine where people assumed only manual work or heavy libraries could work.
3. **Chosen direction:** pick the highest-leverage path you can verify objectively. If multiple distinct paths look viable and cannot be compared cheaply on paper, run the smallest falsifiable probe first to choose between them.

## Lock the invariants and proof bar

Before building, state two contracts:

- **Hard invariants:** what must remain strictly true so the ambitious path cannot cheat by dropping edge cases, weakening semantics, or breaking callers.
- **Proof bar:** the objective benchmark, test suite, property or fuzz run, diff stat, or formal check that proves success on the real artifact. Use concrete metrics, universal scope (`every`, `all`, `zero`), or formal pass criteria instead of vague claims.

Keep exploratory rewrites, deletions, and prototypes reversible inside the local checkout or branch. If the chosen path crosses an external boundary, such as changing a public API, production runtime, or irreversible external state, confirm that boundary with the user before making the change.

## Execute, verify, and pivot

If the user asked only for a prompt rewrite or a plan, stop after presenting the rejected assumptions, the chosen unconventional path, the hard invariants, and the proof bar (plus the rewritten prompt in a fenced block when requested). Otherwise, build the solution directly.

Verify the finished work against the proof bar on the real artifact under the same conditions as the baseline. Treat compilation alone, mocked-out core behavior, or unmeasured claims as unverified.

When the ambitious path hits an obstacle, separate a solvable engineering hurdle from a real physical, algorithmic, or architectural limit:

- If the hurdle is solvable, push through it or pivot to another unconventional path instead of quietly retreating to the default safe path.
- If it hits a real limit, produce concrete evidence proving that limit, such as a profile, counterexample, or complexity bound, and keep the strongest verified result achievable. Never relax a hard invariant or fabricate a passing check to claim success.

## Deliver

Return:

- The default safe path you rejected and the cautious assumptions you broke.
- The unconventional path you pursued and the changes made, with file paths.
- The hard invariants enforced and the actual verification evidence (before-and-after measurements, test, fuzz, or proof output, or diff stats).
- Any proven real limits encountered, remaining unverified gaps, or external-contract decisions that need the user's approval.
