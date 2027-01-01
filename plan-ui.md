# Hematograph UI Redesign Plan — "Projection Room"

A new interface for Hematograph that feels like a curated late-night cinema and
opens almost instantly. This plan replaces the current look page by page, on top
of the existing working playback, library, search, and series flows.

> Status note: the working tree currently has uncommitted WIP in `app/app.blood`,
> `core/library.blood`, `core/settings.blood`, and `engine/client.blood`, and
> `blood check app` fails with 7 errors (non-exhaustive `Event` match in
> `apply_event`, unhandled `Engine.add_mode` failures). Phase 0 fixes or parks
> that before any UI work starts.

## Goals

- **Cool:** cinematic, poster-first, warm and restrained. Strong hero artwork,
  confident typography, clean surfaces, purposeful motion. Not a wall of boxes.
- **Fast:** first frame immediately from cache, no network or process spawn on
  the UI thread, visible posters first, fewer draw nodes, no idle wakeups.
- **Complete:** every existing flow (Home, Search, Library, Series/Episode,
  Sources, Playback, Download, Settings, System theme) keeps working.
- **Maintainable:** split the 2,000-line `app/app.blood` into focused modules
  while redesigning, so the next change is not another monolith edit.

## What is slow or weak today (grounded in the code)

| Area | Current state | Effect |
|---|---|---|
| Startup | `system_colors()` may spawn `gsettings` synchronously before the window opens; 6 poster threads + meta + play threads spawn before first frame; fonts are registered inside the loop after the first draw | Slower cold start, first frame can use fallback font |
| Posters | Cache stores original compressed bytes; every launch re-decodes and Lanczos-resamples to 220px; `ensure_posters` queues the whole catalog/results list at once | Wasted CPU on every start, all posters compete with visible ones |
| Rendering | `draw` builds every card of every row (no cap, no virtualization); `search_page` clones and filters the full result list every frame; `animate: true` is on many grid styles | Node count and per-frame work grow with catalog size |
| Network | Catalog is refreshed every launch; search has debounce and generation tokens but no result cache and clears results while loading; no request cancellation | Visible loading churn on repeat searches |
| Theme | `ThemeTick` wakes every 1.2 s while on System theme | Constant idle timer wakeups |
| Visuals | Everything is JetBrains Mono, including titles and body text; flat surfaces, no hero artwork, flat skeleton blocks; sidebar always takes 204px unless manually hidden | Feels like a terminal skin rather than a media app; dead space at small widths |

## Design direction

### Mood

A projection room: deep charcoal / warm paper surfaces, one warm amber accent
taken from the Omarchy palette, poster art as the color source, generous spacing,
and quiet chrome. Text is mostly system sans; mono is reserved for metadata and
status chips.

### Design tokens

Single token source in `app/theme.blood`:

- **Surfaces:** `bg`, `surface`, `raised`, `hover`, `overlay`; 1px `border` and
  `border_strong`.
- **Ink:** `text`, `muted`, `faint`, `on_accent`.
- **Accent:** from Omarchy system palette when available, otherwise the current
  amber `#E7B24A` (Night) / `#B4532A` (Paper); plus `accent_soft` for tinted
  fills and focus rings.
- **Semantic:** `success`, `warning`, `danger`, `progress_track`.
- **Radii:** 6 / 10 / 14 / 20 (chips, buttons/fields, cards, hero panels).
- **Spacing:** 4-based scale (4, 8, 12, 16, 20, 24, 32, 40).
- **Type scale (system sans):** display 34/40 bold, title 24/30 semibold,
  heading 16/22 semibold, body 13/19, small 12/16. Mono 10.5/14 for metadata
  badges only.
- **Elevation:** no drop shadows on grid cards; one soft shadow only on hero
  panels and overlays (shadows are GPU work in the `ui` layer).

All text colors must pass 4.5:1 on their surface in both Night and Paper.

### Typography

- Register a system sans (first available via Fontconfig: Inter, Cantarell,
  Noto Sans, DejaVu Sans) for UI text, and JetBrains Mono for metadata/status.
- Register all faces once before the first frame.
- Keep sentence case for buttons and headings; use small uppercase mono only for
  eyebrow labels and badges.

