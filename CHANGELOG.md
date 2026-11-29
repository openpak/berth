# Changelog — Berth (OpenPak Xbox emulator, fork of xemu)

Only OpenPak's changes are listed; everything else is upstream xemu. `git log` stays the
source of truth. `nightly` is a rolling pre-release.

## v0.8.141 — 2026-11-29

- Upstream bug fixes cherry-picked from `xemu-project/xemu`:
  - `nv2a/vk`: select the Vulkan physical device matching the GL context UUID (adds `display.vulkan.force_physical_device` override)
  - `nv2a`: remove erroneous assert against linear textures for point sprites
  - `nv2a`: ignore `SET_POINT_SIZE` inside `BEGIN`/`END` blocks to match hardware
  - `ui`: show nav cursor when popup menu sets focus
  - macOS: accept gzipped package list in `download-macos-libs.py` and set `SDL_FILESYSTEM_BASE_DIR_TYPE` to `parent` in `Info.plist`

## v0.8.140 — 2026-11-04

- nv2a: PFIFO pusher suspended on out-of-range DMA instead of aborting; HDD format passed explicitly
- Dashboard sign-in to OpenPak, soak results and the PFIFO fix recorded in the docs
- Upstream merged as it moves (last release v0.8.139, 2026-10-21)
