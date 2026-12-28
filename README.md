# Data Infinity X — company website

Static website for **Data Infinity X Pty Ltd** (ABN 83 670 015 933), Brisbane & Gold Coast, Queensland — serving organisations Australia-wide.

**Positioning:** Tailored business platforms, financial & payments solutions, and AI-accelerated rapid prototyping for Australian SMBs and organisations.

Live site: <https://jche117.github.io/data-infinity-x/>

## Pages & sections

- **Hero** — new positioning and call to action for a rapid prototype sprint
- **Approach** (`#method`) — signature AI-accelerated rapid runnable prototype methodology, with an interactive comparison against traditional delivery
- **Services** (`#services`) — tailored operational & enterprise platforms; financial & payments solutions; data, analytics & cloud integration; AI-accelerated rapid prototyping
- **Engagement** (`#pricing`) — Free 48-Hour Concept Demo lead-in plus three-step indicative pricing (AUD, ex GST): AI Rapid Runnable Prototype Sprint (100% credited toward the full build within 30 days), Tailored Business & Payments Platform Build, Ongoing Care & Evolution
- **Track record** (`#track-record`) — founder & principal track record: SES Queensland, Marine Rescue Queensland / QPS, The Salvation Army (Australia), DBS Bank & ANZ
- **Founder** (`#founder`) — Jason (Jiazhen) Chen, Principal Consultant & Founder
- **Contact** (`#contact`) — discovery chat / prototype sprint enquiry

## Stack

- Plain HTML, CSS, and JavaScript (no build step, no framework)
- Google Fonts (Inter, JetBrains Mono) is the only external asset
- Suitable for **GitHub Pages** (deployed from `main`, root folder)

## Local preview

Open `index.html` in a browser, or serve the folder:

```bash
# Python
python -m http.server 8080

# Node (if you have npx)
npx serve .
```

Then visit `http://localhost:8080`.

## Deploy with GitHub Pages

1. Push to the `main` branch (repository root).
2. In the repo: **Settings → Pages → Build and deployment**.
3. Source: **Deploy from a branch**, branch `main`, folder `/ (root)`.
4. The site is published at `https://jche117.github.io/data-infinity-x/`.

## Contact details used on the site

| Item | Value |
|------|-------|
| Email | `jiazhen.chen@gmail.com` (primary), `hello@datainfinityx.com.au` (company address from the previous site) |
| Phone | `+61 432 189 516` (`tel:+61432189516`) |
| LinkedIn | <https://www.linkedin.com/in/jason-chen-2815358b/> |
| ABN | 83 670 015 933 |
| Location | Brisbane & Gold Coast, Queensland |

## Customise

| Item | Where |
|------|-------|
| Contact email | `index.html` — `mailto:` links in the hero, pricing and contact sections |
| Pricing | `index.html` — `#pricing` section |
| Founder headshot | `index.html` — `.founder-portrait` container in `#founder`; add `assets/jason-chen.jpg` and replace the monogram `<span>` with an `<img>` (instructions in the HTML comment) |
| Brand colours | `styles.css` — CSS variables under `:root` |

## Licence

Site content © Data Infinity X Pty Ltd. All rights reserved.
