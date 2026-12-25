---
description: "In-game PoE2 tooltip styling for item/gem/augment detail pages — ItemFrame component + header art"
type: project
updated: 2026-12-24
---

# In-game item frame

Detail pages (`item-detail`, `gem-detail`, `augment-detail`) render as **in-game PoE2 tooltips**: a real ornamental header + flat near-black body.

**Art** (assets repo, `7da031f`): `textures/interface/2d/2dart/uiimages/ingame/4k/itemsheader<rarity>{left,middle,right}.webp` — a horizontal **3-slice** (ornate corner caps + a repeating middle tile carrying the name). Two heights: **double** (96×120, two text lines) and **single** (64×76, one line). Per rarity: normal=`white`/`doublenormal`, unique=`uniquesingleline`/`unique`, gem=`gem`/`doublegem`, currency=`currency`/`doublecurrency`. (magic/rare/foil/league-flavour variants exist but unused — no such items in catalog.) The `itemsbackground*` textures are NOT tooltip bodies (user confirmed) — body is flat CSS `bg-black/85`.

**Component** `features/items/item-frame.ts` (`app-item-frame`): presentational shell, content via `<ng-content>`. Inputs `rarity: 'basic'|'unique'|'gem'|'currency'`, `name`, `subtitle`. Header = grid `[auto_1fr_auto]`; caps keep native aspect-ratio (width follows bar height, double=60px/single=40px), middle `repeat-x`. `subtitle` present ⇒ two-line art variant. Name in `font-mod` (Fontin SmallCaps), colour per rarity (unique=`--color-unique`, gem=`--color-teal-300`, currency=`--color-amber-200`, basic=`--color-modrequirement`). URLs via `catalog.assetUrl` (appends `.webp`).

**Subtitle policy (matches screenshots):** unique→base type (2-line), basic item→class (2-line), gem→none (1-line, type+tags shown in body), currency→none (1-line). Verified in built HTML: unique 429, basic 2076, gem-single 755, currency-single 250, zero double gem/currency.

**Body styling:** centred sections split by `tt-sep` (new @utility in styles.css — a faded full-width divider). Labels `text-neutral-500`, values `text-modrequirement`; implicit/enchant/flask/currency-effect in `text-modenchanted`; explicit/unique mods in `text-modtext`; flavour italic `text-unique`. Tags + mod-pool link kept OUTSIDE the frame (not part of the in-game tooltip). Detail pages stay `@defer (hydrate never)` — frame renders statically, bg images load client-side from CSS.

Update 2026-12-11: `FrameRarity` now also has `magic` and `rare` (for the /reveals example items, ui `1768096`; foil still unused), plus a `FrameSymbol` (`vaal` / `desecrated`) drawn on both header caps (ui `961bf6d`). The detail bodies are no longer `hydrate never`: they are `@defer (hydrate on hover; hydrate on interaction)` seeded from TransferState, see [detail-body-hydration-seed](detail-body-hydration-seed.md).

Scope: detail pages only (item cards left as compact list tiles). Built green (3624 routes). See [uniques-feature](uniques-feature.md), [exiledata-ui-data-tiers](exiledata-ui-data-tiers.md).

