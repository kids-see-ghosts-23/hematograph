# Hematograph

Hematograph is a Linux media library and player written in
[Blood](https://github.com/anomalyco/blood). It searches Cinemeta for film and
series metadata, discovers playable sources through Stremio-compatible
add-ons, and plays them through mpv while BloodTorrent downloads ahead.

The app has a dark/light system theme, rounded poster cards, search, a
persisted library, watch history, series episode browsing, source ranking, and
a launcher entry for Omarchy/Linux desktops.

## Requirements

- Linux with a working Wayland/X11 desktop
- Blood 0.0.25 or compatible
- The Blood wgpu-native development wrapper and its `clang`
- `mpv`
- libcurl development/runtime support

The original development environment provides Blood at
`$HOME/.blood/bin/blood` and the compiler at
`build/wgpu/29.0.1.1/bin/clang`. If your Blood installation uses different
paths, adjust `PATH` and `BLOOD_CC` accordingly.

## Build and run

```sh
git clone https://github.com/kids-see-ghosts-23/hematograph.git
cd hematograph

export PATH="$HOME/.blood/bin:$PATH"
export BLOOD_CC="$PWD/build/wgpu/29.0.1.1/bin/clang"

./scripts/linux
./build/hematograph
```

The binary starts the local BloodTorrent engine automatically. Its HTTP API is
bound to `127.0.0.1:7878`.

To run the renderer smoke test without opening a visible window:

```sh
./build/hematograph --headless-render build/foyer.png --frames 2
```

## Add it to the app drawer

After building, install the desktop entry and icon:

```sh
./scripts/install-desktop
```

This installs Hematograph into `~/.local/share/applications/` and refreshes the
desktop application database. The entry points to the checked-out build, so
run `./scripts/linux` again after source changes.

## Data and services

Hematograph stores local state under `~/.local/share/hematograph/`:

- `library.json` — saved titles and watch history
- `settings.json` — playback preferences
- `engine/` — BloodTorrent configuration and state

The default public services are:

- Cinemeta: `https://v3-cinemeta.strem.io`
- Torrentio: `https://torrentio.strem.fun`

No Stremio account is required. The project deliberately bundles no media;
testing and playback verification should use open or public-domain sources
only.

## Project layout

- `app` — UI, navigation, theme, poster upload, and event handling
- `core` — title, source, settings, and library models
- `stremio` — manifest/catalog/meta/stream/subtitle protocol and parsers
- `web` — HTTPS libcurl client
- `player` — mpv playback integration
- `engine` — BloodTorrent client and same-binary engine host
- `program` — executable entry point and engine dispatch
- `packaging` — desktop entry and launcher icon
