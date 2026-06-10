# Elevora Hotels Design System

**Project:** Elevora Hotels Reservation Website  
**Primary build:** Next.js + TypeScript + Tailwind CSS + shadcn/ui-style components + mock JSON first + Vercel deployment  
**Version:** 1.0  
**Owner:** Bespoke Technologies  
**Purpose:** Give every design, product, and engineering agent one controlled source of truth for building Elevora Hotels without visual drift, brand hallucination, inconsistent flows, or messy architecture.

---

## 1. Product Direction

Elevora Hotels is a premium hotel reservation website prototype for a refined hospitality brand. It should feel architectural, polished, calm, warm, and highly trustworthy. Unlike LumaStay, which is brighter and more lively, Elevora Hotels should feel more elevated, quiet, mature, and concierge-grade.

The website must demonstrate a complete digital system: room discovery, room details, booking lifecycle, mock checkout, confirmation, guest dashboard, and admin reservation operations.

### Product promise

> Elevated hospitality, quietly exceptional.

### Core user outcome

A guest should be able to arrive on the homepage, understand the hotel’s premium value quickly, explore rooms and suites, choose dates, reserve a room, enter guest information, simulate payment, receive a confirmation, and later view/manage bookings from a clean guest dashboard.

### Business showcase outcome

Elevora Hotels must showcase Bespoke Technologies’ ability to build:

- Premium hotel and hospitality interfaces
- Controlled design systems
- Booking lifecycle logic
- Mock-data-first product architecture
- Reusable component systems
- Guest and admin experiences
- Mobile-first polished layouts
- Vercel-ready frontend systems

---

## 2. Brand Personality

Elevora Hotels must feel:

- Premium
- Architectural
- Calm
- Refined
- Warm
- Trustworthy
- Spacious
- Professional
- Mature
- Quietly luxurious
- Detail-oriented

### What Elevora Hotels is not

Elevora Hotels is not playful, loud, casual, childish, neon, cluttered, over-animated, generic, or heavy with fake luxury clichés.

### Design sentence

> Elevora Hotels should feel like walking into a quiet marble lobby at golden hour: composed, warm, premium, spacious, and professionally handled.

---

## 3. Visual Direction

### Preferred homepage hero direction

Use a clean hero section with:

- A premium elevated hotel building image or refined hotel exterior
- Minimal confident copy
- A floating booking search card
- Clear primary CTA
- Warm cream background
- Champagne accent details
- Strong spacing, alignment, and restraint

The hero must communicate trust and premium hospitality in under five seconds. Do not over-explain.

### Visual principles

1. **Whitespace before ornament**  
   Space, alignment, proportion, and typography should create the premium feeling before decoration is added.

2. **Quiet luxury, not noisy luxury**  
   Avoid loud gold usage. Champagne gold should feel like a detail, not paint spilled everywhere.

3. **One dominant action per section**  
   Every section should make the next action obvious: reserve, explore suites, continue checkout, view booking.

4. **Architecture-led hierarchy**  
   Use strong grids, calm section rhythm, and card systems that feel built, not decorated.

5. **Premium must remain usable**  
   Do not sacrifice contrast, readability, or mobile usability for elegance.

---

## 4. Colour System

Use this palette exactly unless the project owner approves a design-system update.

| Role | Name | Hex | Usage |
|---|---|---:|---|
| Primary | Midnight Blue | `#08111F` | Header, footer, premium panels, strong headings, deep contrast |
| Accent | Champagne Gold | `#C9A45C` | Primary CTA detail, selected states, refined highlights |
| Secondary | Deep Teal | `#145C63` | Trust states, availability, calm operational emphasis |
| Background | Soft Cream | `#FAF4EA` | Main page background, warm hospitality atmosphere |
| Surface | Clean White | `#FFFFFF` | Cards, forms, sheets, reservation panels |
| Soft Surface | Warm Linen | `#F1E6D8` | Alternating sections, filter panels, subtle blocks |
| Text Primary | Charcoal Ink | `#111827` | Body text and readable foreground |
| Text Muted | Cool Gray | `#6B7280` | Descriptions, metadata, helper text |
| Border | Warm Gray | `#E7DED2` | Dividers, input borders, card outlines |
| Success | Emerald | `#15803D` | Confirmed, available, completed |
| Warning | Burnished Burnished Amber | `#D97706` | Pending payment, few rooms left, attention states |
| Error | Deep Deep Red | `#B91C1C` | Cancelled, expired, failed states |

### Colour usage rules

