# Prototype · Juno

> Module 2 · Prototype. The working build that tests your idea, made with your build tool of choice.

## Prototype link

[Action Plan Nudges prototype](https://htmlpreview.github.io/?https://github.com/iliakhan-medallia/juno-pm/blob/claude/great-goodall-oc9uzt/02-prototype/index.html)

Source: [`02-prototype/index.html`](index.html), a single self-contained HTML file with no backend. All data is fictional.

_____

## What it demonstrates

A manager reviewing "My Team's Action Plans" spots a stale plan and nudges its owner in three steps: the staleness badge flags the plan, the Nudge button opens a confirmation modal, and sending it shows a toast and a "Nudged ✓" state. The Notification Preview tab then shows the in-app notification and email the owner would receive.

The prototype is the feature candidate that Juno evaluates, not Juno itself. Juno's feature evaluation of it, first on its own and then with the added company context, is described in `03-harness-prd/prd.md`.

This tests whether a manual, one-click nudge is a clear and low-friction way to prompt a silent owner for an update. It does not test whether owners respond to nudges. The prototype cannot show that.

_____

## Debrief

- **What worked:**
  - The core flow is short and readable end to end: badge, Nudge, confirm, toast, "Nudged ✓", then the preview of what the owner receives. It was enough to walk stakeholders through the interaction.
  - The staleness rules (yellow at 30+ days, red at 90+ days, red for any plan with 0 tasks) made the problem visible at a glance. Seeing the preview next to the sender's action made the notification copy easy to judge.
  - Smoke-tested in headless Chromium with no console errors.
- **What broke / felt like a toy:**
  - Everything is simulated: the data is fixed, nothing persists, the summary bar numbers don't match the table, and nothing is sent. Reloading resets it.
  - Only plan-level nudges are shown. The spec also covers task-level nudges, which the prototype doesn't demonstrate.
  - Open spec questions aren't handled: no rate limit on repeat nudges, no handling when owner and creator are the same person, no role-level permission gate, and no check of who may nudge.
  - There is no response loop, so it can't show whether the owner actually updated the plan. The competitor reference (Perceptyx) tracks engagement, and this does not.
  - A "Complete" plan can still be nudged.
  - The link above is rendered by a third-party preview service (htmlpreview) and points at a branch, so it breaks if the branch is deleted or moved. Check it is acceptable under Medallia's approved-tool policy before sharing widely.
- **What I'd change next pass:**
  - Add a task-level Nudge inside a plan.
  - Show the recipient's side: the notification, a link to the plan, and a way to post a status update, so the owner's response can be observed.
  - Model the open spec decisions: a per-plan cooldown, owner-equals-creator deduplication, and a mock role toggle that hides the button.
  - Disable or hide Nudge on completed plans.
  - Run it with real stakeholders and a few managers, then use what they say to decide whether to build the 7-day owner-response test.
  - Get last-updated and status data per plan so staleness is measured, not assumed.
