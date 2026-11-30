---
name: surprise-me
description: >-
  Break out of default styles and predictable outputs on any creative or
  open-ended request (code, tools, HTML pages, visuals, writing, decks,
  prototypes, or workspace explorations) by ruling out the median default,
  committing to a genuinely unexpected direction in a craft contract, building
  with real substance, and verifying the real output against the contract. Use
  for /surprise-me, "surprise me", "blow me away", "make something
  unexpected", or "break out of the default style", with or without a target.
  Not for routine bug fixes, strict spec implementations, tasks locked to an
  existing house style, or pure engineering optimization.
---

# Surprise me

Reject predictable, median-output defaults on open-ended work. Commit to an unexpected direction, lock its craft standards in a short contract, build with real substance, and verify the actual output against that contract.

## What counts as surprising

A surprising result breaks an unspoken default while serving the request better than the obvious answer. It changes the underlying frame, medium, mechanism, or combination of capabilities rather than layering jokes, visual clutter, or novelty tricks onto a predictable core. Do not mistake unrelated features, broken usability, or cosmetic reskinning for surprise.

Examples of what makes a result genuinely surprising:

- **A shift in medium:** something usually presented as static text or boilerplate turns into something the user can manipulate, probe, or experience directly.
- **An inverted premise:** the angle starts from a hidden contradiction, an unexamined edge case, or a counterintuitive finding instead of repeating the consensus.
- **Hidden structure made visible:** existing data, history, or behavior reveals a real pattern the user had not noticed.
- **Collapsed friction:** a familiar multi-step chore becomes a single direct interaction or zero-setup result.
- **Unexpected synthesis:** separate tools, sources, or concepts join into one cohesive result that neither would yield alone.

## Choose an unexpected direction

Use any text after `/surprise-me` as the target. If the user gave no target, inspect the current workspace, conversation context, and available tools or skills to pick a concrete, worthwhile artifact to build for them; if no context exists, choose a self-contained concept.

Before exploring directions, check which execution, generation, rendering, or inspection tools are available in the environment. Then follow these steps in order:

1. **Name and discard the obvious default.** State in one line the predictable result a model would normally produce first for this request, and rule it out.
2. **Explore divergent directions.** Sketch four to six genuinely distinct directions that vary across real axes: medium, metaphor, angle, structure, interaction model, or unexpected combinations of available capabilities. If two directions are minor variations of the same idea, replace one.
3. **Commit to the sharpest surprise.** Pick the direction with the strongest contrast against the default that you can execute end-to-end with the available tools. Proceed without asking for confirmation.

## Lock the craft contract

Before building, write a short `surprise-contract.md` (in a scratch directory or beside the artifact when appropriate) so the implementation does not drift back toward generic defaults. Unless the user asked to preserve an existing house style, override it. Include five items:

- **Concept:** one sentence stating what makes the user stop and notice immediately.
- **Craft pillars:** two or three specific choices that elevate the work above median output for its medium (such as structure, aesthetics, interaction mechanics, framing, real data, or combining capabilities in an unexpected way). Every choice must earn its place in the concept.
- **Real substance:** what real content, real data, real behavior, or real assets you will create or source. Never ship placeholder text, stubbed logic, or mock demos.
- **Signature detail:** the single moment, interaction, insight, or finish that makes the artifact memorable.
- **Bans:** at least three clichés or generic defaults for this medium that the build must avoid.

## Build and verify the real output

1. **Build the complete artifact.** Implement it against the contract in a form the user can immediately open, read, view, or run.
2. **Observe the real output as the user experiences it, not only the source.** Render and inspect screenshots for visual, HTML, or layout work; run code, scripts, or interactive tools end-to-end and inspect actual output and behavior; read the rendered result for written or analytical artifacts. If an observation tool is unavailable, state that limit explicitly and run whatever checks are available.
3. **Check against the contract and fix gaps.** Compare the observed artifact against every item in `surprise-contract.md`. Fix anything that breaks, violates a ban, or still feels generic, then re-verify the updated output.

## Deliver

Present the finished artifact with minimal preamble. Return:

- The finished artifact with direct evidence of its final state (such as screenshots, rendered excerpts, or captured run output).
- The direction you chose and the obvious default you rejected.
- How to open, view, or run it, with file paths.
- Any verification limits from unavailable tools and what you would push further with more time.
