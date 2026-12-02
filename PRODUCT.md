# Product

<!-- impeccable:product-schema 1 -->

> Written by `/impeccable init` on 2026-12-02 without a live interview. Facts come from this repository and are cited by path. Lines marked *(inferred)* are readings of that evidence, not confirmed answers; open items are marked **[unverified — ask Marius]**. Code comments refer to decision and build documents that are kept outside this public repository; they are not cited here.

## Platform

web

## Users

- Primary: whoever opens an internal Autonom meeting and wants one question to start it ("shows one ice-breaker question at a time to open internal meetings", `README.md`). **[unverified — ask Marius]** who that is in practice (meeting hosts, team leads, HR, anyone) and typical meeting size.
- Secondary: the meeting participants, who see the question on a shared screen in Present mode or hear it read from a phone (`src/components/PresentLayer.tsx`, `src/i18n.ts`: "Present" / "Ecran complet").
- Situation *(inferred)*: the first minute of a meeting, phone in hand or laptop on a projector; the copy addresses "this phone" (`src/i18n.ts`, `resetConfirm`) and an iPhone install hint ships (`src/components/InstallHint.tsx`).

## Product Purpose

Give a meeting a good first question quickly: one question at a time, drawn from a shuffled deck that does not repeat until it runs out, by category or from favourites (`src/state/deck.ts`, `src/types.ts`). Success *(inferred)*: the host gets a fitting question in seconds, and meetings open with a conversation instead of a status round.

## Positioning

*(inferred)* An in-house tool, not a generic icebreaker site: a curated, versioned Romanian and English question set with an editorial safety review for shared screens, in Autonom's own brand, with no accounts or tracking. **[unverified — ask Marius]**

## Operating Context

- Installable PWA at https://stv008.github.io/autonom-icebreakers/, offline after the first visit (`README.md`, `vite.config.ts` workbox precache).
- Content releases: versioned files in `public/data/`, activated by `public/data/manifest.json` (higher `releaseSeq` wins, checked by `sha256`); release inputs live in `content/release-*/`; scripts in `scripts/` validate and patch releases (`README.md`). Current release 2026.10.3: 479 active questions in 8 categories.
- Every push to `main` runs validation, tests and the build, then publishes `dist/` to GitHub Pages (`.github/workflows/deploy-pages.yml`). A post-build check fails the build if editorial provenance or `.md`, `.py`, `.xlsx` files reach `dist/` (`scripts/check-dist.mjs`).
- Internal working documents are kept local and out of git (`.gitignore`: `internal/`, `content/SOURCES.private.md`).

## Capabilities and Constraints

- Categories (`src/types.ts`): Me: Life & Dreams, Values, Personal Growth, Relationships, Professional, Curiosity & Play, Thinking & Decisions, Balance & Presence; plus "All questions" and "Favourites" scopes.
- Next / Back through an in-memory session history; favourites; restart or reshuffle when a deck is done (`src/i18n.ts`, `src/state/deck.ts`).
- Present mode: full-screen question, keeps the screen awake while presenting where the browser allows (`src/components/PresentLayer.tsx`).
- Keyboard: → or Space next, ← back, L language, F favourite, P present, Esc exit (`src/App.tsx`).
- Language: Romanian or English, defaulting from the browser language, switchable at any time (`src/state/storage.ts`).
- Update banner when a new version is available; About sheet shows content version, offline status and a local-data reset (`src/components/UpdateBanner.tsx`, `src/components/AboutSheet.tsx`).
- **Privacy:** no account, no analytics, no cookies; language, favourites and history stay on the device in `localStorage` (`src/i18n.ts`, `privacy`; `src/state/storage.ts`). Future work must keep it that way unless Marius decides otherwise.
- Reserved fields, not read at runtime yet: `presentationSafe` (editorial judgement for a future Present-mode filter, `content/release-2026.10.0/presentation-safety.json`) and `hu` (Hungarian text, empty for every question, `src/types.ts`). **[unverified — ask Marius]** whether a Hungarian edition or a presentation-safe filter is planned.
- Stack: React 19, TypeScript, Vite, `vite-plugin-pwa`, Vitest; Node 22.12+ (`package.json`).

## Brand Commitments

- Name: "Autonom Icebreakers"; product name "Icebreakers" in both languages (`index.html`, `public/manifest.webmanifest`, `src/i18n.ts`).
- Autonom Brand Book tokens only (`src/styles.css` header): Albastru Intens `#10069F` for chrome, selection and links; Verde Proaspăt `#00C65E` for the primary CTA with dark text; Albastru Luminos `#147BD1` for accents in dark mode; spark palette `#00C65E`, `#147BD1`, `#753BBD` (`src/motion.ts`).
- Typeface: Titillium Web 400/600/700, self-hosted (`public/fonts/`, `src/styles.css`).
- Official logos in `public/` (`logo-autonom*.svg`).
- Romanian first: the page and manifest declare `lang="ro"`.

## Evidence on Hand

- The question set itself (`public/data/`), bilingual.
- Logos, icons and fonts in `public/`.
- No usage data, feedback or testimonials exist in the repository; do not invent any.

## Product Principles

*(inferred from the code and README; confirm with Marius)*
1. One question at a time; nothing on screen competes with it.
2. Safe in front of a room: content shown on a shared screen must not push anyone into a personal disclosure.
3. Nothing leaves the device: no accounts, analytics or cookies.
4. Works anywhere, offline, after one visit.
5. Content ships as reviewed, versioned releases, never as ad-hoc edits.

## Accessibility & Inclusion

Observed, not a confirmed standard: full keyboard control, ARIA roles and labels across components, light and dark themes, `prefers-reduced-motion` respected with all motion finite and event-triggered (`src/styles.css`, `src/motion.ts`), and a dark-mode text accent chosen to keep AA contrast (`src/styles.css` comments). **[unverified — ask Marius]** whether to commit to WCAG 2.2 AA.
