# energyinmyarea.online

An energy comparison site with an AI guide in the hero. One HTML file plus one
serverless function.

```
index.html      the whole site (29 pages, hash-routed)
api/chat.js     serverless function holding your API key
vercel.json     headers and URL settings
robots.txt      crawler rules
ads.txt         replace after AdSense approval
sitemap.xml     one URL for now; expand when you move to real paths
```

## Deploying

**Option A — drag and drop.** Go to vercel.com/new, choose to deploy without a
Git repository, and drop this whole folder onto the page.

**Option B — Git.** Push the folder to a GitHub repository, then import it at
vercel.com/new. Every push then redeploys automatically.

**Option C — command line.**

```bash
npm i -g vercel
cd energyinmyarea
vercel          # preview deployment
vercel --prod   # production
```

No build step, no dependencies, no `package.json`. Vercel serves `index.html`
as the site and turns `api/chat.js` into a function automatically.

## The one required setting

The guide will not answer until you add your API key.

1. In Vercel, open the project → **Settings** → **Environment Variables**.
2. Add `ANTHROPIC_API_KEY` with your key from console.anthropic.com.
3. Apply it to Production, Preview and Development.
4. **Redeploy** — environment variables are read at deploy time, so an existing
   deployment will not pick up a key added afterwards.

Test it by asking the guide something. If it answers, you are done. If it says
the key is not set, step 4 is usually the reason.

## Connecting the domain

Project → **Settings** → **Domains** → add `energyinmyarea.online`. Vercel shows
the DNS records to enter at your registrar. Add the `www` version too and let
Vercel redirect one to the other.

## Before you invite traffic

- **Replace the plan data.** `PLANS` near the top of the script in `index.html`
  is sample data, and the site says so on screen. Publishing invented rates on a
  comparison site is both a trust problem and an advertising-policy problem.
- **Set the currency and units.** `CURRENCY` and `UNIT`, same block.
- **Check the contact details.** Phone, email and address appear in the header,
  footer and contact page.
- **Have the legal pages reviewed.** Privacy, Terms and Cookies are written to
  match what this build actually does, but they are templates.

## Editing content

Everything lives in plain arrays near the top of the `<script>` in `index.html`:

| What | Where |
|---|---|
| Plans and rates | `PLANS` |
| Supplier profiles | `PROVIDERS` |
| Blog posts | `ARTICLES` |
| Electricity / gas / solar pages | `SERVICE_PAGES` |
| FAQ, policies, guides | `DOCS` |
| The guide's instructions | `SYSTEM_BASE` — **and** `SYSTEM` in `api/chat.js` |

The guide's instructions are duplicated on purpose: the server copy is the one
that actually runs, so a visitor cannot rewrite it from the browser console.
Change both together or they will drift.

## Adding AdSense

Ad slots are already placed and labelled. In `index.html`, find `function
adSlot()` and paste your unit inside the `.box` element. Load the AdSense script
only inside `applyConsent` when consent is `'yes'` — the consent banner is there
so that visitors who decline get no advertising cookies.

## A note on URLs

The site uses hash routing, so all 29 pages share one URL. That is fine for
visitors and weak for search engines, which will see a single page of content.
When traffic starts to matter, move `ARTICLES`, `PROVIDERS` and `DOCS` into an
Astro or Next.js project to get real paths like `/blog/why-your-bill-jumped`
and a separate title and description per page.
