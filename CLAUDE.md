# iBEC Living — HTML Prototype

Static HTML/CSS prototype for iBEC Living, a NYC apartment development and management company. No frameworks, no build tools — plain HTML files served from XAMPP (`http://localhost/ibec-html-prototype/`).

## Figma

File key: `Knov5E7Kt2PZNv6mrCs8fS`  
One page (`Page 1`) contains all 13 frames laid out horizontally at 1920 px wide.

Frame → file mapping:
| Frame ID | Figma Name | File |
|---|---|---|
| 106:2097 | page 1 | index.html |
| 16:4546 | page 2 | listings.html |
| 100:2001 | Frame 5 | our-buildings.html |
| 100:1932 | Frame 6 | building-detail.html |
| 98:1374 | Frame 8 | application.html |
| 100:1813 | Frame 9 | application.html (alt state) |
| 19:38073 | page 10 | contact.html |
| 19:42788 | page 11 | contact.html (alt state) |
| 87:43 | page 12 | privacy-policy.html |
| 89:344 | page 13 | terms.html |
| 16:9194 | page 3 | listings.html (extended) |
| 17:14178 | page 4 | (footer reference) |
| 17:28535 | page 7 | (footer reference) |

## File Structure

```
ibec-html-prototype/
├── CLAUDE.md
├── index.html
├── listings.html
├── apartment-detail.html
├── our-buildings.html
├── building-detail.html
├── application.html
├── contact.html
├── privacy-policy.html
├── terms.html
└── assets/
    └── css/
        ├── base.css        ← reset, custom properties, typography
        ├── layout.css      ← header, footer, grid helpers
        ├── components.css  ← cards, buttons, forms, nav
        └── pages/
            ├── index.css
            ├── listings.css
            ├── apartment-detail.css
            ├── our-buildings.css
            ├── building-detail.css
            ├── application.css
            ├── contact.css
            └── legal.css   ← shared for privacy-policy + terms
```

Each HTML file links its page CSS after the shared files:
```html
<link rel="stylesheet" href="assets/css/base.css">
<link rel="stylesheet" href="assets/css/layout.css">
<link rel="stylesheet" href="assets/css/components.css">
<link rel="stylesheet" href="assets/css/pages/index.css">
```

## Hard Rules

- **Never use inline styles.** All styling goes in `assets/css/`.
- **All colors, font families, font sizes, and spacing values must be CSS custom properties** defined in `base.css (:root)`.
- **Always download actual images from Figma and use real `<img>` tags in HTML.** Save images to `assets/images/` and reference them with `src="assets/images/filename.ext"`. Never use placeholder divs for content images.
- **Responsive to 375 px.** Every page must be usable at 375 px with no horizontal scroll.
- No JavaScript except for the mobile hamburger menu toggle and the photo gallery lightbox (vanilla, inline `<script>` at bottom of body is acceptable).
- No `<table>` for layout.
- Semantic HTML: `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<aside>`.

## Design System

### Custom Properties (define in `base.css :root`)

```css
/* Colors */
--color-red: #da291c;           /* brand red — headlines, logo accent */
--color-red-cta: #ee4f4f;       /* CTA button border + text */
--color-text-dark: #212121;     /* primary body text */
--color-text-gray: #929497;     /* footer links, copyright, muted text */
--color-text-med: #4f5054;      /* footer section headings */
--color-bg-light: #e6e7e8;      /* image placeholders, light sections */
--color-white: #ffffff;
--color-header-bg: rgba(255, 255, 255, 0.9);  /* sticky header */

/* Typography */
--font-primary: 'Lato', sans-serif;

/* Font sizes */
--text-xs: 18px;     /* footer links, copyright */
--text-sm: 24px;     /* nav links, footer section headings */
--text-md: 25px;     /* body content */
--text-lg: 28px;     /* listing card text */
--text-xl: 36px;     /* section sub-heading */
--text-2xl: 60px;    /* primary section heading */

/* Spacing */
--space-xs: 8px;
--space-sm: 16px;
--space-md: 24px;
--space-lg: 46px;
--space-xl: 80px;
--space-2xl: 120px;

/* Layout */
--container-max: 1920px;
--container-inner: 1488px;   /* main content width (1920 - 2×216px margins) */
--header-height: 157px;
```

