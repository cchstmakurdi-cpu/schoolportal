# CCHST Website — Lovable & Figma Checklist

Paste the sections below directly into Lovable's chat as separate prompts (bugs first, then security, then style). Keep them separate so Lovable doesn't try to do everything in one messy pass.

---

## 1. Bug Fixes — paste into Lovable first

```
Please fix the following bugs on this site:

1. The admissions deadline currently reads "Applications close 19th July, 2026" — this date has already passed. Update this to the correct current deadline, or change the copy to something evergreen like "Applications are open for the 2026/2027 session" until I give you a new date.

2. The three social media icons in the footer link to "#" and go nowhere. Either:
   - link them to our real Facebook/Instagram/X profiles, or
   - remove them entirely until we have active accounts.

3. The "Student portal (coming soon)" link also points to "#". Make it visually disabled (greyed out, not clickable, or with a small "coming soon" tooltip) instead of a live-looking dead link.

4. Check all internal nav links (Home, About, Programs, Admissions, Faculty, News, Gallery, Contact) actually resolve — no 404s.

5. Add a proper custom 404 page instead of the default, styled to match the site.

6. Confirm every image has descriptive alt text (crest, staff photos) for accessibility and SEO.

7. Check the WhatsApp links (wa.me) open correctly on both desktop and mobile and prefill the intended message text.
```

---

## 2. Security Hardening — paste into Lovable second

```
Please harden the security of this site (it's hosted on Netlify):

1. Add a netlify.toml (or _headers file) with these response headers on all routes:
   - Content-Security-Policy (restrict to self + only the CDNs/fonts we actually use)
   - X-Frame-Options: DENY
   - X-Content-Type-Options: nosniff
   - Referrer-Policy: strict-origin-when-cross-origin
   - Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
   - Permissions-Policy restricting camera, microphone, geolocation unless we use them

2. Force HTTPS redirects (Netlify does this by default — please confirm it's enabled, not overridden).

3. Any external links that open in a new tab (target="_blank") must include rel="noopener noreferrer" to prevent tab-nabbing.

4. If there is a contact form or admissions form:
   - validate and sanitize all inputs on submission
   - add basic spam protection (honeypot field or reCAPTCHA)
   - never expose any API keys or form-handling secrets in client-side code — confirm none are hardcoded in the repo

5. Confirm no .env files, API keys, or credentials are committed to the repository or visible in browser dev tools.

6. Update all npm dependencies to patch known vulnerabilities (run an audit and fix flagged packages).

7. Make sure the WhatsApp phone number and email aren't scraped-friendly for spam bots — consider lightly obfuscating or using a click-to-reveal pattern.
```

---

## 3. Luxury / High-End Redesign with Scroll Animations — paste into Lovable third

```
Please redesign this site's visual style to feel luxury and high-end, while keeping all existing content and structure. Specifically:

COLOR & MATERIAL
- Move from the current palette to a deep, premium palette: near-black or deep navy background sections paired with warm off-white, plus a single restrained accent (muted gold, brass, or deep emerald) used sparingly for highlights, dividers, and hover states — not everywhere.
- Add subtle gradients or a soft grain/texture on hero and section backgrounds instead of flat color, for a premium feel.

TYPOGRAPHY
- Pair a refined serif (for headlines like "Education for a Healthier Society") with a clean, high-contrast sans-serif for body text.
- Increase letter-spacing slightly on eyebrow/label text (e.g. "Programs", "Admissions — 2026/2027 session") and set it in small caps for an editorial, high-end feel.
- Increase whitespace/line-height throughout — luxury design breathes, it doesn't crowd.

LAYOUT & DETAIL
- Add thin hairline dividers and generous section padding instead of hard color blocks.
- Give the numbered items (01, 02, 03 in "Our mission" and "Admissions steps") a more refined treatment — e.g. large faint outlined numerals, or a thin gold rule connecting them.
- Add a subtle hover state on program cards and staff cards (slight lift + shadow + border accent color) instead of static cards.

SCROLL-TRIGGERED ANIMATIONS
- As each section enters the viewport, fade + slide content up gently (translateY 20-30px to 0, opacity 0 to 1, ~600-800ms ease-out). Do not animate on every scroll re-entry — only the first time each section appears.
- Stagger the four program cards and four staff cards so they reveal one after another (100-150ms delay between each) rather than all at once.
- Animate the stat counters (4 Programs, 2023 Founded, 3 yrs) so numbers count up from 0 when they scroll into view.
- Add a subtle parallax effect on the hero background/crest image (moves slightly slower than scroll) for depth.
- Keep all animations subtle and fast enough that the site never feels slow or gimmicky — this should read as refined, not flashy. Respect prefers-reduced-motion for accessibility.

Please implement this without breaking any existing links, content, or the bug fixes and security headers from my earlier messages.
```

---

## 4. Figma Companion Checklist (optional, if you want to design first before Lovable builds it)

If you want to mock up the luxury direction in Figma before handing it to Lovable:

- [ ] Create a small design token page first: color palette (background, text, accent gold/emerald), 2 type styles (serif headline, sans body), spacing scale (8px base).
- [ ] Design the hero section at desktop (1440px) and mobile (375px) — this sets the tone for everything else.
- [ ] Design one program card and one staff card in default + hover state, so Lovable has an exact visual target.
- [ ] Design the numbered "01/02/03" treatment once — it repeats in two sections.
- [ ] Add annotations/notes on the frame for scroll-animation intent (e.g. "fades up on scroll," "counts up from 0") since Figma itself won't show motion — use Smart Animate or a quick prototype flow only if you want to preview the feel.
- [ ] Export the finished frames or share the Figma file link with Lovable — Lovable can reference an attached image/screenshot as a style target when you say "match this design."

---

**Suggested order of operations:** fix bugs → add security headers → then restyle, so you're not restyling something that's about to change structurally.
