# kaychi.app website: handoff

Written 2026-12-03 for whoever redesigns and redeploys the site.

## Live now
- https://kaychi.app: the redesigned main page, live since 2026-12-03 (coral and ink; the "cut line" first screen, then the slogan "Salonu dəftərlə yox, Kaychi ilə idarə edin"). www.kaychi.app and http:// both redirect to https://kaychi.app.
- Pages:
  - `/`: main page, Azerbaijani
  - `/privacy.html`: Azerbaijani + English
  - `/terms.html`: Azerbaijani (section 4: weekly billing through Payriff)
  - `/refund.html`: Azerbaijani, cancellation and refunds (added 2026-12-08 for Payriff's production review)
  - `/data-deletion.html`: Azerbaijani + English

## Source
- Public repo github.com/ismayilov449/kaychi-site, branch `main`, files at the root.
- Plain HTML and CSS: no build step, no JavaScript, no cookies, no analytics, no forms.
- Files:
  - `index.html`, `privacy.html`, `terms.html`, `refund.html`, `data-deletion.html`
  - `home.css`: the main page. The app pictures on it are drawn in HTML and CSS (sample data), not screenshots; the repeated cards are written out in full in `index.html`.
  - `styles.css`: the legal pages. Coral #ff5a3c and ink #17151c, light and dark mode via prefers-color-scheme, system fonts
  - `fonts/`: Unbounded, Onest and Caveat (latin and latin-ext), served from this site so visitors never contact Google; their OFL licences are next to them
  - `favicon.svg`: the Kaychi logo (coral square, wedge cut, two finger-ring holes); the same mark is inline in each page's header
  - `CNAME`: contains `kaychi.app`
  - `_config.yml`: keeps `README.md` and this file off the public website
  - `README.md`, `HANDOFF.md`: notes, not published on kaychi.app

## Hosting
- GitHub Pages: "Deploy from a branch", `main` / root.
- Custom domain kaychi.app, HTTPS enforced.
- Let's Encrypt certificate issued 2026-12-03, valid until 2027-03-03. GitHub renews it automatically.
- To redeploy: push to `main`. Pages rebuilds in about a minute. `CNAME` must stay at the root of whatever is published.
- If the new site has a build step (Astro, Vite, the `website/` generator below), pick one:
  - commit the built files to this repo, or
  - set Settings → Pages → Source to "GitHub Actions" and deploy `dist/` with `actions/upload-pages-artifact` + `actions/deploy-pages`. With Actions, the custom domain comes from Settings → Pages, not from the CNAME file, so check it still says kaychi.app.

## DNS (Spaceship → kaychi.app → Advanced DNS)
- "Default record group", added 2026-12-03 for GitHub Pages:
  - A @ → 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
  - AAAA @ → 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153
  - CNAME www → ismayilov449.github.io
- "Email Forwarding Free" group: MX mx1.efwd.spaceship.net and mx2.efwd.spaceship.net, plus TXT `v=spf1 include:spf.efwd.spaceship.net ~all`.
  DO NOT TOUCH these. Every @kaychi.app address (sales@, privacy@ …) forwards to the owner's mailbox through them.
- Nameservers stay Spaceship's (launch1/launch2.spaceship.net).
- DNS changes need the owner signed in to Spaceship. The owner types their own password.

## Gotchas
- `.app` domains are HTTPS-only (HSTS preload). Browsers never let you click past a certificate error, so any new host must have a valid certificate for kaychi.app before DNS is switched to it.
- GitHub requests the certificate only if DNS already points to GitHub when the domain is saved.
  - Check: `gh api repos/ismayilov449/kaychi-site/pages`. If `https_certificate` is null, remove the custom domain and add it back.
  - That's how it was fixed on 2026-12-03: approved within a minute.
- Moving to another host (Vercel, Netlify, Cloudflare Pages): replace only the Default-group records and keep the e-mail records.

## Content facts (confirmed by the owner; keep them true)
- Contact:
  - Phone / WhatsApp: +994 50 882 12 99 (wa.me/994508821299)
  - E-mail: sales@kaychi.app, privacy@kaychi.app
  - Location: Bakı, Azərbaycan
- Price: "İlk ay pulsuz" (first month free), then 0,20 ₼ per client served. Bullets:
  - all features included
  - setup and training by us
  - the client list can be exported to Excel at any time
- Kaychi is run by a sole proprietor (fərdi sahibkar): İsmayılov Rüfət Fariz oğlu. The legal pages and every footer show that name (needed for Meta business verification). Since 2026-12-08 they also show VÖEN 2007215112 (owner's choice, for Payriff's production review). The owner also chose to publish the full registered address; until they send it, the pages say "Bakı, Azərbaycan". Don't invent a company name, client logos, testimonials, ratings or statistics.
- Only show features the app really has:
  - online booking: each salon has its own booking site
  - WhatsApp confirmation and reminders ("Təsdiq" / "İmtina" replies)
  - calendar and waitlist
  - cash desk and payments: cash, card, gift cards, memberships, end-of-day close
  - staff: commission or salary, schedules, a mobile panel for staff
  - reports and stock
  - several branches in one panel
  - the owner's evening summary
- Don't promise numbers, such as "no-shows drop 30%" or "set up in 15 minutes".

## Must keep working
- https://kaychi.app/privacy.html, /terms.html and /data-deletion.html: these URLs go into Meta (WhatsApp Business) and Twilio forms.
  - If the new site uses other paths, keep these as pages or redirects.
  - GitHub Pages has no server-side redirects: use a small HTML page with a meta refresh and a canonical link.
- https://kaychi.app/whatsapp-logo.png: the WhatsApp sender's profile picture (640×640, coral #ff5a3c, full bleed
  because WhatsApp crops it to a circle). Twilio's sender profile points at this URL; keep it.
- https://kaychi.app: salon booking sites link to it in their footer ("Kaychi ilə onlayn qeydiyyat").
- The privacy policy lists these data processors: Meta (WhatsApp), Twilio, Google (e-mail), Payriff (salons' card payments of the Kaychi fee) and the hosting provider. If the redesign adds analytics, Google Fonts, a chat widget, or forms that send data anywhere, update the privacy policy, and add a cookie consent if cookies are used.

## Also exists (not live)
- A richer site was built in parallel: PR #51 in the private app repo, branch `ismayilov449/WebSite`, folder `website/`. Ask the owner for access.
- It's one long page per language (az, ru, en), built with `node build.mjs` from `src/<lang>.json` into `dist/`. Its demo form opens WhatsApp with the details filled in.
- Edit the text in `src/*.json`, not in `dist/`.
- It has no privacy or terms pages, no real screenshots and no share image.
- The redesign can start from it, but the legal pages must come from this repo.

## Open items
- No lawyer has reviewed the legal texts.
- Recommended: verify kaychi.app in the GitHub account (Settings → Pages → Add a domain → one TXT record in Spaceship) so no one else can claim it on GitHub.
- The main page is Azerbaijani only, with no share image (og:image) and no screenshots.
