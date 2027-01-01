# Hematograph — Feature & Usability Plan (Phase 2)

Grounded in the current tree at `061ed93` plus the uncommitted WIP changes in
`app/app.blood`, `core/library.blood`, `core/settings.blood`, and
`engine/client.blood` (300 added lines covering downloads, player choice,
notifications, sidebar, and recommendations).

## Where things stand

- **Working baseline:** Cinemeta catalog/search/meta, Torrentio sources,
  BloodTorrent playback via external player, poster fetch/decode/cache,
  library persistence, series season/episode flow, themes, downloads of direct
  torrents, and recommendation scaffolding is mostly present in the WIP.
- **Build is currently red.** `blood check app` fails with:
  - `non_exhaustive_match` in `hematograph.on` (13 new `Msg` variants have no
    arm: `RemoveContinue`, `DownloadSource`, `SearchPerson`, `CycleSpeech`,
    `CyclePlayer`, `ToggleSkipIntros`, `CycleVolume`, `ToggleNotifications`,
    `CycleDisc`, `ToggleSidebar`, `TickNotice`, `ResetSettings`, `ClearSaved`).
  - `non_exhaustive_match` in `hematograph.apply_event` (`Recommend`,
    `DownloadDone`).
  - Missing `needs { std.sys.Clock }` / clock capability on `notify`.
  - `Engine.add`/`Engine.download` lost their error handling after the
    `add_mode` refactor in `engine/client.blood`.
- **`notes.md` wishes** map almost 1:1 to half-wired WIP: fields and messages
  exist, but draw/event/update paths are not connected and nothing is tested.

## P0 — Get back to a green, coherent build

1. **Repair the WIP compile failures**
   - Fix `engine/client.blood`: either propagate `fails { Trouble }` from
     `Engine.add`/`Engine.download` or wrap `add_mode` in the same `try/catch`
     conversion the previous version used.
   - Add `needs` rows where helpers touch `std.time` (`notify`, `clear_notice`,
     and any UI callers of `TickNotice`).
   - Add placeholder arms for the new messages/events, or wire them in the same
     change as P1 so the tree never sits red.
2. **Finish the state plumbing before UI**
   - `State` already has `recommended`, `rec_pool`, `rec_gen`, `rec_key`,
     `rec_loading`, `download_busy`, `notice_until_ms`, `notice_error`,
     `window_handle`. Make sure every one of them is actually read/reset.
   - Add `inbox`-style actions only through `State` + `Msg`, not direct calls
     in `draw`.

**Exit criteria:** `blood check` clean on `core`, `stremio`, `engine`,
`player`, `app`, `program`; `./scripts/linux` produces `build/hematograph`;
existing playback and library flows still work.

## P1 — Finish the half-built WIP features

### 1. Continue Watching cleanup (`RemoveContinue`)
- Draw a remove (`×`) control on `continue_card` in Home and Library
  (hover/focus visible, not always-on clutter).
- Wire `Msg.RemoveContinue(id)` → `library.remove_from_continue(id)` →
  `save_library` → confirmation toast.
- Keep saved titles; only clear resume positions, per `core/library.blood`.
- Acceptance: card disappears immediately, survives restart, History keeps
  the old watch entry.

### 2. Player selection (`player` setting)
- Settings → Playback → **Player** cycles `mpv → VLC → Celluloid → Haruna`
  using `player_words` / `next_player`.
- Thread `s.settings.player` and `s.settings.volume` into `PlayReq` (the
  struct already has fields; `on(PlaySource)` currently ignores them).
- Validate/fail clearly when the chosen binary is missing
  (`Could not open VLC`), and fall back to `mpv` only if the user opts in
  (or offer a one-click switch in the error toast).
- Thread volume into `run_playback`/`launch_player` for mpv and VLC; document
  which players support start position/volume flags.
- Add `Settings → Playback → Volume` control cycling 20% steps.
- Acceptance: each installed player launches with the right URL, start time,
  and volume; uninstalled player shows a useful message.

