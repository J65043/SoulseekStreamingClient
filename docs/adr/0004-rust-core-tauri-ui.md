# Rust core behind a Tauri 2 UI

We build the product core — the v157 protocol client, the pure **Selection** step, the streaming pipeline (head-buffer, live-throughput monitoring, mid-stream re-selection, pause/resume, warm-next), and FLAC/MP3 decoding — in Rust, with a **Tauri 2** UI. The core is one library that runs unchanged on Windows, macOS, Linux, iOS, and Android; the UI is the thin, replaceable edge (web tech in a Tauri shell). We ship **Windows first**.

We chose this so that the heart of the product — the network seam and the streaming pipeline, both of which need exact ownership of buffers and stall signals — is a single testable systems core rather than being spread across a UI framework's abstractions. A black-box OS media player would hide the stall/throughput signals that re-Selection reacts to, so decoding and buffering live in the core, not the OS. One Rust core also means the test fakes (network, metadata, player) and the pure Selection logic are shared verbatim across all five targets.

**Considered Options**: Flutter (one language, best mobile maturity, but audio goes through a plugin whose buffering we don't control and stall observability is fuzzy); .NET MAUI/Avalonia (strong on Windows, weakest story for mobile audio control); React Native (mobile-first, desktop community-maintained). Rejected because none give a single core full ownership of the protocol + decode + buffer across all five targets the way Rust + Tauri does.

**Consequences**: mobile is best-effort, not parity — local-folder sharing and any future save are sandboxed away on iOS/Android, so the client is in-memory-sharing-only and weaker there. Credentials live in the OS keychain via the `keyring` crate.
