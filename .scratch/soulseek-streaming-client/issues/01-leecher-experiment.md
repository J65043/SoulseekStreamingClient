# Research: Does leeching (no shared files) actually degrade service for FLAC/hi-res?

`Type: research`
`Status: open`
`Blocked by:` (none)

## Question

If a client shares nothing (a "leecher"), how much does its ability to obtain a **Streamable** **Source** degrade — specifically for FLAC/hi-res content from free-slot and high-tier peers — compared to a client that shares a modest local library?

## Why it matters

ADR-0005 commits us to a prominent share (A) + in-memory baseline (C) and no leech-first default, on the strength of community priors. This experiment converts that prior into measured numbers and validates (or refutes) the default posture before it calcifies.

## Known prior (community evidence)

- "Share nothing and Soulseek technically works and practically crawls." (slskd/seedbox guide)
- "Most active users ban leeches automatically." (codegenes 2026 guide)
- "…getting banned by high-tier sharers can cut you off from certain files or file types (FLAC, etc.) completely." (cogipas)
- "…aim to share at least 50 GB of music if you plan to download regularly." (codegenes 2026 guide)

## Hypothesis

Non-sharers are deprioritized or banned by free-slot and high-tier peers, disproportionately for FLAC/hi-res, so a leech-only client underperforms on exactly the content this product targets.

## Suggested method

Build the minimal network-boundary client twice, otherwise identical:
1. **Run A (leecher):** empty share tree.
2. **Run B (sharer):** one modest shared folder (≥ a few hundred MB of music).

For each run, against the live network, repeat searches + streams over a fixed FLAC-heavy tracklist and record:
- free-slot grant rate (how often a free-slot peer actually serves us)
- average queue position
- stall / timeout rate
- auto-ban or "you are not sharing" messages received

## Definition of done

A short written comparison (leech vs. share) with the four metrics above and the same tracklist, enough to confirm or refute the prior and to set the default sharing posture.

## Comments

_(append)_
