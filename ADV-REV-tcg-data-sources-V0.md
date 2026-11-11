# ADV-REV — tcg-data-sources — V0

**Status:** first dump, ready for `/doubt`. Written 2026-11-10 from four web-research agents run that day; it has not been adversarially checked. Next version: `ADV-REV-tcg-data-sources-V1.md`.

**Topic:** which external source(s) should replace the outdated Google Drive CSV seed in `server/data/`, so the coverage algorithm gets complete, current English card data.

---

## 1. Context: what the app needs

The app answers this: walking English sets newest to oldest and taking greedily, which sets give one card of every National Pokédex species? (`src/core/coverage/coverage.ts`)

| Need | Why | Today's seed has it? |
|---|---|---|
| **National Pokédex number** (critical) | The coverage key | Yes, but the dex stops at #1021 |
| **Rarity** (critical) | Chip outline colour | Yes |
| **Energy type** (critical) | Chip fill colour | Yes |
| Stage (Basic / Stage 1 / Stage 2) | Rule: an evolved species counts only from a Stage 1/2 or "evolves from" card | **No**, so the rule is disabled |
| "Evolves from" | Same rule | **No** |
| TAG TEAM / Mega markers | Rule: Tag Team and Mega cards never count | Partly (inferred from the name) |
| Set release date | Ordering newest to oldest | Taken from TCGdex by hand (`server/data/sets.json`) |
| Language | English only | Implicit |

Current seed: 22 sets (Sword & Shield → Paradox Rift, 2020–2023), from Drive CSVs.

How we'll use it: the server on the home server **caches the data** and serves it through a **public**, rate-limited, read-only API (Tailscale Funnel, port 10000). The app is non-commercial.

---

## 2. What I know (stated certain)

### TCGdex: proposed primary source
- K1. Live, free, **no API key**. REST is `https://api.tcgdex.net/v2/{lang}/...`, GraphQL is `/v2/graphql`. https://tcgdex.dev/faq, https://tcgdex.dev/rest
- K2. Data is **MIT-licensed** ("Copyright (c) 2021 TCGdex"), so caching and serving it is fine as long as the notice is kept. `LICENSE` in https://github.com/tcgdex/cards-database
- K3. Field names, checked against the real card `swsh3-136` (Furret):
  - `dexId: [162]`
  - `rarity: "Uncommon"`
  - `types: ["Colorless"]`
  - `stage: "Stage1"`
  - `evolveFrom: "Sentret"`
  - `suffix` (`ex`, `EX`, `GX`, `TAG TEAM-GX`)
- K4. `releaseDate` exists **only on the set endpoint** (`/v2/en/sets/swsh3` gives `2020-08-14`), not on the card's embedded set.
- K5. Mega has no field of its own; it shows only in the name (e.g. `me05-008 "Mega Delphox ex"`).
- K6. Completeness, from fetching every card in four sets:

  | Set | Missing dexId | Missing types | Missing stage |
  |---|---|---|---|
  | base1 (1999) | 0/69 | 0 | 0 |
  | sm12 (2019) | 0 | 0 | 33/227 (GX cards such as Flygon GX) |
  | me05 (2026-07) | 0/93 | 0 | 0 |
  | me06 Delta Reign (2026-11-06) | **112/112** | 0 | 0 |

  me06 also has no `evolveFrom` and no images yet.
- K7. No published hard rate limits ("please be considerate"; cache locally). No paid tiers, only GitHub Sponsors. https://tcgdex.dev/faq
- K8. Self-hostable: `Dockerfile` and `docker-compose.yml` in `cards-database`, serving on port 3000.
- K9. `GET /v2/en/cards` returns **23,912** card briefs (id, localId, name, image) without pagination. That includes TCG Pocket (`tcgp`) cards.
- K10. Ten languages, with English the most complete (221 sets).
- K11. Recommended bulk path: clone `tcgdex/cards-database` and parse `data/<Series>/<Set>/<n>.ts`.

### pokemontcg.io: proposed secondary source / cross-check
- K12. The **API is deprecated**: no new sign-ups, keys work "through March 1, 2027". It answered with intermittent 500/503 errors on 2026-11-10. https://docs.pokemontcg.io/getting-started/rate-limits
- K13. The **bulk JSON repo** `PokemonTCG/pokemon-tcg-data` is still updated: "Add Delta Reign (me6)" was committed 2026-11-08. `sets/en.json` has 177 sets. https://github.com/PokemonTCG/pokemon-tcg-data
- K14. Fields:
  - `nationalPokedexNumbers`
  - `rarity`
  - `types`
  - `subtypes` (with `Stage 1`, `MEGA`, `TAG TEAM`)
  - `evolvesFrom`
  - `releaseDate` (in `sets/en.json`)

  https://docs.pokemontcg.io/api-reference/cards/card-object
- K15. The repo calls itself "legacy", has **no licence file** (GitHub reports `null`), and is English only.

### Scrydex: the paid successor to pokemontcg.io
- K16. Has every field: `national_pokedex_numbers`, `rarity`, `types`, `subtypes`, `evolves_from` (an array), `language`, `expansion.release_date`. https://scrydex.com/docs/pokemon/cards
- K17. **No free tier.**

  | Plan | Price | Credits/month |
  |---|---|---|
  | Starter | $29/mo | 5,000 |
  | Growth | $99/mo | 50,000 |
  | Professional | $399/mo | 250,000 |

  Rate limit is 100 requests/second. https://scrydex.com/pricing
- K18. Terms §4 forbid "redistribute, mirror … substitute backend, proxy, or wholesale data source" use. https://scrydex.com/terms

