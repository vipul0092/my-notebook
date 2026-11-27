---
title: Hydration basics
summary: Why SSR exists, what React hydration actually does, and hydration errors — what's checked, the fallback, common causes, fixes, and why they matter.
tags: [react, ssr, hydration, hydration-errors, nextjs]
type: deep-dive
status: stable
created: 2026-11-27
updated: 2026-11-27
applies-to: React 18–19 (notes React 16/17 differences where relevant)
---

# Hydration basics

## Why SSR

The server renders the app to HTML so the user sees content before the JS bundle has loaded and run. It helps first paint, SEO and low-powered devices. The cost: the HTML isn't interactive until the client "hydrates" it.

## What hydration does

`hydrateRoot(container, <App />)` tells React: the DOM inside `container` was produced by rendering `<App />` on the server — adopt it instead of recreating it.

1. **Same input on both sides.** The client must render with exactly the same data the server used. In practice the server serialises that data into the page (`__NEXT_DATA__`, `window.__INITIAL_STATE__`, or the RSC payload) so the client render produces identical output.
2. **Render and walk the DOM in parallel.** React renders the component tree on the client (running components, creating fibers), but instead of creating DOM nodes it walks the existing DOM and "claims" each node for the matching fiber.
3. **Link DOM nodes to fibers.** Each claimed node gets an internal reference to its fiber and current props.
4. **Events work through delegation, not per-element handlers.** React attaches one listener per event type on the root container (on `document` before React 17). When an event bubbles up, React uses the node → fiber link to find and call the right handler.
5. **Then the component lifecycle starts**: state is live, refs are attached, and effects (`useLayoutEffect`, `useEffect`) run. Effects run only on the client, which is why they're the safe place for client-only values.

## What counts as a mismatch

React does **not** do a full attribute-by-attribute comparison in production.

| Difference | Dev | Production |
|---|---|---|
| Element type / tag | Error | Error → client render fallback |
| Text content | Error | Error → client render fallback (React 18+) |
| Attributes (`className`, `href`, `style`…) | Warning | Mostly not checked, **not patched**: the server value stays in the DOM |

The attribute row is the most overlooked: a wrong `className` or `href` from the server can stay in production with no error.

## What happens on a mismatch

- **React 18+:** React throws away the server HTML **up to the nearest `<Suspense>` boundary** and client-renders that subtree. With no boundary, the whole root client-renders.
- **React 16/17:** React warned in dev, patched what it could and carried on. Structural mismatches could leave the DOM attached to the wrong fibers, causing bizarre bugs.
- **React 19:** clearer error messages (a single diff instead of many warnings), and it tolerates unexpected tags that browser extensions or third-party scripts insert into `<head>`/`<body>`.

## Common causes

- Non-deterministic values in render: `Date.now()`, `new Date()`, `Math.random()`.
- Environment branches in render: `typeof window !== 'undefined' ? A : B`.
- Locale and timezone differences between server and client (`toLocaleString`, `Intl` formatting).
- **Invalid HTML nesting**: `<div>` inside `<p>`, nested `<a>`, `<table>` without `<tbody>`. The browser's HTML parser rewrites the server HTML, so the DOM no longer matches what React expects. Often missed.
- Browser extensions injecting DOM (password managers, translators, Grammarly).
- Data that differs between server and client (not serialised, refetched, or changed in between).

## Fixes

- Render a stable placeholder, then set client-only values in `useEffect` (two-pass rendering).
- `useSyncExternalStore` with a `getServerSnapshot` for external client state.
- `useId` for IDs that must match on server and client.
- `suppressHydrationWarning` for unavoidable differences such as timestamps. It works only one level deep and only for text/attributes.
- Skip SSR for a component: `next/dynamic` with `{ ssr: false }`, or a client-only wrapper.
- Fix invalid nesting (React's dev warnings usually point at it).
- Pass serialised server data to the client instead of refetching.

## Why hydration errors matter

- **Performance:** server-rendered work in the affected subtree is thrown away; possible flash or layout shift.
- **Correctness:** attribute mismatches survive silently in production.
- **Debugging:** often environment-dependent (timezone, locale, extensions), so hard to reproduce.

## Related

- [Streaming & selective hydration](streaming-and-selective-hydration.md)
- [Event replay](event-replay.md)
- [Interview guide](interview-guide.md)