### Typography

Google Fonts import (add to `<head>` of every HTML file):
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Lato:ital,wght@0,300;0,400;0,700;0,900;1,400&display=swap" rel="stylesheet">
```

Usage:
- `font-weight: 300` → Light (section headings)
- `font-weight: 400` → Regular (nav, body, footer links)
- `font-weight: 700` → Bold (footer city headings, copyright)
- `font-weight: 900` → Black (listing card price)
- `font-style: italic` + `font-weight: 400` → neighborhood labels on cards

### Images

Always download images from Figma using the MCP asset URLs and save them to `assets/images/`. Use real `<img>` tags with descriptive `alt` text:
```html
<img src="assets/images/building-670-fulton.jpg" alt="670 Fulton Street exterior">
```

Use `object-fit: cover` in CSS when images need to fill a fixed-size container. The `.img-placeholder` classes in `base.css` remain available as a fallback only when a Figma asset URL is unavailable.

## Components

### Header / Nav

```html
<header class="site-header">
  <div class="site-header__inner">
    <a href="index.html" class="site-header__logo">
      <img src="assets/images/logo.png" alt="iBEC Living logo" class="site-logo-img">
    </a>
    <nav class="site-nav" aria-label="Primary">
      <ul class="site-nav__list">
        <li><a href="listings.html" class="site-nav__link">Apartments</a></li>
        <li><a href="our-buildings.html" class="site-nav__link">Our Buildings</a></li>
        <li><a href="application.html" class="site-nav__link">Application</a></li>
        <li><a href="contact.html" class="site-nav__link">Contact</a></li>
        <li><a href="#" class="site-nav__link site-nav__link--cta">Make a Payment</a></li>
      </ul>
      <button class="site-nav__toggle" aria-label="Toggle menu" aria-expanded="false">
        <span></span><span></span><span></span>
      </button>
    </nav>
  </div>
</header>
```

Key styles: `background: var(--color-header-bg)`, sticky top, nav links `font-size: var(--text-sm)`, `text-transform: uppercase`. The CTA link gets `border: 4px solid var(--color-red-cta)` and `color: var(--color-red-cta)`.

### Footer

Four-column layout. Columns: logo + company blurb | Contact | Helpful Links | Information.

Company blurb: *"IBEC Building Corporation is a development and management company that has market rate housing within the New York City area. Since its inception in 1982, IBEC has maintained 'a hands on approach' to the management of its buildings."*

Contact column:
- **MANHATTAN** — 90 Broad Street, Suite 2003, New York, NY 10004, 212-747-0214
- **BROOKLYN** — 455 1st Street, 2nd Floor, Brooklyn, NY 11215, 718-369-2145
- renewals@ibecliving.com

Helpful Links column: All Apartments Available | Application | Facebook | X  
Information column: Our Buildings | Home / About Us | Terms of Use | Privacy Policy

Copyright bar: `© 2026 IBEC Building Corporation, All Rights Reserved`

Footer text colors: section headings `var(--color-text-med)`, links/body `var(--color-text-gray)`.

### Listing Card

```html
<article class="listing-card">
  <div class="listing-card__image">
    <img src="assets/images/listing-670-fulton.jpg" alt="670 Fulton Street apartment">
  </div>
  <div class="listing-card__body">
    <p class="listing-card__address">670 Fulton Street, Apt 3R</p>
    <p class="listing-card__neighborhood">Fort Greene</p>
    <p class="listing-card__price">$2550 p/m</p>
  </div>
</article>
```

Text overlays on the image (positioned at bottom): address in Regular, neighborhood in Italic, price in Black weight. All white text. The image has a gradient overlay at the bottom for legibility.

### Buttons

```html
<!-- Primary CTA (outline red) -->
<a href="#" class="btn btn--outline-red">Make a Payment</a>

<!-- Primary filled -->
<a href="#" class="btn btn--red">View Apartment</a>

<!-- Form submit -->
<button type="submit" class="btn btn--red">SEND MESSAGE</button>
```

### Form Fields

```html
<div class="form-group">
  <label class="form-label" for="first-name">First Name</label>
  <input class="form-input" type="text" id="first-name" name="first_name">
