# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is the GitHub profile repository of Daniel (`cunla`). It holds public marketing text in Markdown, with no code, build, or tests.

| File | Published at | How it gets there |
|---|---|---|
| `README.md` | https://github.com/cunla | Automatically: a push to `main` is live at once |
| `SPONSORS.md` | https://github.com/sponsors/cunla | By hand: Daniel copies each section into the GitHub Sponsors dashboard |

Because a push to `main` publishes the README, push only when Daniel asks.

## SPONSORS.md

- Each `##` section is one field in the Sponsors dashboard. The opening paragraph and the headings are notes for whoever does the copying, not published text.
- Only tiers with new wording are listed. The live page also has $250 and $1,000 tiers, so a tier missing from the file has not been removed.
- After changing this file, tell Daniel which fields need to be pasted into the dashboard.
- Tier perks are commitments to sponsors. Do not change prices or perks unless asked.

## README.md

- The technology badges at the end are shields.io images, grouped by area with a blank line between groups. Oracle, Valkey, DynamoDB, Dragonfly and Azure embed their logo as a base64 SVG in the URL, so avoid reading or rewriting those lines in full.
- The two download badges in "Open Source" update themselves. The numbers in the text beside them do not.

## Facts shared with other places

The same claims appear in several places. When one changes, check the others and report any that no longer match:

- FakeRedis and GitHub Actions Manager download counts: `README.md`, `SPONSORS.md` (FakeRedis only), and the company site, whose repository is `dsoftwareinc/landing-page`. Its `stats.json` is refreshed daily and is the easiest source for current numbers.
- Project descriptions, and the Django Commons role and package count: `README.md` and `SPONSORS.md`.
- Blog posts are at https://dev.to/cunla and are not kept in this repository.

Both files here use Daniel's own address for contact. The company site uses the info@ address instead.
