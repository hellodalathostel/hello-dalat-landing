# CONTEXT.md — hello-dalat-landing

> Read this file before every task in this repo.
> Source of truth: Hello Dalat Brain (Supabase). Last synced from Brain: 2026-12-08.
> If anything here conflicts with a task description, STOP and ask the owner. Do not guess.

---

## 1. What this is

- Public website for **Hello Dalat Hostel**: https://hellodalathostel.com
- Small private-room hostel in central Da Lat, Vietnam (8 rooms). Targets couples, solo travelers and small groups. Minimal, calm aesthetic.
- This repo is **separate** from the PMS. The PMS lives at `pms.hellodalathostel.com` in another repo. Never add PMS features here.
- Owner / product owner: Hieu. Every PR is reviewed by Claude (lead dev) and then approved by Hieu.

## 2. Stack

- Next.js 16 (App Router), deployed on Vercel.
- Supabase is used only as a **data source** (same project as the PMS). This repo must **never** create or alter tables, policies or functions. Schema changes belong to the PMS repo as migrations.
- Fonts: **Fraunces** (headings, variable axes opsz/SOFT/WONK) and **Inter** (body), loaded with `next/font/google` (self-hosted, no CDN link).
- Room data and prices come from the DB through `getRooms()` (async Server Component, `revalidate = 3600`). **Never hardcode prices.**
- Content flags live in `lib/content.ts`.

## 3. Design system

### Colors

| Token | Hex | Use |
|---|---|---|
| Pine | `#2D4A3E` | Primary dark, accent text on light backgrounds |
| Pine dark | `#1a2e26` | Text on gold CTA buttons |
| Cream | `#F7F3ED` | Main light background |
| Gold | `#C8A96E` | **Only** CTA button backgrounds and thin divider lines |
| Muted text | `#666` | Secondary text on cream (5.19:1, passes) |
| Logo green | `#2BB459` | Exists only inside the logo files. Not a UI color. |

### Contrast rules (WCAG audit, 2026-11-13)

- Gold on cream (2.03:1) or white (2.24:1): **fails**. Never use gold as a text color on light backgrounds.
- White text on gold: **fails**. Text on gold buttons is pine dark (6.40:1).
- Gold on pine (4.33:1): only for large text or UI elements. Small text (<18px) on pine uses cream.
- `#888` on cream (3.21:1): **fails** for small text. Use `#666`.
- Re-check hero contrast when `HAS_PHOTOS` is turned on (real photos behind the text).

### Logo

- Official files: `public/brand/svg/` → `badge-light`, `badge-dark`, `logo-for-light-bg`, `logo-for-dark-bg`.
- Nav: 44px badge, with "Hello Dalat" text on desktop. Hide the text at ≤640px.
- Footer: `logo-for-dark-bg`, 120px wide.
- Favicon and OG image are made from the badge.
- **No logo in the hero.**

## 4. Guest-facing facts (website copy must match these exactly)

All website copy is **English**: professional, warm, minimal emoji.

- **Address:** 33/18/2 Phan Dinh Phung, Ward 1, Da Lat
- **Google Maps:** https://maps.app.goo.gl/fKWDDgJ1MxpXrW8eA (use in FAQ and contact strip)
- **Phone / Zalo:** 0969 975 935
- **Email:** hellodalathostel@gmail.com
- **Check-in / check-out:** check-in from 14:00, check-out before 12:00 (flexible if the guest messages ahead).
- **Breakfast:** included in all room rates, served daily 07:00–09:30.
- **Parking:** free motorbike parking for in-house guests only. **No car parking.**
- **Payment:** cash (VND) or Vietnamese bank transfer at check-in.
- **Direct booking:** the guest sends the form, and we confirm by phone/Zalo within a few hours. No prepayment is needed to request.
- **Cancellation (direct bookings):**
  - Cancel less than 3 days before check-in: no refund.
  - Cancel 3–7 days before check-in: 50% refund.
- **Airport:** no shuttle bus from Lien Khuong airport. The taxi counter in arrivals costs about 180,000–250,000 VND. The hostel can arrange a private transfer on request.
- **Tours:** guests book tours **through the hostel**. No external links and no third-party names on the tours section.

If a task needs a fact that is not listed here (a new amenity, a price, a policy), **ask the owner**. Do not invent it.

## 5. Booking form flow (do not break)

- Route `/api/booking`: Zod validation on the server, then insert into `booking_requests` with the anon key (RLS policy `anon_insert_booking_request`).
- The DB rejects the insert unless all of these hold, so client and Zod validation must match them:
  - `status = 'pending'`
  - `name`: 1–200 characters
  - `phone`: 5–40 characters
  - `email`: ≤320 characters
  - `note`: ≤2000 characters
  - `check_in >= today - 1`
  - `check_out <= check_in + 90 days`
- After success, show "Request sent!" only. No VietQR or payment step.
- The anti-spam rate limiter and honeypot must stay.
- Keep the ICT (Asia/Ho_Chi_Minh) timezone handling for dates.
- New-request notifications should hang off the **DB table (trigger)**, not the `submit-booking-request` Edge Function (the landing page does not call it).
- Unverified: `app/api/booking/route.ts` may still contain an old `notifyTelegram` helper. Check before touching notifications, and report what you find.

## 6. Feature flags and pending items

| Flag / item | State | Flip only when |
|---|---|---|
| `HAS_PHOTOS` | false | Owner supplies real photos |
| `SHOW_TESTIMONIALS` | false | Three real Booking.com reviews are provided |
| `BOOKING_SCORE` | empty | Owner gives the current score |

## 7. Rules for AI agents (Claude Code, Codex, Gemini/Antigravity)

1. Work on a **new branch** and open a **PR**. Never push to `main`.
2. One task = one PR. Keep diffs small and focused, with no unrelated refactors.
3. The PR description must cover:
   - what changed
   - how you tested it
   - anything you were unsure about
4. Before opening the PR, `npm run build` and lint must pass.
5. Never commit secrets, `.env*` files or keys. Never print env values.
6. Do not add new dependencies without saying why in the PR.
7. **Photos:** never use AI to change what a room looks like (adding furniture, enlarging space, changing the view). Light and color correction only. AI-generated images are allowed only for clearly illustrative or promotional graphics.
8. Do not touch Supabase schema, RLS or Edge Functions from this repo.
9. If the task is ambiguous or needs a fact not in section 4, stop and ask. A clear question beats a wrong PR.

### Owner approval is always required for

- Anything in the booking form or `/api/booking`
- Changes to policies, prices or contact info shown on the site
- Flipping feature flags
- Domain, DNS or Vercel settings

Copy tweaks and small UI fixes can be merged after CI passes and Claude has reviewed them.
