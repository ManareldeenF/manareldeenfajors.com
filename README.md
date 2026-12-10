# manareldeenfajors.com

Static personal site for **Manareldeen Fajors**, built with plain HTML and CSS (no build step, no JavaScript, zero external requests) for Cloudflare Pages.

## Before Deploying (Required)

1. Add your real photo at `img/headshot.jpg` (square or portrait, at least `400x400`, compressed `< 80 KB`). Do **not** use a stock photo.
2. Replace every `[PLACEHOLDER_*]` value in `index.html`:
   - `[PLACEHOLDER_SUBSTACK]`
   - `[PLACEHOLDER_X]`
   - `[PLACEHOLDER_LINKEDIN]`
   - `[PLACEHOLDER_EMAIL]`
   - `[PLACEHOLDER_SUDAANI]`
   - `[PLACEHOLDER_GPUEVOLVE]`
   - `[PLACEHOLDER_SUBSTACK_POST]`
3. Replace `favicon.ico` with a crisp `200x200` icon derived from your headshot or monogram (a valid `200x200` placeholder `favicon.ico` is included).
4. Optional: uncomment the Cloudflare Web Analytics beacon in `index.html` and add your beacon token.

## Deploy to Cloudflare Pages

1. Push this directory as the root of a GitHub repository (e.g., `ManareldeenF/manareldeenfajors.com`).
2. Open the **Cloudflare Dashboard** → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Select the repository and configure the build settings:
   - **Framework preset:** `None`
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/`
4. Click **Save and Deploy**.
5. Once deployed, open the Pages project → **Custom domains** → **Set up a custom domain**:
   - Add `manareldeenfajors.com` and activate DNS (Cloudflare manages the CNAME/apex record automatically if the domain is on Cloudflare DNS).
   - Add `www.manareldeenfajors.com`, then create a **Redirect Rule** (`Rules → Redirect Rules`) forwarding `https://www.manareldeenfajors.com/*` → `https://manareldeenfajors.com/$1` (`301 Permanent`).
6. Under **SSL/TLS → Edge Certificates**, enable **Always Use HTTPS** (`Force HTTPS`) and **Automatic HTTPS Rewrites**.
7. Submit `https://manareldeenfajors.com/sitemap.xml` in **Google Search Console** and request immediate indexing for `https://manareldeenfajors.com/`.

## Pre-Deploy Verification Checklist

- [ ] `The September thing` section sits below `Now` and `Selected work` (not at the top).
- [ ] Real headshot at `/img/headshot.jpg` — no mugshot, no stock photo.
- [ ] No skills bars, no gradients, no pill badges, no emoji.
- [ ] Renders cleanly with JavaScript disabled down to `320px` viewport width.