### 3. Notifications / toast behavior (`notifications`, `TickNotice`)
- Convert the permanent top banner into an auto-dismissing toast:
  - Use `notify()` (already added) instead of direct `s.notice = ...` writes.
  - Schedule `Msg.TickNotice` with `cmds.after(...)` while
    `notice_until_ms > now`; on tick, clear only if still expired.
  - Keep errors sticky/longer (8s) and success/info short (4s).
  - Add `s.settings.notifications` toggle that suppresses success toasts but
    never hides errors.
  - Reposition so it does not shift page layout (overlay or reserved slot).
  - Add close button that calls `DismissNotice` and resets the timer.
- Add an initial empty-state/skeleton pass so the first frame is not blank.
- Acceptance: toasts do not leave stale text, do not steal clicks from page
  content, and disabling notifications still shows errors.

### 4. Source ranking by quality and language
- Add Settings → Playback/Sources rows:
  - **Quality**: SD / 720p / 1080p / 4K (current cycle already exists).
  - **Audio language**: cycles `language_codes()` with `language_words`.
  - **Subtitle language**: cycle or Off.
- Use these in `Wants { quality, speech, order: addon priority, ... }` when
  ranking `Event.Sources`; already supported by `core/sources.blood`.
- Show the reason on the BEST row: e.g. `1080p · English · 42 seeds`.
- Filter/flag mismatches (wrong language, cam rip) with a muted badge instead
  of hiding them, so users can still override.
- Add unit tests in `core/sources_tests.blood` for:
  - preferred language outranks higher seed count,
  - preferred quality wins within same language,
  - failed/cam sources sort last.
- Acceptance: changing quality/language and reopening a title visibly changes
  which print is `BEST`, and survives restart.

### 5. Actor / director search (`SearchPerson`)
- In the title detail hero (source page), render cast and directors as
  clickable chips from `Detail.cast` / `Detail.directors` (already parsed).
- `Msg.SearchPerson(name)`:
  - Search Cinemeta catalog for the name as a fallback, then verify each
    result's `Detail.cast`/`directors` contains the name; also include titles
    already present in `home`, `results`, and `library` whose cached detail
    matches.
  - Show a dedicated result header: `With <Name>` with a clear button to
    return to normal search.
- Cap per-person meta lookups (e.g. 12 concurrent/bounded) so it stays fast;
  cache lookups in the existing home/result cache or an in-memory map.
