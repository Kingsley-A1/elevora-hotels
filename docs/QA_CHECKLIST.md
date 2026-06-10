# QA Checklist — Elevora Hotels

## Design system

- [ ] Soft cream background is used as the main page background.
- [ ] Midnight blue anchors header/footer/premium panels.
- [ ] Champagne gold is used only for refined primary actions and selected states.
- [ ] Deep teal is used only for availability, confirmed states, and trust signals.
- [ ] No random colours, neon colours, or LumaStay palette drift.
- [ ] Typography is calm, premium, readable, and consistent.
- [ ] Homepage copy is minimal and not cluttered.

## Product lifecycle

- [ ] Homepage shows hero, booking search, stats, featured rooms, experiences, testimonials, final CTA.
- [ ] `/rooms` lists all room options from mock data.
- [ ] `/rooms/[slug]` shows room details, gallery, amenities, policies, and reservation CTA.
- [ ] `/booking` explains the booking lifecycle clearly.
- [ ] `/booking/checkout` uses mock guest/payment flow only.
- [ ] `/booking/confirmation` shows reference, guest, room, dates, amount, and status.
- [ ] `/dashboard` shows guest booking state and account summary.
- [ ] `/admin` shows reservation operations and status visibility.

## Booking statuses

- [ ] Only approved statuses are used.
- [ ] Primary lifecycle is visible: `draft → pending_payment → confirmed → checked_in → checked_out → completed`.
- [ ] Exception statuses are supported: `cancelled`, `refunded`, `expired`.
- [ ] Status badges use correct tone mapping.

## Engineering

- [ ] Mock data is loaded through `lib/data.ts`.
- [ ] Route files compose reusable components and do not become component dumps.
- [ ] TypeScript types match mock data.
- [ ] No backend, auth, real payment, or secrets are added.
- [ ] Project remains Vercel-ready.

## Mobile and accessibility

- [ ] Header and navigation are usable on mobile.
- [ ] Booking search card stacks cleanly.
- [ ] Room cards are readable on small screens.
- [ ] Forms have labels.
- [ ] Buttons have clear names.
- [ ] Images have alt text.
- [ ] Focus states are visible.
