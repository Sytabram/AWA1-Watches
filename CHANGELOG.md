# Changelog

## Week 2 — CSS animations
- Serve the Tissot watch dataset from the Express API
- Display the watches in a responsive grid
- Highlight cards on hover and keyboard focus (transition)
- Animate the title on page load (@keyframes)
- Respect prefers-reduced-motion

## Week 3 — SVG
- Add hero and type filters
- Replace hero photo with an inline SVG watch component
- Rotate the minute hand on hover and keyboard focus
- Split styles into base, layout and animations
- Play the watch hand animation once on load
- Disable the watch hand animation with reduced motion
| Before | After |
|---|---|
| ![Before](docs/screenshots/week3-before.png) | ![After](docs/screenshots/week3-after.png) |

## Week 4 — GSAP tween
- Added GSAP; the watch grid fades in with a `fromTo` tween when a filter is selected
- Respects `prefers-reduced-motion` in JavaScript

## Week 5 — GSAP timeline
- Replaced the grid tween with a timeline: result count first, then cards one by one (`stagger`)
- Previous timeline is killed on rapid filter clicks

## Week 6 — Scroll animation
- Added a "L'exception horlogère" spotlight section (Jacob & Co Astronomia).
- Revealed on scroll with IntersectionObserver (threshold 0.45, plays once via unobserve).
- Image rises and scales in, text slides in 0.3 s later (CSS transitions).
- Content hidden only under prefers-reduced-motion: no-preference.

## Week 7 — Architecture and integration
- Extracted the watch card into a `WatchCard` component (emits `open`).
- Explicit loading, empty and error states with a retry button.
- Watch-dial loader and friendlier state messages.
- Image fallback when a watch picture fails to load.
- Spotlight reveal now driven by Vue state; observer and GSAP timeline cleaned up on unmount.
- Keyboard: Space opens a card; fixed the spotlight focus-within rule.
- Added a test sheet with a degraded-mode audit (`docs/TESTS.md`) and a `<noscript>` message.