# Valigia

A mobile-first packing checklist. Single self-contained `index.html` (no build
step, no backend). Two independent lists live as tabs: **Travel** (seeded from
the Google packing sheet) and **Gym**.

Live: https://stefanoamato93-wq.github.io/valigia/

## What it does

- **Two tabs — Travel and Gym** in the sticky header. Each tab is its own
  independent checklist (own categories, items, packed state and completion %).
  The active tab is remembered between sessions.
- **Categorised checklist** of everything to pack, grouped into categories
  (Travel: Viaggio, Vestiti, Bagno, Tech, Accessori; Gym: In palestra, Per
  doccia, Vestiti, Addosso, Zaino). Items inside each category are always shown
  in alphabetical order (default sort).
- **Tap an item** (circle or label) to mark it packed / unpacked. Packed items
  get a check and are greyed out with a strike-through.
- **Progress** card at the top shows `X / Y in valigia`, a percentage and a
  progress bar (turns green at 100%).
- **Always-visible completion %** in the sticky header: a percentage pill plus a
  thin progress bar sit in the top bar, so the overall % stays in view while you
  scroll the list.
- **Metti tutto** marks every item packed. **Svuota** empties the suitcase
  (marks everything unpacked) to reset for the next trip. Both are undoable.
- **Mark a whole category** packed or empty: each category header has a round
  check toggle. If the category is not fully packed, tapping it packs the whole
  category; if it is already full, tapping empties it. Undoable. (Always visible,
  no need to enter edit mode.)
- **Mancano box:** when less than 10% of a tab's items are still unpacked
  (and at least one is), an orange "Mancano N" card appears at the top of the
  list with every missing item and its category. Tap one to pack it; the card
  disappears at 100%. Hidden in Sposta selection mode (`renderMissing`).
- **Da mettere** filter (next to the search box) hides packed items and
  fully-packed categories, so you only see what's left.
- **Search** finds any item fast, lets you toggle it packed, or create a brand
  new one (`+ Crea`) into a category you pick.
- **Add** items with the floating `+` (pick a category) or inline at the bottom
  of each category.
- **Edit mode** (gear, top right) reveals move (⇄), rename (✎) and delete (🗑)
  buttons on every item; on each category it shows reorder arrows (↑ / ↓),
  rename and delete, plus **+ Nuova categoria**.
- **Reorder categories:** in edit mode use the ↑ / ↓ arrows on a category header
  to move it up or down. The order is saved and persists. (Items are not manually
  orderable; they stay alphabetical.)
- **Move items between categories**, single or in bulk:
  - *Single:* in edit mode tap the ⇄ button on an item and pick the destination
    category.
  - *Bulk:* tap **Sposta** in the list header to enter selection mode. Tap any
    items (across categories) to select them, or use **Tutti** in a category
    header to grab the whole category. The bottom bar shows the count and
    **Sposta in…** opens the destination picker; **Fine** exits. Moving one or
    many lands them in the chosen category.
- **Expand / collapse** all categories from the list header. Each expanded
  category also has a **▲ Chiudi categoria** button at its bottom (below the add
  row): tap it when you reach the end of a long category to collapse it and jump
  its header up under the sticky bar (`collapseFromBottom`).
- **Che viaggio? (trip tags, Travel tab only, Dec 2026).** A card at the top
  picks the trip: **Weekend / Viaggio lungo**, **Estate / Inverno**, the
  transport chips **Volo, Treno, Auto** (`MEZZO_TAGS`, multi-select, stored in
  `trip.mezzo`; e.g. Contenitori <100ml and Download content = Volo only) and the
  activity chips **Mare, Trekking, Neve, Estero, Lavoro**. `TAG_UPDATES_V2` holds
  the one-time tag fixes of 20 Dec 2026 (applied once, flag `allData.tagsV2`). The list then shows
  only what that trip needs:
  - an item with **no tags** is always shown (base items: documents, phone,
    toothbrush...);
  - an item **with tags** shows only if at least one of its tags is active
    (OR rule). `Lungo` is active on Viaggio lungo, `Estate`/`Inverno` follow the
    season, the others follow the chips. Examples: Passaporto = Estero;
    Costumi = Mare; Crema solare = Mare, Estate, Neve, Trekking; PC = Lavoro.
  - **Season is preselected by month** (May-Sep = Estate, otherwise Inverno,
    labelled `auto`). Tapping the other season keeps that choice for 3 weeks,
    then it goes back to auto (`SEASON_KEEP_MS`).
  - **Lista completa** turns the filter off and shows everything.
  - The card tells how many items are hidden for this trip. A small **Vedi**
    button opens the hidden items as one small grey comma list (A-Z);
    **Chiudi** hides it again (`showHidden`, not saved).
  - Progress %, Mancano box, category counts, category toggle and **Metti tutto**
    count only the items shown. **Svuota** empties everything.
  - Categories with nothing for this trip are hidden (shown again in edit mode).
  - **Search** finds hidden items too, marked "non in questo viaggio".
  - **Edit tags:** in edit mode each Travel item shows its tags in grey (or
    "sempre") and a tag button that opens a chip picker. New items start with no
    tags (always shown).
