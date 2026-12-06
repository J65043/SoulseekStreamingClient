# Soulseek Streaming Client

`Status: ready-for-agent`

A spec for a peer-to-peer audio client that streams a **Track** live from the Soulseek network — picking the best **Source**, playing while it arrives, and never persisting the media. A **Rust** core (protocol, selection, streaming pipeline, audio decode) behind a **Tauri 2** UI, shipping **Windows first** and targeting iOS, Android, macOS, and Linux. Terminology follows the project glossary; the ADRs (0001 tiered selection, 0002 v157 network, 0003 never-persist media, 0004 Rust+Tauri stack, 0005 share-to-be-served) are authoritative.

## Problem Statement

A listener who uses the Soulseek network wants to *listen* to music, not manage downloads. Today, Soulseek clients are download-centric: they fetch whole files to disk, and the user must manually judge which peer to use by weighing each **Source**'s format (FLAC vs MP3), advertised speed, upload-slot status, and queue length — while also guarding against mislabeled files. That friction means the user either ends up with a saved local library (storage, upkeep, duplication) or spends time hand-picking sources. A listener who wants high-quality (FLAC-preferred) audio played *right now*, streamed so it starts while it's still arriving, from a source that is actually fast enough to be smooth, with no local copy left behind, has no good fit.

## Solution

A client that is a player, not a downloader. The listener searches for a track (or builds a queue) and it simply plays: the client picks the best **Source** automatically — preferring the highest quality **Tier** (hi-res over lossless FLAC over lossy MP3, with hi-res opportunistic and the promise being lossless) that is **Streamable**, i.e. fast enough to sustain playback — buffers a head so playback starts reliably, watches the live stream and switches to the next best **Source** if one lags, and never writes the audio to disk. It pre-acquires the **next Track** while the current one plays so the session flows without a gap, and it pauses and resumes a track without restarting it (continuing the transfer, playing from memory, or re-acquiring at the same point). When nothing can stream a track, it says so plainly and moves on instead of hanging.

## User Stories

1. As a listener, I want to search the Soulseek network by text (artist, track, or album), so that I can find the music I want to play.
2. As a listener, I want to see the available **Sources** for a track — each with its format (FLAC/MP3) and the peer's speed, upload-slot status, and queue — so that I can understand what's on offer.
3. As a listener, I want the client to choose the best **Source** for me, so that I don't have to judge speed and quality myself.
4. As a listener, I want FLAC to be preferred over MP3, so that I get the highest quality the track is available in.
5. As a listener, I want the client to choose only a **Source** that is fast enough to stream without stalling, so that I don't sit through a stuttering track.
6. As a listener, I want the client to fall back to MP3 only when no FLAC **Source** is **Streamable**, so that I still get audio rather than silence.
7. As a listener, I want the track to begin playing while it is still downloading, so that I don't wait for the whole file.
8. As a listener, I want a short head-buffer before playback starts, so that the start is reliable rather than a stutter.
9. As a listener, I want the client to switch to the next best **Source** if the current one lags, so that playback keeps flowing.
10. As a listener, I want to build a queue of tracks and have them play in order, so that I can enjoy a session without re-picking each one.
11. As a listener, I want my queue to persist, so that I can resume my session later.
12. As a listener, I want the app to never save the audio to disk, so that I don't accumulate a local library or use storage.
13. As a listener, I want a clear "unavailable" message when no **Source** can stream a track, so that I know it's the network, not a bug.
14. As a listener, I want to sign in with my Soulseek account, so that the client can authenticate and search.
15. As a listener, I want hi-res FLAC to be used automatically when a clearly-fast, free-slot peer is available, so that I get the best quality at no extra cost.
16. As a listener, I want one track to play at a time, so that playback stays focused and predictable.
17. As a listener, I want to move to the next or previous track in my queue, so that I can navigate my session.
18. As a listener, I want the client to cap its own upload while I'm streaming, so that my download gets priority bandwidth.
19. As a listener, I want the client to rank **Sources** by free-slot status and queue length, not just advertised speed, so that the chosen **Source** can actually start serving me now.
20. As a listener, I want the client to prefer a **Source** whose rate comfortably exceeds the track's need, so that there's headroom when the line dips.
21. As a listener, I want the client to re-judge a **Source** when live throughput drops below the track's need, so that I'm not stuck on a peer that turned out to be slow.
22. As a listener, I want the client to remember which peers already failed for a track, so that it doesn't waste time retrying the same dead peer.
23. As a listener, I want to remove a track from my queue, so that I can curate my session.
24. As a listener, I want to pause and resume a track, so that I can take a break without the track restarting from the beginning (resuming continues the transfer, plays from memory, or re-acquires at the same point).
25. As a listener, I want to set the volume, so that I can control the level.
26. As a listener, I want to see the track playing, which peer is serving it, and its quality (FLAC/MP3), so that I know what I'm hearing.
27. As a listener, I want the client to keep a share ratio so I'm not treated as a leech, so that the network keeps serving me.
28. As a listener, I want the client to reconnect and re-sign-in if the server connection drops, so that my session survives a network blip.
29. As a listener, I want the next track to begin playing without a gap, so that my session flows (the client pre-acquires it while the current track finishes).
30. As a listener, I want tracks shown by a clean name, with duplicates of the same track grouped into one entry, so that I see the music, not a flat list of peer files.

