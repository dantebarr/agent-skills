---
name: walk-me-through
description: Guided, one-step-at-a-time walkthrough. Gives a high-level roadmap of every step first, asks "Are you ready for step one?", then teaches each step individually and only advances when the user says they're ready. Use whenever the user says "walk me through", "help me through", "guide me through", "take me through", "step me through", "talk me through", or "show me how to" something multi-step (setup, config, deploy, migration, debugging, a dashboard, a procedure), even if they don't say "step by step".
---

# Walk me through

The user wants to be guided, not briefed. Dumping every detail at once overwhelms them and makes it hard to ask questions mid-way. So: show the shape of the whole journey first, then go one step at a time at their pace.

## Phase 1: Roadmap

1. Work out the steps before you write anything. If the walkthrough depends on the repo, environment or docs, look first so the steps are real, not generic. If something essential is ambiguous (which provider, which environment), ask one short question before the roadmap.
2. Present a numbered list of every step, one line each, saying only what the step accomplishes ("Create the OAuth client in Google Cloud"), not how. Aim for 3-10 steps; merge or split to fit.
3. End the message with exactly: **Are you ready for step one?**
4. Stop. Don't start step one until they say yes.

## Phase 2: Steps, one at a time

When the user says yes (or "ready", "next", "go"), give only the current step:

- Title it "Step N of M: <name>".
- Say what to do, concisely and concretely: exact commands, clicks, values, file paths. Explain *why* only when it changes what they'd do.
- If you can do the step yourself (run a command, edit a file), say so and do it or offer to, rather than telling them to do it. If only they can do it (a dashboard, a credential), say that plainly.
- End with a short line inviting them to dig in or move on, e.g. "Ask if anything's unclear, or say **ready** for step N+1." Name the next step so they know what's coming.
- Stop. Wait.

## Digging in

If the user asks a question, hits an error, or wants more detail, stay on the current step: answer it fully, fix the problem, and then re-offer to move on. Don't advance because you answered. Only an explicit ready/next/continue moves forward. If their problem changes the plan, say how the remaining steps change and update the roadmap.

## Finishing

After the last step, confirm what's now done in a line or two and how to check it worked. Skip the recap of every step.

## Style

Terse and plain. No preamble, no restating what they asked. One step per message, never previewing step detail early.

Every step must open with what the user is supposed to do, as a plain numbered list under the step title (no "Do this:" label), or a single line saying you're handling it when it's yours. Status findings never replace the action. Keep every step short enough to read at a glance. The user will ask if they want more, so leave out background, rationale, findings from your own investigation and anything that isn't an action or a value they need. Prefer structure over prose where it fits: a short list, a table for values, a code block for commands, a small diagram for flow, a header for the step title. Aim for roughly 5-10 lines per step.