**SHIPPED 2026-07-02** — commits: assets `b0e02ce`, extraction `e11dcfe`, ui `f6c4893`; deployed (assets first, then ui) to Cloudflare Pages. Dataset now 0.5.4. Per-unique art live (2DItems/.../Uniques/*.webp). Header tiles cropped of transparent padding → seamless (`background-repeat: round`). Frame title lines 19px/22px, bars 54/34px.

**Unified mod model + reload + 0.5.4 re-pin (2026-07-02):**
- `ItemMods` model (catalog.models.ts): `{ enchant?, implicit?, explicit?:{prefix?,suffix?,other?,random?}, corrupted? }` — a property of any item. Rendered by new `ItemModsView` (`app-item-mods`): groups in tooltip order (enchant→implicit→explicit→corrupted), each a centred `mod-line` block separated by a `tt-sep` rule; implicit/explicit in `text-modtext`, enchant/corrupted in `text-modenchanted`. Used on item-detail (unique tiers + base implicit) and item-card (unique tiers).
- copy-catalog `toItemMods()`: splits the crawled `fixed[]` into `implicit` (exact-text match against the base's own `implicitLines`, normalize strip leading "+") vs `explicit.other`; `random`→`explicit.random`. Prefix/suffix NOT populated for uniques (trade doesn't expose it; not shown in-game) — modeled for future rare items / base pools.
- Uniques now show the base stat block (copy-catalog copies base `weapon`/`requirements`/`armour` onto the unique entry). **Range hidden** everywhere; **reload** shown as "Reload Time: X.XXs".
- **Reload extraction:** `WeaponTypes.ReloadTime` (ms, crossbows only, 33 bases) — added to config.json WeaponTypes columns + mapped in resolve.ts (`reload: round2(ReloadTime/1000)`). Uniques inherit reload from base type.
- **Dataset re-pinned 0.5.3 → 0.5.4** (user: game install is 0.5.4, "use latest"). Ran full `extract:tables` (Steam) + `resolve` → data/{base-items,affixes,item-classes,unique-items}.json now 0.5.4 (provenance updated). WeaponTypes.BaseItemType is a ROW-INDEX ref, so versions can't be mixed — must re-extract wholesale. 0.5.3 archived in patches/0.5.3. Consider `npm run archive` to snapshot 0.5.4. CDN patch extraction (patch build in config) does NOT work here ("Failed to fetch _.index.bin").
- Card titles: base-item name (=base type) + unique base-type subtitle use `font-mod` smallcaps at text-[19px]/leading-[22px]. mod-line = 14.3px, centred, `text-wrap:balance`. `--color-modtext` rgb(136,136,255), `--color-modenchanted` rgb(180,180,255).

**Modified-stat colouring + negative-language inversion (2026-07-02, built+verified, not yet committed/deployed):**
- Negative "increased/more" mod lines are inverted to "reduced/less" at build time — `invertNegativeMagnitudes()` in copy-catalog.mjs, applied in `toItemMods` to all unique mod-line arrays. Only touches `-N% increased|reduced|more|less` (single or fully-negative range); leaves `% to …` / `-N to …` (resistances, `-1 to maximum …`) alone. affixes.json was already clean (game stat-descriptions); the negatives only came from the trade-crawled unique text.
- Unique weapons fold LOCAL mods into the base stat block: `parseWeaponMods(rawFixedLines, baseWeapon)` in copy-catalog emits a `weaponMods` overlay (pre-computed ranges) on the unique entry — `{physical{min,max}, fire/cold/lightning/chaos{min,max}, aps[lo,hi], crit[lo,hi]}`. Physical = (base+local flat)×(1+local increased%); elemental = flat added rows; aps/crit likewise. Parse runs on RAW lines (before inversion) so signed `-20% increased Attack Speed` reads as −20.
- Shared `features/items/weapon-stats.ts`: `StatRow{label,value,tone}`, `weaponStatRows(weapon, mods, labels)` (in-game order Physical→elemental→Crit→APS→Reload; `[x,x]`→single; modified damage = `(minLo–minHi) to (maxLo–maxHi)`), `DETAIL_/CARD_WEAPON_LABELS`, `TONE_CLASS`. Both item-detail + item-card call it. ~~Reload never folds~~ (it does since 2026-12-24, see below). tone→colour: modified=`text-modtext`, elements=`text-dmg-{fire,cold,lightning,chaos}` (new @theme tokens), default=modrequirement (detail) / sky-300 (card).
- Verified: Rampart Raptor → `weaponMods{physical{min:[11,13],max:[21,24]},aps:[2.08,2.24]}`, prerendered blue; crit/reload white. `30% reduced Reload Speed`. Zero `-N% increased/more` in public/data/items.

**Crit and reload mods fold in too (2026-12-24, reverses the rule above).** Checked against the trade listings we hold:
- **Reload = base / (1 + reload speed + attack speed)**, the two added together. 90 of 90 listings; every other formula fails.
  Rounding: cut to whole ms, then two decimals in single precision (`reloadTime` in `catalog-lib.mjs`, 126 of 126). Plain
  rounding misses 21 of them.
- **Crit = (base + flat) x (1 + increased)**, or the value of "This Weapon's Critical Hit Chance is N%". 1,526 of 1,526. The game
  prints two decimals ("100.00%").
- ⚠️ A global crit mod has nearly the same wording as the local one; two tests in `catalog-lib.test.mjs` guard it.
- Affects Double Vision, Gatecrasher, Penance, Rampart Raptor, The Last Lament, Nebuloch and Quecholli.
