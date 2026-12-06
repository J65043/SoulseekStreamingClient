# Never persist audio media

We **Stream** every **Track** live from a **Source** and never write the audio to disk. This is a deliberate product boundary: the app is a player, not a library — it keeps no on-disk collection and offers no offline replay. App state that is not media (settings, and the user's ordered list of **Track**s) may persist.

**Consequences**: a **Track** is replayed only by re-acquiring it from a **Source** (re-search), so availability always depends on the live network. We traded offline access and a growing library for a zero-storage, always-fresh model.
