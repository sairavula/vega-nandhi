# vega-nandhi

A small personal developer project built on the Reddit Devvit platform.

## What it does

The app runs as a scheduled background job inside Reddit's Devvit runtime. Every interval, it fetches a small batch of recent and hot posts from a few subreddits I personally follow and counts occurrences of `$`-prefixed symbols mentioned in post titles and bodies.

The aggregated counts are HMAC-signed and POSTed to a private server I run for personal data analysis.

## What it does NOT do

- It does **not** store, log, or transmit any user-level data, comments, votes, or PII.
- It does **not** post, comment, vote, modify, or interact with any subreddit content.
- It does **not** display anything to Reddit users — no custom posts, no menu items, no UI.
- It is **not** a commercial product, paid service, or user-facing application.

## Data handled

Per scheduled run, the only data that leaves Reddit is an aggregate per-symbol count for the configured subreddits. Reddit post IDs are included for audit purposes only; no post bodies, no usernames, and no comment data are transmitted.

## Network

Outbound HTTPS only, to a single allowlisted destination owned by the developer. All requests are HMAC-SHA256 signed.

## Author

Personal project — single developer, no external collaborators.
