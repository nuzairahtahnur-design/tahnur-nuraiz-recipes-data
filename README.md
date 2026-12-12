# Tahnur Nuraiz — clean data datasets

Clean, data-only export of the Tahnur Nuraiz recipe blog + Ranna Khela game
corpus, fetched **live** from https://tahnur-nuraiz.vercel.app on 2026-12-10.
No ZIP download, no GitHub source files, no old exports were used.

**Live sources used**

| Source | What it gave |
|---|---|
| `GET /api/menu` | 235-dish house menu (kept in the app bundle, not in this repo) |
| `GET /api/recipes` | 3 house recipes with videos (Kacchi, Rui, Ilish) |
| `GET /api/recipes-community?page=1..202&limit=100` | All **20,173** blog recipes, full records |
| `GET /api/settings` | Live shop rules (discount, delivery, loyalty) |
| `GET /api/fact-cards` | 11 Did-You-Know facts |
| `GET /ranna-khela` (live JS chunk) | All **25,974** game dishes + **2,238** ingredients + stoves/tools/forms/methods |

## Files

| File | Contents |
|---|---|
| `recipes-by-country/<country-slug>.json` (215 files: 214 country slugs; China is sharded as `china-1.json`/`china-2.json`) | Full unified records, one file per country (China is sharded, see below) |
| `recipes-index-1.json`, `-2.json`, `-3.json` | Lightweight index, sharded: one row per record (`id, slug, game_id, title_en, title_bn, country, country_slug, category, source, nutrition_estimated, has_nutrition`) — 29,240 rows total |
| `ingredients.json` | All 2,238 game ingredients with nutrition per 100g, taste, vitamins (tags only) |
| `drawers.json` | The 17 ingredient drawers |
| `manifest.json` | Exact machine-readable counts |
| `README.md` | This file |

## Verified counts (counted from the live fetches, not assumed)

| | Count |
|---|---|
| Blog recipes (`/api/recipes-community`, total 20,173) | **20,173** unique slugs, 0 duplicates |
| Blog recipes with nutrition | 20,171 (2 without: `morich-khola`, `icelandic-malt-og-appelsin`) |
| Game dishes (live chunk) | **25,974** unique ids, 212 countries |
| Game ingredients (live chunk) | **2,238** in 17 drawers |
| Overlap (blog slug == game dish id) | **16,907** |
| **Union total** | **29,240** (16,907 both + 3,266 blog-only + 9,067 game-only) |
| Records with nutrition | 29,238 of 29,240 |

## Nutrition

- Blog recipes keep their original website nutrition (`kcal, protein, carbs, fat`).
- Game-only dishes (9,067) have **derived** nutrition, summed from their
  core + optional ingredients' per-100g values × (`suggested_g` ?? `def`)
  grams, marked `nutrition_estimated: true` and shown as "(est.)" in the app.
- Iron / B12 exist only as ingredient tags (`vitamins: ["iron"]` etc.) —
  no mg/µg amounts were invented.
- No steps were invented for game-only dishes (their `steps_en` is empty).

## How the app uses this repo

The fresh Flutter app bundles `recipes-index.json`, `ingredients.json` and
the Bangladesh country file, and lazy-loads any other country file from:

```
https://raw.githubusercontent.com/nuzairahtahnur-design/tahnur-nuraiz-recipes-data/main/recipes-by-country/<country-slug>.json
```

## Sharding note (2026-12-10)
Two files exceed the ~5 MB per-file push limit of the GitHub connector, so
they are stored as shards and must be concatenated in order to recover the
original array:
- `recipes-index.json` → `recipes-index-1.json` + `recipes-index-2.json` + `recipes-index-3.json` (29,240 rows total)
- `recipes-by-country/china.json` → `recipes-by-country/china-1.json` + `recipes-by-country/china-2.json` (753 records total)
No records were dropped; shard row counts were verified against the manifest.

## Haram permanent removal (2026-12-12)

Owner decision: haram must not exist in the data at all, not merely
be hidden. Deleted from this repo copy (and from the app bundle):
36 dishes (e.g. sinigang/Pork Sinigang, pasta-carbonara, tonkatsu,
feijoada, coq-au-vin, fish-and-chips, mapo-tofu, lumpia), 24
ingredients (pork/ham/bacon/pancetta, unspecified sausages, lard,
unspecified gelatin/marshmallow, beer/wine/mirin), and house-menu
id 254 "Sausage" (species unspecified; menu lives in the app
bundle). Slice 3 (2026-12-12, same day) deleted the missed snail scope:
88 more dishes and 10 ingredients (snail/conch/whelk/cockle plus
abalone, periwinkle, limpet, top shell, and mopane worms).
Current counts: **29,116 dishes, 205 countries, 3,767
ingredients, 285 menu items (280 food incl. halal Chicken
Sausage + 5 disposables)**. The app's
`lib/haram_filter.dart` remains as a permanent import/live-fetch
guard with no toggle. Note: the app index shards additionally carry
`allergen_tags`; these repo index shards do not yet — regenerate
before any re-export into the app so the tags are not wiped.
