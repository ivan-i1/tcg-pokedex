# ADV-REV — tcg-data-sources — V2

**Input:** `ADV-REV-tcg-data-sources-V1.md`, including Ivan's answers in its §10, §5–§7. They were committed alongside this file.
**This round:** 2026-12-22. Four read-only agents (pricing, scheduled refresh, images, UI cost), plus local checks against the full TCGdex and pokemontcg.io catalogues and a read-only SSH session on escalenusserver.

Prices: TCGplayer market prices in USD, taken from tcgcsv.com on 2026-12-22. They cover 59 English expansion groups released 2018-02 to 2026-11 (9,020 Pokémon cards), with promos and mini-sets excluded.

Questions are numbered across the whole loop. **Q1–Q12 are answered; new questions start at Q13.**

---

## 1. Verdict table

### Refuted or in conflict

| # | Claim | Verdict |
|---|---|---|
| Ivan, Q7 | "Don't ignore baby pre-evolutions… the idea is to complete a Pokédex" | **Conflicts with the goal.** No English card of Jigglypuff, Hitmonlee, Chansey, Marill, Sudowoodo, Mantine, Hitmontop, Roselia or Chimecho has ever been printed as "evolves from" its baby. Every one of their cards in both catalogues is Basic (§2.1). Under that rule, **1,016 is the permanent maximum**, so the Pokédex can never be completed. |
| Ivan, Q6 | "Newest first" (§8) and "both" (§6) | **The two answers contradict each other.** Q14. |
| Pricing agent | Newest-first costs about 3.9× the cheapest route ($840 vs $217) | **REFUTED on recomputation.** The agent priced each species at its card in the newest set that covers it. Once the sets are chosen you own all of them, so each species can come from its cheapest card in *any* chosen set: **$236.04**, 9% above the global cheapest of $217.07 (§2.2). |
| Ivan, Q9 | Keep rainbow and gold apart, or make everything "secret" | **No TCGdex field separates them reliably.** TCGdex calls both "Secret Rare". Using the suffix (GX/V/VMAX means rainbow) is right only 86% of the time for Sun & Moon and 82% for Sword & Shield. TCGdex also files 40 such cards as plain "Rare". By Ivan's all-or-nothing rule, the answer is **all secret**, unless Q17 opens another route. |

### Corrected

| # | Claim | Correction |
|---|---|---|
| Ivan, §5 | "I think we have enough memory on the server" | **True of the server, but it misses the point.** 5.1 GiB is free and our container uses 34.8 MiB (`docker stats`, 2026-12-22). The 128 MiB ceiling is our own `mem_limit` in `server/compose.yml`, so raising it is a one-line change. |
| V1 §3.3 | Pin the TCGdex Docker image by digest | **Incomplete.** `tcgdex/server:latest` was last updated **2025-04-30**. Only `edge` follows the data (updated 2026-12-22). A monthly job must look up the newest `edge` digest each run, or use GraphQL. Dependabot will not update an image named inside a script. |
| V1 | "TCGdex alone is enough" | Still true for card data. **Not for prices:** TCGdex prices exist only in REST card responses, added when the API serves the card. They are not in GraphQL or in the repo's data. |

### Confirmed

| # | Evidence |
|---|---|
| Ivan, Q4: cut-off later by reverse searching | The shipped loop already stops once everything is covered (`coverage.ts`, inside `solveReverseRelease`). The oldest set picked **is** that cut-off. |
| Ivan, Q11: exclude Primal like Mega | Free with TCGdex. Its XY-era Primal cards have `stage: "MEGA"`, so the "regex or stage MEGA" rule from V1 already excludes all 6. |
| Ivan, Q3: reject cards with no stage | Same sets either way (V1). |
| Ivan, Q12: secret or illustration rares count | `cardCovers` has no rarity filter (`coverage.ts`), so they already count. |
| Ivan, Q5: monthly scheduled job | Feasible and free (details in §3.2). |
| Ivan, §5: "Tailscale is up" | SSH works now. Server up 85 days, 85 GB of disk free, container healthy. Cron has only `health-push`. |
| Images load | TCGdex returned 200 for 42 of 42 sampled cards, including all of me06, with `access-control-allow-origin: *` and a one-year immutable cache. A thumbnail (`low.webp`) averages 19 KB, so all 1,025 are about 20 MB. |

