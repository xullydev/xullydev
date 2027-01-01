# XULLY — Brand & GitHub Identity Reference

> Local draft only. Nothing has been created, registered, or published online.

## Identity

| Field | Value |
| :--- | :--- |
| **GitHub Username** | `xullydev` *(confirmed available via API check; verify at signup)* |
| **Display Name** | `XULLY` |
| **Brand Identity** | `XULLY — Cybersecurity Research & Development` |
| **Profile Headline** | `XULLY \| Cybersecurity Researcher & Developer` |
| **Profile Description (Bio)** | `Independent Security Research • OSINT • Network Security • Automation` |
| **README Signature** | `[XULLY@GITHUB] — Exploring the Digital Frontier.` |
| **Registration Email** | `koyunpolat070@gmail.com` *(keep private in GitHub settings; omitted from public README & SVGs)* |

## GitHub Username Availability Check

Checked directly against `https://api.github.com/users/<handle>` on `2027-01-01`:

| Handle | HTTP Status | Status |
| :--- | :--- | :--- |
| `xully` | `200` | **Taken** |
| `0xully` | `200` | **Taken** |
| `xully-sec` | `404` | **Available** *(Recommended)* |
| `xullydev` | `404` | **Available** |
| `xullysec` | `404` | **Available** |
| `xully-rd` | `404` | **Available** |

> Final availability is confirmed by GitHub during account signup/rename.

## Visual System (Dark Terminal)

| Token | Hex | Usage |
| :--- | :--- | :--- |
| Void Black | `#090B0D` | Primary canvas & banner background |
| Charcoal Surface | `#0C1013` / `#0F1316` | Cards, panels, container fill |
| Border Slate | `#1E252B` | Subtle 1px frames & chrome dividers |
| Muted Text | `#6F7D8B` / `#7E8B97` | Keys, labels, metadata |
| Primary Text | `#E6EDF3` | Wordmark, headings, primary values |
| Terminal Green | `#00E676` | Minimal accent (cursor, prompt, active node, rule) |

## Assets in This Folder

- [README.md](./README.md) — Draft GitHub profile README (no personal email or previous identity exposed)
- [assets/banner.svg](./assets/banner.svg) — Dark terminal header banner (`1200×320`)
- [assets/terminal-card.svg](./assets/terminal-card.svg) — Minimal `identity.json` terminal card (`1200×290`)
- [assets/avatar.svg](./assets/avatar.svg) — Square geometric `X` monogram emblem (`512×512`)

## Pre-Publish Approval Checklist

- [x] Confirm final GitHub username (`xullydev`)
- [x] Update `xullydev@github` prompt label inside `assets/banner.svg`
- [ ] Register / rename GitHub account as `xullydev` using `koyunpolat070@gmail.com` (enable **Keep my email addresses private** and **Block command line pushes that expose my email**)
- [ ] Set Profile Name (`XULLY`), Bio, and upload `assets/avatar.png`
- [ ] Approve [README.md](./README.md) and SVG assets before creating `xullydev/xullydev` (Public) repo and pushing files
