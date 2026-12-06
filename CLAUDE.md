# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A GitHub profile repository (`NHKritDat/NHKritDat`): GitHub renders `README.md` on the owner's profile page. There is no application code, build, linter or test suite. Changes go live once they reach `main`.

## How the README is assembled

`README.md` is hand-written apart from one generated animation, made by the only workflow in `.github/workflows/`:

- **`breakout.yml`** (every 12 hours, manual, and on every push to `main`) runs `cyprieng/github-breakout` twice, once with a dark and once with a light purple palette (with custom colors the action writes a single `custom.svg`, so each theme needs its own run). It pushes `breakout-dark.svg` and `breakout-light.svg` to the separate `output` branch, replacing what was there. The README's `<picture>` element loads them from `raw.githubusercontent.com/.../output/`, so the files are not on `main` and `output` must not be deleted.

Everything else (typing banner, badges, stats cards, the WakaTime card and total-time badge, tech icons) is an image from an external service configured through its URL query string. The stats cards use a custom Vercel deployment, `github-readme-stats-omega-seven-10.vercel.app`, not the public `github-readme-stats` instance. The WakaTime card and badge read public all-time stats for WakaTime user ID `0031843a-18a0-4fd3-90ae-865b2396a61d`, so they need "Display code time publicly" and "Display languages publicly" kept on in WakaTime settings. The free WakaTime plan has no custom username, so the ID stands in for it.

`assets/bar_graph.png` is not referenced by the README; it is left over from the removed waka-readme workflow.

## Working here

- Trigger the breakout workflow manually with `gh workflow run breakout.yml`.
- The README is bilingual and aimed at recruiters: headings are `English · Tiếng Việt`, and each description has an **EN** and a **VI** paragraph. Change both together.
- Tech icons come from `skillicons.dev` (one image per row). Do not use devicon through jsDelivr: the package exceeds its 50 MB limit, so some icons return 403.
- Stats cards and the typing banner use `<picture>` with separate dark (`A371F7`) and light (`8054B3`) URLs; change both sources and the `<img>` fallback. Write commas in these URLs as `%2C`, because GitHub cuts `srcset` URLs at a literal comma. GitHub strips `<style>` and most inline CSS, so layout relies on HTML attributes such as `align`, `width` and `height`.