---

## 2. What changes the shape of the project

### 2.1 With babies counted, the Pokédex can never be completed

Every species whose pre-evolution is a baby, across all English cards in both catalogues:

| Species | Cards (both catalogues) | Ever printed "evolves from" the baby? |
|---|---|---|
| Jigglypuff, Hitmonlee, Chansey, Sudowoodo, Mantine, Hitmontop, Roselia, Chimecho | 15–39 each, all Basic | **Never** |
| Marill | 27, Basic | Never. One pokemontcg.io "Stage 1 from Marill" record is an Azumarill data error. |
| Clefairy, Hitmonchan, Mr. Mime, Jynx, Electabuzz, Magmar, Wobbuffet | All Basic | Only in TCGdex, from base2/base3/gym1 records that list the baby where the card prints nothing. Not real. |
| Pikachu, Snorlax, Togetic, Lucario, Toxtricity | Have real evolved cards | Fine either way |

"Ignoring babies" doesn't remove Igglybuff, Pichu and the rest from the Pokédex. They are Basic cards and are always required. It only means Jigglypuff can count from a Basic Jigglypuff card. The V1 wording may have suggested otherwise, so **Q13 asks again with the trade-off spelled out.**

### 2.2 "Cheapest" is a new goal, and newest-first is compatible with it

V1 §10 introduced it: "build a physical card Pokédex with the cheapest cards". The shipped algorithm uses no prices; it picks sets by date and shows the lowest collector number. Measured (2018+ scope; promos excluded; Tag Team, Mega and evolution rules not applied):

| Strategy | Sets | Cost for 1,025 |
|---|---|---|
| Cheapest card per species, any set | 48 | **$217.07** |
| Newest-first sets; each species' card from the newest set that has it | 41 | $853.89 |
| **Newest-first sets; each species' cheapest card among the chosen sets** | 41 | **$236.04** |

The middle row costs four times more because it forces cards like:

| Card | Set | Price |
|---|---|---|
| Arceus VSTAR (Secret) | Crown Zenith Galarian Gallery | $160.20 |
| Squirtle (Illustration Rare) | Stellar Crown | $93.26 |
| Raging Bolt ex (Special Illustration Rare) | Prismatic Evolutions | $51.17 |

**What dies:** "the Pokémon's card is the one from the pack where it first appears". **What replaces it:** choose the sets newest-first as now, then show for each Pokémon the cheapest eligible card among the chosen sets. This needs a price per card, and the chip's pack can then differ from the pack that "added" the Pokémon (Q15).

### 2.3 Prices are the new weak link, not card data

| Source | How you get it | Terms |
|---|---|---|
| TCGdex | REST, one card at a time: about 18k requests a month at the suggested ~3 requests/second, so about 100 minutes | Prices come from TCGplayer and Cardmarket. A search summary says TCGplayer's API terms forbid storing or redistributing prices; the page itself returned 403 |
| tcgcsv.com | About 120 requests for every group, updated daily | FAQ: "Permission is implicit"; projects that "profiteer" get shut down. No licence |

The agent's name-to-species matching on tcgcsv agreed with TCGdex on **8,771 of 8,771** overlapping cards, and **all 1,025 species have a priced card**. Data quality is not the obstacle. **Permission to republish prices is the open risk** (Q16).

---

## 3. Evidence, claim by claim

### 3.1 Ivan's answers, checked