</div>
```

All form inputs get `border-bottom: 1px solid var(--color-text-gray)` style (underline-only, no box border per Figma). Contact form has a 2-column grid for paired fields (First/Last name, Phone/Email, Building/Apt#, Subject/Category).

## Page Summaries

### index.html
1. `<header>` — sticky nav
2. Hero — full-width placeholder `img-placeholder--hero` with overlay text
3. Listing carousel — 4 listing cards in a horizontal row, with prev/next arrows
4. "NO FEE AFFORDABLE AND MARKET RATE HOUSING" section — red `var(--color-red)` heading 60px, subtext 36px, horizontal divider line
5. About/history section — two-column text layout with one image placeholder
6. `<footer>`

### listings.html
Grid of listing cards. Filter/sort bar at top. Paginated or full list.

### apartment-detail.html
- Large hero image placeholder
- Apartment details: address, neighborhood, price, bedrooms, bathrooms, sq ft
- Photo gallery grid (placeholder divs)
- Description text
- "Schedule a Tour" / "Apply Now" CTAs
- Related listings

### our-buildings.html
Grid of building cards. Each card: building image placeholder, building name, address, unit count.
Sample buildings: Seven at Boerum, 1460 Bedford Ave, 670 Fulton Street, Clermont Armory Towers, State Renaissance Court.

### building-detail.html
- Centered building name heading + divider
- Photo gallery: 1 large + 2×2 thumbnails, "Show all photos" opens the shared photo lightbox
- Building description (two short paragraphs: building type/location, year built/stories/unit count)
- Sidebar: map with pin + building address/email (sticky, no application or contact form — those live on apartment-detail.html)
- Video Tour section (heading + video thumbnail)
- Building's Features section (icon + label list: Pets Allowed, Cats Allowed, Live-in Super)
- The Neighborhood section (description + Nearby Transit list)

### application.html
Multi-section form. Sections match Figma Frame 8/9:
- Personal Information (name, DOB, SSN, phone, email)
- Current Address
- Employment / Income
- Rental History
- References
- Signature / Submit

### contact.html
- Heading: "CONTACT"
- Intro: "There's always someone ready to assist you. Please use the form on this page or email us directly."
- Form fields (2-col grid): First Name / Last Name, Phone / Email, I'm a Tenant in Building / Apartment Number, Subject / Category (dropdown: Request Repair, Share Ideas, Concerns, Other)
- Message textarea (full width)
- SEND MESSAGE button (centered)
- Social icons row (Facebook, Instagram)

### privacy-policy.html / terms.html
- Shared layout from `legal.css`
- Header + footer identical to other pages
- Full-width text content, max-width `var(--container-inner)`, centered
- Content sourced from Figma page 12 (privacy) and page 13 (terms)

## Responsive Breakpoints

```css
/* Tablet */
@media (max-width: 1024px) { ... }

/* Mobile */
@media (max-width: 768px) { ... }

/* Small mobile */
@media (max-width: 375px) { ... }
```

At mobile:
- Header nav collapses to hamburger
- Listing card grid goes to 1 column
- Footer columns stack vertically
- Hero height reduces
- Font sizes scale down (heading 60px → 36px → 28px)

## Sample Content (use throughout)

**Apartments:**
- 670 Fulton Street, Apt 3R — Fort Greene — $2,550/mo — 1 bed / 1 bath
- State Renaissance 326 — Boerum Hill — $5,500/mo — 3 bed / 2 bath
- 171 Clermont Avenue, Apt 4V — Fort Greene — $1,650/mo — Studio
- 670 Fulton Street, Apt 3R — Fort Greene — $1,350/mo — Studio

**Buildings:**
- 670 Fulton Street, Fort Greene, Brooklyn
- Clermont Armory Towers, 171 Clermont Ave, Fort Greene (111 units)
- State Renaissance Court, Downtown Brooklyn (158 units)
- Seven at Boerum, Boerum Hill
- 1460 Bedford Ave, Brooklyn

**Company copy:**
> IBEC Building Corporation was founded in 1982 by brothers Samy and Hesky Brahimy, with its roots in Fort Greene, Brooklyn. Since then, IBEC has developed and currently manages over 1000 apartments throughout New York City and has received broad recognition and awards. IBEC takes pride in the reputation it has earned as a "developer that cares".
