# Kawan Sehat

A health website that adapts to the person using it, instead of asking them to adapt to it.

**Live:** [kawansehat.vercel.app](https://kawansehat.vercel.app)

![Kawan Sehat home page](docs/screenshot.webp)

Kawan Sehat was built as a team entry for the **UI/UX Competition IT CAS 2026** (theme: building digital spaces that are useful and inclusive). The interface is in Indonesian.

## How it adapts

The site has two independent layers of adaptation that can be combined freely.

**1. Age profile.** On first visit the user picks who is using the site: `anak` (child), `remaja` (teen), `dewasa` (adult) or `lansia` (elderly). The profile changes the illustrations, colour palette, tone of the copy and, on some pages, the whole layout. The health information stays the same; only the way it is presented changes.

**2. Accessibility preferences.** On top of any profile:

- larger text (several steps)
- high contrast
- text-to-speech for page content
- slots for BISINDO (Indonesian Sign Language) videos
- a simplified view
- reduced motion

Preferences are saved on the device and applied before the first paint, so the page never flashes in the wrong style.

## Features

- **Piko**, the mascot guide: a per-page tour that explains what is on the current screen, and **Tanya Piko**, a chat that answers common health questions by pointing to pages with cited sources. It never gives health numbers, diagnoses or doses, and emergency keywords show a `119` call button.
- **Health info** pages (for example dengue fever), with content written per profile.
- **Nutrition and body check** (`/cek-gizi`): BMI, daily nutrition needs and food values. Every number comes from an official source (Kemenkes AKG 2019, WHO growth references, Permenkes 2/2020, PGS 2014) and each page cites it. The method changes with age, and calorie targets are hidden for children and teens.
- **Puskesmas queue booking** with a digital ticket, and an online consultation option that can request a sign-language interpreter.
- **Medication reminders** for yourself or a family member.
- **Emergency page** with a one-tap `119` button, reachable from the header on every page.
- **Dengue quiz for kids**, based on the Ministry of Health's 3M Plus leaflet, with badges to collect.

All personal data (preferences, food log, tickets, reminders) stays in the browser's `localStorage`. Nothing is sent to a server.

## Tech stack

- React 19 and React Router
- React Aria Components for accessible dialogs, menus and popovers
- Vite
- Plain CSS with design tokens: each profile and preference redefines CSS custom properties
- Vitest for the nutrition and chat logic
- ESLint with `eslint-plugin-jsx-a11y`, and pa11y-ci (axe + HTML_CodeSniffer) for accessibility audits
- Deployed on Vercel

## Getting started

Requires Node.js 20 or newer.

```bash
git clone https://github.com/hanwaa/kawansehat.git
cd kawansehat
npm install
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`).

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the build on `http://localhost:4173` |
| `npm run lint` | ESLint, including accessibility rules |
| `npm test` | Unit tests (Vitest) |
| `npm run a11y` | Accessibility audit of every route and profile (needs `npm run preview` running) |

### Trying a profile quickly

Query parameters override the saved preferences on load, which is handy for demos:

```
/beranda?profil=lansia&teks=sangat-besar&kontras=ya&isyarat=ya&gerak=ya
```

## Project structure

```
src/
├ prefs/          preference state, presets per profile
├ styles/         tokens.css (per-profile and per-preference variables), base.css
├ pages/          one folder or file per route
├ piko/           mascot button and the Tanya Piko chat
├ tour/           per-page guided tour
├ lib/            pure logic (nutrition, storage helpers) with tests
├ data/           nutrition tables transcribed from official sources
└ content/        health topic content, written per profile
docs/konsep.md    concept, problem background and sources (Indonesian)
public/docs/      user flow diagrams and low-fidelity wireframes
```

## Disclaimer

Kawan Sehat is a competition prototype. It is not medical advice, and the queue and consultation features are demonstrations, not connected to real health services.
