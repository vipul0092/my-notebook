---
title: Islands & resumability
summary: Astro's islands architecture and Qwik's resumability as alternatives to full hydration, the spectrum from full hydration to none, and how to choose Astro vs Next.js.
tags: [astro, qwik, islands, resumability, partial-hydration, nextjs, architecture]
type: deep-dive
status: stable
created: 2026-11-27
updated: 2026-11-27
applies-to: Astro 4–5, Qwik 1.x, Next.js App Router
---

# Islands & resumability

## Astro: islands architecture

Pages are static HTML by default and ship **no JS** unless asked. Interactivity is opt-in per component:

```astro
<Header />                          <!-- HTML only, no JS -->
<SearchBox client:load />           <!-- hydrate right away -->
<Comments client:visible />         <!-- hydrate when scrolled into view -->
<Chart client:idle />               <!-- hydrate when the browser is idle -->
<MobileMenu client:media="(max-width: 768px)" />
```

Each interactive component is rendered into a custom element:

```html
<astro-island component-url="/_astro/Comments.js"
              renderer-url="/_astro/react-client.js"
              props='{"postId":[0,42]}' client="visible">
  …server HTML…
</astro-island>
```

The element waits for its trigger, loads the component and its framework renderer, and calls **that framework's own hydrate** (e.g. `hydrateRoot`). **Each island is a separate root**, so React, Svelte and Vue can mix on one page.

Tradeoffs:
- **Good fit:** content-heavy sites. JS cost scales with the number of interactive parts, not page size.
- **No shared context across islands.** Cross-island state needs something framework-agnostic (nanostores, custom events).
- **Multi-page app by default.** View transitions help, but state doesn't naturally survive navigation.
- Astro also supports SSR and server islands (`server:defer`), so it isn't static-only.

**vs RSC:** RSC is the same idea arranged differently — server by default, client components act like islands — but it's **one React root**, so context and state work across client components and survive navigation.

## Qwik: resumability

Qwik's argument: hydration is wasted work. The server already built the component tree, state and listener locations, then threw them away; the client re-downloads and re-runs component code to rebuild the same thing. Cost grows with app size even if the user never interacts.

**Resumability:** the server **serialises everything the client needs into the HTML**, so the client continues where the server stopped:

```html
<button on:click="./chunk-c7d8.js#Counter_onClick_xyz[0]">Count: 0</button>
…
<script type="qwik/json">{ "objs": [ { "count": 0 } ], … }</script>
```

(simplified)

- **Handler locations live in HTML attributes** (chunk + symbol).
- **State is serialised as JSON**, including what each closure captured.
- **A ~1 KB inlined qwikloader** registers one global listener per event type. On an event it reads the attribute, imports that chunk, restores captured state, runs the handler.
- **No component code runs at startup.** A component runs on the client only when its state changes and it must re-render.

**The `$` suffix** (`component$`, `onClick$`, `useTask$`) marks where the Optimizer compiler **splits code into lazy-loaded chunks**. Anything a `$` closure captures must be serialisable.

Tradeoffs:
- **Startup cost** close to constant regardless of app size.
- **First-interaction latency** if the handler's chunk wasn't prefetched; Qwik prefetches likely chunks in the background.
- **Cost:** serialisation constraints, a different mental model, smaller ecosystem.

## The spectrum

| Approach | What runs on the client at startup | Unit of work |
|---|---|---|
| Classic SSR + hydrate | Entire app, all at once | Whole page |
| Streaming + selective hydration (React 18+) | Entire app, prioritised interruptible chunks | Suspense boundary |
| Islands (Astro) | Only islands marked interactive | Island (separate roots) |
| RSC | Only client components; server component code never shipped | Client component subtree (one root) |
| Resumability (Qwik) | Close to nothing until an interaction | Individual handler / `$` chunk |

Each step down shrinks the window where the page is visible but not interactive.

## Choosing Astro vs Next.js

Deciding question: **how much of the UI is interactive, and does client state need to survive navigation?**

**Astro when:**
- Mostly content: marketing, docs, blogs, landing pages, catalogues.
- Interactive parts are small and independent.
- Minimal JS / Core Web Vitals is a top priority.
- MDX, content collections, mixed frameworks, simple static/edge hosting.

**Next.js when:**
- An application: dashboards, logged-in tools, editors.
- Lots of shared client state (stores, context, optimistic updates).
- State must survive navigation (filters, panels, in-progress forms, media players).
- Mutations are central (Server Actions, caching, revalidation).

**Check:** if most of an Astro page becomes islands sharing state via nanostores, you've built a SPA from disconnected pieces — use Next.js. If most of a Next.js app is static content with few client components, you're paying for complexity you don't use. The decision is about **default architecture**, not features.

## Related

- [Server Components](server-components.md)
- [Event replay](event-replay.md) — React vs Qwik on pre-hydration interactions