| Q | Answer | Finding |
|---|---|---|
| 1 | Exclude promos and mini-sets | Consistent with every number above |
| 2 | Fold subsets into their parent | 41 sets instead of 43 in the priced scope; the cost doesn't change ($236.04 both ways) |
| 3 | Reject cards with no stage | No effect on the sets |
| 4 | No cut-off; reverse search instead | Already the behaviour |
| 5 | Monthly | §3.2 |
| 6 | Newest-first / both | Conflict, Q14 |
| 7 | Don't ignore babies | Conflict, Q13 |
| 8 | TCGdex + PokéAPI only | Still sufficient for cards; prices need a third source (§2.3) |
| 9 | Keep rainbow and gold, or all secret | §1. Q17 |
| 10 | Split the chip | Medium cost. `Card.type` is a single string everywhere: `coverage.ts`, `api.ts`, the client `api.ts`, `model.ts` `typeColors` and `PokemonChip.tsx`. No gradient library is installed; two half-width blocks need none. Text colour has to read on both halves, so it must be checked by eye. Keep `type` alongside a new `types[]` for older cached clients. |
| 11 | Exclude Primal | Free (§1) |
| 12 | Rare cards count | Already true. Its "cheapest" rationale becomes §2.2. |

### 3.2 Monthly refresh as a scheduled job

| Finding | Evidence |
|---|---|
| A workflow can open a PR, but **that's currently switched off** | `gh api …/actions/permissions/workflow` returns `{"default_workflow_permissions":"read","can_approve_pull_request_reviews":false}`. Ivan must tick "Allow GitHub Actions to create and approve pull requests". |
| Scheduled workflows stop after 60 days with no repo activity | [GitHub docs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows): "automatically disabled when no repository activity has occurred in 60 days". Merging each monthly PR keeps it alive; leaving two unmerged probably doesn't (whether bot PRs count isn't documented). |
| Runs can be late or dropped | Same page. Use an off-peak time (e.g. `17 6 1 * *`) and add a manual trigger. |
| Free | Standard runners are free for public repos. One Docker pull a month is far under Docker Hub's anonymous limit of 100 per 6 hours. |
| PRs from the workflow don't trigger other workflows | Irrelevant today: the repo has no `.github/`. |

### 3.3 Images ("ship with originals and hope for the best")

