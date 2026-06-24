# Portfolio — Deployment & Maintenance Guide
### Setup: Domain at Hostinger · Hosting on Cloudflare Pages · Source on GitHub

Your site is a **single static HTML file** (`index.html`) — no build step, no
server code, no database. This is the most durable kind of website; it will keep
working untouched for years.

**Your stack:**
- **Hostinger** = domain registrar only (you are NOT buying their hosting)
- **GitHub** = where the file lives (source of truth + permanent backup)
- **Cloudflare Pages** = free hosting, auto-deploys from GitHub, free SSL + CDN

The big win of this setup: once it's wired up, **you update the site by pushing
to GitHub, and Cloudflare redeploys automatically.** No manual file uploads ever.

---

## PART 1 — Put the File on GitHub

This gives you version history + an off-machine backup AND becomes your deploy
source. Two birds.

### A. Create the account & repository
1. Make a free account at **github.com**.
2. Click **New repository** (the `+` top-right → "New repository").
3. Name it something like `portfolio` or `jayant-portfolio`.
4. Set it to **Public** (fine for a portfolio) or **Private** (Cloudflare can
   still deploy from private repos). Either works.
5. Check **"Add a README file"** so the repo isn't empty.
6. Click **Create repository**.

### B. Upload your `index.html`
Easiest path, no command line needed:
1. In your new repo, click **Add file → Upload files**.
2. Drag `index.html` into the page.
3. At the bottom, write a short message like "Add portfolio" and click
   **Commit changes**.

That's it — your file is now version-controlled and backed up. Every future
upload here is saved as a new version you can roll back to.

> **Optional (nicer long-term): GitHub Desktop.** If you'd rather not use the
> website each time, install **GitHub Desktop** (a free app). It lets you edit
> `index.html` locally in VS Code, then "commit" and "push" with button clicks.
> Not required — the web upload works fine — but smoother once you update often.

---

## PART 2 — Host on Cloudflare Pages

1. Make a free account at **cloudflare.com** and log in.
2. Go to **Workers & Pages → Create → Pages → Connect to Git**.
3. Authorize Cloudflare to access your GitHub, then **select your repo**.
4. **Build settings** — this is the only place people trip up. Because your site
   is a plain HTML file with no build process:
   - **Framework preset:** None
   - **Build command:** leave EMPTY
   - **Build output directory:** `/` (root)
5. Click **Save and Deploy.**

