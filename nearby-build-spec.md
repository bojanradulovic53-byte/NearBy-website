# NearBy — Build Spec

A web-based (browser, responsive) dating/connections platform. No traditional
sign-up — phone OTP verification only, then a lightweight session-based
profile. Marketplace-style browsing (grid + map). Casual, warm, playful tone.
Not an app (yet) — app version is a future phase if traffic/monetization
justify it.

---

## 1. Core concept

- Users verify once via phone OTP (no email, no password).
- After verification, they get a persistent session/profile tied to their
  phone number (so it survives across devices if they re-verify).
- Users build a lightweight profile: optional photos, short bio, tags,
  general area.
- Browsing is marketplace-style: a grid of profile cards, with a map view
  toggle.
- Messaging is open (no mutual-match requirement) — anyone can send a first
  message (capped length), and the recipient decides whether to reply.
- Reporting/blocking is built in from day one, with a weighted auto-suspend
  system pending human review.

---

## 2. Tech stack (suggested — adjust freely in Claude Code)

- **Frontend**: Next.js (React) — SSR/SEO benefits matter since this is
  web-only and growth depends on search/shareability, not an app store.
- **Styling**: Tailwind CSS, using the design tokens in section 6.
- **Backend**: Next.js API routes or a lightweight Node/Express service.
- **Database**: PostgreSQL (profiles, messages, reports) — a hosted option
  like Supabase or Neon is a reasonable starting point.
- **Phone OTP**: Twilio Verify or a similar SMS OTP provider.
- **Image moderation**: an automated moderation API (e.g. AWS Rekognition
  moderation, Google Cloud Vision SafeSearch, or Sightengine) to auto-screen
  uploaded photos for nudity before they go live.
- **Payments**: Stripe (web checkout, subscriptions for freemium features).
- **Ads**: Google AdSense, responsive ad units.
- **Maps**: Mapbox or Google Maps JS API, with location fuzzing applied
  server-side before coordinates are ever sent to the client (see section 4).

This stack is a starting recommendation, not a requirement — Claude Code can
propose alternatives if there's a reason to.

---

## 3. Site structure / pages

1. **Landing / Home** — hero, value prop, phone OTP entry point, "how it
   works" steps (see section 7 for copy).
2. **Onboarding** — OTP verification → build profile (photos, bio, tags,
   area).
3. **Browse / Discover** — grid view (default) + map view toggle, filters
   (age range, distance, tags).
4. **Profile view** — expanded profile when a card is opened.
5. **Messages** — message requests (from non-matched users) separate from
   active conversations.
6. **My Profile** — edit photos, bio, tags, visibility.
7. **Settings** — notifications, block list, delete profile/data, read
   receipts toggle (paid feature — see section 8).
8. **Safety / Report** — accessible from every profile and every chat, not
   buried in settings.
9. **About / How it works** — explains the no-signup model and moderation
   approach, builds trust.

---

## 4. Feature details

### Verification & profile (no traditional sign-up)
- Phone number + OTP is the only verification step. No email, no password.
- Session persists via the phone number as the durable key (with a
  device/browser token for convenience between visits).
- Profile fields:
  - Photos: 0–6, fully optional.
  - First name or nickname (no surname).
  - Age (self-declared at OTP step).
  - Bio: 150 character limit.
  - Tags (multi-select, visible on card): New friends, Something casual,
    Relationship, Drinks/activity partner, Not sure yet.
  - General area/neighborhood (auto-filled from location, editable).
- Photo rules: no nudity or explicit content. Automated moderation on
  upload; anything borderline goes to a manual review queue. Face photos
  are optional, not required.

### Browsing
- **Grid view** (default): scrollable/paginated cards — photo (or
  placeholder), name/age, tags, distance. Filters at the top: age range,
  distance, tags.
- **Map view** (toggle): same profiles, pinned by fuzzed location (show
  neighborhood-level, not exact GPS — randomize within a few hundred
  meters for safety). Tap a pin → mini card → tap again for full profile.

### Messaging
- Open messaging — no mutual match required to send a first message.
- First message capped at 200 characters.
- Incoming messages from non-matched users land in a separate "Requests"
  inbox (like Instagram DMs) — not mixed into the main inbox.
- Once the recipient replies, the conversation moves to the main inbox.
- Read receipts: on by default, but users can toggle them off (this toggle
  can be a paid/premium feature — see section 8).

### Safety: reports & suspension
- Report reasons are categorized (e.g. harassment, fake profile,
  inappropriate photo, solicitation) — reason affects weighting.
- Reports from users who've actually matched/messaged count more than
  reports from users who only viewed the profile.
- Suggested starting thresholds (tune with real data later):
  - 3 reports with the same specific reason (e.g. 3x "harassment") →
    auto-hide pending review.
  - 5+ mixed-reason reports → auto-hide pending review.
  - Automated image screening can pull flagged photos immediately,
    independent of user reports.
