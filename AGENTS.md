# Axio Capture

Public Tauri v2 region screenshot and annotation app for macOS, Windows and
Linux. Rust owns pixels and OS side effects. The overlay and editor render
them. Optional Axio workstation component `axio/capture`, with a live
GitHub Releases updater and an independent checkout.

## Commands

Use the Node, pnpm and Rust pins in `umbra.dev.yaml`. Esbuild's postinstall is
approved in `pnpm-workspace.yaml`.

```bash
pnpm install --frozen-lockfile
pnpm dev                         # browser editor only
pnpm app                         # native Tauri dev
pnpm lint
pnpm typecheck
pnpm test
pnpm build                       # frontend bundle
pnpm app:build                   # native bundles in src-tauri/target/release/bundle
python3 scripts/check-release.py # version agreement
```

In `src-tauri/` run `cargo check --locked`, `cargo fmt -- --check`,
`cargo clippy --all-targets --locked -- -D warnings` and `cargo test --locked`.
A second `axio-capture` launch requests capture.
Use `axio-capture --open shot.png` to open a file in the editor.

## Capture and local data

- Keep xcap in `capture.rs`. Map viewport CSS pixels to image pixels there.
  xcap's monitor geometry is in logical points on macOS and physical pixels
  on Windows/X11. Place overlay windows in matching units. Create overlays
  hidden and reveal after the first draw. Keep the tray alive when the editor
  closes and destroy the editor window on close.
- Keep window creation in Rust and the `editor` / `overlay-*` labels in
  `src-tauri/capabilities/default.json`. Keep IPC names in `src/shared/ipc.ts`,
  pass images as raw bytes and keep save dialogs and disk writes off the main
  thread. Native drag/drop belongs to Rust.
- Validate both raw and expanded filename patterns after separator
  normalization. Keep automatic Save on exclusive `export::save_new` so it
  cannot overwrite or follow a link. Only the confirmed Save As path can
  replace a file. Preserve unknown tokens verbatim and add new ones to
  `TOKENS`, `token()` and the tests.
- Preserve `#[serde(default)]` for older settings files and a single
  validation path. Register the new hotkey before writing settings and
  restore the old hotkey on registration or write failure. Apply system
  settings from Rust. Keep `LSUIElement` and set the initial Dock policy via
  `App::set_activation_policy` in setup. Switch to Regular before building
  the editor when its policy requires it so macOS can focus the window.
- Preflight Screen Recording before capture. macOS can return wallpaper when
  permission is absent. Reset only this app's stale entry, leave the grant
  toggle to the user and restart after the grant. Keep the macOS tray icon a
  black template with alpha. Wayland capture uses the desktop portal and
  global shortcuts need compositor support for GlobalShortcuts. Keep
  platform-specific plugin APIs behind `cfg`.

## Signing, updater and release

- Keep foreground GUI off the owner's Mac. Use an authorized isolated host
  for native capture, permission and updater checks. Source checks do not
  authorize signing, installation, publication or production-feed testing.
- Preserve signature verification against the embedded Tauri updater public
  key. Keep the matching private key out of the public repo, logs and
  artifacts. Preserve its authorized backup for existing installs. Keep
  automatic checks disabled in debug builds and when `check_updates` is off.
  The tray check is interactive. Install only after the user accepts and
  restart only after a successful install. Run the blocking dialogs off the
  main thread. On macOS keep the move-to-Applications offer so the updater can
  target one installed copy.
- `bundle.createUpdaterArtifacts` requires the contents of
  `TAURI_SIGNING_PRIVATE_KEY` and `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` in the
  build environment. Use an empty password for the existing passwordless key.
  Tauri CLI 2.11 ignores the `_PATH` form and prompts when the password is
  unset. Load the key through approved secret handling.
- For a stable local Screen Recording grant on macOS set
  `APPLE_SIGNING_IDENTITY` to an authorized Apple Development identity.
  Dev grants can attach to the terminal or dev binary. Packaged grants
  attach to the app, and ad-hoc signatures change on rebuild. Distribution
  requires Developer ID signing, notarization and stapling. Keep Gatekeeper and updater-artifact
  verification distinct from runtime acceptance.
- Align versions in `package.json`, `src-tauri/Cargo.toml` and
  `src-tauri/tauri.conf.json`. The `v*` workflow produces signed artifacts and
  `latest.json` in a draft. Review before publishing to the live feed.
  Keep Ubuntu 24.04 for xcap's PipeWire bindings and follow the workflow for
  Linux build dependencies.
- If a failed DMG build leaves a mounted image, identify and detach the
  affected image before retrying. For an app-only artifact use
  `pnpm app:build --bundles app`.

## Definition of done

Pass the affected frontend and Rust checks from `umbra.dev.yaml`. Keep
the [handoff](docs/handoff.md) and [September 5 receipt](docs/change-set-2026-09-05.md)
accurate. Native capture, shortcuts, permissions, DPI and updater acceptance
require evidence on the relevant hosts. Report pending cases separately from
source checks, packaging and feed integrity.

## Documentation

Axio vault folder `~/umbral/axio/docs/components/axio-capture/` (GitHub
`axio-sh/docs`).

- Read [DEVELOPMENT](https://github.com/axio-sh/docs/blob/main/components/axio-capture/axio-capture-DEVELOPMENT.md) for Umbra CLI source actions and the owned install root.
- Read the [agent guide](https://github.com/axio-sh/docs/blob/main/components/axio-capture/axio-capture-agent-guide.md) when changing overlay, editor, settings or filenames, or tracing the native and release evidence.