- Be explicit in UI if no titles can be verified (e.g. "Cinemeta does not index
  people directly; showing matching titles from your catalog").
- Acceptance: clicking an actor shows a non-empty, clearly scoped result set;
  Esc/Back returns to the previous screen; no UI freeze.

### 6. Recommendations on Home (`recommend_titles`, `Recommend`)
- Wire `queue_recommend()` after library changes (`PlaybackDone`,
  `RemoveContinue`, `ClearHistory`, `Save`) and app start.
- Render a **Recommended for you** row on Home when `recommended` is non-empty,
  plus keep Continue Watching above it.
- Use genre overlap from `Library.taste_titles()`; enrich seeds with `Detail`
  metadata when missing (worker already does this in `Job.Recommend`).
- Deduplicate against Continue Watching and Saved; cap to a row length,
  not a second wall of cards.
- Give the row a reason line: `Because you watched <Title>` or `More like <genre>`.
- Acceptance: after watching/saving a title, Home shows relevant titles on
  next load; empty library shows no recommendation row (no fake content).

### 7. Sidebar hide (`sidebar_hidden`, `ToggleSidebar`)
- Add a compact toggle button in the top bar (`☰` / `Hide sidebar`) wired to
  `Msg.ToggleSidebar`, persisted via `save_settings`.
- Collapsed state: narrow icon/label rail or hidden rail with a clear way to
  restore; keep active page indicated.
- Ensure Search field keeps usable width at 820px when collapsed/expanded.
- Acceptance: state persists across restarts; layout never overflows at 820px.

## P2 — New user-facing features

### 8. Downloads / Torrents page
The engine client already exposes `torrents()`, `pause()`, `resume()`, `drop()`.
- Add `SECTION "DOWNLOADS"` with a sidebar entry (and count badge when active).
- Worker/poll every 1–2s only while the page is visible; stop timers after
  leaving the page (no idle wakeups).
- Row per torrent: name, progress bar, download rate, peers/seeds, state,
  actions: **Pause/Resume**, **Open folder**, **Remove** (confirm).
- Settings → Downloads: download directory (editable path with sane default),
  disk budget; validate before saving.
- Wire `DownloadSource` on source rows (secondary action, not competing with
  Play) and `Event.DownloadDone` to a toast + Downloads refresh.
- Empty/error states: engine down, no torrents, socket errors with Retry.
- Acceptance: download starts from a source row, appears on the page, can be
  paused/resumed/removed, and files land in the configured directory.

### 9. Better Settings page
Grouped, scannable sections with current values visible:
- **Appearance**: Theme (System/Night/Paper), Sidebar hidden.
- **Playback**: Quality, Player, Volume, Autoplay next, Skip intros, Audio
  language, Subtitle language.
- **Sources & Add-ons**: enabled add-on list, priority order (up/down), add
  custom manifest URL, enable/disable, remove (uses existing `Addon` helpers).
- **Notifications**: toast toggle.
- **Downloads**: directory, disk budget.
- **Data**: Clear history, Clear saved, Reset settings (with confirm).
- Make disabled/dangerous actions visually distinct; add confirm step for
  destructive ones (`ResetSettings`, `ClearSaved`, `ClearHistory`).
- Acceptance: every setting persists to `settings.json`, survives restart,
  and has a visible effect; no dead buttons.

### 10. Usability polish
- **Cursor/focus bug (home page):** ensure clickable cards/rows use the
  correct cursor and hover affordance; audit `ui.View` focus/pointer handling
  in `card`, `continue_card`, `source` rows; no text-edit I-beam over cards;
  clear keyboard focus ring; Tab order follows visual order.
- **Keyboard:** `/` focuses search, `Esc` backs out / clears, `Enter` submits,
  `b` back, `s` save, `p` play best source, arrow/tab navigation on cards.
- **Loading & errors:** every async page has skeleton, empty, and error+retry
  states; retries increment generation tokens to discard stale results.
- **Top bar:** show current section/search context; keep brand minimal; avoid
  layout shift when toast appears.
- **Library:** filters (All / Saved / In progress / Watched), sort options,
  and per-item remove from history.
- **Source page:** expandable synopsis, season/episode memory (remember last
  season/selected episode per show), "Play next episode" when an episode
  finishes, and clear resume indicator (`Resume 12:34`).
- **Offline / network failures:** keep cached Home and cached posters usable;
  show a quiet offline indicator instead of an empty page.

### 11. Reliability & maintenance
- Add `core` unit tests for new library/settings helpers (`recommend_titles`,
  `taste_titles`, `remove_from_continue`, `enrich`, `next_language`,
  `next_player`, `Source.rank` with language/quality).
- Add headless render checks for: 820px narrow width, wide width, dark/light,
  collapsed sidebar, empty library, downloads page empty/error, source rows
  with long names.
- Consider splitting `app/app.blood` (~2.1k lines) once P1 lands:
  `theme.blood`, `state.blood`, `update.blood`, `pages/*.blood` keeping the
  same `Msg`/`Event` surface.
- Avoid busy-wait loops and idle timers; keep worker polling scoped to active
  work.

## Suggested implementation order

1. P0 compile repair + verify baseline (`blood check`, build, smoke render).
2. Finish wired WIP in one reviewable pass: sidebar, player/volume, toasts,
   RemoveContinue, settings rows, language/quality ranking.
3. Downloads page + engine actions.
4. Recommendations home row + actor/director search.
5. Settings rework with add-on management and confirms.
6. Usability polish, tests, headless screenshots, optional module split.

## Verification checklist

- `blood check` on all packages and `./scripts/linux` build.
- Existing tests (`core`, `stremio`) plus new ranking/library tests pass.
- Manual/headless smoke: search, play, resume, series next episode, remove
  from continue watching, save/unsave, library persistence.
- Playback with every supported player installed on the machine.
- Download a small legal torrent, pause/resume/remove, confirm files on disk.
- Toggle quality/language and confirm BEST source changes as expected.
- Restart app to confirm settings, sidebar, history, and downloads survive.
- Verify no regression at 820px and wide window sizes, dark and light themes,
  and with notifications off.
