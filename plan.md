# Hematograph Enhancement Plan

Pulled commit: `7870fe4` ("Polish Hematograph app UI and playback flow")

## Findings from the pulled commit

The latest commit simplified `app/app.blood`, but it also removed several working behaviors:

- Playback is disconnected: `Msg.PlaySource` only sets a notice; it never calls the engine or mpv.
- Posters never appear: poster jobs and upload handling are gone, so every card shows an empty placeholder.
- Library is missing: the Library button shows the Discover page; Save is a no-op; continue-watching/history are not rendered.
- Series flow is removed: metadata/detail loading, season tabs, episodes, and per-episode sources are gone.
- System theme is ignored: `Look.System` resolves to dark in `draw`, and the window is hardcoded to `.Dark`.
- UI freezes during network calls: catalog, search, and Torrentio source requests run synchronously on the UI thread.
- Dead polling: a 90ms `Poll` timer runs continuously while `Msg.Poll` does nothing.
- Layout issues: fixed 5-column rows overflow at the 820px minimum window width, and fixed 320px card heights can clip wrapped titles/metadata.

## P0 — Restore core functionality

1. **Working playback**
   - Connect `PlaySource` to the BloodTorrent engine and mpv.
   - Handle direct URLs and torrents (`Engine.add`, wait for the playable file, stream through `127.0.0.1:7878`).
   - Show `Preparing... / Buffering... / Playing... / Failed` states instead of only a text notice.
   - Record progress/history and support resume positions from `core/library`.
   - For series, support next-episode/autoplay hooks.
   - Keep external mpv as the reliable first step; wiring the existing `hematograph.player` libmpv renderer into the window can be a later enhancement.

2. **Posters**
   - Fetch and decode posters off the UI thread, with a concurrency limit and memory reuse.
   - Upload once, round with the poster style, and show a skeleton/placeholder while loading.
   - Reuse the same cached poster for Home, Search, Library, and Continue Watching.

3. **Library and history**
   - Restore Continue Watching, Saved Titles, and History views.
   - Wire Save/Unsave on title/source pages and Clear History in Settings.
   - Persist through the existing `load_library`/`save_library` helpers.

4. **Series and title detail**
   - Load Cinemeta metadata for movies and series.
   - Restore season tabs, episode list, per-episode Torrentio sources, and back navigation.
   - Preserve the previous screen when going back from a title opened via Search.

5. **System theme**
   - Restore `system_theme()` via `gsettings get org.gnome.desktop.interface color-scheme` with `gtk-theme` fallback.
   - Pass the effective theme to `WindowSpec` and the palette.
   - Let Settings show and cycle `System -> Night -> Paper`, and refresh when the desktop theme changes.

6. **Async network loading**
   - Revive the existing `Job`/`Event` worker scaffolding for catalog, search, sources, metadata, and posters.
   - Add generation tokens so stale search/source results are discarded.
   - Replace the 90ms no-op timer with polling only while work is pending.
   - Add real loading, empty, and error/retry states instead of stale notices.

## P1 — Cleaner UI

- Define clear design tokens: background, surface, raised, border, hover, text, muted, accent, success/danger. Use neutral surfaces with one restrained accent and accessible contrast in both themes.
- **Typography**: system sans for navigation, buttons, headings, inputs, movie titles, and settings; JetBrains Mono only for compact metadata/status labels. Register the mono font explicitly once at startup and use consistent size/weight helpers.
- **Chrome**: remove permanent clutter like `MENU`, `WORKING...`, and `READY`; use a compact sidebar with a clear active pill and a single unified top bar/search area.
- **Cards/grid**: poster-first cards with consistent 2:3 artwork, rounded corners, uniform card height, clean title wrapping, single-line metadata (`year · rating · genre`), hover/focus states, and responsive column counts so the layout works at both 820px and wide windows without overflow or dead space.
- **Pages**:
  - Home: simple `Discover` heading, optional Continue Watching strip, skeleton cards, no hardcoded "Good evening."
  - Search: query/result context, clearable field, loading state, and useful empty/error messages.
  - Library: clean sections for Continue Watching, Saved, and History.
  - Sources/detail: title header with poster, metadata, synopsis, Save, and readable source rows with quality/size/seeds badges, best-print highlight, and a clear Play button.
  - Settings: grouped Appearance / Playback / Data rows with label, description, current value, and compact controls. Make quality cycling actually cycle values and show the current theme.
- Replace shouty all-caps controls with concise labels where appropriate; add keyboard support (`Enter` to search, `Esc` back) and visible focus styles.

## P2 — Optimization and structure

- Cache the home catalog with a TTL and fall back to cached content when offline.
- Debounce search input and cancel obsolete requests.
- Batch/lazy-load poster fetches so only visible titles are fetched first.
- Use real sleeps/timeouts instead of busy-wait loops while waiting for torrent metadata.
- Remove unnecessary full-UI rebuilds and idle timer wakeups.
- Split the growing app file into logical modules (`theme`, `state`, `update`, `pages`) after the restoration work so future changes stay maintainable.

## Verification

- `blood check` on all packages and a production build.
- Headless renders in dark/light themes at minimum and wide window sizes.
- Verify poster rounding, grid overflow, long-title wrapping, page transitions, and empty/error states.
- Verify search, library persistence, series episode flow, engine health, and real playback using open/public-domain media only.