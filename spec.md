# Fyllo Workshop — Website Design Spec

## Overview

**Fyllo Workshop** is a handmade Greek pie business based in Reykjavík, Iceland. We make authentic Greek pies (pites) from scratch using traditional recipes and quality ingredients. This is a single-page, premium-feel website built as one self-contained HTML file for deployment via GitHub Pages.

## Tech Requirements

- **Single self-contained `index.html` file** — all CSS and JS inline
- **No build step, no frameworks, no npm** — must work as a static file
- **External CDN imports allowed** (e.g., Google Fonts)
- **Fully responsive** — must look great on mobile (primary testing device is a phone)
- **Fast loading** — no heavy assets, prefer CSS effects over images
- **SSR-ready feel** — content visible immediately, no flash of unstyled content

## Brand Identity

### Name
**Fyllo Workshop** — "Fyllo" comes from the Greek word "phyllo" (φύλλο), meaning "leaf" or "layer", referencing the thin handmade dough layers in traditional Greek pies. The Icelandic-style spelling bridges Greek heritage with the Nordic home.

### Tagline
"Handmade Greek Pies in Reykjavík" (or similar — feel free to suggest alternatives)

### Tone
- Artisanal, warm, premium but approachable
- Emphasize "handmade" and "authentic Greek"
- Not corporate, not hipster — honest craft

### Color Palette
- Warm golds and ambers (phyllo dough, baked crust)
- Deep olive green (spinach, Mediterranean)
- Off-white / cream backgrounds
- Dark charcoal for text
- Subtle use of terracotta or warm brown as accent

### Typography
- Headings: A serif or elegant display font (e.g., Playfair Display, DM Serif Display)
- Body: Clean sans-serif (e.g., Inter, DM Sans)
- Import from Google Fonts CDN

## Page Sections

### 1. Hero Section
- Large, bold brand name "Fyllo Workshop"
- Tagline underneath
- Warm, inviting background — use CSS gradients or subtle patterns that evoke golden baked dough
- Optional: subtle CSS animation (gentle gradient shift or a soft glow)
- A single CTA button: "See Our Pies" (scrolls to menu)

### 2. Our Story (About)
- Brief paragraph about the concept:
  - Greek heritage, traditional family recipes
  - Handmade in Reykjavík with care
  - Every pie made from scratch — no shortcuts
- Keep it short, 3-4 sentences max
- Could include a line like: "A taste of the Mediterranean, made in the land of fire and ice."

### 3. The Pies (Menu / Product Showcase)
- Display the following pies as cards or an elegant grid:

#### Spanakopita (Spinach Pie)
- Classic Greek spinach pie with fresh herbs and olive oil
- Layers of handmade dough filled with seasoned spinach, onions, and dill

#### Spanakotiropita (Spinach & Cheese Pie)
- The best of both worlds — spinach and a blend of feta and soft cheese
- Rich, creamy, and packed with flavor

#### Tiropita (Cheese Pie)
- A celebration of cheese — feta, ricotta, and a touch of golden cheese
- Light, flaky, and irresistible

#### Kreatopita (Meat Pie)
- Hearty pie with seasoned Icelandic lamb and aromatic herbs
- A Mediterranean take on Iceland's finest ingredient

#### Manitaropita (Mushroom Pie)
- Earthy mushrooms with feta, garlic, and fresh herbs
- A vegetarian favorite with deep, savory flavor

**For each pie card:**
- Greek name + English name
- 2-line description
- A visual element — could be an icon, illustration placeholder, or a colored accent that represents the filling (green for spinach, golden for cheese, brown for meat, etc.)
- No real photos needed for the prototype — use color/pattern to differentiate

### 4. How It Works (Ordering Info)
- Simple 3-step visual:
  1. **Choose** your pies
  2. **Order** via message (link to Instagram DM or email or phone)
  3. **Enjoy** fresh, handmade pies
- Note: "Currently taking orders in the Reykjavík area"
- Mention: "Whole pies serve 6-8 people. Perfect for gatherings, parties, or just because."

### 5. Contact / Footer
- Instagram handle (placeholder: @fylloworkshop)
- Email (placeholder: hello@fylloworkshop.is)
- Phone (placeholder)
- Simple footer: "Fyllo Workshop · Reykjavík, Iceland · Handmade with love"
- No map needed for now

## Design Notes

- **No stock photos** — the prototype should look good without any images
- Use CSS-only decorative elements: subtle borders, gradient backgrounds, geometric patterns that hint at phyllo dough layers
- The pie cards should feel tactile — subtle shadows, hover effects on desktop
- Smooth scroll behavior between sections
- Consider a subtle repeating pattern or texture in the background (CSS-generated) that suggests layered dough
- Keep total file size under 50KB if possible

## Language

- Primary: English
- Optional future: Icelandic toggle (not needed for prototype)

## What Success Looks Like

When I open this on my phone, it should:
1. Load instantly
2. Feel premium — like a real artisan food brand, not a template
3. Clearly communicate what Fyllo Workshop is and what we sell
4. Make it easy to understand how to order
5. Make me want to eat a pie

## Deployment

- This file will be served via **GitHub Pages** from the repo root
- File must be named `index.html`
- No other files needed — everything self-contained
