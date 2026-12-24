# grapheme-desktop

Standalone home for the Grapheme [`desktop`](https://github.com/EntasisLabs/grapheme-ui) capability. Tom approved moving `desktop` out of [EntasisLabs/grapheme-ui](https://github.com/EntasisLabs/grapheme-ui). [`serve`](https://github.com/EntasisLabs/grapheme-ui/blob/main/capabilities/serve/README.md) stays in grapheme-ui.

`desktop` opens a Grapheme UI app in a native [`rndr`](https://github.com/EntasisLabs/rndr) window. It mounts into the `grapheme` CLI through the same `grapheme.capability/v1` manifest as `serve`, so a stock `grapheme` binary needs no `--features ui` rebuild.

This tree is the capability that lived at `capabilities/desktop` on grapheme-ui `main` at `a2f867b64917e2270f96849164a210a8c46bd86d` (the merge of PR #65). The host depends on the published [`grapheme-ui` 0.6.0](https://crates.io/crates/grapheme-ui) crate from crates.io, with the `desktop` feature. That crate is older than current grapheme-ui `main`; see [Crate dependency](#crate-dependency).

## Quickstart

Until a `desktop-v*` GitHub release exists on this repository, install from a packed archive or a checkout (see [Install](#install)). After that release is published:

```bash
# Direct archive for this machine, digest from the release SHA256SUMS
grapheme install https://github.com/EntasisLabs/grapheme-desktop/releases/download/desktop-v<version>/grapheme-desktop-<version>-<target>.tar.gz --sha256 <hex>
grapheme desktop init my-app                      # or --template panel
grapheme desktop my-app --dev
```

`grapheme install desktop` is the intended named install, matching `grapheme install serve`. It needs a CLI change in [EntasisLabs/grapheme](https://github.com/EntasisLabs/grapheme) (list `desktop` next to `serve`, and pick the archive for this platform). `grapheme install github:EntasisLabs/grapheme-ui` currently installs the latest capability tarball on that repo, which is `serve`.

- `grapheme desktop [dir]` opens the window and blocks until it closes.
- `--dev` reloads the window when the file is saved. Store state is kept. A save that does not compile leaves the last good UI up with the error over it.
- `--check` compiles and mounts the app without a window. It works in CI and over SSH.
- `--main FILE` and `--glyph NAME` override the config below.

## Configuration

```toml
[capabilities.desktop]
allow = ["exec.native"]

[capabilities.desktop.config]
main = "app.gr"      # default
glyph = "HomeApp"    # needed only when the file has several UI glyphs
title = "My App"     # default: the glyph name
width = 720          # default: 1200
height = 480         # default: 820
```

An unknown key is an error. With grapheme-ui 0.6.0 the host still accepts `title`, `width` and `height`, but that crate has no `Shell::title` or `Shell::window_size`, so the window uses the crate defaults (glyph name, 520×640) until a newer crate is published.

## Architecture

- **`capability.json`**: declares the `grapheme desktop` command, the `grapheme-ui/v2` element catalog, templates, and `runtime.kind: "native"`.
- **`host/` (`bin/grapheme-desktop`)**: a small binary that reads the mount context and hands the program to `grapheme_ui::shell::Shell`.
- **`catalog/v2.json`**: this repo's copy of the merged `grapheme-ui/v2` catalog committed by grapheme-ui PR #65.

`serve` is `hybrid`: a sandboxed Wasm worker plus sockets the CLI owns. The CLI has no window primitive to lend a Wasm worker, and a window needs the OS event loop and GPU, so `desktop` is a native binary instead. That has two consequences:

- **Trust.** `exec.native` runs the bundled binary with your user's permissions; `PolicyGuard` does not sandbox it. The `.gr` app is still contained: the shell gives it no host I/O and no network.
- **One archive per platform.** `serve` ships one bundle for every machine. `desktop` ships one per target.

## Crate dependency

The host depends on **grapheme-ui 0.6.0** from crates.io (`features = ["desktop"]`). That is the newest published version. It was published on 2026-12-20, before the mounted desktop capability landed on grapheme-ui `main`.

What 0.6.0 still provides, and what this host uses:

- `desktop` feature, `run_file_with`, `dev_file_with`
- `Shell::mount` for `--check`
- rndr 0.9.1 window loop

What current grapheme-ui `main` has that 0.6.0 does not, so a packed install from this repo cannot match PR #65 until the crate is republished:

- `Shell::title` and `Shell::window_size` (config title / width / height)
- Dark `UiTheme` pin so `rndr_view` labels stay readable on the dark window
- Default window size 1200×820 instead of 520×640
- Full-bleed layout when the mounted root scrolls or paints its own surface
- Grapheme compiler 0.15.0 (0.6.0 depends on grapheme 0.13.1)
- Later UI work on `main` after 0.6.0, including the multiline `CodeEditor`

The host-side packed-archive fixes from PR #65 are in this repo: committed catalog, templates, Linux Wayland/X11 backend checks in `build.sh`, and a missing-library error instead of a winit panic.

The host carries its own Grapheme compiler, the version grapheme-ui 0.6.0 depends on (0.13.1). Language features added in a later CLI are not available in desktop apps until grapheme-ui moves to that release and this host bumps the crate.

## Install

Need [`grapheme` 0.14.0 or later](https://github.com/EntasisLabs/grapheme/releases) on `PATH`. `--check` of the templates works with the compiler inside grapheme-ui 0.6.0.

### From a packed archive (no Rust toolchain)

Build once on a machine of the same target, or download the archive for that target after `desktop-v*` is tagged:

```bash
./build.sh --pack
SHA=$(awk '{print $1}' dist/SHA256SUMS)
grapheme install dist/grapheme-desktop-*.tar.gz --sha256 "$SHA"
```

Linux x86_64 archive name: `grapheme-desktop-<version>-x86_64-unknown-linux-gnu.tar.gz`. Other targets use the rustc host triple (`aarch64-unknown-linux-gnu`, `x86_64-apple-darwin`, `aarch64-apple-darwin`, `x86_64-pc-windows-msvc`, `aarch64-pc-windows-msvc`).

### From a checkout

On macOS, Linux or Windows (Git Bash), with Rust:

```bash
./build.sh
grapheme install .
```

On Linux the build needs `pkg-config libxkbcommon-dev libxkbcommon-x11-dev libwayland-dev libfontconfig1-dev libxcb1-dev libx11-dev`.

### Runtime libraries (Linux)

The prebuilt Linux binary dlopens the window backends. A typical desktop already has them. A minimal image needs:

- X11: `libxkbcommon-x11-0`, `libxcb1`, `libx11-6`
- Wayland: `libwayland-client0`
- plus a Vulkan or OpenGL driver

`--check` does not need a display or those window libraries.

### Release URL

Pick the archive for your target and pass its digest from `SHA256SUMS`:

```bash
grapheme install https://github.com/EntasisLabs/grapheme-desktop/releases/download/desktop-v<version>/grapheme-desktop-<version>-<target>.tar.gz --sha256 <hex>
```

That URL 404s until someone tags `desktop-v<version>` and the release workflow attaches the archives. Do not use `grapheme install github:EntasisLabs/grapheme-ui` for desktop: with no tag it resolves to the latest release tarball, which is `serve`.

## Packaging and releases

```bash
./build.sh --pack   # dist/grapheme-desktop-<version>-<target>.tar.gz + SHA256SUMS
```

`.github/workflows/release-desktop.yml` builds every target and attaches the archives to the GitHub release for a `desktop-v*` tag.

## License

Apache-2.0. See [LICENSE](LICENSE).
