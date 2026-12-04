# 48TH Members CDN

Content Delivery Network (CDN) for BNK48 and CGM48 member profile photos, powered by jsDelivr. This repository serves as a centralized asset hub for developers building fan-made websites.

&nbsp;

## How to use

Use a two-part version number (`MAJOR.MINOR`) in the URL, e.g. `@5.1`. This pins a specific profile photo set while still receiving fixes (patch releases) automatically.

### Optimized Version: WebP format, 250x250px

`https://cdn.jsdelivr.net/gh/withmywish/48th-members-cdn@[MAJOR.MINOR]/optimized/[member name in lowercase].webp`

e.g. https://cdn.jsdelivr.net/gh/withmywish/48th-members-cdn@5.1/optimized/emma.webp

### Original Version: JPG format

`https://cdn.jsdelivr.net/gh/withmywish/48th-members-cdn@[MAJOR.MINOR]/original/[member name in lowercase].jpg`

e.g. https://cdn.jsdelivr.net/gh/withmywish/48th-members-cdn@5.1/original/emma.jpg

&nbsp;

## Versioning

Versions follow `MAJOR.MINOR.PATCH` and are based on which official profile photo set changes, not on events.

| Level | When | Example |
|---|---|---|
| MAJOR | BNK48 main profile set changes for the whole group (new single, album, or joint special single), or files of graduated members are removed | `v4.0.0` BNK48 6th Album, `v5.0.0` BNK48 & CGM48 Special Single |
| MINOR | Partial profile update for either group, such as a CGM48 single, a generation-specific profile, a special single, or new members added | `v4.1.0` CGM48 11th Single, `v4.2.0` CGM48 5th Generation Debut Song, `v5.1.0` CGM48 "สถานีเชียงใหม่ – Chiang Mai Station" |
| PATCH | Fixes or replacements of individual photos within the same set | `v4.0.2`, `v5.0.1` |

A new event that uses the same profile photos does not get a new release.

### Which version to use in your URL

| URL | Receives | Use when |
|---|---|---|
| `@5.1` (recommended) | `5.1.x` fixes only | You want a fixed profile set that does not change unexpectedly |
| `@5` | Latest `5.x.x` | You want partial profile updates automatically within the same BNK48 era |
| `@5.1.0` | Exact release, never changes | You need fully immutable assets |

A MAJOR release may remove files of graduated members. Check the release notes before moving your URL to a new major version.

&nbsp;

## Versions & Releases

Check the available versions, profile sets, and changed files at Releases:

https://github.com/withmywish/48th-members-cdn/releases

&nbsp;

## Disclaimer

All images are property of iAM (Independent Artist Management) and their respective agencies. This project is a community-driven tool for non-commercial use. Please use these assets responsibly.