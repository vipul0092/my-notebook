---
title: Server Components
summary: How React Server Components avoid hydration — bundler split at "use client", the Flight payload, SSR, client decoding — plus who does what, and Server Actions as RPC.
tags: [react, rsc, server-components, server-actions, flight, nextjs, bundler]
type: deep-dive
status: stable
created: 2026-11-27
updated: 2026-11-27
applies-to: React 19, Next.js App Router
---

# Server Components

## Short answer: React never sees them on the client

By the time the client builds its tree, server components have already been reduced to their output. The work is split between React, the bundler and the framework.

## Step 1: the bundler splits the module graph at `"use client"`

`"use client"` marks a **module boundary**. When building the server bundle, the bundler plugin (`react-server-dom-webpack`, and Turbopack/Parcel equivalents) replaces imports of client modules with **client references** (module ID + export name) and produces a **manifest** mapping each reference to its client chunks. Server component code is never included in the client bundle.

## Step 2: server components run and produce the RSC payload ("Flight")

React runs the server components and serialises the result. Server components are fully resolved into **plain elements**; client components appear only as **references with serialised props**. Simplified:

```
1:I["./LikeButton.js",["chunk-a1b2.js"],"default"]
0:["$","article",null,{"children":[
     ["$","h1",null,{"children":"My post"}],
     ["$","$L1",null,{"postId":42}]
   ]}]
```

`Post` (server component) has disappeared — only its `<article>`/`<h1>` output remains. `LikeButton` is reference `$L1` with props `{postId: 42}`. The payload **streams** in chunks.

Consequence: **props from server to client components must be serialisable** — no functions, except Server Actions (also serialised as references).

## Step 3: SSR turns the payload into HTML

A separate render (normal `react-dom/server`) renders the payload to HTML. **Client components are SSR'd too** — "client component" means "also runs on the client", not "only on the client". The framework embeds the payload in the HTML (Next.js: `self.__next_f.push(...)` script tags) so the client doesn't refetch it.

## Step 4: the client decodes and hydrates

`createFromReadableStream` (`react-server-dom-webpack/client`) turns the payload into a React element tree, resolving client references to loaded modules, then hands it to `hydrateRoot`.

The client tree contains **only host elements and client components**. React still claims the DOM nodes of server component output during hydration, but there's no component code to run for them: no state, no effects, no JS shipped. Only client components execute.

## Who does what

- **React:** the Flight protocol, server and client runtimes, the rules (`"use client"`, `"use server"`, serialisation).
- **Bundler:** splits the module graph, produces manifests.
- **Framework (Next.js etc.):** routing, RSC requests, embedding the payload, caching, running both render steps.

## Navigation keeps client state

On navigation the framework fetches a **new RSC payload** and React reconciles it into the existing tree: server-rendered content updates while **client component state survives** (form input, open dropdowns). Plain SSR can't do this.

## Why no `onClick` from a server component, but Server Actions are fine

- An **`onClick` must run in the browser**, synchronously with the event. A server component's code is never shipped, and a function is code plus captured variables in server memory — it can't be transferred.
- A **Server Action never leaves the server.** `"use server"` tells the bundler to replace the function with a **reference ID**. Calling it from the client sends a **POST** with serialised arguments; the server looks up the ID and runs it. It's **RPC**.

### Gotchas

- **Server Actions are public HTTP endpoints.** Anyone can call them with any arguments — always check auth and validate input.
- **Variables captured by inline Server Actions** round-trip through the client. Next.js encrypts them, but don't capture sensitive data.
- `<form action={serverAction}>` works **before hydration** (progressive enhancement). See [Event replay](event-replay.md).

## Related

- [Streaming & selective hydration](streaming-and-selective-hydration.md)
- [Islands & resumability](islands-and-resumability.md) — RSC compared with Astro islands
