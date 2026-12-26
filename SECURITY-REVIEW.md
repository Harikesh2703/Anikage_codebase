# Anikage audit: ani-cli-rs provenance and scraper isolation

Audit basis: Anikage commit `c694554` and the `ani-cli-rs` `0.11.0` tag
(`6d66e98`), checked on 2026-12-26. This report records repository evidence
and is not legal advice.

## Code origin and license

`rust-scraper/Cargo.toml` matches the upstream `ani-cli-rs` 0.11.0 manifest
exactly, including package name, version, edition, GPL-3.0-only declaration,
description, repository URL, and crate targets (`rust-scraper/Cargo.toml:1-25`).
Fourteen Rust source files are byte-for-byte identical to that tag:

- `src/download.rs`, `src/error.rs`
- `src/gui/app.rs`, `src/gui/main.rs`, `src/gui/mod.rs`, `src/gui/state.rs`
- `src/history.rs`, `src/hls_relay.rs`, `src/i18n.rs`, `src/lib.rs`,
  `src/log.rs`, `src/player.rs`, `src/test.rs`, `src/updater.rs`

`src/anikoto.rs`, `src/anikoto_cz.rs`, `src/main.rs`, and `src/models.rs` are
near-identical, with small edits. The file/module structure also overlaps.
This is strong evidence that `rust-scraper` is a fork/adaptation of
`ani-cli-rs` 0.11.0, rather than merely an independently written backend or a
dependency on it. The upstream repository has since tagged 0.12.1; 0.11.0 is
the version reflected in Anikage's checked-in manifest.

The root `README.md` does not mention `ani-cli-rs`. The Rust subproject's
`README.md` retains the upstream project branding and links, though it is not
byte-for-byte identical. Both root `LICENSE` and `rust-scraper/LICENSE` contain
the full GPL version 3 text and match the upstream 0.11.0 license file. The
Rust manifest identifies the license as `GPL-3.0-only`.

**Recommendation:** Add the proposed acknowledgements section to the main
README, but describe the Rust backend as based on/forked and adapted from
`vorlie/ani-cli-rs` at tag `0.11.0` (not as a current 0.12.1 snapshot or only
as a dependency). Link the upstream repository and GPL-3.0-only license. The
repository already contains the GPL-3.0 license text in both relevant
locations, so another copy of the license is not indicated by this audit.
Preserve applicable upstream notices and meet GPL source/license obligations
when distributing the combined work.

## Uploaded scraper isolation

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🔴 CRITICAL | `server/pluginManager.mjs` | 233-249 | Untrusted plugin JavaScript executes in a Node `vm` context with host-realm functions/objects exposed; the `fetch` constructor chain can escape and reach host `process` and OS capabilities. | 9/10 |

The desktop backend constructs the VM globals (`fetch`, `console`, timers, URL
helpers) and evaluates plugin source with `vm.Script` (`server/pluginManager.mjs:230-249`).
Plugins in the plugin directory are loaded at startup (`:193-200`); remote
plugin sync writes fetched JavaScript into that directory and reloads it
(`:155-184`). Thus the VM is not a security boundary for any untrusted script
that reaches the desktop loader. The backend runs as an Electron utility
process, but it inherits the application's environment and ordinary OS
permissions (`electron-main.mjs:101-110`); that process separation does not
confine a VM escape.

The file-picker import found in this repository is in the Android Settings
screen, not the desktop frontend. Android accepts any file type, reads the
whole selected file into memory, derives a sanitized plugin ID, and installs
the source (`anikage-android/app/src/main/java/com/anikage/ui/screens/AnikageScreens.kt:533-552,769`).
The installer applies a second conservative ID normalization and writes under
the app-private `filesDir/plugins` directory
(`anikage-android/app/src/main/java/com/anikage/data/plugins/PluginManager.kt:63-83`),
so the selected filename is not used as an arbitrary filesystem path.

Android evaluates plugin JavaScript in an embedded QuickJS runtime
(`anikage-android/app/src/main/java/com/anikage/data/plugins/QuickJsPluginWrapper.kt:43,161`),
not in Node. The wrapper does not expose Node `process`, filesystem, or shell
APIs; however, QuickJS runs in the app process and is not an OS-level
isolation boundary. Its bridge permits arbitrary URL/method requests using
OkHttp and returns the complete response body
(`QuickJsPluginWrapper.kt:35-36,57-88,133`). The 20-second connect/read
timeouts limit individual network waits, not JavaScript execution, response
size, or memory. No upload byte limit, JavaScript runtime timeout, or memory
cap is apparent in these paths. A non-terminating script can therefore block
the dedicated QuickJS thread, and large input/responses can consume memory.

**Recommended fixes:** Do not treat Node `vm` as a sandbox. Execute desktop
plugins in a separately restricted OS process, with no inherited secrets,
minimal filesystem access, and explicitly limited network access; do not pass
host-realm callable objects into an untrusted VM. For Android, cap source and
response sizes, reject unexpected file types/content, impose enforceable
execution and memory limits (or execute in an isolated process), and constrain
network destinations where practical. Keep the existing plugin-ID
normalization and add bounds before reading uploaded files.
