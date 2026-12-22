# Cyber Security Tips 2026

A short talk on staying safe online for non-technical people, in German, English and Italian. Built with [Slidev](https://sli.dev).

Live: https://christianf88.github.io/security-tips/

## Languages

Every slide has a DE | EN | IT switch in the top right corner; the choice is kept for all slides. A link can preset the language, which is what the three QR codes on the first slide do:

- https://christianf88.github.io/security-tips/?lang=de
- https://christianf88.github.io/security-tips/?lang=en
- https://christianf88.github.io/security-tips/?lang=it

## Run locally

```bash
bun install
bun run dev
```

## Edit

- `slides.md` holds all slides. Text is written once per language as `<span lang="de">…</span><span lang="en">…</span><span lang="it">…</span>`.
- `style.css`, `layouts/reveal.vue` and `global-top.vue` hold the look and the language switch.
- Pictures are in `public/assets/`. The QR codes there encode the live address above; regenerate them if the address changes.

## Publish

Every push to `main` builds the deck and publishes it to GitHub Pages (`.github/workflows/build.yml`).

The 2024 version of this talk was a reveal.js deck; it is in the Git history before the `slidev-2026` branch was merged.
