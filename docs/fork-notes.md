# Fork Notes

This repository is a fork of [G-man3207/Hemoglobin](https://github.com/G-man3207/Hemoglobin). This file records intentional divergences that should be preserved when rebasing onto upstream.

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
