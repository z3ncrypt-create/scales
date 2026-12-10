# Scales — Hosting & Deployment Guide

This guide covers deploying Scales to production hosting platforms, configuring custom domains safely, and securing your repository.

---

## 1. Initial Preparation: Create a Private GitHub Repository

Always use a **Private** repository when hosting your deployment to keep your commit history and project configuration private.

1. Log into your GitHub account.
2. Click **New repository**.
3. Name your repository (e.g. `my-store-catalogue`).
4. Select **Private** (do not choose Public).
5. Leave "Initialize with README", `.gitignore`, and License unchecked.
6. Click **Create repository**.
7. In your unzipped project folder on your computer, push your clean code (`.gitignore` automatically excludes `.env` and `node_modules`):
   ```bash
   git init
   git branch -M main
   git remote add origin https://github.com/your-username/my-store-catalogue.git
   git add .
   git status
   git commit -m "Initial commit"
   git push -u origin main
   ```
   > Verify in `git status` that `.env` and `node_modules/` are **not** listed before committing.

---

## 2. Deploying on Cloudflare Workers (Recommended)

**Cloudflare Workers (Static Assets)** is the recommended host for Scales. It offers unlimited static bandwidth, zero third-party corner badges, automatic SSL certificates, no credit card requirement, and clean `/admin` SPA routing pre-configured via `wrangler.jsonc`.

### Step A: Connect Your Private Repository
1. Log into the [Cloudflare Dashboard](https://dash.cloudflare.com/).
2. In the left sidebar, go to **Workers & Pages** -> **Create** (or **Create application**).
3. Import your private GitHub repository (`my-store-catalogue`).
4. Confirm build & deploy settings:
   - **Build command**: `npm run build`
   - **Deploy command**: `npx wrangler deploy`
   - **Production branch**: `main`

### Step B: Add Build Environment Variables
Vite injects `VITE_*` variables during `npm run build`, so they must be added under **Builds** (not Runtime variables):
1. Open your Worker -> **Settings** -> **Builds** -> **Variables and secrets**.
   *(Ignore "Runtime variables and secrets" at the top of Settings—static-asset Workers only use Build variables.)*
2. Add both variables (for **Production** and **Previews**):
   - **`VITE_SUPABASE_URL`** = `https://your-project-ref.supabase.co` *(root URL only, without `/rest/v1/`)*
   - **`VITE_SUPABASE_ANON_KEY`** = your Supabase Publishable (`sb_publishable_...`) or `anon` key
3. Save, then trigger a redeploy (or push a commit to `main`) so Vite builds with your keys.
4. Open your `*.workers.dev` URL (and `/admin`) to verify the storefront and admin login work.

### Step C: Custom Domain & Safe DNS Migration
1. In Cloudflare Account Home, click **Add a domain**, enter `yourbrand.com`, and choose the `$0` plan.
2. Cloudflare scans your existing registrar DNS records. **Before changing nameservers at your registrar**:
   - Check that any existing live subdomains (such as `billing`, `api`, `app`) and email records (`MX`, `TXT`) are present in Cloudflare DNS. Add any missing records manually.
   - If an existing subdomain points to an external host (such as Render), set its proxy toggle to **DNS only (grey cloud)** so external SSL stays intact.
   - Delete only old parking `A` (`@`) and default `www` records so they do not conflict with your Worker.
3. Go to **SSL/TLS** -> **Overview** for your domain and set encryption mode to **Full** (never Flexible).
4. Copy the 2 Cloudflare nameservers shown and update your domain's nameservers at your registrar (GoDaddy, Namecheap, etc.).
5. Wait until Cloudflare marks your domain as **Active** (typically 5–30 minutes).
6. Open your Worker -> **Domains** -> **Add** -> **Custom domain** and add both `yourbrand.com` and `www.yourbrand.com`.

---

## 3. Alternative: Deploying on Render (Static Site)

If you prefer **not** to change your domain's nameservers at your registrar, **Render Static Sites** offers zero corner badges and simple `A` / `CNAME` DNS records.

1. Log into [Render](https://render.com/), click **New +** -> **Static Site**, and connect your private GitHub repo.
2. Configure build settings:
   - **Branch**: `main`
   - **Build Command**: `npm install && npm run build`
   - **Publish Directory**: `dist`
3. Under **Environment Variables**, add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`.
4. Under **Redirects/Rewrites**, add one rule so `/admin` routes properly:
   - **Source**: `/*`
   - **Destination**: `/index.html`
   - **Action**: `Rewrite`
5. Under **Custom Domains**, add `yourbrand.com` and `www.yourbrand.com`, then add these records at your registrar (GoDaddy, Namecheap, etc.):
   - `A` record: Name `@` -> Value `216.24.57.1`
   - `CNAME` record: Name `www` -> Value `your-site.onrender.com`

---

## 4. Alternative: Deploying on Netlify

Netlify reads `netlify.toml` (`npm run build`, `dist`, `/* -> /index.html` 200) automatically.

> **Important Notes for Netlify**:
> - **Project Visibility**: New projects on Netlify's starter plans may default to **Private** (requiring a Netlify login). Go to **Project configuration** -> **General** -> **Visitor access** -> **Project visibility** and set production deploys to **Public**.
> - **Powered by Netlify Badge**: To turn off the badge on supported plans, go to **Project configuration** -> **General** -> **Powered by Netlify badge** -> **Off** -> **Save**. *(Note: On newer credit-based plans, disabling this badge requires a paid upgrade.)*

1. Import your private repository from GitHub in Netlify.
2. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` under environment variables and trigger a fresh deploy.
3. Under **Domain management**, add `yourbrand.com` and point your registrar's `@` `A` record to `75.2.60.5` and `www` `CNAME` to `your-site.netlify.app`.

---

## 5. Post-Deployment Setup

1. **Supabase Auth URLs**: In Supabase Dashboard -> **Authentication** -> **URL Configuration**, set **Site URL** to `https://yourbrand.com` and add `https://yourbrand.com/**` and `https://www.yourbrand.com/**` to **Redirect URLs**.
2. **Admin Portal**: Open `https://yourbrand.com/admin` and sign in with your Supabase Admin email and password.
3. **Store Branding**: Open **Store Settings** from the top-right admin menu:
   - Set **Store Name**, **Store Logo**, **WhatsApp Number** (with country code, e.g. `+919876543210`), **Currency Symbol** (`₹`, `$`, `€`, etc.), and **Brand Accent Color**.
   - *(Optional)* Customize the browser tab `<title>` in `index.html` and app name in `public/manifest.webmanifest` for your store brand.
4. **Publish Inventory**: Add categories and products (prices can be left blank for inquiry-only items).
5. **Verify Storefront**: Open `https://yourbrand.com/` to test search, categories, WhatsApp ordering, and Chrome's **Add to home screen** icon.
