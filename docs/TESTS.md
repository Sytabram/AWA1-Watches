# Test sheet — AWA Watches

## Network states (week 7)

| # | Test | How to reproduce | Expected result | OK |
|---|---|---|---|---|
| 1 | Loading | In the server route, temporarily use `setTimeout(() => res.json(watches), 3000)` | Dial loader + "Nous préparons la collection…" for 3 s | ✅ |
| 2 | Empty | In the server route, temporarily use `res.json([])` | "Aucune montre pour le moment", no filters or count | ✅ |
| 3 | HTTP error | Stop the Node server, reload the page | "La collection est momentanément indisponible" + error detail | ✅ |
| 4 | Retry | After test 3, restart the server and click "Réessayer" | Watches load without reloading the page | ✅ |
| 5 | Broken image | In `watches.json`, change one `image` path | Card shows "Image indisponible", same size as other cards | ✅ |

Temporary changes from tests 1, 2 and 5 are reverted and never committed.

## Accessibility & animations

| # | Test | How to reproduce | Expected result | OK |
|---|---|---|---|---|
| 6 | Keyboard | Tab through the page | Every card and button is reachable; Enter and Space open a card | ✅ |
| 7 | Keyboard reveal | Tab to "Découvrir la marque" | Spotlight section scrolls into view and is visible | ✅ |
| 8 | Reduced motion | DevTools › Emulate `prefers-reduced-motion: reduce` | All content visible at once, no movement | ✅ |
| 9 | Mobile | DevTools device mode (iPhone) | Single-column layout, scroll reveal still triggers | ✅ |
| 10 | Reading | Scroll during animations | Nothing blocks reading or clicking | ✅ |

## Degraded mode audit

| If… | The user sees… |
|---|---|
| the API is down | Hero, spotlight section and footer stay visible; error message with a retry button |
| the API returns no data | A friendly empty message instead of a blank grid |
| an image fails to load | A styled placeholder, layout unchanged |
| animations are disabled | All content, without movement |
| GSAP fails | Content stays visible: GSAP only animates opacity after content is rendered |
| JavaScript is disabled | Nothing: the site is a Vue app and needs JavaScript (known limitation) |