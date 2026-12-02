# Growth Audit — Kinomap

**Live:** https://bterzic123.github.io/kinomap-flow-rebuild/
**Prototype:** https://bterzic123.github.io/kinomap-flow-rebuild/?view=proto

Kinomap asks every new user what they train on, which landscapes they want and how much time they have. Then everyone meets the same Premium screen. This audit rebuilds the first launch in Kinomap's own design so those answers show up on the screen where people pay. Three phones side by side: one install from the Meta ad, a treadmill runner and a rower.

## The five ideas

| # | Idea | Screen | Expected effect |
| :-- | :-- | :-- | :-- |
| 1 | Name their machine and routes in the Premium headline | Premium | CR +15–20% |
| 2 | Swap the welcome text for their first month | Your first month | CR +10–15% |
| 3 | Let them start before the login wall | Arrive | CR +5–10% · ARPU +10–17% |
| 4 | Ask for Bluetooth and email after Premium | Home | CR +10–15% |
| 5 | Put your 4.5 stars and a subscriber next to the price | Premium | CR +10–15% |

The tracking prompt stays first. Closing Premium goes straight into the app, never to a second offer.

## Grounding

Screens, copy, icons, brand tiles and prices come from the Kinomap iOS app as recorded on 2 December 2026 (French storefront: 11,99 € a month, 89,99 € a year). The rating (4.5 from 8.9K ratings), 70,000+ videos and the quoted reviews come from the French App Store listing. Photography and route clips come from kinomap.com. The ad is Kinomap's Meta creative running since 21 October 2026, as seen by AppMagic.

Impact ranges are Adapty's expected effect from teardowns and A/B tests across subscription apps, not measured lift for Kinomap.

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

Prepared by Adapty · [Book a demo](https://calendly.com/d/cty4-37z-zqj)
