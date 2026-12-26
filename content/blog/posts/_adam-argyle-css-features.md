---
title: "Adam Argyle's New CSS Features (Tik)Talk (CascadiaJS 2025)"
author: adarshrkumar
date: 12/26/26
categories: ["general"]
---
Intro: notes from Adam Argyle's "(Tik)Talk" on new CSS features at CascadiaJS 2025, which Argyle describes as TikTok-style short little bites, and why it stuck with me.

## View Transitions

Section on what view transitions do and where I'd use them.

Opting a multi-page app (MPA) into view transitions:

```css
@view-transition {
    navigation: auto;
}
```

Making an MPA feel like a single-page app (SPA) by keeping certain elements in place, using the rule above plus:

```css
.stay-fixed {
    view-transition-name: --stay-fixed; /* or whatever */
}
```

There's also a JavaScript API.

## Responsive Layouts

Section on how these change the way I build layouts, with a demo of each.

- Media query range syntax
- Container queries (the "perfect bento")
- Container query units
- Quantity queries using `:has()`
- Scroll-state queries

## Cascade Layers

Section on splitting the one main cascade into sub-cascades with their own order.

## Color

Section on theming and color manipulation.

- `color-scheme` and the `light-dark()` function
- Setting `color-scheme` to `light` or `dark` on a component forces its user-agent styles, and anything inside it that uses `light-dark()`, to follow
- `accent-color`
- `color-mix()`
- Relative colors

## Forms & HTML

Section on what I no longer need JavaScript or custom components for.

- `field-sizing: content`
- `<hr>` elements inside a `<select>`
- The `<search>` element
- `:user-valid` and `:user-invalid`
- Accordions with `<details>` and `<summary>`, where opening one can close the others
- `<dialog>` and popovers
- CSS anchor positioning

## Animation

Section on the animations I want to try.

- `@property`
- Scroll-driven animations
- The `linear()` easing function
- Animating to `height: auto` with `interpolate-size: allow-keywords`
- `@starting-style`

## Math & Functions

Section on what CSS can now calculate by itself.

- Trigonometry: `sin()`, `cos()`, `tan()`, `asin()`, `acos()`, `atan()`
- `sibling-index()` and `sibling-count()`
- `random()` and `random-item()`
- `progress()` and `media-progress()`
- `calc-mix()`, `cross-fade()`, `transform-mix()`, and other mix functions
- `first-valid()`, `toggle()`, and `calc-size()`

## Typography & Polish

Section on the small details that make a page feel finished.

- `text-wrap: balance` and `text-wrap: pretty`
- Text box trim
- Setting the track in `scrollbar-color` to transparent

## CSS vs. JavaScript

Section on whether CSS doing more under the hood makes it simpler than JavaScript.

> "JavaScript is more complicated and sophisticated than CSS."
>
> "Nuh-uh, you just wrote all that complicated stuff in an easier-to-read-and-write way. CSS just did all of that under the hood for you."

## Wrap-Up

Section on which feature I'll try first.
