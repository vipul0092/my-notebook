---
title: Streaming & selective hydration
summary: How React 18+ streams HTML around Suspense boundaries, how the client hydrates boundaries independently and by priority, and how to place boundaries.
tags: [react, ssr, streaming, suspense, selective-hydration, nextjs]
type: deep-dive
status: stable
created: 2026-11-27
updated: 2026-11-27
applies-to: React 18–19
---

# Streaming & selective hydration

## The problem with classic SSR

With `renderToString`, every step waits for the previous one to finish for the whole page:

```
fetch ALL data → render ALL HTML → send → load ALL JS → hydrate ALL → interactive
```

One slow query holds up the whole page; one large component's JS holds up interactivity everywhere.

## Streaming SSR

APIs: `renderToPipeableStream` (Node), `renderToReadableStream` (web streams).

The server renders until it reaches a `<Suspense>` boundary whose content isn't ready (e.g. waiting on data). It sends the **fallback** in its place and keeps the connection open:

```html
<main>
  <h1>Product</h1>
  <!--$?--><template id="B:0"></template>
  <div class="spinner">Loading reviews…</div>
  <!--/$-->
</main>
```

When the data arrives, the rest of the HTML is sent **in the same response**, with a small inline script that swaps it in:

```html
<div hidden id="S:0"><ul class="reviews">…</ul></div>
<script>$RC("B:0", "S:0")</script>
```

(Marker and function names are React internals and may change; the mechanism is what matters.)

- **Content appears before React loads.** `$RC` is a few lines of plain JS.
- **Comment markers tell the client hydration step where boundaries are:** `<!--$-->` completed on the server, `<!--$?-->` still pending, `<!--$!-->` failed on the server — client should render it from scratch.
- **Server errors are contained.** An error inside a boundary sends the fallback, marks it `$!`, and the client retries rendering that part.

### Practical points

- **Where the data is fetched matters more than where `<Suspense>` goes.** If a page-level component `await`s the slow call before rendering, the whole page still waits. The fetch must happen **inside** the component wrapped in the boundary. Most common streaming mistake in Next.js.
- **Keep boundaries tight**, and make fallbacks skeletons with the same dimensions as the real content to avoid layout shift.
- **One HTTP response.** Once the first part is sent, **status code and headers are fixed** — you can't switch to a redirect or 404 later. Anything that decides status must resolve before the shell is sent.
- **Start loading JS early** (`bootstrapScripts`, `modulepreload`) so hydration can start while HTML is still streaming.

## Selective hydration

`hydrateRoot` treats **each Suspense boundary as an independent unit of hydration**, and hydration is **interruptible** (done in small slices that yield to the main thread).

1. **Skip what isn't ready.** If a boundary's HTML hasn't arrived or its code hasn't loaded (`React.lazy`), React hydrates everything else and comes back to it later.
2. **Prioritise what the user touches.** A click inside an unhydrated boundary makes React hydrate that boundary (and its parent path) immediately; hover raises its priority. Details in [Event replay](event-replay.md).
3. **Contain mismatches.** A hydration mismatch client-renders only up to the nearest boundary.

## Boundary placement is an architectural decision

A Suspense boundary is the unit of **streaming, hydration, error recovery and loading UI** at once.

- **Too few:** large chunks block each other; one mismatch re-renders a big area; long synchronous hydration when a click lands in a dehydrated region (bad INP).
- **Too many:** content pops in piece by piece, layout shift, spinners everywhere.

## Updates before hydration finishes

If a **parent re-renders with new props or context while a child boundary is still dehydrated**, React can't hydrate that boundary against the old HTML. React 18 switched the boundary to client rendering with the warning *"This Suspense boundary received an update before it finished hydrating."* Fix: wrap the update in `startTransition`, so React finishes hydrating with the old props first. Typical source: a global store or context updating right after page load.

## Related

- [Hydration basics](hydration-basics.md)
- [Event replay](event-replay.md)
- [Server Components](server-components.md)