### Commercial / price APIs
- K19. None of them documents a National Pokédex number field.
- K20. **TCGplayer** ("no longer granting new API access") and **Cardmarket** ("not accepting applications") are closed to new users.
- K21. **PokéWallet** has `card_info.rarity`, `card_info.card_type` (holds the energy type), `card_info.stage` and a free-text `release_date`, but no dex number. Free tier: 100/hour, 1,000/day. Commercial use is allowed on every plan if you show "Data by PokéWallet". https://www.pokewallet.io/api-docs

  The others:

  | API | Fields | Free tier | Paid plans | Notes |
  |---|---|---|---|---|
  | **JustTCG** | rarity only | 1,000/month (non-commercial) | $19 / $49 / $149 per month | https://justtcg.com/pricing |
  | **PokemonPriceTracker** | rarity, set release date | 100 credits/day | $9.99/month; Business $99/month for commercial use | |
  | **tcgapi.dev** | prices | 100/day | $9.99 to $99.99 per month | commercial use needs Pro ($49.99) or above |
  | **TCGFast** | rarity and prices | 200/day | | |
  | **PriceCharting** | prices | | | must delete all data when the subscription ends |

### Community / other sources
- K22. **Limitless TCG**:
  - Its official API covers tournaments only, with no card endpoints.
  - Its card database is current (Base Set → Delta Reign) and its search supports `dex:`, `rarity:`, `type:`, `stage:` and `is:tag-team`.
  - robots.txt allows everything, so using it would mean scraping HTML.
  - https://docs.limitlesstcg.com/developer.html, https://limitlesstcg.com/cards/syntax
- K23. **malie.io**: free bulk JSON taken from TCG Live, newest set SV10 (2025-05), format labelled "alpha". https://malie.io/static
- K24. **Bulbapedia** content is CC BY-NC-SA 2.5. **PokéAPI** has no TCG data but does have evolution chains.
- K25. **Avoid** Pokémon.com (terms §5 forbid downloading to a database) and TCG Collector (private, partner-only API).

---

## 3. What I don't know (stated uncertain)

- U1. Does TCGdex `dexId` ever list **several** species on one card (Tag Teams, multi-Pokémon cards), and in what order?
- U2. Is `stage` missing on sm12 GX cards a one-off, or does it hit whole eras (EX, GX, BREAK, LEGEND, Prime, V/VMAX)? How many cards across the English catalogue have no `stage`?
- U3. How long after release does TCGdex fill in `dexId` and `evolveFrom` for a new set? (me06 had none at four days.)
- U4. Does TCGdex mark TAG TEAM for **Sun & Moon TAG TEAM-GX only**, or also for later "multi-Pokémon" cards? Is a Mega reliably detectable from the name across both the XY-era "M Charizard-EX" and the 2025+ "Mega Charizard ex" naming?
- U5. Are TCGdex English set ids and release dates the same as the ones already in `server/data/sets.json` (they were copied from TCGdex)?
- U6. Do TCGdex and the pokemontcg.io bulk JSON agree on dex numbers and rarities for the same cards? How big is the disagreement?
- U7. Do subsets (Trainer Gallery, Galarian Gallery, Shining Vault, the `me55c` style "c" sets) appear as separate sets, or inside their parent set? Our Drive data had them empty.
- U8. Does the TCGdex English catalogue include promos (SWSH Black Star, SVP), McDonald's sets, and Pokémon GO-style mini-sets? Should those count for coverage?
- U9. Is the `.ts` file layout of `cards-database` stable enough to parse, or is building their Docker server and querying it locally safer?
- U10. Does the pokemontcg.io bulk repo keep getting new sets after the API shuts down on 2027-03-01?
- U11. Rarity strings: does TCGdex use the same names our `RARITY_OUTLINE` map expects ("Rare Holo", "Double Rare", "Illustration Rare", "Hyper Rare", "Rare Secret", "Amazing Rare" / "A"…)? Which new ones would fall through to "no outline"?
- U12. Energy type for cards with two types (e.g. dual-type cards): which one should colour the chip?
- U13. What licence covers TCGdex card **images**, if we ever show them? (Not stated on https://tcgdex.dev/assets.)

---

## 4. Wonders (tangents)

- W1. Self-host the TCGdex server on escalenusserver next to our API, instead of fetching from api.tcgdex.net at all?
- W2. Could PokéAPI evolution chains fill in "evolves from" where TCGdex lacks it (new sets, GX cards), or would that wrongly let Basic EX/GX cards count?
- W3. Is a price feed worth adding later (PokéWallet's free tier allows commercial use)?
- W4. Japanese sets as a second algorithm mode later; TCGdex has `ja` with 204 sets.

---

## 5. Proposed plan (to be doubted)

1. Seed from a clone of `tcgdex/cards-database`, English only, excluding TCG Pocket.
2. Map fields:
   - `dexId` → `dexNumbers`
   - `stage` → `subtypes`
   - `evolveFrom` → `evolvesFrom`
   - `suffix`/name → TAG TEAM / MEGA
   - set `releaseDate`
3. Cross-check against the pokemontcg.io bulk JSON, and fill gaps from it (e.g. new sets with no `dexId` yet).
4. Turn the evolution rule back on, now that stage data exists.
5. Refresh on a schedule (cron on the home server); the public API stays the same.
6. Skip Scrydex and the price APIs for now.

Task name if this becomes work: `DATA MAIN seed-from-tcgdex` (estimate not given yet).

---

## 6. Open questions for the human (numbered across the loop)

1. Should promos, McDonald's sets and other mini-sets count toward coverage, or only main expansions?
2. Should subsets (Trainer Gallery, Shining Vault, …) count as part of their parent set or as separate picks?
3. Is a card with **no** stage data (e.g. some GX) eligible or excluded under the evolution rule?
4. Should sets released before Sword & Shield be included, all the way back to Base Set (1999)?
5. Is a cron refresh on the home server acceptable, and how often?