### Shell and navigation

- Compact left sidebar (216px expanded, 64px icon rail collapsed) with brand
  mark, Home / Library / Settings, and a bottom theme/status dot.
- Collapse state persists in `settings.sidebar_hidden`; toggle via button and
  keyboard shortcut. Content width is computed from the real viewport minus
  actual sidebar width, so grids never overflow at 820px.
- Top bar is one row: back button (on detail), page title or search field, and
  contextual actions. No permanent `MENU`, `WORKING...`, `READY` text.
- Responsive columns: 2 at 820px, 3–4 at 1180px, 5–6 on wide windows, computed
  from measured content width.

### Components

- **Poster card:** 2:3 rounded artwork, skeleton while loading, fade-in on load,
  hover lift `scale: 1.02` + accent ring + subtle border; title 2 lines, single
  meta line (`year · rating · genre`). Hover reveals a small Play/Save action
  strip over the poster (keyboard reachable).
- **Continue card:** same card with a bottom progress bar on the artwork and a
  resume label; remove action in a small hover/focus button.
- **Hero billboard:** backdrop image with a 2-stop gradient scrim (poster
  fallback until backdrop arrives), title, meta, 2-line synopsis, primary Play
  and secondary Details/Save buttons. Uses `Style.gradient`; no blur (frost is
  macOS-only).
- **Buttons/chips/fields:** pill-ish 10px radius, clear hover/pressed/focus
  states, visible focus ring on every interactive node.
- **Skeletons:** softly pulsing or static raised blocks matching final card
  dimensions; no layout shift when content arrives.
- **Badges:** quality (`4K`, `1080p`, `720p`), seeds, size, `BEST`; mono 10.5.
- **Toasts:** single bottom-right toast with auto-dismiss; replaces the wide
  banner notice except for persistent errors (with Retry).

### Pages

1. **Home — Discover**
   - Hero billboard from the first catalog title (backdrop loaded lazily and
     cached; poster + gradient fallback shows instantly).
   - Continue Watching horizontal rail (max 8, scrollable) with progress.
   - "Trending this week" responsive grid, capped at 24–30 titles with a
     "Show more" button, not the entire catalog.
   - Recommended rail when recommendations are available.
   - Skeleton hero + skeleton cards while the first catalog loads; cached home
     renders immediately.
2. **Search**
   - Focused search field in the top bar; `/` or Ctrl+K focuses it, Esc clears or
     goes back.
   - Filter chips (All / Films / Series) with counts; result grid with poster
     fade-in.
   - Keeps previous results visible while a new query loads (subtle top progress
     indicator instead of replacing the grid with skeletons).
   - Recent searches (last 6) stored locally; clearable.
   - Empty, no-results, and offline/error states with Retry.
3. **Title & Sources**
   - Backdrop header with gradient scrim, poster, title, meta, synopsis, cast /
     director lines, Save button, and a primary "Play best" button.
   - Series: season tabs (segmented chips) and episode list with still/overview;
     selected episode highlighted; selecting an episode loads its sources.
   - Sources: ranked rows with quality/size/seeds badges, best-print highlight,
     clear Play and Download buttons, "searching" skeleton rows, and an empty /
     retry state.
4. **Library**
   - Sections: Continue Watching, Saved Titles, History; counts in headers.
   - Remove from Continue Watching, clear history, clear saved (with confirm for
     destructive actions).
   - Empty states with a direct action back to Discover.
5. **Settings**
   - Grouped cards: Appearance, Playback, Data.
   - Real controls: theme segmented control (System / Night / Paper), quality
     chips, toggles for subtitles / autoplay / notifications / skip intros /
     sidebar, player selector, spoken language, volume, disc budget, reset.
   - Each row shows label, one-line description, and current value.

### Motion and interaction

- One motion vocabulary: 140–180 ms ease for hover/press, 220 ms fade+6px slide
  for page change, 200 ms fade for poster arrival, skeleton shimmer optional and
  disabled when idle.
- Do not enable `animate: true` on every grid card; use paint-only hover color
  changes and scale only on the hovered card. Respect reduced motion.
