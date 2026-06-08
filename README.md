# Sprout — Merchant Event Ticketing Portal

A web portal for event organizers (vendors, summer camps, recurring-event hosts) to create and sell tickets to kids' events on the Sprout platform — no separate website needed.

This repo contains the **front-end design prototype** (a single, self-contained HTML file). It is the design hand-off — there is **no backend or logic** behind it yet. It defines the screens, fields, and flows the production app needs to implement.

🔗 **Live preview:** https://sprout-merchant.pages.dev

---

## What's in here

```
index.html   ← the entire portal (HTML + CSS + vanilla JS, no dependencies)
README.md    ← this file
```

Open `index.html` in any browser — no build step, no install.

---

## Screens & flows implemented

### Auth & onboarding (4 steps)
1. **Login** — email + password
2. **Create account** — email, password, confirm
3. **Business details** — contact person (name, phone), business (name, type, website, bio), full mailing address (street, suite, city, state, ZIP, country)
4. **Banking** — account holder, routing/account number, bank, payout currency

### Main app (left sidebar nav)
- **Dashboard** — KPI cards + activity
- **Sales & Analytics**
- **Create Event** — type picker → three forms:
  - **One-time event** — name, date/time, venue, category, age range, capacity, ticket price, early-bird price
  - **Recurring event** — frequency, day picker, repeat-until, per-session capacity/price
  - **Summer camp** — multiple sessions/weeks, age groups, early-bird %, multi-week bundle %, sibling discount
- **My Events**
- **Ticket Buyers** — who bought tickets, per event
- **Payouts**
- **Account Settings** — profile, business, banking, notifications, password, danger zone

### Event images (on all three event forms)
- **Upload mode** — multi-image grid (cover badge, up to 8 photos, remove)
- **Generate with AI mode** — prompt field (auto-filled from title/description) + style presets → 4 generated cover options to pick from

---

## Notes for the developer

- **Single-file prototype.** All markup, styles, and interactivity live in `index.html`. View-switching uses `display:none/block` toggling via small JS functions (`showView`, `showAuth`, `showApp`, `showSettingsPanel`).
- **The AI image generation is simulated** — clicking *Generate* shows a loading state then reveals placeholder gradient tiles. Wiring a real image model (e.g. prompt → image API) and actual file upload is a backend task.
- **No persistence / validation / auth** — all fields are pre-filled sample data to show layout and copy. Forms don't submit anywhere.
- **Design tokens** are CSS custom properties at the top of the `<style>` block:
  `--green: #2d5c2e`, `--green-mid: #3d7a40`, `--bg: #f0ede6`, `--surface: #ffffff`.
- Fonts: Google Fonts (Playfair Display + Jost).

This is intended as a **visual + interaction spec**. Use it to lift the exact fields, copy, layout, and flows when building the real (data-backed) portal.

---

_Design by Ahmad Fauzan · Sprout_