- **Undo toast** on every destructive or bulk action (delete item, delete
  category, Metti tutto, Svuota, move single/bulk, mark category packed/empty).

The five requested actions map as: **add** (+ FAB / inline / search Crea),
**remove** (edit mode 🗑 or search 🗑), **modify** (edit mode ✎ rename),
**mark all as complete** (Metti tutto), **empty** (Svuota). Plus **move** items
between categories (edit-mode ⇄ for one, **Sposta** selection mode for bulk).

## Data model

Keyed objects with stable IDs (so single fields can be rewritten without
clobbering the whole list). The top level holds one list per tab:

```
allData = {
  active: "travel" | "gym",
  lists: {
    travel: { cats: { <catId>: { name, order, collapsed,
                                 items: { <itemId>: { name, order, packed } } } } },
    gym:    { cats: { ... same shape ... } }
  }
}
```

`state` always points at `allData.lists[activeId]`, so every operation below
works on `state.cats` exactly as in the single-list version. Switching tabs
re-points `state` and re-renders. Tabs are a fixed set (`TAB_DEFS`): Travel and
Gym.

- `tags` (array of `TAGS` ids: `lungo, estate, inverno, mare, trekking, neve,
  estero, lavoro`) per Travel item. On first load after the tag release,
  `seedTags()` fills every item that has no `tags` field from `DEFAULT_TAGS`
  (by lower-case name) once and sets `allData.tagsSeeded`. Renamed items keep
  their tags. The trip lives in `allData.trip = { on, long, acts: [..],
  season: null|"estate"|"inverno", seasonAt }`. Visibility is `isVisible(item)`;
  lists use `visItems(cat)`.
- `packed` (boolean) is the only per-item packing state. Default seed is everything
  `packed: false`.
- Item display order is **always alphabetical** (`itemList` sorts by `name`,
  Italian locale, case-insensitive, `numeric` on so "2a chiave" sorts naturally).
  The per-item `order` field is still stored but no longer drives item display.
- Category display order follows the category `order` field, which the user
  controls with the ↑ / ↓ arrows in edit mode. `moveCatOrder(cid, dir)` swaps a
  category with its neighbour and reassigns sequential `order` values (0..n-1).
- `markCategory(cid, val)` sets every item in one category to `packed = val`
  (used by the per-category round toggle) and registers one undo. `renderProgress`
  updates both the top progress card and the sticky-header pill/bar (`#hPct`,
  `#hBar`) from `totals()`.
- Moving an item keeps its stable `<itemId>` and `packed` state; it just
  relocates the entry from the source category's `items` to the destination's
  (with a fresh `order` at the end). `moveItems(targets, destCid)` handles one or
  many and registers a single undo that restores each item's original category
  and order.
- Persisted to `localStorage` under key `valigia_v2` (the whole `allData`). The
  "Da mettere" filter state is stored separately under `valigia_filter_v1` and is
  shared across tabs.
- **Migration:** on first run with no `valigia_v2`, the app reads the old
  single-list key `valigia_v1` and makes it the **Travel** tab (so existing data
  carries over untouched), then adds a fresh **Gym** tab. If there is no old data
  either, Travel seeds from `DEFAULT` and Gym from `DEFAULT_GYM`. `valigia_v1` is
  left in place, not deleted.

