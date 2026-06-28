# مجوهرات أحمد العودات — Demo Site

A single-page, static demo website for **مجوهرات أحمد العودات** (Ahmad Al-Awdat Fine Jewellery), a personal, bespoke jeweller's atelier in Amman, Jordan. Built by ARO Solutions as an agency pitch.

| | |
|---|---|
| **Business** | مجوهرات أحمد العودات (Ahmad Al-Awdat) |
| **Category** | Jewelry store |
| **pitch_type** | `site` |
| **Build date** | 2026-06-28 |
| **Demo URL** | https://aro-software.github.io/demo-ahmad-al-awdat/ |

## About this build

- **Arabic-first, full RTL** (`<html lang="ar" dir="rtl">`) with an elegant MSA voice, a typographic Arabic wordmark («أحمد العودات»), and a maker's-monogram mark («ع»).
- **Art direction:** intimate, premium personal atelier — warm gold, soft ivory/taupe, espresso ink; classic serif (Amiri) + graceful Arabic body (Tajawal) + refined Latin accents (Cormorant Garamond).
- **Mobile-first**, fluid `clamp()` type, ≥44px tap targets, no horizontal scroll.
- **Tasteful 60fps motion** (transform/opacity only): hero entrance, sticky condensing header, IntersectionObserver scroll-reveal, smooth-scroll nav, gentle image parallax/zoom. Fully respects `prefers-reduced-motion`.
- **Sections:** hero · نبذة (about) · المجموعات (collections — gold / diamonds / repair + bespoke "التصميم حسب الطلب") · المعرض (gallery/feature) · ساعات العمل والموقع (hours + Google Maps embed) · تواصل معنا (contact).
- **WhatsApp CTA** wired to the business number (`https://wa.me/962798610212`); phone also linked as `tel:+962798610212`.
- **Credibility:** «صُمّم بواسطة ARO Solutions» (https://aro.solutions) + portfolio reference to Khalili Jewellery (https://khalilijewellery.com).

## Assets / photo note

Only one real photo was provided (`assets/photo-1.jpg`, 1080×2316). It is a **stylized cartoon portrait of a person**, not a jewellery product or storefront. To keep the page honest and on-brand for a *signature-name* jeweller, it is framed as **the maker's portrait** ("The Maker · أحمد العودات") in the About section and echoed once in the gallery/feature block — the one place a portrait genuinely belongs on a personal-atelier site. No grids were faked, nothing was hotlinked, downloaded, or invented.

## Structure

```
.
├── index.html          # the entire single-page site (inline CSS + JS)
├── README.md
└── assets/
    └── photo-1.jpg      # the one provided photo (maker portrait)
```

No build step, no backend, no external JS. Fonts load from Google Fonts; everything else is local/inline.

## Deploy (handled outside this step)

Repo `demo-ahmad-al-awdat` under the **ARO-Software** org; static files at root on `main`; GitHub Pages on `main` (root).

---

*Demo by ARO Solutions.*
