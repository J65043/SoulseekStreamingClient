# SoulseekStreamingClient

A peer-to-peer audio client that plays a **Track** pulled live from the Soulseek network: it picks the best **Source**, streams it for playback, and never persists the media.

## Language

### Playback

**Track**:
The identity of a piece of music the user wants to hear. A **Track** is not any single file: the same **Track** has many **Sources** across **Tiers**, and it is canonicalised by its display name — the title stripped of format, quality, and encoding detail.
_Avoid_: song, file, clip, album, download

**Source**:
A specific offering of a **Track** by one peer (Soulseek user). The same **Track** has many **Sources**, each in its own format and with its own current speed and availability.
_Avoid_: peer, host, node, file

**Stream**:
Playing a **Track** while its bytes are still arriving from a **Source**, without the media ever being written to disk.
_Avoid_: download, save-and-play

### Selection

**Selection**:
Choosing which **Source** to **Stream** a **Track** from: the best available quality **Tier** that is **Streamable**, ranking within a tier by likely sustained speed.
_Avoid_: picking, choosing, best source

**Tier**:
A rank of audio quality for a **Track**, highest first: hi-res, lossless (FLAC), lossy (MP3). A **Track** is streamed from the highest **Tier** that is **Streamable**. Hi-res is opportunistic — the product promise is lossless.
_Avoid_: quality, format, bitrate class

**Streamable**:
Of a **Source**: fast and available enough to sustain live playback of a **Track** without stalling. A **Source** that is not **Streamable** is treated as unavailable, and we drop to the next **Tier**.
_Avoid_: available, ready, working

### Session

**Queue**:
The user's ordered list of **Track**s, played one at a time. The only non-media app state that persists across sessions (ADR-0003).
_Avoid_: playlist, library, history
