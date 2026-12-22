# ADV-REV — tcg-data-sources — V1

**Input:** `ADV-REV-tcg-data-sources-V0.md` (2026-11-10). **This round:** 2026-12-11, six read-only research agents plus simulations with the shipped algorithm.

**How the numbers were made.** Both catalogues were cloned and read in full, not sampled:
- `tcgdex/cards-database` @ `1109175` (2026-12-09). 17,971 English, physical Pokémon cards.
- `PokemonTCG/pokemon-tcg-data` @ `90f27d0` (2026-11-08). 20,776 cards.
- Species and evolutions: PokéAPI `pokemon_species.csv`, 1,025 species.

"Simulated" means `solveReverseRelease` from `src/core/coverage/coverage.ts`, unmodified, run on that data. The scripts were temporary and are not in the repo.

---

## 1. Verdict table

### Refuted

| # | V0 claim | What is true |
|---|---|---|
| §1, plan 4 | The evolution rule is off only because cards lack stage data, so adding stage turns it on | **REFUTED.** The rule also needs `Species.evolvesFrom` (`coverage.ts`, `cardCovers`), and `parseNationalDex` (`server/seed.ts`) never sets it. With stage data alone the answer does not change. |
| plan 4 (implied) | The rule, once on, still allows a complete Pokédex | **REFUTED.** Applied literally it caps coverage at **1,016 of 1,025**. See §2.1. |
| plan 3 | pokemontcg.io is needed to fill gaps | **REFUTED.** Matching card names to species fills the dex gap with no second source. See §2.2. |
| K5 | Mega has no field, only the name | **REFUTED.** XY-era Megas have `stage: "MEGA"` (94 cards). 2025+ Megas carry Basic/Stage1/Stage2 and show Mega only in the name. |
| K6 / U2 | Missing stage is a one-off in sm12 | **REFUTED.** 834 cards: Sun & Moon 565, Black & White 112, EX era 81, XY 72, Sword & Shield 4. Includes 438 of 456 GX cards. |
| K11 | Cloning and parsing `.ts` files is the recommended bulk path | **REFUTED** as TCGdex advice. Compiled JSON ships in their Docker image, and GraphQL returns full cards. See §3.3. |
| K19 | No commercial API documents a dex number | **REFUTED.** PokemonPriceTracker has `pokedexNumbers` ([OpenAPI](https://www.pokemonpricetracker.com/api/openapi)). Still unusable: its [terms](https://www.pokemonpricetracker.com/terms) §6 (2026-10-13) bar redistribution, and its own Charizard example returns `[25]`. |
| K23 | malie.io stops at SV10 | **REFUTED.** Its [export index](https://cdn.malie.io/file/malie-io/tcgl/export/index.json) has `me6` Delta Reign. SV10 was only the last news post. |

### Corrected

| # | V0 claim | Correction |
|---|---|---|
| §1 | "Dex stops at #1021" | True by count, but three rows at the end are **mislabelled**: the CSV puts Raging Bolt, Iron Crown and Terapagos at #1019–1021. The real #1019–1021 are Hydrapple, Gouging Fire and Raging Bolt. |
| §1 | Tag Team/Mega "partly inferred from the name" | Mega only, by regex. Tag Team needs a subtype the seed never fills. |
| K3 | `stage` is Basic/Stage1/Stage2 | 11 values. Also VMAX 210, VSTAR 94, MEGA 94, LEVEL-UP 77, BREAK 37, V-UNION 20, RESTORED 13, Baby 9. |
| K4 | `releaseDate` only on the set endpoint | GraphQL `sets{id releaseDate}` also returns every date in one call. On a card's nested set it is `null`. |
| K6 | me06: 112 cards without dex | 114 of 114, and **still empty 35 days after release** (live API checked 2026-12-11). Also 30 of 30 evolved cards lack `evolveFrom`, and 12 evolved ex cards are marked Basic. Images now exist. |
| K7 | No rate limits | Still none published. A contributor suggests about 3 requests/second ([#2593](https://github.com/tcgdex/cards-database/issues/2593), 2026-11-15). Outages were reported Aug–Sep 2026 ([#2293](https://github.com/tcgdex/cards-database/issues/2293), [#2304](https://github.com/tcgdex/cards-database/issues/2304)). |
| K9 | 23,912 cards | 23,919, of which 2,480 are TCG Pocket. |
| K10 | 10 languages, English 221 sets | 17 language codes return sets. The 221 includes 15 Pocket sets and 4 empty shells: **202 English physical sets have cards**, 200 have Pokémon. |
| K13 | Bulk repo "still updated" | No commits since Delta Reign, but no newer English set exists either. Its README says routine updates "are no longer the focus". |
| K18 | Scrydex §4 forbids a "substitute backend" | **V0 truncated the quote.** It continues "…*for a competing commercial product or service* without written authorization" ([terms](https://scrydex.com/terms)). "Redistribute, mirror" is still barred without permission. |
| K21 | tcgapi.dev returns prices | Also rarity, stage and energy type. TCGFast has paid plans at $14.99 and $89.99/month. JustTCG's free tier is also capped at 100/day. |

### Confirmed

| # | Evidence |
|---|---|
| K1 | [FAQ](https://tcgdex.dev/faq): "free to use and requires no API key". |
| K2 | MIT. README: "The Database is licensed under the MIT License"; a contributor says it covers everything in the repo (#2593). It cannot license Pokémon's own art or text. |
| K8 | Image `tcgdex/server:edge`, last pushed 2026-12-09. Port 3000 by default. |
| K12 | [Docs](https://docs.pokemontcg.io/getting-started/rate-limits). The API was still returning 500s. |
| K14, K15 | Field names seen in the data. Licence `null`; the licence question has been unanswered since 2023-01-20 ([#334](https://github.com/PokemonTCG/pokemon-tcg-data/issues/334)). |
| K16, K17 | [Docs](https://scrydex.com/docs/pokemon/cards), [pricing](https://scrydex.com/pricing). |
| K20 | [TCGplayer](https://docs.tcgplayer.com/docs/getting-started), [Cardmarket](https://help.cardmarket.com/en/cardmarket-api). |
| K22 | [Docs](https://docs.limitlesstcg.com/developer.html). Its Scarlet & Violet and later card text comes from malie.io ([about](https://limitlesstcg.com/about)), so the two are not independent checks. |
| K24 | PokéAPI part only. Its data is BSD-3-Clause. |
| K25 | Pokémon.com [terms](https://www.pokemon.com/us/legal/terms-of-use) §5(v). |

### Unverifiable this round

| # | Why |
|---|---|
| K21, PriceCharting | Site returns 403. |
| K24, Bulbapedia licence version | Site returns 403. |
| K25, TCG Collector | Site returns 403. Only a search summary supports the claim. |

---

## 2. What changes the shape of the project

### 2.1 The evolution rule makes the goal impossible as written

The rule is: "a Pokémon that evolves counts only from a card that says Stage 1/2 or *evolves from*." Nine species can never satisfy it:

> Jigglypuff, Hitmonlee, Chansey, Marill, Sudowoodo, Mantine, Hitmontop, Roselia, Chimecho

Each has a **baby** pre-evolution (Igglybuff, Tyrogue, Happiny…) added in a later game, and their cards are printed as Basic.

| Rule | Sets | Covered |
|---|---|---|
| Off | 45 | 1,025 |
| On, literal | 49 | 1,016 |
| **On, baby pre-evolutions ignored** | **45** | **1,025** |

**What dies:** the literal rule. **What replaces it:** a species counts as "evolved" only if its pre-evolution is not a baby (PokéAPI `is_baby`).

**And the rule barely matters.** With babies ignored, on and off give the *same 45 sets*; 10 species move to a different pack. It is worth having for honesty, not because it changes how many sets to buy. Stage quality is therefore not a reason to pick one source over another.

### 2.2 TCGdex alone is enough, if we compute dex numbers ourselves

V0's plan needed pokemontcg.io because new sets arrive in TCGdex without dex numbers. That source has no licence, is labelled legacy and needs a hand-made alias table for 51 sets.

It isn't needed. Matching the card's English name against the 1,025 species names gives:

| Test | Result |
|---|---|
| Delta Reign, checked against pokemontcg.io | **114 / 114** |
| All cards with one dex number, checked against TCGdex | **17,725 / 17,728** |
| The 3 mismatches | All are **TCGdex errors**: Chimchar 391 (is 390), Electrode 130 (is 101), Lapras 129 (is 131) |

The resulting set list is identical to the one built with pokemontcg.io's numbers.

**What dies:** pokemontcg.io as a runtime source. **What replaces it:** name matching when `dexId` is empty, and as a check when it isn't. pokemontcg.io stays useful as a one-off test fixture, outside the repo.

### 2.3 Newest-first does not give "the smallest set of packs"

The original brief expected newest-to-oldest greedy to give "the smallest most recent set of packs". It gives the most recent, not the smallest. Main sets only, subsets folded into their parent:

| Method | Sets for 1,025 |
|---|---|
| Newest-first (shipped) | **40** |
| Newest-first, then drop older sets made redundant | **29** |
| Biggest gain first, ignoring dates | 25 |

The middle row is a cheap second pass over the same answer: walk the 40 from oldest to newest and drop any set whose Pokémon all appear in the others. This is a product choice (Q6), not a bug.

---

## 3. Evidence behind the rest

### 3.1 Unknowns from V0, resolved

| # | Answer |
|---|---|
| U1 | Yes, 129 cards list several species (111 Tag Team, 16 LEGEND, 2 other). **Order is unreliable.** |
| U2 | 834 cards, see table above. |
| U3 | Varies widely. me05: 0 days. 30th: 4. me03: 7. me01: 32. me02.5: arrived day 35, **deleted the next day by an unrelated commit** (`dab05fbb`), restored day 211 (`d86b5107`). me06: not yet. |
| U4 | `suffix` misses 11 of 118 Tag Teams. Suffix, or a name with both "&" and "GX", catches them. For Mega, use the name regex **or** `stage === "MEGA"`; that covers all 218 matched Megas. It also excludes 6 Primal Kyogre/Groudon cards. |
| U5 | Yes, all 22 ids, names and dates match. |
| U6 | Dex agrees on 99.95%; TCGdex is right in 8 of 9 conflicts. Rarity strings agree on only 69%. Where TCGdex has a stage, 59 cards conflict. |
| U7 | Galleries, Shining Vault and Classic Collections are **separate sets** in both sources, with the parent's date. Radiant Collection and Paldean Fates shinies are inside the parent. |
| U8 | Yes: promos, McDonald's, POP, trainer kits and energy sets are all there. |
| U9 | Neither; use the compiled JSON. See §3.3. |
| U10 | No commitment either way. No longer matters given §2.2. |
| U11 | Only 5 of our 17 rarity keys match. **4,425 cards (25%) would lose their outline.** See §4.3. |
| U12 | 105 cards have two types; two of those are data errors (`Darkness, Darkness`). Which one colours the chip is a choice (Q10). |
| U13 | No answer found. See §5. |

### 3.2 Wonders, briefly

- **W1** Self-hosting TCGdex: no benefit for a periodic import.
- **W2** PokéAPI chains: needed for *species*, must not overwrite the *card's* stage.
- **W3** PokéWallet prices: feasible with visible credit; ask about re-serving prices first.
- **W4** Japanese: available (204 sets), not examined.

### 3.3 Ingest path

`server/compiler/index.ts:60` writes `generated/<lang>/{cards,sets}.json`, and the published image contains it. The proposal is to copy the files out of the image with `docker create` and `docker cp`, pinned by digest, so none of their code runs. **Not tried yet.** Fallback: GraphQL `cards(filters:…, pagination:…)`, confirmed working, but it can't be pinned to a version.

---

## 4. Additions V0 never mentioned

1. **Species table.** Replace `national-dex.csv` with PokéAPI's `pokemon_species.csv` (1,025 rows, `evolves_from_species_id`, `is_baby`). Fixes the wrong names, the missing species and the evolution links together. It holds identifiers such as `mr-mime`, so display names need another column or file.
2. **Value normalisation.** `Stage1` is not `Stage 1`, and `TAG TEAM-GX` is not `TAG TEAM`. Copied as they are, 107 Tag Team cards would count.
3. **Rarity colours.** Several misses are only letter case ("Illustration rare"). One is a real loss: the seed's `Rare Rainbow` (79 cards) and `Rare Secret` (41) both become `Secret Rare`, so **white and gold can't be told apart** from TCGdex rarity.
4. **Card numbers with letters.** `api.ts:29-36` picks the lowest number with `parseInt`. `TG01`, `SV001` and `SWSH001` give NaN, so whichever card comes first wins. Affects 1,474 cards.
5. **Today's live answer has holes.** 73 Pokémon cards in the Drive CSVs have a blank dex number. The public site shows 949 of 1,021 from 21 sets.
6. **Refresh has nowhere to run.** Data is baked into the image and read once at startup (`server/main.ts`); `compose.yml` has no volume.
7. **Refresh can go backwards** (the me02.5 wipe). It needs gates: hold back a set with more than 5% of dex numbers missing after name matching, never let coverage drop silently, fail on unknown stage or rarity values, and record the upstream commit.
8. **Set ids change.** `swsh9.5tg` became `swsh9tg` on 2026-08-03 (`0eb4c72`).
9. **Release dates are slightly wrong.** 20 of 177 differ between sources. TCGdex has Black Bolt/White Flare and Team Up a day early. 27 dates are shared by several sets, though reversing the tie order did not change which sets were picked.
10. **Memory.** A 2.8 MB trimmed dataset measured 102 MB on macOS, against the container's 128 MB limit. Parsing the raw 39 MB file took 296 MB, so trim before deploying.
11. **Attribution.** MIT and BSD both require keeping their notices. The app shows none today.

**Unstated assumption, not measured:** a Pokémon counts as obtainable from a set even if its only card there is a very rare one.

---

## 5. Dark areas

| Question | Searched | Why empty | What would settle it |
|---|---|---|---|
| Licence for card **images** | tcgdex.dev/assets, README, issues; Scrydex terms | TCGdex says nothing; Scrydex disclaims ownership | Ask TCGdex, or don't show images. Not needed today. |
| When Delta Reign gets dex numbers upstream | Commits and open PRs | No PR does it | Nothing; §2.2 removes the dependency |
| Home server's free memory and cron jobs | SSH | Tailscale is stopped on this Mac | Start Tailscale and rerun |
| Container's real memory use with the full dataset | Measured on macOS only | Not deployed | Run the image with the 128 MB limit |
| Stage accuracy for 554 cards absent from pokemontcg.io | Join by set and number | No second source | Hand-check; low impact per §2.1 |

---

## 6. Decisions for Ivan

| Q | Decision | Options and consequence | Recommendation |
|---|---|---|---|
| 1 | Promos and mini-sets | Include: 45 sets. Exclude: 43. Both reach 1,025. | **Exclude**: not sold as normal packs |
| 2 | Subsets | Separate: 45 picks. Folded into parent: 42. With Q1 excluded too: **40**. | **Fold**: they come out of the same packs |
| 3 | Cards with no stage data | Accept or reject: no change to the sets (45 either way) | **Reject** unless `evolveFrom` is set; simplest |
| 4 | How far back | Sword & Shield onward: 1,009 from 35 sets. Without a cutoff: 1,025 from 40, oldest Lost Thunder (2018). | **No cutoff** |
| 5 | Refresh | See §7 | Weekly pull request |
| 6 | Which answer to show | 40 strictly newest-first, or 29 after dropping redundant sets | **Offer both**; it fits the options menu |
| 7 | Baby pre-evolutions | Ignore: 1,025. Literal: 1,016 at most. | **Ignore** |

The 16 species lost with a Sword & Shield cutoff: Treecko, Grovyle, Sceptile, Wynaut, Happiny, Munchlax, Nihilego, Pheromosa, Xurkitree, Celesteela, Kartana, Guzzlord, Poipole, Naganadel, Stakataka, Blacephalon.

---

## 7. Tradeoffs

**Refresh: pull request or live fetch**

| | Buys | Costs |
|---|---|---|
| Scheduled job opens a PR with new JSON | History, review, easy undo, no credentials on the server | You merge and redeploy; a deploy rebuilds the web app |
| Server fetches to a volume | No manual step | No review or history; needs a volume, restart logic and rollback |

**Rainbow vs gold outline**

| | Buys | Costs |
|---|---|---|
| One "secret" colour | Simple, single source | Loses the white outline you asked for |
| Guess from other fields | Might keep both | Unproven; nobody has checked that a reliable signal exists |

**Not a real tradeoff:** TCGdex vs Scrydex. TCGdex is free and licensed, and its gaps are fillable.

---

## 8. Questions for the next dump

Ordered by how much each answer unblocks. Q1–Q5 are carried over from V0; Q6 onward are new.

- **Q7.** Ignore baby pre-evolutions, so Jigglypuff, Chansey and the rest count from Basic cards?
- **Q6.** Show the 40-set newest-first answer, the 29-set trimmed one, or both?
- **Q2.** Fold galleries and vaults into their parent set?
- **Q1.** Leave out promos, McDonald's, POP and trainer kits?
- **Q4.** Go back as far as needed (2018 in practice)?
- **Q8.** Is TCGdex plus PokéAPI alone acceptable, dropping pokemontcg.io?
- **Q9.** Rainbow and gold: merge into one colour, or look for a way to keep both?
- **Q10.** Two-type cards: colour by the first type, or split the chip?
- **Q11.** Primal Kyogre and Groudon: exclude them like Megas, or allow them?
- **Q5.** Weekly refresh as a pull request you approve?
- **Q3.** Reject evolved Pokémon whose card has neither stage nor "evolves from"?
- **Q12.** Should a Pokémon count for a set if its only card there is a secret or illustration rare?

---

## 9. Revised plan, if the recommendations hold

1. Import compiled JSON from a pinned TCGdex image; English, physical, main sets.
2. Species from PokéAPI, with evolution links and the baby flag.
3. Dex number from `dexId`, filled and checked by name.
4. Normalise stage, Tag Team, Mega and rarity; fix letter-prefixed card numbers.
5. Write one trimmed JSON into `server/data/`, with the upstream commit and licence notices.
6. Add the gates from §4.7, then the weekly refresh.

## 10. Ivan's Answers

### 8. Questions for the next dump

- **Q7.** Ignore baby pre-evolutions, so Jigglypuff, Chansey and the rest count from Basic cards?
Don't ignore baby preevolutions, the main goal is to be able to build a physical card pokedex with the cheapest cards
- **Q6.** Show the 40-set newest-first answer, the 29-set trimmed one, or both?
Newest first
- **Q2.** Fold galleries and vaults into their parent set?
yes
- **Q1.** Leave out promos, McDonald's, POP and trainer kits?
yes
- **Q4.** Go back as far as needed (2018 in practice)?
yes
- **Q8.** Is TCGdex plus PokéAPI alone acceptable, dropping pokemontcg.io?
yes
- **Q9.** Rainbow and gold: merge into one colour, or look for a way to keep both?
keep both, prices might vary between them
- **Q10.** Two-type cards: colour by the first type, or split the chip?
Split the chip
- **Q11.** Primal Kyogre and Groudon: exclude them like Megas, or allow them?
exclude like megas
- **Q5.** Weekly refresh as a pull request you approve?
do it monthly
- **Q3.** Reject evolved Pokémon whose card has neither stage nor "evolves from"?
yes
- **Q12.** Should a Pokémon count for a set if its only card there is a secret or illustration rare?
yes, ultimately, it should appear on other sets or none at all, showing the way to complete the pokedex in the cheapest way

### 5. Dark areas

| Question | Searched | Why empty | What would settle it | Ivans recommendation
|---|---|---|---|
| Licence for card **images** | tcgdex.dev/assets, README, issues; Scrydex terms | TCGdex says nothing; Scrydex disclaims ownership | Ask TCGdex, or don't show images. Not needed today. | Images can be modified, blurred or mosaiched if needed, lets ship with originals and hope for the best
| When Delta Reign gets dex numbers upstream | Commits and open PRs | No PR does it | Nothing; §2.2 removes the dependency | OK
| Home server's free memory and cron jobs | SSH | Tailscale is stopped on this Mac | Start Tailscale and rerun | Sorry, tailscale is up, try again
| Container's real memory use with the full dataset | Measured on macOS only | Not deployed | Run the image with the 128 MB limit | I think we have enough memory on the server, dont worry
| Stage accuracy for 554 cards absent from pokemontcg.io | Join by set and number | No second source | Hand-check; low impact per §2.1 | same as 2.2, OK

### 6. Decisions for Ivan

| Q | Decision | Options and consequence | Recommendation | Ivan's decision
|---|---|---|---|---|
| 1 | Promos and mini-sets | Include: 45 sets. Exclude: 43. Both reach 1,025. | **Exclude**: not sold as normal packs | Yes, exclude
| 2 | Subsets | Separate: 45 picks. Folded into parent: 42. With Q1 excluded too: **40**. | **Fold**: they come out of the same packs | Yes, Fold
| 3 | Cards with no stage data | Accept or reject: no change to the sets (45 either way) | **Reject** unless `evolveFrom` is set; simplest | Yes, reject, already answered above
| 4 | How far back | Sword & Shield onward: 1,009 from 35 sets. Without a cutoff: 1,025 from 40, oldest Lost Thunder (2018). | **No cutoff** | No cutoff, cut off can come later by reverse searching all pokemon until the last one is found on the older set
| 5 | Refresh | See §7 | Weekly pull request | Monthly
| 6 | Which answer to show | 40 strictly newest-first, or 29 after dropping redundant sets | **Offer both**; it fits the options menu | both
| 7 | Baby pre-evolutions | Ignore: 1,025. Literal: 1,016 at most. | **Ignore** | Don't ignore, the idea is to complete a pokedex

The 16 species lost with a Sword & Shield cutoff: Treecko, Grovyle, Sceptile, Wynaut, Happiny, Munchlax, Nihilego, Pheromosa, Xurkitree, Celesteela, Kartana, Guzzlord, Poipole, Naganadel, Stakataka, Blacephalon.

---

## 7. Tradeoffs

**Refresh: pull request or live fetch**

| | Buys | Costs |
|---|---|---|
| Scheduled job opens a PR with new JSON | History, review, easy undo, no credentials on the server | You merge and redeploy; a deploy rebuilds the web app |
| Server fetches to a volume | No manual step | No review or history; needs a volume, restart logic and rollback |

I would prefer scheduled job, I think

**Rainbow vs gold outline**

| | Buys | Costs |
|---|---|---|
| One "secret" colour | Simple, single source | Loses the white outline you asked for |
| Guess from other fields | Might keep both | Unproven; nobody has checked that a reliable signal exists |

**Not a real tradeoff:** TCGdex vs Scrydex. TCGdex is free and licensed, and its gaps are fillable.
If available use both, falling back into a single secret color is also ok, just do it for all relevant cards: either all have rainbow and gold or all have secret color