- Use `#FAF4EA` as the main ambient background.
- Use `#FFFFFF` for high-readability cards and reservation surfaces.
- Use `#08111F` for header, footer, hero text, premium content blocks, and major visual anchors.
- Use `#C9A45C` carefully for refined action emphasis: primary CTA details, small highlights, selected states, premium separators.
- Use `#145C63` for availability and trust language.
- Do not use bright champagne gold, neon green, random blue, purple, pink, or unrelated gradients.
- Do not use champagne gold for long body text.
- Do not place low-contrast gold text on cream backgrounds unless font size and weight preserve accessibility.
- Avoid pure black except where inherited from text tokens.

### Approved gradients

Use only these controlled gradients:

```css
/* Hero warmth */
background: linear-gradient(135deg, #FAF4EA 0%, #FFFFFF 50%, #F1E6D8 100%);

/* Premium midnight panel */
background: linear-gradient(135deg, #08111F 0%, #102033 100%);

/* Champagne glow, decorative only */
background: radial-gradient(circle, rgba(201, 164, 92, 0.2) 0%, rgba(201, 164, 92, 0) 62%);
```

Do not use loud multi-colour gradients.

---

## 5. shadcn/ui Theme Tokens

Use semantic tokens. Do not hardcode brand colours repeatedly in component markup unless a unique visual treatment is required.

```css
:root {
  --background: 36 57% 95%;        /* #FAF4EA */
  --foreground: 221 39% 11%;       /* #111827 */

  --card: 0 0% 100%;               /* #FFFFFF */
  --card-foreground: 221 39% 11%;  /* #111827 */

  --popover: 0 0% 100%;
  --popover-foreground: 221 39% 11%;

  --primary: 216 59% 8%;           /* #08111F */
  --primary-foreground: 0 0% 100%;

  --secondary: 34 46% 90%;         /* #F1E6D8 */
  --secondary-foreground: 221 39% 11%;

  --muted: 34 46% 90%;             /* #F1E6D8 */
  --muted-foreground: 220 9% 46%;  /* #6B7280 */

  --accent: 39 48% 57%;            /* #C9A45C */
  --accent-foreground: 216 59% 8%;

  --destructive: 0 74% 42%;        /* #B91C1C */
  --destructive-foreground: 0 0% 100%;

  --border: 32 33% 88%;            /* #E7DED2 */
  --input: 32 33% 88%;
  --ring: 39 48% 57%;

  --radius: 1rem;
}
```

---

## 6. Typography

### Font direction

Use modern sans-serif typography. The default should feel premium, editorial, and easy to read.

Preferred stack:

```css
font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
```

### Type scale

| Element | Desktop | Mobile | Weight | Notes |
|---|---:|---:|---:|---|
| Hero heading | 56–72px | 40–48px | 700–800 | Tight tracking, strong line-height |
| Page heading | 44–56px | 34–40px | 700 | Calm authority |
| Section heading | 32–44px | 28–34px | 700 | Clear visual rhythm |
| Card title | 18–24px | 18–22px | 600–700 | No decorative fonts |
| Body | 16–18px | 15–16px | 400–500 | Line-height 1.6–1.8 |
| Metadata | 12–14px | 12–13px | 500–600 | Uppercase tracking allowed sparingly |

### Typography rules

- Use short headings with strong meaning.
- Avoid paragraph-heavy homepage sections.
- Avoid all-caps body text.
- Avoid fake luxury words: “royal”, “palatial”, “opulent paradise”, “world-class” unless truly justified.
- Prefer concrete hospitality language: suite, arrival, check-in, concierge, dining, reservation, guest.

---

## 7. Layout System

### Container

Use one global container class:

```css
.container-shell {
  @apply mx-auto w-full max-w-7xl px-4 sm:px-6 lg:px-8;
}
```

### Section spacing

```css
.section-padding {
  @apply py-16 sm:py-20 lg:py-24;
}
```

### Grid rules

- Homepage hero: 2-column desktop, stacked mobile.
- Room listing: 1 column mobile, 2 tablet, 3 desktop.
- Admin metrics: 1 mobile, 2 tablet, 4 desktop.
- Checkout: summary and form split on desktop, stacked mobile.

### Spacing rules

- Use `gap-6`, `gap-8`, `gap-10`, `gap-12` for section-level rhythm.
- Avoid cramped cards.
- Use generous internal card padding: `p-5`, `p-6`, `p-8`.
- Use rounded cards: `rounded-2xl`, `rounded-[1.5rem]`, or `rounded-[2rem]`.

---

## 8. Component System

### Required UI primitives

Create and use reusable shadcn/ui-style primitives:

- `Button`
- `Card`
- `Badge`
- `Input`
- `Label`

