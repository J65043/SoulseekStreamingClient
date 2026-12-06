# Source selection is tiered by quality with a speed floor

We **Stream** a **Track** from the best quality **Tier** (hi-res above lossless/FLAC above lossy/MP3 — with hi-res opportunistic, admitted only when it passes the same streamability bar, and the product promise being lossless) that is **Streamable**, and within a tier we rank **Sources** by likely sustained speed (free upload slot, advertised average rate, low queue) rather than peak speed. We drop to a lower **Tier** only when no higher-tier **Source** can sustain live playback.

We optimise for *reliable, timely playback*, not *highest bit depth at any cost*: Soulseek is single-source (no swarming) and a peer's speed/queue is highly variable, so a slow FLAC is worse than a clean, fast MP3.

**Considered Options**: speed-first (fastest wins, FLAC only breaks ties); quality-first (always FLAC if it exists, however slow); a single weighted score. Rejected because they either ignore the streamability floor or force a slow FLAC over a working MP3.
