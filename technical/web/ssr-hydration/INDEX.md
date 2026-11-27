# SSR & hydration

How server-rendered HTML becomes an interactive React app, what goes wrong, and the alternatives to hydration.
Suggested reading order is top to bottom.

## Notes

- [Hydration basics](hydration-basics.md) — Why SSR, what hydration does, hydration errors: what's checked, causes, fixes, why they matter.
- [Streaming & selective hydration](streaming-and-selective-hydration.md) — Streaming SSR with Suspense, the HTML markers, selective/prioritised hydration, boundary placement.
- [Event replay](event-replay.md) — What happens to clicks, keys and hovers before hydration finishes; discrete vs continuous events; pre-hydration fixes.
- [Server Components](server-components.md) — How RSC avoids hydrating server components (bundler, Flight payload, SSR, client), Server Actions as RPC.
- [Islands & resumability](islands-and-resumability.md) — Astro islands, Qwik resumability, the spectrum from full hydration to none, Astro vs Next.js.
- [Interview guide](interview-guide.md) — Question sequence, expected answers by level, red flags, follow-up probes.
