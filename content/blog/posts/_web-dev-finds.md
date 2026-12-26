---
title: Web Dev Finds Worth Remembering
author: adarshrkumar
date: 12/26/26
categories: ["general"]
---
Intro: a running list of libraries, tools, links, and lessons I've picked up and want to come back to.

## UI Libraries & Components

Section on what each one offers and when I'd reach for it.

- ShadCN UI
- UIVerse
- StoryBook

## Animation & Visual Effects

Section on how these compare and what I'd like to build with them.

- Framer Motion
- Animate.js
- [shshaw/Splitting](https://github.com/shshaw/Splitting)
- [shaders.com](https://shaders.com)
- Three.js (and maybe React Three Fiber)

## CSS & Design

Section on where CSS and design are heading for me.

> New features in CSS are like "when a chef has been given a new ingredient, but nobody has ever baked with it yet."
>
> — Adam Argyle

- Graffiti (Scott Tolinski)
- [Scott Tolinski's post on X](https://x.com/stolinski/status/1976420407386439778)
- Mattias Ott's color palette selector, built on the sine function
- Refactoring UI (book)
- [Prop For That](https://prop-for-that.netlify.app) (June 13, 2026): Adam Argyle's tool for letting CSS see what JavaScript sees

## JavaScript & Data

Section on the problem each of these solves, maybe with a short code example.

- The JavaScript Temporal API, with a polyfill
- Database upserts: update or insert in one operation
- TipTap
- An npm package for properly rendering streamed Markdown as HTML in the DOM (TODO: add the package name)

## Codebase Health

Section on how these overlap and which ones I'd actually run on my own projects.

- [jscpd](https://jscpd.dev): scans for duplicated code blocks across a codebase
- [Knip](https://knip.dev): JavaScript and TypeScript only; finds unused packages, unused exports, and more
- [Fallow](https://fallow.tools): finds dead code and unused dependencies, and checks complexity, hotspots, and overall codebase health (JavaScript and TypeScript)

## AI Agents & Debugging

Section on how these change the way I work with AI.

- [Spotlight](https://spotlightjs.com) (from Sentry): gives AI the errors, logs, and context from a local development instance, with no copy-pasting browser or server logs, starting the dev server to read its logs, or using a headless browser
- Hermes Agent
- Prime Agent RLM harness

### Rules for My Claude Global File

Section on why I want these rules and what prompted each one.

- Never tell me that I'm "absolutely right."
- Avoid `as any`, `unknown`, and `ts-ignore` when possible. The exception is an `any` cast on a `window` object in an Astro server-side script in the client-side code of an Astro file.
- If something I asked for keeps failing, don't switch to something else on your own. Tell me, and ask for confirmation before proceeding.

## Testing

Section on what golden screenshot testing is and where it would help.

- Golden screenshot tests

## Fun Extras & Links

Section on why each of these caught my attention.

- [nerdy.dev/resume](https://nerdy.dev/resume)
- [nerdy.dev/sizzle-rizzle](https://nerdy.dev/sizzle-rizzle)
- Strudel (live-coded music)
- [README.so](https://readme.so) (see blog.katherinempeterson.com)
- [A YouTube Short](https://youtube.com/shorts/zDiJpqVbszk) (TODO: add what it's about)

## Wrap-Up

Section on which of these I want to try first.