- Auto-hide is temporary and pending a human review — not an automatic
  permanent ban, to avoid users being falsely "gamed" off the platform by
  coordinated false reports.
- Rate-limit reports per reporter (can't spam-report the same profile, and
  brand-new profiles can't mass-report immediately).
- Block/report accessible in one tap from any profile card, full profile,
  or chat.

---

## 5. Data model (starting point)

- **users**: id, phone_number_hash, created_at, status (active/suspended),
  age, area, last_active
- **profiles**: user_id, nickname, bio, tags[], photos[] (URLs +
  moderation status)
- **messages**: id, sender_id, recipient_id, body, sent_at, is_request
  (bool), read_at
- **reports**: id, reporter_id, reported_user_id, reason, weight,
  created_at, review_status
- **blocks**: blocker_id, blocked_id, created_at

(Claude Code should refine this schema as implementation details emerge —
this is a starting scaffold, not final.)

---

## 6. Branding & design tokens

**Name**: NearBy

**Palette**:
- Coral (primary/CTA): `#FF6B57` (hover/dark: `#E8503C`)
- Teal (secondary/map accents): `#2FC8B4` (dark: `#1FA695`)
- Gold (highlights/tags): `#FFB84D`
- Plum (primary text): `#3B2A4A`
- Plum Soft (secondary text): `#6B5A7A`
- Blush (background): `#FFEFE6`
- White: `#FFFFFF`

**Typography**:
- Display (headlines, wordmark): Baloo 2 (weights 500–800)
- Body/UI: DM Sans (weights 400–700)

**Logo**: a location-pin mark in coral, with a signature "pulse ring"
animation (used in the hero, loading states, and "someone new nearby"
notification moments). Two versions:
- Full lockup: pin + "NearBy" wordmark (site, marketing, email headers)
- Icon-only: pin shape alone (favicon, notification icon, loading spinner)

**Visual style**: rounded corners, soft shadows, warm and playful — not
corporate/clinical. Reference mockup: `nearby-branding-concept.html`
(already generated, includes hero, palette strip, sample browse grid, and
type specimen).

---

## 7. Landing page copy (locked)

**Hero**
> Say hey, NearBy.
> Real people, close by — no forms, no fuss. Verify once, build your
> profile, start browsing in under a minute.

Buttons: **Start browsing** / **See how it works**

**How it works**
1. **Verify once** — just your phone number, nothing stored beyond that.
   No email, no password to remember.
2. **Build your vibe** — add a photo if you want (or don't), write a line
   about yourself, pick what you're open to.
3. **Browse & say hi** — grid or map, your call. Message anyone — they
   decide if they reply.

**What are you looking for?**
> Everyone's here for something different, and that's the point. New
> friends, something casual, a real relationship, a plus-one for drinks —
> just pick your tags and let people know without a whole essay.

**Safety**
> You're always in control. Block or report anyone in one tap. We review
> flagged profiles fast, and photos are automatically screened before they
> go live.

**Footer tagline**
> NearBy. Find someone, your way.

---

## 8. Monetization (v1 scope)

- **Display ads**: Google AdSense, responsive placements (e.g. every 8–10
  cards in the grid feed). Flag: dating content sometimes gets rejected by
  AdSense review — have a backup plan (Ezoic, Mediavine, or another
  general-audience ad network) in case AdSense declines.
- **Freemium features** (via Stripe web checkout — no app store cut since
  this is web-only):
  - **Boost** — temporarily raise profile placement in grid/map for a set
    number of hours.
  - **See who liked/messaged you** — without opening each profile
    individually.
  - **Unlimited first messages** — if free tier has a daily cap on
    outbound first messages, paid removes it.
  - **Read receipts toggle** — free users get default behavior; paid users
    can turn read receipts off.
- **Future phase (not v1)**: local sponsorships/partnerships (e.g. bars,
  event spaces sponsoring the "Drinks/activity partner" tag or getting
  featured placement) — revisit once there's real usage data and a
  specific city/market to anchor it to.

---

## 9. Explicitly out of scope for v1

- Native mobile apps (iOS/Android) — web-only for now; app is a future
  phase if traffic and monetization justify it.
- Local/city-specific visual branding — brand is designed to be portable
  across markets from day one (global rollout, not HK-only).
- Sponsorship monetization — phase 2.
- Advanced filters beyond age/distance/tags — phase 2.

---

## 10. Notes for Claude Code

- This spec reflects product decisions already made through a planning
  conversation — treat sections 1–9 as settled direction, not open
  questions, unless something is technically infeasible as described (flag
  it if so, and propose an alternative).
- The branding mockup file `nearby-branding-concept.html` shows the
  intended visual direction (palette, type, card style, pin logo/pulse
  animation) — use it as a direct visual reference when building the real
  site.
- Legal/compliance note: this is a general dating/connections platform,
  not an explicit adult content site. Keep photo moderation, reporting, and
  age-appropriate framing in place throughout — these aren't just UX nice-
  to-haves, they're part of why this product is viable to run and monetize
  responsibly.
