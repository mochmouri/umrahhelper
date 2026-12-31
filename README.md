# Umrah Helper | دليل العُمرة

A step-by-step Umrah companion for iOS and the web, built by a Muslim for Muslims.

**Live web app:** https://mochmouri.github.io/umrahhelper/

---

## What it does

Umrati guides you through every ritual of Umrah in order:

1. **Miqat Prep** — Ihram rules, dos & don'ts
2. **At the Miqat** — Niyyah, Talbiyah, entering the Masjid
3. **Tawaf** — 7-lap tracker with timing, Black Stone and Yemeni corner checkpoints, lap-specific adhkar, Idtiba' reminder for men
4. **Sa'i** — 7-round tracker with timing, Safa/Marwa duas, jogging reminder for men
5. **Tahleel** — Hair cutting instructions, Ihram lifted

**Additional features:**
- Bilingual Arabic / English — follows device language automatically
- Full Umrah history with per-lap and per-round breakdowns
- Works completely offline
- No account, no sign-up, no data collected

---

## Tech stack

| Layer | Technology |
|-------|-----------|
| Web app | React 19, TypeScript, Vite, Tailwind CSS |
| iOS app | SwiftUI, iOS 17+ |
| Deployment | GitHub Pages (`gh-pages` branch) |

---

## Development

```bash
npm install
npm run dev
```

Build and deploy to GitHub Pages:

```bash
npm run build
npx gh-pages -d dist --repo git@github.com:mochmouri/umrahhelper.git
```

---

## Project structure

```
src/
  stages/       # Stage0–Stage5 screen components
  views/        # About, Adhkar, History views
  context/      # UmrahContext — global state and reducer
  data/         # strings.ts (bilingual), duas.ts, adhkar.ts
  components/   # Shared UI components
ios/
  UmrahHelper/  # SwiftUI iOS app (mirrors web features)
public/
  privacy.html  # Privacy policy
```

---

## Privacy

The app stores all data locally on-device. No tracking, no analytics.
See the full policy at: https://mochmouri.github.io/umrahhelper/privacy.html