## Implementation Decisions

**MVP scope (what ships now vs. deferred):**

- **In the MVP:** sign-in; text search; the Sources view; auto-selection with tier-drop; hi-res as the opportunistic top **Tier** (a full Tier now, not a special rule); head-buffer start; reactive re-selection; failed-peer memory; queue build/remove/persist; next-track advance; unavailability mark-and-skip + Retry; now-playing info; one-at-a-time; volume; reconnect/re-sign-in; sharing via a local folder (A) + in-memory baseline (C); pause/resume without restart; warm-next / gap-less advance; clean grouped display names.
- **Deferred (not in the MVP):** previous-track navigation; capping our own upload while streaming; a save-to-disk / offline-library feature (a separate re-opening of ADR-0003, not a toggle here).

**Platform & stack (ADR-0004):**

- **Rust core + Tauri 2.** The core — v157 protocol client, pure Selection, streaming pipeline (head-buffer, live-throughput monitoring, mid-stream re-selection), FLAC/MP3 decode — is one Rust library that runs unchanged on all five targets; the UI is web tech in a Tauri 2 shell. We ship **Windows first**; iOS/Android/macOS/Linux follow on the same core.
- **Mobile is best-effort, not parity.** Local-folder sharing and any future save are sandboxed away on iOS/Android, so there the client is in-memory-sharing-only and is weaker, not equivalent, to desktop.
- **Credentials** live in the OS keychain via the `keyring` crate; a plaintext config is only a documented last resort behind an explicit flag.

**Modules (and the boundaries between them):**

- **Network boundary** — the single seam to the Soulseek network, targeting the v157 protocol (ADR-0002). Exposes the client-side operations — sign-in with credentials; search, which returns a list of **Sources**; and open-stream, which yields a live byte stream for a chosen **Source** — and the serve surface used to be a peer: answering other peers' transfer requests from a designated local folder (A) and from in-memory-recent **Track**s (C) (ADR-0005). In production this is the real protocol client; in tests it is faked.
- **Source catalog** — normalizes raw search results into the domain's **Source** (the track's identity, its **Tier**/format, the peer, its advertised rate, upload-slot status, and queue length).
- **Metadata service** — resolves a **Track**'s canonical display name and identity. The identity key is the normalized display name (works offline); a cached MusicBrainz **MBID** refines it where available (disambiguating same-name-different-song). Uses **MusicBrainz** (primary: names, IDs, album→track structure) and the **iTunes Search API** (secondary: clean names), both fully **advisory** — every call degrades to offline filename normalization, and the app is fully functional with the API down. Caches filename↔MBID↔canonical-name (non-media app state, so ADR-0003 permits persisting it).
- **Selection** — a pure step that, given the candidate **Sources** and a track's bitrate need, returns the chosen **Source**. It is where ADR-0001 lives: the best quality **Tier** that is **Streamable**, ranking within a tier by likely sustained speed. It has no access to the network, so it is fully deterministic.
- **Streaming pipeline** — opens the chosen **Source**'s byte stream, holds audio in a bounded RAM buffer (the full track up to a hard cap, else a rolling tail), hands decoded-ready audio to the player, monitors live throughput, and triggers a re-Selection when the stream falls behind. Owns pause/resume (continue → play-from-RAM → re-acquire at offset) and the warm-next pre-acquire of the next **Track**.
- **Player** — a thin output boundary the pipeline calls to play, stop, and signal completion. In production it is the audio output; in tests it is a recording sink.
- **Playback controller** — owns the listener-facing interaction model: search, building the Queue, and playing/advancing it. It is the top of the system.
- **Queue** — the ordered list of **Track**s to play. Non-media app state, so it may persist (ADR-0003), alongside settings and the metadata cache.

**Architectural decisions:**

