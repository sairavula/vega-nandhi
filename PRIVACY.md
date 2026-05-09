# Privacy Policy — vega-nandhi

Last updated: 2026-05-08

## Overview

vega-nandhi is a personal developer project running on the Reddit Devvit platform. This document describes what data the app accesses and how it is used.

## Data the app accesses

The app reads publicly visible post titles and bodies from a small list of subreddits. It does this through Reddit's first-party Devvit API.

## Data the app stores

Inside Reddit's Devvit runtime, the app stores nothing persistently.

## Data the app transmits externally

Once per scheduled run, the app transmits an aggregate count of `$`-prefixed symbol mentions per subreddit to a single privately-operated server owned by the developer. The transmission also includes a small list of public Reddit post IDs (used for audit only).

The transmission contains:

- per-subreddit symbol mention counts (integers)
- per-subreddit positive / negative keyword counts (integers)
- a small set of public Reddit post IDs (max 5 per symbol)
- the timestamp of the run

The transmission does NOT contain:

- usernames or user IDs
- post bodies, titles, or comment text
- vote counts, awards, or moderation data
- any data attributable to any specific Reddit user

## Data sharing

The aggregated data is not shared, sold, or transmitted to any third party. It is used solely by the developer for personal data analysis.

## Retention

Aggregated counts on the developer's private server are retained for up to 14 days, then automatically purged.

## Security

All transmissions to the private server are HMAC-SHA256 signed and sent over HTTPS to an allowlisted domain.

## Contact

This is a personal project by an individual developer. For questions, contact the developer through their Reddit account.
