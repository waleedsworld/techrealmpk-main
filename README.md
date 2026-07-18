# TechRealm Pakistan — Agency Website

> _Imagine the possibilities, bring visions to reality._ 🚀

The marketing site for **TechRealm Pakistan** — a digital agency that ships software
development, AI solutions, cloud infrastructure, cybersecurity, and digital marketing.
It's a fast, dependency-light, **static multi-page website**: pure HTML, CSS, and a
sprinkle of vanilla JavaScript. No build step, no framework tax, no `node_modules` the
size of a small planet. Open a file, and it just runs.

<p align="center">
  <img src="docs/media/home-desktop.png" alt="TechRealm homepage on desktop" width="800">
</p>

---

## ✨ Why it's cool

- **Zero build, zero fuss.** It's static HTML/CSS/JS — deploy it anywhere that can serve a
  folder (GitHub Pages, Cloudflare Pages, Netlify, an S3 bucket, your grandma's Raspberry Pi).
- **Multi-page, not single-scroll.** Dedicated pages for Services, Pricing, FAQ, and a
  per-service detail template — real structure for a real agency.
- **Mobile-first & responsive.** Frosted sticky header, a dedicated mobile menu, and layouts
  that behave from a 390px phone to an ultrawide monitor.
- **Motion that means it.** Scroll-reveal appear/unload animations and a hero video treatment
  give it that "premium studio" feel without a heavyweight animation library.
- **Service pages galore.** Software Development, AI Development, Cybersecurity, DevOps,
  Digital Marketing, Infrastructure, IT Investments — each with its own detail page.
- **A little playground.** `Projects/apps/` hosts a bunch of standalone demo micro-apps
  (chatbots, AI tools, e-commerce mockups) TechRealm has prototyped over time.

<p align="center">
  <img src="docs/media/home-mobile.png" alt="Mobile view" width="260">
  &nbsp;&nbsp;
  <img src="docs/media/services-desktop.png" alt="Services page" width="460">
</p>

---

## 🗂️ What's in the box

```
techrealmpk-main/
├── index.html            # The homepage (hero, stats, portfolio, contact)
├── css/                  # config, libraries, styles, responsive rules
├── js/                   # core interactions + animation glue
├── images/ · fonts/      # brand assets (TechRealm logo, favicon, media)
├── services/             # Services hub + per-service detail pages
│   ├── serviceslist/     #   → the "Our Services" landing page
│   ├── service-page/     #   → reusable service-detail template
│   └── *.html            #   → AI-Development, cybersecurity, devops, …
├── pricing/              # Pricing page
├── faq/                  # FAQ page
├── Infrastructure/       # Infrastructure showcase ("infinite list")
├── Projects/apps/        # Standalone demo micro-apps & prototypes
└── docs/media/           # Screenshots used in this README
```

> Heads-up: a few `test*.html` / `*-test.html` files in the root are old design scratchpads
> kept around for reference. The live homepage is **`index.html`**.

---

## 🏃 Run it locally (beginner-friendly, promise)

You need **exactly one thing**: a way to serve static files. Because some pages fetch assets
with relative paths, opening `index.html` via `file://` can be flaky — a tiny local server
makes everything happy.

### Option A — Python (already on most machines)

```bash
# 1. Grab the code
git clone https://github.com/waleedsworld/techrealmpk-main.git
cd techrealmpk-main

# 2. Start a static server (Python 3)
python3 -m http.server 5734

# 3. Open it
#    → http://localhost:5734/
```

### Option B — Node (if that's more your jam)

```bash
npx serve .        # then open the URL it prints
# or
npx http-server -p 5734
```

### Option C — VS Code

Install the **Live Server** extension, right-click `index.html` → **Open with Live Server**.

That's it. No compiler, no bundler, no environment variables required to browse the site. 🎉

---

## 🔌 The demo micro-apps (optional)

Some prototypes under `Projects/apps/` talk to third-party APIs (Google Gemini, Google Maps).
Any API keys have been **removed from the source** and replaced with placeholders like
`YOUR_GEMINI_API_KEY` / `YOUR_GOOGLE_MAPS_API_KEY`. If you want to run one of those demos,
drop in **your own** key where the placeholder is — never commit a real key back. 🔐

---

## 🎨 Customizing it

- **Branding:** swap `images/logo.png` and `images/favicon.png`, then update the `<title>` and
  the SEO/OG `<meta>` tags in `index.html`.
- **Copy:** headings and body text live inline in each page's HTML — search for the words you
  see on screen and edit in place.
- **Styles:** global look-and-feel is in `css/style.css` + `css/config.css`; breakpoints live
  in `css/responsive.css`.
- **Services:** duplicate `services/Service-template.html` to spin up a new service page.

---

## 🚀 Deploying

It's static, so deployment is refreshingly boring (the good kind):

- **Cloudflare Pages / Netlify:** point it at this repo, set the build command to _none_ and the
  output directory to the repo root (`/`). Done.
- **GitHub Pages:** enable Pages on the `main` branch, root folder.
- **Any static host:** upload the folder. There's no server-side code to worry about.

### Live demo

**Deploying soon** — a public link will land here once it's live. ⏳

---

## 🧾 Credits

Built and maintained by **TechRealm Pakistan**. The front-end scaffolding is based on a
licensed commercial HTML UI kit, extensively customized with TechRealm's own branding,
content, service pages, and demo apps.

---

<p align="center"><sub>Made with ☕, curiosity, and a healthy respect for whitespace.</sub></p>
