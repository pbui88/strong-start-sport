# Strong Start Sports — Marketing Website

A conversion-optimized, multi-page static marketing site for a youth sports training business in Garden Grove, CA. Built with zero dependencies — vanilla HTML, CSS, and JavaScript only.

---

## Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Markup | HTML5 (semantic) | SEO-friendly, no build step |
| Styling | Vanilla CSS (inline per page) | Zero runtime, no FOUC, fully portable |
| Scripting | Vanilla JS (ES6+) | No frameworks, fast TTI |
| Fonts | Google Fonts CDN | Barlow Condensed + Inter |
| Hosting | Netlify (static) | Free tier, built-in form handling, CDN |
| Forms | Netlify Forms | Serverless POST, no backend required |
| DNS | Netlify DNS via Hostinger nameservers | Automatic SSL provisioning |
| Booking | Google Calendar Appointments | Embedded iframe + fallback CTA |

---

## Project Structure

```
strongstartsports/
├── index.html              # Homepage — hero, programs, pricing, lead form
├── netlify.toml            # Netlify build + redirect config
└── pages/
    ├── programs.html       # Program detail — Explorers, Juniors, Adaptive
    ├── services.html       # SSS Method, class structure, future services
    ├── pricing.html        # Session packages, rain policy, FAQ
    ├── gallery.html        # Photo grid (filterable) + video embeds
    ├── contact.html        # Contact form + location + FAQ accordion
    ├── waiver.html         # E-signature waiver + Google Calendar embed
    ├── thank-you.html      # Post-submission confirmation
    ├── privacy.html        # Privacy policy (TCPA/SMS compliant)
    └── terms.html          # Terms & conditions
```

---

## Architecture Decisions

**Single-file CSS** — All styles are scoped and inlined per page. No shared stylesheet. This eliminates render-blocking CSS, avoids specificity conflicts across pages, and makes each file fully self-contained and portable. Trade-off: some duplication of base styles.

**CSS custom properties** — Design tokens defined in `:root` per page (`--navy`, `--orange`, `--border`, etc.) for consistent theming without a preprocessor.

**pointer-events: none on decorative overlays** — All `position:absolute; inset:0` glow/gradient overlays explicitly set `pointer-events:none` to prevent click interception on underlying CTAs.

**Netlify Forms** — Both lead forms use `data-netlify="true"` with native POST (no `e.preventDefault()`). No backend, no serverless functions. Form submissions route directly to `strongstartsports@gmail.com` via Netlify email notifications.

**No JS frameworks** — IntersectionObserver for scroll animations, vanilla event delegation for tab filters and FAQ accordion, native form validation via `required` attributes.

---

## Forms

Two Netlify-managed forms, both submit natively (no JS intercept):

```html
<!-- Lead capture -->
<form name="free-trial-enrollment" method="POST" data-netlify="true" action="pages/thank-you.html">
  <input type="hidden" name="form-name" value="free-trial-enrollment">
  ...
</form>

<!-- Waiver / e-signature -->
<form name="waiver-submission" method="POST" data-netlify="true" action="thank-you.html">
  <input type="hidden" name="form-name" value="waiver-submission">
  ...
</form>
```

Netlify detects forms at build time by scanning HTML. Email notifications configured post-deploy via **Dashboard → Forms → Notifications**.

---

## SMS / TCPA Compliance

All lead forms include dual opt-in checkboxes:
- SMS consent with STOP opt-out language
- Terms & Conditions / Waiver agreement

Both are `required` fields — form cannot submit without explicit consent. This satisfies A2P 10DLC and TCPA requirements for SMS marketing.

---

## Deployment

```bash
# Deploy via Netlify UI — drag & drop unzipped folder
# OR connect GitHub repo for CI/CD

# DNS setup (Hostinger → Netlify)
# 1. Netlify: Domains → Activate Netlify DNS → copy 4 nameservers
# 2. Hostinger: hpanel → Domains → Change Nameservers → paste all 4
# 3. Netlify: HTTPS → Provision certificate (auto via Let's Encrypt)
```

**Propagation:** 15 min – 2 hrs. HTTPS provisioned automatically once DNS resolves.

---

## Performance Notes

- No JS framework overhead — sub-50kb total HTML per page
- Google Fonts loaded with `display=swap` to prevent layout shift
- Images lazy-loaded via native `loading="lazy"` (gallery page)
- IntersectionObserver replaces scroll event listeners for animation
- All decorative `::before`/`::after` pseudo-elements and overlay divs use `pointer-events:none`

---

## Local Development

No build step required. Open any `.html` file directly in a browser:

```bash
# Option 1 — VS Code Live Server extension
# Option 2 — Python
python3 -m http.server 3000

# Option 3 — Node
npx serve .
```

> Netlify form submissions only work on the deployed site. Local testing will silently fail — test forms post-deploy.

---

## License

Private — Strong Start Sports. All rights reserved.