### Product components

Use product-specific components for repeatable patterns:

- `Header`
- `Footer`
- `Hero`
- `BookingSearchCard`
- `SectionHeader`
- `RoomCard`
- `FeaturedRooms`
- `Experiences`
- `Testimonials`
- `FinalCta`
- `BookingSteps`
- `BookingSummary`
- `CheckoutForm`
- `StatusBadge`

### Button hierarchy

| Variant | Usage |
|---|---|
| Primary | Structural navigation and dark-panel actions |
| Accent | Main reservation CTAs only |
| Outline | Secondary actions |
| Ghost | Header navigation and quiet actions |

### CTA wording

Approved CTAs:

- Reserve a suite
- Explore rooms
- Continue checkout
- Confirm reservation
- View booking
- Manage stay
- Contact concierge

Avoid:

- Get started now!!!
- Book luxury today
- Click here
- Start your journey
- Unlock paradise

---

## 9. Image Direction

### Image style

Images should feel:

- Architectural
- Premium
- Calm
- Naturally lit
- Warm
- Clean
- Editorial
- Realistic

### Use image categories

- Hotel exterior / elevated building
- Lobby / reception
- Rooms and suites
- Dining
- Pool / terrace
- Work lounge / meeting room

### Image rules

- Use external prototype images only as placeholders.
- Do not claim the images belong to Elevora Hotels.
- Avoid overused resort clichés.
- Avoid people-heavy images unless they feel refined and natural.
- Avoid dark, noisy, low-resolution, distorted, or AI-looking images.
- Always use `alt` text.

### Recommended aspect ratios

- Hero image: 4:5 or 16:10 depending on layout.
- Room cards: 4:3.
- Room detail gallery: large 16:9 + smaller 4:3 details.
- Experience cards: 4:3.

---

## 10. Information Architecture

The prototype must include these routes:

| Route | Purpose |
|---|---|
| `/` | Homepage: brand, hero, search, featured rooms, stats, experiences, testimonials, CTA |
| `/rooms` | Browse rooms and suites |
| `/rooms/[slug]` | Room detail page |
| `/booking` | Booking lifecycle explanation and active reservation summary |
| `/booking/checkout` | Guest details and mock payment |
| `/booking/confirmation` | Confirmation receipt |
| `/dashboard` | Guest booking dashboard |
| `/admin` | Hotel operations dashboard |

Do not add extra major routes until this vertical slice is polished.

---

## 11. Booking Lifecycle

Use only these status values.

Primary flow:

```txt
draft → pending_payment → confirmed → checked_in → checked_out → completed
```

Exception flow:

```txt
cancelled → refunded → expired
```

### Status tone mapping

| Status | Label | Tone | Meaning |
|---|---|---|---|
| `draft` | Draft | Muted | Reservation started but not submitted |
| `pending_payment` | Pending payment | Warning | Guest details saved; payment required |
| `confirmed` | Confirmed | Success | Reservation ready for check-in |
| `checked_in` | Checked in | Default | Guest has arrived |
| `checked_out` | Checked out | Default | Guest has left; final review pending |
| `completed` | Completed | Success | Stay lifecycle complete |
| `cancelled` | Cancelled | Destructive | Reservation cancelled |
| `refunded` | Refunded | Muted | Payment refunded |
| `expired` | Expired | Destructive | Unpaid reservation expired |

### Availability statuses

Use only:

```ts
type RoomAvailability = "available" | "few_left" | "sold_out";
```

---

## 12. Mock Data Contract

Use mock JSON first. Do not build a backend for the showcase prototype.

Required data file:

```txt
data/elevora.json
```

Required models:

```ts
type Hotel = {
  name: string;
  tagline: string;
  location: string;
  description: string;
  phone: string;
  email: string;
  heroImage: string;
};

type Room = {
  id: string;
  slug: string;
  name: string;
  shortDescription: string;
  description: string;
  pricePerNight: number;
  currency: string;
  capacity: number;
  beds: string;
  size: string;
  availability: "available" | "few_left" | "sold_out";
  roomsLeft: number;
  images: string[];
  amenities: string[];
  policies: string[];
  featured: boolean;
  rating: number;
};

type Booking = {
  id: string;
  reference: string;
  guestId: string;
  roomId: string;
  checkIn: string;
  checkOut: string;
  guests: number;
  status: BookingStatus;
  total: number;
  currency: string;
  createdAt: string;
};
```

Mock data must be realistic enough to power every screen.

---

## 13. Page-Level Guidance

### Homepage

Must include:

