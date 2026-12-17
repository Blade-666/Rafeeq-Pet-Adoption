# Rafeeq – Phase 1 backlog

Open UI/layout items before / after Phase 1 submit. Update status as work lands.

| Status | Item | Notes |
| --- | --- | --- |
| Open | **Homepage: Add the featured pets pictures** | Featured cards (Luna, Rex, Snow) are text-only. Add `<img>` using `images/luna.jpg`, `images/rex.jpg`, `images/snow.jpg` (same assets as Pets / details). |
| Open | **Homepage: There's a lot of empty space** | Large vertical gaps between hero CTAs and Featured pets, between cards, and above the footer. Tighten margins/padding in shared `.page` / `.card` / homepage sections. |
| Open | **Pets page: Empty space on top** | Large mint gap below the nav before “Browse Pets” / before the Cats section. Reduce top margin/padding on `.page` or pets-only rules. |
| In progress (Hisham) | **Pets page: Bug — pet images seem stretched** | `.pet-card img` uses fixed `width` + `height` (e.g. 100% × 150px), which distorts photos. Fix aspect ratio without breaking the card layout. **Currently in development by Hisham.** |

## Related (done / track elsewhere)

- Homepage featured “View details” links → `#luna` / `#rex` / `#snow`: see PR [#4](https://github.com/YousefHindi/Rafeeq-Pet-Adoption/pull/4).