Cloudflare gives you a temporary URL like `your-project.pages.dev` — visit it to
confirm the site is live. (You'll attach your real domain next.)

From now on, **every push to the GitHub repo auto-redeploys** the site.

> **No-GitHub alternative:** Cloudflare Pages also has **"Upload assets"** —
> drag `index.html` in directly, no Git. Simpler to start, but you lose
> auto-deploy and the backup benefit, and you'd re-upload manually each update.
> GitHub is worth it.

---

## PART 3 — Connect Your Hostinger Domain

The domain is registered at Hostinger but hosting is at Cloudflare, so you point
Hostinger's domain at Cloudflare. **Recommended: move nameservers to Cloudflare**
— then Cloudflare manages DNS + SSL + CDN + hosting in one place, and Hostinger
is purely the registrar.

1. In **Cloudflare → Add a site**, enter your domain. Cloudflare scans it and
   gives you **two nameservers** (e.g. `xxx.ns.cloudflare.com`).
2. Log into **Hostinger → hPanel → your domain → DNS / Nameservers**.
3. Change from Hostinger's default nameservers to **Custom nameservers** and
   paste in Cloudflare's two. Save.
4. Propagation takes minutes to a few hours. Cloudflare emails you when active.
5. Back in your **Cloudflare Pages project → Custom domains → Set up a custom
   domain**, add `yourdomain.com` (and `www` if you want). Because Cloudflare now
   runs your DNS, this links automatically.

### SSL — free & automatic
Once the domain is connected, Cloudflare provisions SSL on its own. Your site is
`https://` with zero effort and no Hostinger SSL purchase.
- ⏳ Cert provisioning can take a few minutes to a couple hours after connecting.
  If you see a certificate warning right after setup, it's almost always just
  that — wait and it resolves.

---

## PART 4 — Updating the Site

### The loop (with GitHub auto-deploy)
1. Edit `index.html` locally in **VS Code**.
2. Push the update to GitHub:
   - **Web method:** in the repo, open `index.html` → pencil/edit icon → paste
     new content (or delete the file and re-upload) → **Commit changes**. *(For
     small text edits the in-browser editor is fine; for a full file swap,
     "Add file → Upload files" and overwrite is easiest.)*
   - **GitHub Desktop method:** commit + push with buttons.
3. Cloudflare detects the push and **auto-redeploys within ~1 minute.** Done.

### Seeing your changes — purge the cache
Cloudflare caches aggressively at its edge. After an update, if you don't see the
change:
1. **Cloudflare dashboard → Caching → Configuration → Purge Everything.**
2. Then hard-refresh your browser (**Cmd/Ctrl + Shift + R**).
This is the Cloudflare equivalent of the old "hard refresh" step — keep it in
mind whenever an update doesn't show immediately.

### Preview locally before pushing
- Double-click `index.html` → opens in your browser, works standalone.
- Or use the **Live Server** VS Code extension (right-click → "Open with Live
  Server") for auto-reloading while you edit.

### Adding a new PROJECT
The file has ONE project card (Adyakalika). Find
`<!-- ============ PROJECTS ============ -->`, duplicate the
`<div class="proj reveal"> ... </div>` block, and edit the title, description,
stats, image, and link.

> ⚠️ **Image note (important as you grow):** images are currently *embedded* in
> the file (base64) — great for a portable single file, but embedding many
> screenshots bloats it and slows loading. Once you add a second project, switch
> to *linked* images: keep image files in the repo (e.g. an `images/` folder) and
> reference them like `<img src="images/project2.jpg">`. With Cloudflare Pages,
> those files deploy right alongside `index.html` automatically.
>
> **When you're ready to add project #2, bring the file back to Claude** and ask
> to convert it to linked images. Quick change, sets you up cleanly.

### Wiring up the BLOG
The blog is a styled "Coming Soon" placeholder now. When you publish posts
(Medium, Substack, LinkedIn, Hashnode, dev.to…):
1. Write the post on that platform.
2. Replace the placeholder block (`<!-- BLOG -->` section) with blog *cards* —
   title, date, excerpt, link out to the post.

> When you have your first post, bring the file back to Claude and ask to replace
> the placeholder with a blog-card layout you can copy-paste for future posts.

### Updating EXPERIENCE
In the `<!-- EXPERIENCE -->` section, each role is one `<div class="exp-row">`.
Duplicate and edit role / company / dates. Keep newest at top.

### Swapping your PORTRAIT
The portrait is dithered live in-browser; a new photo needs re-processing
(background removal → dither → re-embed). Bring a new photo to Claude to swap it.

---

## PART 5 — Keeping It Alive for Years

The site won't "break" — static HTML/CSS/JS is the most durable thing on the web.
The real risks are administrative:

### 1. Domain renewal — THE #1 way personal sites die
This is at **Hostinger** (your registrar), and it's unchanged by using Cloudflare.
The intro-price domain renews at **full price** later. Miss it / expired card →
domain lapses → someone grabs it → your URL is dead.
- ✅ **Set the domain to AUTO-RENEW at Hostinger.**
- ✅ **Keep a valid card on file.**
- ✅ **Don't ignore renewal emails.**
This kills more portfolios than any technical issue.

### 2. WHOIS privacy — quick check
You opted to skip Hostinger's paid "Domain Shield." That's fine **if** basic
WHOIS privacy/redaction is included (many registrars include it; GDPR redacts a
lot for individuals). Just confirm your domain isn't registered with your home
address/phone/email **fully public**. If basic privacy is included, you're set.

### 3. GitHub is your backup AND deploy source
No separate backup step needed — pushing an update *is* backing it up, with full
version history you can roll back. Still smart to keep a copy of `index.html` on
your laptop too (and optionally Drive/Dropbox). **Hosting is not a backup; the
file is the asset.**

### 4. No hosting bill to lapse
Cloudflare Pages free tier has no renewal — nothing to expire or forget. One less
thing than shared hosting.

### 5. No maintenance otherwise
No framework, no dependencies, no backend → nothing to patch or that can rot.
That's the upside of the single-file design.

---

## Quick Reference Checklist

**One-time setup:**
- [ ] `index.html` uploaded to a GitHub repo
- [ ] Cloudflare Pages connected to that repo (build command empty, output `/`)
- [ ] Domain nameservers at Hostinger pointed to Cloudflare's
- [ ] Custom domain added in Cloudflare Pages
- [ ] SSL active (site loads as `https://`)

**Every update:**
- [ ] Edit `index.html` locally in VS Code
- [ ] Commit/push to GitHub (auto-deploys to Cloudflare)
- [ ] If change doesn't show: Cloudflare → Purge Everything + hard-refresh

**Longevity (set once, check periodically):**
- [ ] Hostinger domain auto-renew ON, valid card, watch renewal emails
- [ ] WHOIS not fully public (basic privacy included)
- [ ] `index.html` also kept on laptop (GitHub already covers backup + history)

**When you grow (bring file back to Claude):**
- [ ] Project #2 → convert embedded images to linked `images/` folder
- [ ] First blog post → replace placeholder with blog-card layout

---

*Single self-contained HTML file. Source on GitHub, hosted free on Cloudflare
Pages, domain at Hostinger. Push to update; the hosting is replaceable; the file
— backed up on GitHub — is the asset.*
