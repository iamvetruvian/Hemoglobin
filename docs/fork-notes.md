# Fork Notes

This repository (**Odin**) is a fork of [G-man3207/Hemoglobin](https://github.com/G-man3207/Hemoglobin). This file records intentional divergences that should be preserved when rebasing onto upstream.

## Full Project Rebrand: Hemoglobin -> Odin & Upstream Rebase Runbook

- **What this fork does:** Fully rebrands the browser from `Hemoglobin` / `hemo` / `HEMO_*` to `Odin` / `odin` / `ODIN_*` across all layers:
  - CLI (`odin`), Blood root package & namespaces (`odin`, `odin.*`), all 159 internal C FFI symbols (`odin_*`), trusted JS bridge (`engine/web/script/odin.blood`, global `odin`, `.Told => "odin"`), WebDriver (`browserName: "odin"`, `"odin:options"`), MCP (`{"name":"odin"}`), User-Agent & UA-CH (`; Odin/$VERSION)` / `/(Chrome|Odin)\/`), fixed 40-byte cache header (`net/boxes.blood`: `"What Odin keeps, version 1              "`), and OS/desktop integration (Linux `WM_CLASS`/`app_id`/`odin.desktop`/MPRIS/keyring, macOS `Odin.app`/`io.github.iamvetruvian.odin`/ObjC classes & selectors, Windows `Odin.exe`/`OdinPage`/`AppUserModelId\Odin`).
  - **Clean-break user storage:** Uses `~/.local/share/odin`, `~/.cache/odin`, `~/.config/odin/plugins`, `~/Library/Application Support/odin`, `%LOCALAPPDATA%\Odin`, and `odin`/`Odin` keyring/Keychain entries (installable side-by-side with Hemoglobin; no auto-migration).
  - **Visual identity:** `OD[Trident]N` wordmark (heavy geometric `O` and `D` with centered `14×102` capsule slits, weight-matched ultra-black sharp `N`, and a bold-rooted symmetrical single-path trident replacing `I`) and Nordic Gold (`#d99b26`) accent on Obsidian (`#0e0e0e`) / Off-White (`#f4f1ee`) neutrals across `brand/`, `docs/assets/hero.svg`, `docs/assets/processes.svg`, `browser.blood` (`MARK`), `ui/interface.blood` (`<symbol id="logo">` & CSS tokens), `ui/shell.blood` (`icon()`), and `ui/ui_tests.blood`.
  - **Auto-updater & PGO safety:** `newer.blood` points `RELEASES` to `https://github.com/iamvetruvian/odin/releases/latest` with zeroed placeholder `RELEASE_KEYS` (safely refusing unsigned auto-updates until Odin Ed25519 keys are generated with `tools/sign.py`). `tools/pack.py` clears `PROFILES = {}` because upstream `profile-14` PGO profiles were trained on `hemo.*` mangled symbols; regenerate with `tools/train.py`.
  - **Attribution:** GPL-3.0 `LICENSE` stays verbatim; upstream credit to `G-man3207/Hemoglobin` is preserved in `README.md`, `AGENTS.md`, `HYPHENS-LICENSE.txt`, and this file.
  - **Brand-leak guard:** `tools/rebrand_check.py` (wired into the harness as `harness/suites/s13_brand_audit.py`) fails if any unallowlisted `hemo`/`hemoglobin`/`G-man3207`/`hemoglobin.io`/`io.hemoglobin` reference appears or any of the 6 cross-file invariants break.
  - **Project version & production remote:** Odin tracks its own version starting at `0.0.1` (`package.blood`, `browser.blood` `VERSION`, `packaging/io.github.iamvetruvian.odin.metainfo.xml`, `architecture.md`, and `driver/wants.blood` `fits_version` bounds updated to `>=0.0.1`/`<0.0.1`). The production git `origin` remote is `https://github.com/iamvetruvian/odin.git`.
- **Single-source config & future GitHub org migration:**
  - `tools/brand.json` stores `display_name`, `cli_name`, `env_prefix`, `repo_owner`, `repo_name`, `homepage_url`, `bundle_id`, `accent_hex`, and `upstream_repo`.
  - To move from `iamvetruvian/odin` to a GitHub organization later in one command:
    ```bash
    python3 tools/rebrand.py update-org --repo-owner <ORG> --repo-name <REPO> --bundle-id <REVERSE_DNS_ID> [--homepage-url <URL>] --dry-run
    python3 tools/rebrand.py update-org --repo-owner <ORG> --repo-name <REPO> --bundle-id <REVERSE_DNS_ID> [--homepage-url <URL>]
    ```
- **Rebase-safe layered commit history (base `upstream/main` `v0.7.1` / `ac4bbc6a9`):**
  - Pre-rebrand fork tip **`F5`**: `c4d206d86` (all pre-rebrand fork commits `F1..F5` remain in upstream `hemo` naming)
  - **`R1`** (`6fd18e1ff`): `tools/brand.json`, `tools/rebrand.py`, `tools/rebrand_check.py`, `harness/suites/s13_brand_audit.py`
  - **`R2`** (`72d977075`): Deterministic mechanical rebrand (`python3 tools/rebrand.py --apply` + `harness/fixtures/visual/make_test_font.py`)
  - **`R3`** (`0a0192f01`): Odin Trident visual assets & Nordic Gold UI palette
  - **`R4`**: Curated docs, packaging, zeroed updater keys, cleared PGO profiles, CI, and this runbook (the commit containing this note)
- **When rebasing onto upstream (e.g. `v0.8.0`):**
  1. Create a backup branch (`git branch backup-pre-rebase-$(date +%Y%m%d)`) and run `git fetch upstream`.
  2. Rebase pre-rebrand fork commits `F1..F5` onto the new `upstream/main` (zero rename conflicts):
     `git checkout -b rebase/f-layer c4d206d86 && git rebase --onto upstream/main v0.7.1 rebase/f-layer`
  3. Cherry-pick `R1` (`6fd18e1ff`), then regenerate `R2'` deterministically across both existing and newly added upstream files:
     `python3 tools/rebrand.py --apply && python3 harness/fixtures/visual/make_test_font.py && git add -A && git commit -m "Apply deterministic mechanical rebrand from Hemoglobin to Odin"`
  4. Cherry-pick `R3` (`0a0192f01`) and `R4` (resolve only small semantic doc/UI diffs).
  5. Rebase any future post-rebrand Odin feature commits (`O1..On`, already in `odin` naming) onto the new `R4'`:
     `git rebase --onto HEAD <old-R4-SHA> main`
  6. Run `python3 tools/rebrand.py --check-idempotent && python3 tools/rebrand_check.py && python3 harness/verify.py --tier B --odin ./odin`.
  - Tip: `python3 tools/rebrand.py rebase-plan --upstream upstream/main --old-base v0.7.1 --last-pre-rebrand c4d206d86 --old-rebrand-tip <old-R4-SHA>` prints these exact commands.

## New-Tab Ambient Gold Glow & SIMD Curtain Dithering

- **Upstream behaviour:** `#start` in `ui/interface.blood` draws two hatched circular pseudo-elements (`#start::before` and `#start::after`) using `repeating-linear-gradient(135deg, var(--hover) 0 2px, transparent 2px 9px)` on viewports at least `1000×600`, and `engine/paint/shade.blood` rounds all gradients directly to 8-bit integers without dithering.
- **What this fork does instead:**
  - **Native vertical-column height-field gradient (`-odin-curtain`):** Adds `Curtain { mid: f32, edge: f32, curve: f32 }` end-to-end across CSS parsing/serialization (`engine/css/style.blood`, `engine/css/gradient.blood`, `engine/css/text.blood`), layout (`engine/layout/gradient.blood`), and paint/toning (`engine/paint/canvas.blood`, `engine/paint/shade.blood`, `engine/paint/tone.blood`, plus match arms in `engine/layout/gradient_tests.blood` and `engine/font/graph_tests.blood`). Syntax: `-odin-curtain(<mid> <edge> <curve> [in <space>], <color-stop-list>)`. Every 1px vertical column emerges straight upward from the bottom edge with height `h(x) = mid + (edge - mid) * |2x - 1|^curve` (evaluated via `u²`..`u⁵` polynomial blending without `pow()` in 8-wide SIMD, zero circles/ellipses, zero offscreen bitmaps). `Brush.reach()` culls all untouched rows above `h * max(mid, edge) * last_alpha_stop`, and non-`.Linear` SIMD scanlines automatically inherit `BAYER8` 8×8 ordered dithering.
  - **Zero-image dual-layer bottom-emerging bloom (`ui/interface.blood`):** Removes upstream's hatched circles and renders two `inset: 0`, `BAYER8`-dithered `in oklab` `-odin-curtain(...)` pseudo-elements behind `#start > * { z-index: 1; }`, anchored to the bottom edge with `transform-origin: 50% 100%` and Light, Dark, and `.private` semantic `--glow-core-0..4`, `--glow-rim-0..2`, `--glow-halo-0..3`, and `--glow-pill` tokens:
    - `#start::before`: core curtain `-odin-curtain(16% 62% 3.8 in oklab, ...)` — flat shallow middle rising smoothly toward the left/right edges.
    - `#start::after`: optical bloom combining a hot luminous bottom rim `-odin-curtain(6% 18% 3.4 in oklab, ...)` over a wide upward atmospheric halo `-odin-curtain(28% 78% 2.8 in oklab, ...)`.
  - **Subtle staggered breathing animation (`ui/interface.blood`):** Animates `opacity` and `transform: scaleY(...)` gently from the bottom edge via `@keyframes glow-core` (`9s ease-in-out infinite alternate`, `0.88/0.96 → 1/1.03`) and `@keyframes glow-bloom` (`11s ease-in-out -3.5s infinite alternate`, `0.65/0.92 → 1/1.08`).
  - **Legibility & accessibility (`ui/interface.blood`):** Styles visible `#news-of p` notices as centered translucent `--glow-pill` pills for contrast over the bottom glow; disables both pseudo-elements (`#start::before, #start::after { display: none; }`) under `@media (max-height: 460px)`, `@media (prefers-contrast: more)`, and `@media (forced-colors: active)` (setting `--glow-pill: Canvas`); and extends `@media (prefers-reduced-motion: reduce)` to `*, *::before, *::after` so pseudo-element breathing halts cleanly.
  - **8×8 Bayer ordered SIMD dithering (`engine/paint/shade.blood`, `engine/paint/canvas_tests.blood`):** Adds `priv const BAYER8: [[f32; 8]; 8]` with thresholds in `[-31.5/64, +31.5/64]`, preloads one row vector per scanline before the `i += 8` SIMD loop for `.Round`, `.Radial`, `.Conic`, and `.Curtain` gradients, and clamps monotonically to `[0.0, 255.0]` so `0`, `255`, flat plateaus, and premultiplied `R, G, B <= A` invariants remain exact. `.Linear` gradients intentionally keep exact rounding (`1.0e-5`) to preserve existing nearest-color tests and `room.shaded` single-row caching. Covered by `"radial gradients dither smoothly without leaking alpha or breaking premultiplication"` in `engine/paint/canvas_tests.blood`.
- **When rebasing onto upstream:**
  - Preserve the `-odin-curtain` `Curtain` variant across `engine/css/{style,gradient,text}.blood`, `engine/layout/gradient.blood`, `engine/paint/{canvas,shade,tone}.blood`, `engine/layout/gradient_tests.blood`, and `engine/font/graph_tests.blood`.
  - Do not re-add upstream's hatched `#start::before` / `#start::after` circles in `ui/interface.blood`; keep `#start > * { z-index: 1; }`, the semantic `--glow-*` / `--glow-pill` tokens, the dual-layer `in oklab` `-odin-curtain` pseudo-elements, `@keyframes glow-core` / `glow-bloom`, `#news-of p` pill styling, the `*, *::before, *::after` reduced-motion rule, and the `display: none` guards for `max-height: 460px`, `prefers-contrast: more`, and `forced-colors: active`.
  - Keep `BAYER8` and the `dither` parameter on `Slope.at` / `Slope.channel` in `engine/paint/shade.blood` (keeping `.Linear` undithered for row caching), and keep the dithering unit test in `engine/paint/canvas_tests.blood`.

## Sidebar Spaces UI (bottom `#dots` strip removed)

- **Upstream behaviour:** Renders one coloured dot per space plus a `+` button (`#more-spaces`) inside `#dots` in `#foot` at the bottom of the sidebar, and only shows `#here` once there are two or more spaces. Removing a space requires opening the *"Name and colour"* edit dialog first.
- **Why we changed it:**
  - In this fork, `#foot` also hosts always-visible Proxy and Downloads controls. Sharing that narrow row with space dots caused 6–7 spaces to overflow the sidebar and push `+` outside its bounds.
  - Bare coloured dots do not indicate which space is active by name, and become indistinguishable past the 6 palette colours.
  - A dedicated dropdown scales to any number of spaces with zero layout pressure while keeping `#foot` clean for Proxy, Downloads, Capture, Zoom, and Private.
- **What this fork does instead:**
  - Removes `#dots`, `#spaces-bar`, `#more-spaces`, and drop-onto-dot (`aim.space`) code from `ui/interface.blood` and `ui/ui_tests.blood`.
  - Always displays `#space-row` in non-private sidebar mode, containing:
    - `#here`: a dropdown switcher showing the active space's colour dot, name, and chevron (`.chev`), listing all spaces (with separate sign-ins note and checkmark on the active one), *"Name and colour"*, and *"New space"* (while under the backend `MOST_SPACES = 20` limit).
    - `#trash-space`: a `22×22` trash icon button (`14×14` SVG) nested inside `#space-row` to the left of `.chev` (`position: absolute; right: 24px; top: 3px`, with `padding-right: 22px` reserved on `#here span` when visible) for non-default spaces (`id !== 0`). Clicking it opens the existing confirmation dialog directly (*"Remove “X”? Its tabs close, and what is pinned there stays in your bookmarks."*).
  - `#space` opens below `#space-row`, and `$('space').onsubmit` checks `.drops` before reading colour inputs so direct deletion works even if the create/edit form was never opened.
  - Guards `show_aim()` with `if (a?.folder) a.folder.classList.add('aims')` so falsy `a.folder` values do not throw.
  - Updates the spaces description in `README.md` to describe the dropdown menu and trash button instead of bottom dots.
  - Tabs are still moved to another space via their context menu, and switching via `Ctrl+Alt+Left`/`Ctrl+Alt+Right` or horizontal two-finger wheel swipe still works.
- **When rebasing onto upstream:** Do not re-add `#dots`, `#more-spaces`, `#spaces-bar`, or drop-onto-dot handling in `ui/interface.blood` or the old dot-coordinate tests in `ui/ui_tests.blood`. Keep `#trash-space` nested inside `#space-row` to the left of `.chev` and keep the `show_aim()` guard.

## Settings: "Show title bar" (sidebar mode)

- **Behaviour:** Adds a sidebar-only checkbox (`name="title_bar"`) under **Settings → Look** with a platform-specific shortcut note (`#title-bar-note`) below it:
  - macOS (`MacIntel`): *"When hidden, use Cmd+W to close, Cmd+M to minimize, or Ctrl+Cmd+F for full screen."*
  - Windows (`Win32`): *"When hidden, use Alt+F4 to close or Alt+Space for the window menu (minimize, maximize)."*
  - Linux / default: *"When hidden, use Ctrl+Q or Alt+F4 to close, or Alt+Space for the window menu (minimize, maximize)."*
  - When unchecked in sidebar mode, hides window control buttons and collapses the top frame strip (`lid()` from `30`/`36` to `8`/`0`) while keeping empty toolbar, strip, and sidebar space draggable (`holds`), double-click to maximize, right-click window menu, and edge resizing active.
- **Guards:**
  - Automatically shows window controls when tabs are on top (`top`) or when the window narrows below `640px` (`LEAST`).
  - In Settings when Tabs = *Above the page*, the checkbox is shown checked and disabled with *"Only available when tabs are at the side."* while preserving the saved sidebar preference (`saved_title_bar` / `${profile}/titlebar`).
  - Hidden in Private windows (inherited read-only; `change_setting` rejects `"title_bar"` when `b.is_private()`) and on Linux server-side decorations / tiling WMs (`!d.display.frame(s.w).0`).
  - macOS hides/shows traffic lights via `desk.Order.Buttons` (`standardWindowButton:`, skipping floating panels); Windows clears the native button hit-test area via `tell_buttons(s.w, 0.0, 0.0)`.
- **Files & storage:**
  - Profile file: `${profile}/titlebar` (`"on"` / `"off"`), loaded by `last_title_bar` and written by `Browser.keep_title_bar`.
  - Touched files: `fronts.blood`, `desk/protocol.blood` (`Order.Buttons`), `window/desk.blood` (`Display.show_buttons`), `cocoa/pane.blood` (`set_buttons`), `cocoa/run.blood` (`.Buttons`), `ui/shell.blood` (`Desktop.title_bar`, `frames_new`, `Shell.shows_title_bar`, `open_shell`, `tell_frame`, `.Resized`, `ui.side`, `describe_settings`, `change_setting`), `ui/interface.blood` (checkbox, `#title-bar-note`, `.tick:has(input:disabled)`, `hides_title_bar`, `render_frame`, `lid`, `make_room`, `saved_title_bar`, `sync_title_bar_setting`), and `ui/ui_tests.blood`.
- **When rebasing onto upstream:**
  - Keep `sync_title_bar_setting(is.side !== 'top')` called *after* the `[name]` loop in `draw_settings()` so the loop does not overwrite `cb.checked` / `cb.disabled`.
  - Keep `tell_frame` called on `.Resized` and via `d.frames_new = true` when `ui.side` switches `Top ↔ Side/Away`.
  - Keep `Order.Buttons` wired on macOS and `tell_buttons(0, 0)` on Windows.

## Settings: "Downloads" section & Save As

- **UI controls:** Adds a **Downloads** section (`#downloads-section`) in Settings between `#proxy-section` and *Links and updates* (hidden in Private windows, inherited read-only):
  - Read-only **Location** input (`#dl-dir`, selectable/copyable) paired with a **Change** button (`#dl-change` → `ui.choose_download_dir`).
  - **Always ask where to save each file before downloading** checkbox (`name="ask_download"`). Checking it disables `#dl-dir` and `#dl-change`; unchecking re-enables them.
- **Default location & fallback:** `Browser.new_file()` reads `b.download_dir()` dynamically for interactive user windows (`b.options.window && k == 0 && folder == ""`). If a custom folder is missing or unwritable, it falls back to OS `user_downloads()` and emits `"Download folder unavailable; saved to $fb"`.
- **Save-As behaviour:**
  - Applies to interactive user downloads (web downloads, right-click Save, `Ctrl+S`, `blob:`/`data:`, Print-to-PDF, Password CSV export). Never prompts agents, headless sessions, or automated tests (`should_ask_download()`).
  - Streams to a private `0o600` temp `.part` file under `std.sys.temp_dir()` while the Save File dialog is open. Pending entries stay hidden from `how_far()`, `Browser.downloading()`, `downloads_json()`, `tell_files()`, `describe_files()`, and macOS Dock `show_files()` until Save is clicked.
  - Uses `Written`, `Writing.Relocate`, and `Writing.GoneTemp` to avoid split-file races: chunks keep writing to `temp_path.part` until completion, then `replace_file()` moves it into the chosen path (removing the target first on Windows, falling back to a temp copy + remove on cross-mount rename failure, and writing with `0o600` for `is_secret` exports).
  - Deletes temp files and temp directories on Cancel or browser exit (`end_downloads()`).
  - Reuses the chosen path on retries/resumes (`Download.save_to` and `temp_dir == ""` guard on `Download.can_go_on()`). Handles mid-stream `.Failed` errors while hidden behind Save As without prematurely calling `end_download()`, and clears `temp_path`/`temp_dir` after removing failed temp files in `end_download()`.
  - Remembers the last Save-As directory in `${profile}/save-dir` (never persisted in Private windows).
  - Queues concurrent Save-As prompts sequentially in `Shell.pending_saves`. If another chooser interrupts an active Save As, `Shell.show_files()` re-queues it at index 0 to resume once the new chooser closes. `Shell.close()` cancels active and queued saves.
  - Suppresses empty `""` notices from deferred `keep_file()` calls in `hear.blood` (`Browser.mention`), `logins_csv.blood`, and `printing.blood`.
- **Native Save File dialogs:**
  - Linux: XDG Desktop Portal `FileChooser.SaveFile` via `Choosers.ask_save()`, `save_question()`, and `HEMO_SAVE` in `choose_alone()` (`window/chooser.blood`), with `ui.choose_download_dir` seeding `d.choosers.within`.
  - macOS: `NSSavePanel` via `save_file()`, `Head.is_save`, and `URL` vs `URLs` handling in `on_chosen()` (`cocoa/input.blood`, `cocoa/run.blood`).
  - Windows: `GetSaveFileNameW` (`OFN_EXPLORER | OFN_PATHMUSTEXIST | OFN_OVERWRITEPROMPT | OFN_NOCHANGEDIR`) via `save_file()` (`user32/exchange.blood`, `user32/run.blood`).
  - Fallback: save mode (`p.save`) in the built-in `#pick` dialog (`ui/interface.blood`).
- **Files & storage:**
  - Profile files: `${profile}/download-dir`, `${profile}/ask-download` (`"on"` / `"off"`), `${profile}/save-dir`.
  - Touched files: `profile.blood`, `settings.blood`, `browser.blood` (`pending_saves`, `News.SaveAs`), `downloads.blood`, `hear.blood`, `logins_csv.blood`, `printing.blood`, `desk/protocol.blood` (`Order.SaveFile`), `window/window.blood` (`Display.choose_save`), `window/chooser.blood`, `cocoa/input.blood`, `cocoa/run.blood`, `user32/exchange.blood`, `user32/run.blood`, `ui/shell.blood`, `ui/interface.blood`, `downloads_tests.blood`, `window/methods_tests.blood`, and `ui/ui_tests.blood`.
- **When rebasing onto upstream:**
  - Preserve `if (e.id !== 'proxy-section' && e.id !== 'downloads-section') e.hidden = ...` in `draw_settings()` (do *not* fold `e.id !== 'downloads-section'` into an `e.hidden = ... && ...` assignment, which would force `#downloads-section` visible in Private windows and when `download_dir` is absent).
  - Keep dynamic `b.download_dir()` resolution in `Browser.new_file()` rather than caching `user_downloads()` once in `b.agents[0].files_at`.
  - Keep `!d.is_hidden_temp()` filters everywhere downloads are listed, counted, persisted, or reported to the OS.
  - Keep `is_save` at the *end* of `cocoa.Head` after the Objective-C block fields whose addresses AppKit reads directly.
  - Keep `Order.SaveFile` wired on macOS and Windows.

## Downloads Page, Download History & Proxy Support (prior fork commit `1a870118a`)

- **Full Downloads page & history:** Adds `#downloads-page` with search/filtering, circular progress ring on `#loads`, EWMA transfer speed and ETA, `remove_download` / `show_downloads`, and versioned JSON persistence (`downloads` file in the profile, skipped in Private windows).
- **Proxy profiles & pattern routing:** Adds HTTP/HTTPS/SOCKS5 proxy profiles, system/direct/profile/patterns routing modes, bypass/pattern lists, localhost toggle, encrypted proxy credentials, async probe testing, DNS/WebRTC leak prevention, `#proxy-section` in Settings, and the `#proxies` toolbar menu.
- **PAC `https://` & Windows SSPI over `Tube`:**
  - `net/proxy.blood` (`ways_of`) accepts `https://` alongside `http://` and `socks5://` in PAC / multi-proxy failover lists (whereas upstream 0.7.1 skips `https://` as unsupported). `net/proxy_tests.blood` tests `socks4://` instead of `https://` as the unsupported scheme while keeping all upstream PAC failover assertions.
  - `net/signing.blood` (`Net.tunnel`) accepts and returns `Tube` instead of raw `std.os.Fd` so Windows Kerberos/NTLM auth (`Negotiate`/`NTLM`) works across both HTTP and HTTPS proxies.
- **Key files:** `downloads.blood`, `downloads_tests.blood`, `proxies.blood`, `proxies_tests.blood`, `browser.blood`, `profile.blood`, `logins.blood`, `peers.blood`, `tab.blood`, `net/conn.blood`, `net/desktop.blood`, `net/net.blood`, `net/proxy.blood`, `net/proxy_tests.blood`, `net/signing.blood`, `window/proxy.blood`, `ui/compose.blood`, `ui/interface.blood`, `ui/shell.blood`, and `ui/ui_tests.blood`.
- **When rebasing onto upstream:** Preserve `#downloads-page`, `downloads_json` / `downloads_in`, `#proxy-section`, `#proxies`, `proxies.blood` routing hooks, `"https"` support in `ways_of()`, and `Tube`-based `Net.tunnel` in `net/signing.blood`.

## Regression Testing Harness & Fork Docs (prior fork commits `51b4f3d09`, `e1c874587`)

- Adds the `harness/` verification suites and baselines (`s01_lint.py` through `s12_replay_corpus.py`, golden images, conformance fixtures), plus additional fuzz, benchmark, driver, leak, and sandbox test files (`driver/driver_tests.blood`, `sandbox_tests.blood`, `engine/*/fuzz_tests.blood`, `engine/*/*_bench.blood`, `engine/page/leak_tests.blood`).
- Adds fork reference documents `architecture.md`, `blood_bible.md`, and `Bugs.md`, and adds a rule in `AGENTS.md` pointing contributors to `docs/fork-notes.md` before rebasing onto upstream.
- **When rebasing onto upstream:** Keep `harness/`, the added test files, `architecture.md`, `blood_bible.md`, `Bugs.md`, and the `docs/fork-notes.md` rule in `AGENTS.md`.