- Keyboard: Tab focus visible everywhere, Enter activates, Esc goes back, `/` or
  Ctrl+K search, `[` toggles sidebar.
- Accessibility labels on icon buttons and images; heading roles on page titles.

## Performance plan

### Budgets

| Metric | Target |
|---|---|
| Warm start to first frame | ≤ 150 ms (cached home/library/settings, no network/process on UI thread) |
| Cold start to first frame | ≤ 300 ms (skeletons visible) |
| Above-the-fold posters (warm cache) | ≤ 400 ms after first frame |
| Interaction frame | ≤ 16 ms; no full-tree invalidation on hover |
| Idle wakeups | none except a ≥ 5 s theme file check and active animations |
| Draw nodes on Home | ≤ 40% of current (cap + virtualization) |

### Changes

1. **Startup path**
   - Read Omarchy colors file (cheap) before opening the window; if it is
     missing, use the default palette and resolve `gsettings` on a background
     job that posts `Event.SysColors` when done. Never run `gsettings` on the UI
     thread.
   - Register fonts before entering the main loop (use the window handle once
     up front).
   - Spawn 1 metadata worker and 2 poster/decode workers at startup; spawn the
     playback worker lazily on first play. Keeps thread and memory overhead low.
   - Load settings, library, home cache, and poster index synchronously (small
     files); start catalog refresh in the background with a TTL and keep the
     cached list visible (stale-while-revalidate).

2. **Poster pipeline**
   - Cache **decoded, resized** pixels on disk keyed by `title.id + variant`
     (e.g. card 2:3 at 240×360 and hero at 480×720 for HiDPI), with a version
     prefix so old entries are ignored. Raw RGBA read needs no decode/resample.
   - Memory LRU of uploaded images; dedupe in-flight requests; priority queue:
     hero → continue-watching → first visible rows → rest.
   - `ensure_posters` queues only the first visible window (hero + 2 rows +
     continue); more are queued in chunks as the user scrolls or clicks "Show
     more".
   - Batch image uploads per frame and upload only what is visible; avoid one
     `invalidate_all()` per poster event.
   - Failed posters get a neutral fallback (initial letter / gradient tile) and
     are not retried endlessly.

3. **Rendering**
   - Precompute filtered lists in state on events (`search` results, home rows)
     instead of cloning/filtering every frame in `draw`.
   - Cap Home/Search grids; paginate "Show more" (24 at a time). Use `v.list`
     virtual rows only if profiling shows a need after capping.
   - Keep large containers static across hover; only the hovered card's style
     changes (paint-only path). Avoid layout springs in grids.
   - Cache `Palette`/`Skin` tokens per frame; construct styles once, not per card.
   - Replace the 1.2 s `ThemeTick` with a 5 s file check or file watcher.
   - Add an optional `HEMATOGRAPH_TRACE=1` timing log (start, first frame, fonts,
     poster batch, catalog) for measuring budgets.

4. **Network**
   - Search: 280 ms debounce, cache last N queries in memory, keep previous
     results while loading, drop stale responses via existing generation tokens.
   - Detail and sources: cache per title/episode for the session; prefetch
     detail only for the hero/selected title.
   - Home catalog: TTL (e.g. 6 h) + refresh in background; offline falls back to
     cache with a quiet "offline" chip.

## Code structure

Split while redesigning, keeping the package entry `hematograph.run`:

- `app/theme.blood` — palette, system colors, tokens, font setup, base styles.
- `app/model.blood` — `State`, `Msg`, `Job`, `Event`, `Poster`, `PlayReq`.
- `app/data.blood` — workers, caches, catalog/search/detail/sources calls,
  playback/download, poster pipeline.
- `app/components.blood` — buttons, chips, fields, cards, rails, skeletons,
  badges, hero, toast.
- `app/pages/home.blood`, `search.blood`, `library.blood`, `detail.blood`,
  `settings.blood`.
- `app/app.blood` — shell, routing, `draw`, `on`, run loop, worker lifecycle.

`core/` stays the source of truth for `Title`, `Detail`, `Source`, `Settings`,
`Library`; add only small helpers needed by the new UI (e.g. recent searches,
cache metadata).

## Phases