| Finding | Evidence |
|---|---|
| No licence covers the images | TCGdex's MIT covers "every[thing] IN the git repo" ([#2593](https://github.com/tcgdex/cards-database/issues/2593)); the images are hosted separately and aren't in it. [tcgdex.dev/assets](https://tcgdex.dev/assets) says nothing about rights. |
| TPCi has sued over card images | Beckett Media, 2010 ([Kotaku](https://kotaku.com/5592306/pokemon-suing-over-pictures-of-pokemon-cards)); Pokellector, 2014, settled ([Techdirt](https://www.techdirt.com/articles/20140205/07471826095/pokemon-vs-pokellector-trademarkcopyright-dispute.shtml)). Both targets were commercial. No takedown of a free card database was found; the Lumen database couldn't be checked (CAPTCHA). |
| Well-known sites show scans | PkmnCards hosts its own; Limitless hotlinks pokemontcg.io's. Both show TPCi disclaimers. |
| Blurring or mosaicking: effect on risk | **Unknown.** No source addresses it. |
| Hotlinking vs hosting copies | Hotlinking: zero load on your home uplink, and TCGdex remains the distributor. Hosting copies: about 20 MB per full scroll through your connection, and you become the distributor. |

---

## 4. Additions

1. **Price data needs its own pipeline and refresh.** Monthly prices go stale; the app should show the price date.
2. **Which currency?** TCGdex has both USD (TCGplayer) and EUR (Cardmarket). Nothing in the brief says.
3. **The cheapest card may come from a different chosen set than the one that added the Pokémon.** The "Pack order" view groups Pokémon under the pack that added them, so the two can disagree (Q15).
4. **Credit.** A screen or footer needs room for TCGdex (MIT), PokéAPI (BSD-3) and a TPCi disclaimer if images are shown. The app shows none today.
5. **Pricing scope here stops at 2018.** Older printings of Ultra Beasts (the costliest species, e.g. Nihilego at $12.32) weren't priced and could be cheaper.
6. **The 60-day disable needs a safety net.** For example, an Uptime Kuma push monitor that the workflow pings, which alerts to Discord if a month is missed.

---

## 5. Dark areas

| Question | Searched | Why empty | What would settle it |
|---|---|---|---|
| Can tcgcsv or TCGdex prices be republished? | tcgcsv FAQ, TCGdex docs, TCGplayer and Cardmarket help | TCGplayer's terms page returns 403 to automated fetching; no licence anywhere | Ivan reads TCGplayer's API terms, or asks tcgcsv and TCGdex directly |
| Does a bot-created PR count as "activity" for the 60-day rule? | GitHub docs | Not documented | Watch the first two months, or rely on merging |
| Do blurred images lower the IP risk? | Web search | No source | A lawyer; or don't show images |
| Rainbow vs gold for 2017-era and earlier secret rares | Only Sun & Moon and Sword & Shield were measured | Not looked at | Moot if Q17 is "all secret" |

---

## 6. Decisions for Ivan

| Q | Decision | Options and consequence | Recommendation |
|---|---|---|---|
| 13 | Babies | **Literal:** at most 1,016 forever, and the 9 Pokémon show as uncollectable. **Ignore babies:** 1,025, and Igglybuff, Pichu etc. are still required. | **Ignore**: it's the only way to complete the Pokédex |
| 14 | Newest-first only, or both? | Newest-first only: no new logic. Both: a new trimming pass and its tests, plus an option row (medium) | Newest-first now; trimmed later |
| 15 | Which card to show per Pokémon | Lowest number in the adding pack (today, unpriced); cheapest in the adding pack ($854 here); cheapest among chosen packs ($236) | **Cheapest among chosen packs**, labelled with its own pack |
| 16 | Price source | tcgcsv (USD, ~120 requests, unclear terms); TCGdex REST (USD + EUR, ~18k requests, same upstream terms); no prices | tcgcsv, if Ivan accepts the terms risk |
| 17 | Rainbow vs gold | All "secret" (TCGdex-only, consistent); a one-time hand-made list for the closed Sun & Moon and Sword & Shield eras (~400 Pokémon cards); copy pokemontcg.io's labels (unlicensed, against Q8) | **All secret** now; the hand list later if prices show the difference matters |
| 18 | Images | Hotlink TCGdex originals; no images; host copies | Hotlink, with a disclaimer and a way to turn them off |

---

## 7. Tradeoffs

**Card shown per Pokémon**

| | Buys | Costs |
|---|---|---|
| Cheapest among chosen packs | About $618 cheaper on today's prices | Needs prices and monthly refresh; the chip's pack can differ from the pack that added the Pokémon |
| Lowest number in the adding pack | No prices needed; simple | Ignores the "cheapest" goal |

**Price source**

| | Buys | Costs |
|---|---|---|
| tcgcsv | ~120 requests, daily data, name matching already proven | One unofficial mirror of TCGplayer; implicit permission only |
| TCGdex REST | Same API as card data; EUR too | ~100 minutes of requests a month; prices are only added when cards are served, so they can't be pinned; same TCGplayer terms underneath |

**Not real tradeoffs:**
- Refresh via Actions vs home-server cron. Actions wins: no long-lived token on the server.
- Monthly vs weekly. Ivan chose monthly; nothing argues against it.

---

## 8. Questions for the next dump

Ordered by how much each answer unblocks.

- **Q13.** Knowing that the literal rule makes 9 Pokémon permanently uncollectable (and that Igglybuff, Pichu etc. stay required either way), should Jigglypuff and the others count from their Basic cards?
- **Q15.** For each Pokémon, show the cheapest card among the chosen packs, even if it sits in a different pack than the one that added it?
- **Q16.** Use tcgcsv (TCGplayer, USD) for prices, accepting unclear republishing terms? Or EUR from Cardmarket, or no prices?
- **Q14.** Newest-first only for now, with the 29-set trimmed view later? (Your answers said both "newest first" and "both".)
- **Q17.** All secret rares share one "secret" colour?
- **Q18.** Hotlink TCGdex images with a disclaimer and a setting to hide them?
- **Q19.** Will you tick "Allow GitHub Actions to create and approve pull requests"? The monthly PR can't be opened without it.
- **Q20.** Should the app show how old the prices are, and credit TCGdex, PokéAPI and the price source in About?
