---
title: Event replay
summary: What React does with clicks, key presses and hovers that happen before hydration finishes — discrete vs continuous events, why clicks aren't replayed late, and how to handle the pre-React window.
tags: [react, hydration, events, event-replay, selective-hydration, inp]
type: deep-dive
status: stable
created: 2026-11-27
updated: 2026-11-27
applies-to: React 18–19 (internals; verify against current React if precision matters)
---

# Event replay

## The two windows

With SSR the page **looks ready before it is**:

```
HTML painted ──► JS downloading ──► hydrateRoot() ──► boundaries hydrating ──► fully interactive
      │                │                   │                    │
      └── Window A ────┘                   └──── Window B ──────┘
       (React not loaded)                  (React loaded, some parts not hydrated)
```

## Foundation: one listener at the root

When `hydrateRoot` runs, React **immediately** attaches one listener per event type (capture and bubble) on the root container, before any component has hydrated.

When a native event fires, React walks up from `event.target` to the nearest node linked to a fiber. If the path goes through a **dehydrated Suspense boundary** (server HTML not yet hydrated), the event is **blocked** — there's no handler to dispatch to yet.

## Window B: React loaded, target not hydrated

### Discrete events (click, keydown, input, submit…): hydrate now, then dispatch

Often called "replay", but in React 18+ it isn't really one:

1. The click reaches React's **capture-phase** listener on the root.
2. React **synchronously hydrates** the boundary containing the target, skipping the normal priority queue.
3. The **same native event** continues propagating; by the bubble phase the tree is hydrated and the `onClick` runs normally.

The handler runs **during the original event**, so `e.preventDefault()` and `e.stopPropagation()` still work.

**If synchronous hydration isn't possible** (the boundary's lazy chunk or HTML hasn't arrived), the click is **not queued for later**. The handler doesn't run; only the browser default happens (link navigates, checkbox toggles, form submits natively).

### Continuous events (mouseover, pointerover, focusin, dragenter): queue, prioritise, replay

- **Queued**, keeping only the **latest** of each type.
- **Raise the hydration priority** of the hovered/focused boundary, anticipating a click.
- **Actually replayed** after hydration, so hover/focus state matches reality.

## Why clicks aren't replayed later

Early React 18 designs queued clicks and replayed them after hydration. Dropped because a late replay can't faithfully represent the original event:

- **`preventDefault()` can't apply retroactively.** The default action has already happened; the late handler mixes default and custom behaviour.
- **Stale intent.** A click replayed seconds later, after the UI changed, can double-submit or hit the wrong thing.
- **Ordering.** A queued click replayed after a later keystroke was already handled leads to inconsistent state.

Hover and focus describe **current state**, so replaying the latest is safe. Clicks and keys are **actions**, so running them late is risky.

## Window A: React not loaded yet

No listeners exist, so **the interaction is lost** apart from native browser behaviour. Mitigations are outside React's runtime:

- **Native elements:** real `<a href>`, `<form action>`, `<button type="submit">` work without JS. A `<div onClick>` does nothing until hydration.
- **React 19 form replay:** for `<form action={serverAction}>`, the streaming renderer can inline a small script that captures submits before hydration and replays them once React hydrates; without JS at all, the form does a native POST. (Recent internal detail — verify per version/framework.)
- **Other frameworks remove the window:**
  - **Qwik:** the inlined qwikloader listens from first paint. See [Islands & resumability](islands-and-resumability.md).
  - **Angular 18+:** `withEventReplay()` uses Google's **JSAction**, an inline script that captures events before the app loads and replays them after hydration (same approach as Google's internal Wiz framework).

React vs Qwik in one line: React has to *catch up* (hydrate, then handle); Qwik is *ready from the start* and loads only that one handler.

## Practical takeaways

- "**The button doesn't work on the first click**" is almost always Window A, or Window B with the boundary's code not ready. Reproduce with **CPU and network throttling**.
- **Smaller bundles and early JS loading** shrink Window A; nothing else removes it in React.
- **Boundary size** sets how much React must hydrate synchronously inside a click → affects **INP**.
- **Native HTML first** is the most reliable way to stay functional before hydration.

## Related

- [Streaming & selective hydration](streaming-and-selective-hydration.md)
- [Islands & resumability](islands-and-resumability.md)
- [Interview guide](interview-guide.md)