- **Selection is isolated and pure.** The network never reaches into selection; selection is a function of a list of **Sources** and a bitrate need. This keeps the heart of the product (ADR-0001) trivially testable in isolation and stops the protocol client from leaking into the ranking logic.
- **Streamability is judged twice.** Once up front from the **Source**'s advertised rate, slot, and queue versus the track's bitrate need (the fast path), and again continuously from live throughput (the reactive path). A **Source** that was chosen can still be dropped if it turns out to be too slow.
- **Tier order: hi-res above lossless above lossy.** **Tiers** rank hi-res > lossless (FLAC) > lossy (MP3). Hi-res is a full top **Tier**, selected only when it itself is **Streamable** (i.e. fast enough) — opportunistic, never a requirement; the product promise is lossless. This subsumes the old "hi-res bonus" special case.
- **Memory-only media (ADR-0003 holds).** The pipeline holds audio bytes only in RAM and never writes to disk. Consequence for pause/resume: there is no *persisted* position, so resume is (1) continue the live transfer, (2) play the remainder already in RAM, or (3) re-acquire a fresh **Source** and request the transfer from the pause offset — none of which persist media.
- **One seam, two fakes.** Everything the tests need to fake lives behind the network boundary (plus a fake metadata service for names/IDs), with a recording player as the assertion sink. Selection is pure and needs no fake.
- **Share to be served (ADR-0005).** Sharing is first-class and prominent (a designated local folder, desktop-first) with an in-memory baseline (C), and there is no leech-first default — because the network penalizes non-sharers hardest on the FLAC/hi-res this client targets.
- **Warm-next.** In the final window of a track, pre-acquire and head-buffer the next **Track**'s best **Source**, then hand off on completion (falling back to normal selection). This is about our *downlink* priority and is in the MVP; the separate "cap our own *upload*" story is deferred.

**Specific interactions:**

- Search → catalog **Sources** → select the best **Streamable** **Source** → open its stream → build the head-buffer → play → monitor → (on stall) re-select the next best **Streamable** **Source** and resume.
- In the final window of a track, warm-next: pre-acquire the next **Track**'s best **Source** and build its head-buffer, then hand off on completion.
- On track completion, select and stream the next **Track** in the Queue (auto-advance).
- **Pause** stops consumption; the buffer holds the remainder (full track, or its tail). **Resume**: (1) if the live transfer is still alive, continue it; (2) else play the remainder from RAM; (3) else re-acquire a fresh **Source** at the pause offset. A break never restarts the track.
- When no **Source** is **Streamable** (even MP3), the **Track** is marked *unavailable* in the Queue (position kept), the failed **Sources** are remembered so they aren't retried, playback advances to the next **Track**, and a user-triggered **Retry** re-runs a fresh search + Selection. No automatic retries.

## Testing Decisions

- **What makes a good test:** assert only what the listener would observe — which **Source** was chosen, whether playback started, when a re-selection happened, whether pause/resume preserved the position, whether the next track warmed and the hand-off was gap-less, and whether the track completed or was reported unavailable. Do not assert on internal buffer sizes or private state beyond what is externally observable.
- **Modules tested:** Selection (direct and deterministic — a fixed candidate list and bitrate need to an exact expected **Source**, pinning ADR-0001 including the tier-drop and the hi-res-as-top-tier rule); the streaming pipeline and playback controller (driven against a fake network, a fake metadata service, and a recording player, covering head-buffer start, reactive re-selection, pause/resume position preservation, warm-next hand-off, unavailability mark-and-skip + Retry, and queue auto-advance).
- **Prior art:** none — this is a greenfield repo, so the fake network, fake metadata service, and recording player established here become the shared test harness. Because they sit at the network and metadata seams, future tests reuse the same fakes.

## Out of Scope

- A first-class **Album** concept; an album is simply its **Track**s queued in order.
- Browsing a specific peer's shared files; text search is the discovery path.
- Simultaneous playback of more than one **Track**.
- A local library, offline playback, or any persisted audio (ADR-0003) — including a save-to-disk / offline-replay feature, which would be a separate re-opening of ADR-0003, not a toggle in this spec.
- Previous-track navigation, and capping our own upload while streaming — both deferred past the MVP (see MVP scope above).
- The legacy v156 network (ADR-0002).
- Real-time verification of "fake FLAC" (a mislabeled low-quality file); an accepted limitation, because true-lossless can't be cheaply confirmed while streaming.
- A CDN or streaming-service fallback; that is a different product.

## Further Notes

- The single-source nature of Soulseek (no swarming) caps consistency: a track with no fast, free-slot peer may have no **Streamable** **Source**, and that surfaces as "unavailable" rather than as a slow, stuttering stream. This is a property of the network, not a defect in the design.
- Tunables to be set during implementation (intentionally left un-fixed by this spec, and **implementation defaults, not user-facing settings**, in the MVP): the head-buffer size, the full-track buffer cap (default 512 MB) and rolling-tail size (default 64 MB), the stall-detection threshold and window, the "comfortably exceeds bitrate" headroom multiplier, the re-selection cooldown, the warm-next window (default ~30 s), and the MusicBrainz request-rate budget.
- This spec is ready for implementation; the five ADRs and the project glossary are the authoritative reference for vocabulary and decisions.
