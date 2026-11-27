---
title: SSR & hydration interview guide
summary: Interview sequence for web-heavy full-stack roles — SSR → hydration → hydration errors → senior follow-ups — with expected answers by level, red flags and probes.
tags: [interviewing, hiring, react, ssr, hydration, rubric]
type: guide
status: stable
created: 2026-11-27
updated: 2026-11-27
applies-to: React 18–19, Next.js App Router
---

# SSR & hydration interview guide

## Why ask it

- **Tests a mental model, not API recall:** the server and client both render the same app, and the two renders must agree.
- **Connects to real bugs:** anyone who has shipped Next.js/Remix has likely hit "Text content does not match server-rendered HTML". How they debugged it is telling.
- **Scales across levels:** juniors explain why SSR exists; mid-levels explain hydration and mismatch causes; seniors discuss Suspense boundaries, streaming, RSC and tradeoffs.

Background for every answer below is in the deep-dive notes: [hydration basics](hydration-basics.md), [streaming](streaming-and-selective-hydration.md), [event replay](event-replay.md), [Server Components](server-components.md), [islands & resumability](islands-and-resumability.md).

## Sequence

### Q1. What is SSR and why would you use it?

- **Expected (all levels):** server renders HTML; faster first paint, SEO, less work for slow devices; the page isn't interactive until JS loads.
- **Strong:** mentions the cost — the gap where the page looks ready but isn't — and when SSR isn't worth it (internal tools behind auth, highly interactive apps).

### Q2. At a high level, how does React hydrate server HTML?

- **Mid:** client renders the same components with the same props; React walks the existing DOM alongside its render, matches nodes, and attaches behaviour instead of recreating DOM.
- **Strong adds:**
  - Data must be **serialised** from the server so the client renders identically.
  - React **links DOM nodes to fibers**; events work through **one root listener** (delegation), not per-element handlers.
  - State, refs and effects start after hydration; `useEffect` is the safe place for client-only values.

### Q3. What's a hydration error, and why does it matter?

- **Mid:** server and client output differ; React warns/errors and falls back to client rendering.
- **Strong adds:**
  - Fallback is to the **nearest Suspense boundary**, not necessarily the whole page (React 18+).
  - **Attributes aren't patched in production** — silent bugs.
  - Causes: `Date`/`Math.random`, `typeof window` branches, locale/timezone, **invalid HTML nesting**, browser extensions.
  - Fixes: `useEffect` two-pass, `useSyncExternalStore` + `getServerSnapshot`, `useId`, `suppressHydrationWarning` (one level), disable SSR for a component.

### Q3b. Practical check

Show a component rendering `new Date().toLocaleString()` or branching on `typeof window !== 'undefined'`. Ask what goes wrong and how to fix it. Separates people who've dealt with it from people who've read about it.

## Senior follow-ups

### F1. One slow API call on a page — how does streaming change what the user sees? Where does the Suspense boundary go?

- **Expected:** wrap the slow part in `<Suspense>`; the rest streams immediately; the slow part streams in later.
- **Strong adds:**
  - The **fetch must happen inside** the suspended component; a page-level `await` still blocks everything.
  - Tight boundary + same-size skeleton fallback.
  - One HTTP response: **status/headers are fixed** after the shell is sent — no late redirect/404.
  - Rest of the page can hydrate first (selective hydration).

### F2. A user clicks a button before its JS is ready. What happens in React 18+? In Qwik?

- **Expected:** React prioritises hydrating that part so the click is handled.
- **Strong adds:**
  - Root listener catches it in the capture phase; React **hydrates that boundary synchronously**, and the **same event** reaches the handler (so `preventDefault` works).
  - If the boundary's code/HTML isn't available, the click is **not** queued — only native defaults happen. Hover/focus are queued and replayed.
  - If React hasn't loaded at all, the click is lost → native `<a>`/`<form>`, React 19 form actions work before hydration.
  - **Qwik:** inlined qwikloader is listening from first paint; it loads just that handler's chunk and runs it with deserialised state.

### F3. Why can't you pass an `onClick` from a server component to a client component, but you can pass a Server Action?

- **Expected:** props must be serialised into the RSC payload; functions can't be; `"use server"` makes the bundler turn the action into a reference.
- **Strong adds:**
  - `onClick` must **run in the browser**, and server component code is never shipped — nothing to transfer.
  - A Server Action **never leaves the server**: the reference ID becomes a **POST/RPC** call.
  - Server Actions are **public endpoints** → auth and input validation required.

### F4. When would you choose Astro over Next.js?

- **Expected:** Astro for content sites, Next.js for apps.
- **Strong:** frames it as "how much is interactive, and must state survive navigation?"; mentions islands as separate roots (no shared context), JS cost scaling with islands, and the "everything became an island" warning sign. Knows both can do SSR/static — the choice is default architecture.

### F5 (optional). How do RSC know not to hydrate server components?

- **Strong:** bundler splits at `"use client"`; server components resolve to plain elements in the Flight payload; client gets only host elements + client references, so there's nothing to run. React, bundler and framework each own a part.

## Red flags

- Thinks hydration means "re-rendering the page on the client from scratch".
- Fixes every mismatch with `suppressHydrationWarning` or `ssr: false` without understanding the cause.
- Believes React compares and fixes every attribute.
- Can't connect hydration errors to performance or correctness.
- (Senior) Treats Suspense only as a loading spinner, not as the unit of streaming/hydration/error recovery.
- (Senior) Treats Server Actions as private functions with no security considerations.

## Quick level summary

| Level | Signals |
|---|---|
| Junior | Explains SSR and roughly what hydration is |
| Mid | Explains hydration mechanics, common mismatch causes and fixes |
| Senior | Suspense boundary placement, streaming constraints, selective hydration/event handling, RSC mechanics, framework tradeoffs |