## Storage / sync (phone + PC, since 20 Dec 2026)

- **Local copy first:** the whole `allData` is kept in `localStorage`
  (`valigia_v2`), so the app opens at once and works offline.
- **Shared copy:** Firebase RTDB project `groceries-d6616`, node
  `taskApp/valigia` (open node like the tasks app and Patagonia; top-level
  nodes are denied by the rules). No sign-in. Firebase loads in the background
  (dynamic import, `startSync()`).
- **Document:** `{ lists, trip, tagsSeeded, tagsV2, lastEdit, by }`. The open
  tab (`active`) and the "Da mettere" filter stay per device.
- **Rule (`onRemote`):** on every snapshot, the copy with the newer `lastEdit`
  wins. Local newer → upload (`pushNow`); remote newer → replace local
  (`applyRemote`); equal → nothing (own echo). Every edit goes through
  `saveLocal()`, which stamps `lastEdit = Date.now()` and uploads after 400 ms;
  `saveLocal(false)` saves without counting as an edit (tab switch, applied
  remote data).
- **First sync:** old data with no `lastEdit` counts **0** if it is still the
  untouched default list (`isPristine`), else **1**. So the device with real
  edits (Stefano's phone) wins over a fresh/default one (the PC), whichever
  connects first.
- RTDB drops empty arrays, so an item that comes back with no `tags` field is
  read as `tags: []` (always shown).
- **Sync dot** left of the % in the header: green = synced, yellow = saving,
  red = error, faint = offline (local copy only).
- Last write wins on the whole document; fine for one person on two devices.

## Install icon (pin / add to home screen)

The app ships a full icon set so it shows a proper suitcase icon when pinned or
installed from Chrome, and when added to the iOS home screen:

- `favicon.svg` - vector tab/pin icon (source of truth for the artwork: brand
  square `#0f6e8c` + white suitcase glyph).
- `icon-192.png`, `icon-512.png` - PNG icons referenced by the web app manifest
  (declared `any` and `maskable`; the full-bleed brand background is
  maskable-safe).
- `icon-180.png` - `apple-touch-icon` for iOS home screen.
- `manifest.webmanifest` - PWA manifest (name, `standalone` display,
  `theme_color`/`background_color` `#0f6e8c`, icon list).

The PNGs are rendered from `favicon.svg` at each size. To regenerate after
changing the artwork: open the SVG in a browser (or a temp HTML page that
scales it to the viewport), set the viewport to 512/192/180 and screenshot each,
or use any SVG-to-PNG tool. Keep the glyph inside the centre ~80% so the
maskable crop never clips it.

## Common edits

- **Change the default lists:** edit `DEFAULT` (Travel) or `DEFAULT_GYM` (Gym) at
  the top of the `<script>` in `index.html`. Defaults only apply on a fresh
  browser (existing saved state is not overwritten); clear `localStorage` keys
  `valigia_v2` (and `valigia_v1`) to re-seed.
- **Add another tab:** add an entry to `TAB_DEFS` (`{ id, label }`), add a
  matching default object, and seed/normalise it in `loadAll` / `normalizeAll`
  the same way `gym` is handled.
- **Add a trip tag:** add it to `TAGS`; if it is a chip on the card, also to
  `ACT_TAGS`, `ACT_IC` and an `IC` icon. Default tags for seed items: `DEFAULT_TAGS`.
- **Icons:** simple line SVGs in the `IC` map (no emoji), placed with
  `data-ic="<name>"` in HTML (`hydrateIcons()`) or `IC.<name>` in JS.
- **Rename categories / add categories:** do it in the app (edit mode), or edit
  the relevant `DEFAULT*` object.
- **Colours:** `--brand` / `--brand-dark` CSS vars for the theme; per-category
  accent colours come from `categoryPalette`.
- **Change the storage key:** `KEY` / `OLD_KEY` / `FILTER_KEY` constants.
- **Undo toast timing / position:** auto-dismiss is `1500` ms in `showUndo`; the
  on-screen position is the `bottom` of the `.toast` CSS rule (currently near the
  bottom of the screen, `16px` + safe-area).

## Deploy

Push to `main`; GitHub Pages serves the root. See the workspace `my-apps`
steering for the push + Pages routine.