### Phase 0 — Stabilize baseline (must come first)
- Fix the 7 `blood check app` errors in the WIP (exhaustive `Event` match,
  `Engine.add_mode` failure handling), or stash the WIP and land it separately.
- Confirm `blood check` passes for all workspace members and `./scripts/linux`
  builds.
- Capture baseline headless renders at 820×560, 1180×760, 1600×1000 in Night and
  Paper for comparison.
- Add timing trace + record current start/first-frame/poster timings.

**Exit:** clean build, baseline screenshots, baseline numbers.

### Phase 1 — Foundation: modules, tokens, shell
- Split `app/app.blood` into the module layout above with no behavior change;
  verify build and headless renders match.
- Implement `theme.blood` tokens, system palette + system-sans/mono font setup
  before first frame.
- Build the new shell: collapsible sidebar, single top bar, responsive content
  width, page container, toast.
- Rebuild shared primitives: buttons, chips, fields, cards, skeletons, badges,
  empty/error states, focus rings.

**Exit:** shell and primitives render in both themes at all three sizes; no
layout overflow; node count on Home recorded.

### Phase 2 — Fast data path
- Poster cache v2 (decoded/resized on disk), visible-first priority queue,
  batched uploads, LRU, fallback tiles.
- Startup reorder: fonts before first frame, background `gsettings`, lazy play
  worker, 2 poster workers, stale-while-revalidate home.
- Search cache + keep-previous-results; precompute filtered lists; cap grids;
  remove per-card animation flags; 5 s theme check.
- Instrument and tune to budgets.

**Exit:** warm start ≤ 150 ms to first frame, cold ≤ 300 ms; above-fold posters
≤ 400 ms warm; idle has no 16 ms pump and no 1.2 s wakeup.

### Phase 3 — Pages
- **Home:** hero billboard + Continue Watching rail + capped Trending grid +
  Recommendations + skeletons.
- **Search:** top-bar search, filters, recent searches, loading/empty/error.
- **Detail & Sources:** backdrop header, series season/episode picker, source
  rows with badges/actions.
- **Library:** sections, remove/clear actions, empty states.
- **Settings:** grouped cards with real segmented/chip/toggle controls for every
  existing setting.

**Exit:** all flows work (search → title → episode → source → play/download,
save/unsave, continue/history, theme cycle, sidebar collapse, keyboard).

### Phase 4 — Motion, polish, audit
- Page fade/slide, poster fade-in, hover lift/focus ring, toast enter/exit;
  reduced-motion handling.
- Contrast audit Night/Paper/System at 820px and wide.
- Long-title wrapping, missing-poster fallback, offline/error states.
- Optional stretch (only after core passes): "Play best" direct action on cards,
  genre rails, recently added, actor/director search chips.

**Exit:** screenshots reviewed; no clipped text or overflow; accessibility
labels/focus complete.

## Verification

- `blood check` on all packages and `./scripts/linux` production build.
- Headless renders (`--headless-render`) at 820×560, 1180×760, 1600×1000 in
  Night and Paper; compare against baseline.
- Measure with `HEMATOGRAPH_TRACE=1`: start, fonts, first frame, first poster
  batch, catalog completion; repeat warm vs cold cache.
- Manual flows: search, filter, open movie/series, select season/episode, rank
  sources, play, download, save/unsave, continue-watching remove, clear history,
  theme cycle, sidebar toggle, keyboard shortcuts.
- Confirm idle CPU/wakeups (no 16 ms pump when `pending == 0`; theme check not
  every 1.2 s) and no `invalidate_all` storm during poster loading.
- Use only open/public-domain media for playback checks.

## Risks and constraints

- `ui` has no backdrop blur on Linux (frost is macOS-only); use gradient scrims
  and tinted surfaces instead.
- Gradients are 2-stop; build scrims as two layered rects if a 3-stop look is
  needed.
- Shadows are per-node GPU work; keep them to hero/overlay only.
- `v.list` rebuilds the frame on resize; prefer capping/pagination unless
  profiling proves otherwise.
- The WIP tree is currently broken; do not mix UI work with unfinished
  feature work until Phase 0 is done.
- Keep external mpv playback as-is; in-window libmpv rendering is out of scope
  for this redesign.