- Header
- Premium hero with hotel image
- Booking search card
- Trust stats
- Featured suites
- Experiences
- Testimonials
- Final CTA
- Footer

Hero copy should be minimal:

**Headline:** Stay elevated, from arrival to checkout.  
**Body:** Reserve refined rooms, calm suites, and thoughtful hotel experiences through a clear booking flow designed for modern guests.

### Rooms page

Must include:

- Page heading
- Search context card
- Filter chips
- Room cards with image, price, rating, amenities, capacity, and availability

### Room detail page

Must include:

- Gallery
- Room name and description
- Price per night
- Amenities
- Policies
- Booking CTA
- Side reservation summary panel

### Booking page

Must show the lifecycle, not just a form.

### Checkout page

Mock only:

- Guest details
- Check-in/check-out summary
- Payment method panel
- No real payment processing
- Clear disclaimer that payment is simulated

### Confirmation page

Must show:

- Booking reference
- Guest name
- Room
- Dates
- Number of guests
- Total amount
- Confirmed status
- Next steps

### Dashboard

Must show:

- Guest booking cards
- Upcoming stay
- Status badges
- Total spend
- New reservation CTA

### Admin

Must show:

- Reservation count
- Guests booked
- Room types
- Mock revenue
- Reservation table
- Status badges

---

## 14. Copy System

### Voice

- Calm
- Confident
- Human
- Premium
- Clear
- Useful

### Copy rules

- Short sentences.
- Concrete hospitality words.
- Avoid overpromising.
- Avoid fake exclusivity.
- Avoid empty hype.
- Every section should help the guest make a booking decision.

### Approved phrase bank

- Refined rooms
- Calm suites
- Thoughtful arrivals
- Reservation clarity
- Concierge-ready
- Guest-first booking
- Quiet comfort
- Premium stay
- Arrival-to-checkout
- Stay lifecycle

### Avoid phrase bank

- World-class
- Revolutionary
- Next-generation
- Luxury paradise
- Unforgettable journey
- Best ever
- Magical escape
- Cutting-edge hotel experience

---

## 15. Interaction Rules

- Hover states should be subtle: lift, shadow, border, or slight background change.
- No bouncy animations.
- No excessive parallax.
- No autoplaying video.
- Focus states must be visible.
- Buttons must look clickable.
- Forms must be readable and easy to complete on mobile.

---

## 16. Accessibility Rules

- Preserve contrast between text and backgrounds.
- Use semantic headings in order.
- Use meaningful button labels.
- Use alt text for images.
- Do not rely on colour alone to communicate status.
- Inputs must have labels.
- Keyboard focus must be visible.

---

## 17. Engineering Rules

- Use TypeScript.
- Use mock data through `lib/data.ts`; route components should not import JSON directly.
- Keep route files as composition layers.
- Reuse components before repeating markup.
- Keep client components minimal.
- No backend secrets.
- No real payment integration.
- No authentication for this prototype.
- Keep the app Vercel-ready.

### Preferred folder structure

```txt
elevora-hotels/
  app/
  components/
  components/ui/
  data/
  docs/
  lib/
  prompts/
  public/
  AGENTS.md
  README.md
  package.json
  tailwind.config.ts
  tsconfig.json
  next.config.mjs
```

---

## 18. Quality Checklist

Before final delivery, the agent must verify:

- Homepage feels premium within five seconds.
- Colour usage follows the Elevora system.
- Champagne gold is not overused.
- All core routes exist.
- Booking lifecycle is visible and understandable.
- Mock data powers rooms, bookings, guests, stats, experiences, and testimonials.
- Mobile layout is clean.
- Room cards are consistent.
- Status badges map correctly.
- Checkout is clearly mock/simulated.
- Admin dashboard is useful and not decorative.
- No hallucinated backend features.
- No random colours.
- No cluttered homepage copy.

---

## 19. Agent Non-Negotiables

Agents must not:

- Invent new brand colours.
- Use LumaStay colours for Elevora Hotels.
- Add real payment or authentication.
- Add noisy animations.
- Add unrelated routes.
- Replace design-system decisions without updating this document.
- Use long marketing paragraphs.
- Claim placeholder images are owned by Elevora Hotels.
- Ship components with inconsistent spacing or CTA hierarchy.

---

## 20. Final Design Standard

Elevora Hotels should look like a premium hospitality company that could confidently approach real hotels, resorts, apartments, and short-stay brands. The prototype must show Bespoke Technologies can build a clean, serious, operational reservation system — not just a beautiful homepage.

The standard is: **quietly premium, technically clean, booking-lifecycle complete, and ready for showcase.**
