# SB Construction South West (shaunbrake.com): project guide

Website for SB Construction South West (Shaun Brake), building, roofing, extensions, carpentry, kitchens, bathrooms and groundworks, based in Evercreech, Somerset. Live at **https://shaunbrake.com**.

The site is plain static HTML and CSS. There is no build step: edit the files in `site/` directly.

## History
- Until Nov 2026 it was a WordPress site (Neve block theme, Contact Form 7 / WPForms, Complianz cookie banner) on Fasthosts WordPress hosting.
- On 27 Nov 2026 it was copied (`D:\Claude\Website-Manager\move-domains\tools\mirror_site.py` plus the WordPress REST API) and rebuilt as static pages. The page wording, headings, photos and contact details are the WordPress ones, unchanged. Only the layout is new.
- sbconstructionsw.com (same business) 301-redirects to https://shaunbrake.com, keeping the path, so old sbconstructionsw.com paths land here.

## Folder layout
- `site/`: everything the browser gets.
  - Pages: `/` (home), `/bathrooms/`, `/carpentry/`, `/extensions/`, `/groundworks/`, `/kitchens/`, `/roofing/`, `/portfolio/`, `/contact-us/`, the area pages `/evercreech/`, `/shepton-mallet-builder/`, `/glastonbury/`, `/castle-cary/`, plus `/terms-and-conditions/`, `/privacy/` (new), `/thank-you/` (after the form, noindex), `404.html`.
  - `img/`: all photos (WordPress originals, shrunk to max 1400px), `logo-sb.png` (the blue SB logo).
  - Root icon files `favicon.ico`, `favicon.svg`, `apple-touch-icon.png`, `icon-192/512.png`, `logo-512.png`, `og-image.png`, `site.webmanifest`: see "Search results and link previews".
  - `style.css`, `app.js` (mobile menu only).
  - `_redirects`: old WordPress and common addresses (e.g. `/contact`, `/cookie-policy-uk/`, `/wp-content/uploads/...` images) to their new homes.
  - `_headers`: Cloudflare security headers.
  - `sitemap.xml` and `robots.txt`: written by `python -I "D:\Claude\Website-Manager\move-domains\tools\make_sitemap.py" site https://shaunbrake.com`. Re-run after adding a page.
- `scripts/check.js`: search-result checks, run before pushing.
- `.claude/launch.json`: "site" preview on port 8083. Or run `python -m http.server 8083 --directory site`.

Every page repeats the same header (logo, menu with a "What we do" drop-down, phone button) and footer (call-to-action band, contact details, services, areas). If you change one, change them all (a search and replace across `site/**/index.html`).

## Hosting
- Code: GitHub **NoMhawk/shaunbrake** (public). Branch `main`.
- Cloudflare Pages project **shaunbrake**: Git-connected to that repo, no build command, output folder `site`. Every push to `main` goes live in about a minute. It also serves https://shaunbrake.pages.dev.
- Custom domains on the Pages project: `shaunbrake.com` and `www.shaunbrake.com` (both Active, SSL enabled). Cloudflare made the proxied DNS records for them (CNAMEs to `shaunbrake.pages.dev`).
- Redirect rule "www to bare domain": `https://www.shaunbrake.com/*` → `https://shaunbrake.com/${1}`. It is a 301 and keeps the query string. `http://` goes to `https://` with a 301.
- The domain's DNS moved from Fasthosts to Cloudflare (nameservers `peaches` and `stan.ns.cloudflare.com`) at about 14:47 UTC on 27 Nov 2026 (records in `D:\Claude\Website-Manager\move-domains\shaunbrake.com\`). Before that the site was WordPress on Fasthosts WordPress hosting:
  - apex and `www` A `109.228.34.3`, AAAA `2a00:da00:100f:f000::200`
  - To undo, put those back as DNS only in place of the two Pages CNAMEs. The WordPress hosting has **not** been cancelled or changed.
- The old Fasthosts zone (not live, kept as a fallback) was also changed on 27 Nov 2026, because some resolvers keep asking Fasthosts for up to 48 hours after the nameserver move:
  - apex and `www` A records now `172.67.204.244` and `104.21.50.110`, AAAA `2606:4700:3033::6815:326e` (were the WordPress addresses above)
  - its MX and SPF were changed on 28 Nov 2026 to the same Cloudflare Email Routing values (see Email)
  - Fasthosts' "Automatic DNS Updates" may put the WordPress addresses back if the hosting package changes. Email is set up separately; see **Email** below. Don't change the email DNS records when working on the website.

## Email
Set up 28 Nov 2026. It replaced the Fasthosts livemail forwarders (website@, form@, shaun@, email@ and a catch-all, which went to Shaun's Gmail/iCloud). Rich chose one catch-all, like his other sites; Shaun's own mailboxes are no longer used.
- Cloudflare Email Routing: **catch-all → shaunbrake@richietaylor.net** (enabled), which reaches Rich's Gmail. No per-address rules. Destination verified 28 Nov 2026.
- DNS (Cloudflare, DNS only): MX `route1.mx.cloudflare.net` (73), `route2` (15), `route3` (62); DKIM TXT `cf2024-1._domainkey`; SPF `v=spf1 include:_spf.mx.cloudflare.net include:spf.smtp2go.com ~all` (the only SPF; it covers Cloudflare and SMTP2GO). The routing-managed records are locked by Cloudflare.
- Kept: `_dmarc` `v=DMARC1; p=none; rua=mailto:rua@dmarc.brevo.com`, `brevo1/2._domainkey` CNAMEs, `brevo-code` TXT, both `google-site-verification` TXTs. The old `livemail1-4._domainkey` CNAMEs and `mail`/`mailserver`/`smtp`/`webmail`/`mcp` A records are still there and do no harm.
- Replies go out as hello@shaunbrake.com through Gmail "Send mail as" via SMTP2GO. SMTP2GO's DNS records must stay, set to DNS only: CNAMEs `em1267897` (to return.smtp2go.net), `s1267897._domainkey` (to dkim.smtp2go.net) and `link` (to track.smtp2go.net). Where the login is kept is in SITE.md.
- The old Fasthosts zone has the same MX and SPF (for resolvers still asking Fasthosts in the first 48 hours).
- The Fasthosts WordPress hosting (which carried the old forwarders) can be cancelled now routing works. Cancelling it is Rich's call.
- Notes: `D:\Claude\Website-Manager\move-domains\shaunbrake.com\email.md`.

## Analytics
- Cloudflare Web Analytics, automatic setup (added 27 Nov 2026). There's no script in the code and no cookies. The beacon is added by Cloudflare at the edge.
- Google Search Console: domain property `shaunbrake.com`. It already existed (sitemap from Dec 2023) under another owner; Rich's Google account was verified as an owner on 27 Nov 2026 with the TXT record `google-site-verification=c5vCFX3d...` in Cloudflare DNS. The older `google-site-verification=3XTtWba2...` TXT belongs to the other owner. **Do not delete either.**
- Sitemap `https://shaunbrake.com/sitemap.xml` submitted on 27 Nov 2026. The old WordPress sitemap `https://shaunbrake.com/page-sitemap.xml` (submitted 20 Dec 2023) is still listed there and now returns 404. It can be removed in Search Console.

## Search results and link previews
Added 28 Nov 2026. Everything is a file on the site, no icon services.
- `site/favicon.svg` redraws the business's real logo (`img/logo-sb.png`, 192 px from WordPress: white serif "SB" on blue `#55aaff`) so the icons can be made at any size. It is not a new design. If Shaun has a bigger or newer logo, swap it in and remake the icons.
- `favicon.ico` (16/32/48), `apple-touch-icon.png` (180, blue background), `icon-192.png`, `icon-512.png` and `logo-512.png` (schema logo, on white) are made by:
  `python "D:\Claude\Website-Manager\move-domains\tools\make_icons.py" --svg site/favicon.svg --out site --bg "#55aaff"`
- `og-image.png` (the link-preview card: logo, "SB Construction South West", and the home page's own heading "Experienced local building & roofing contractor" on the site's dark `#121417` with accent `#31b5c7`) is made by a second run into a scratch folder, then copied to `site/og-image.png`:
  `python "D:\Claude\Website-Manager\move-domains\tools\make_icons.py" --svg site/favicon.svg --out <scratch folder> --bg "#121417" --accent "#31b5c7" --card-title "SB Construction South West" --card-sub "Experienced local building & roofing contractor"`
- The tags in each page's `<!-- search-appearance -->` block (icon links, manifest, theme colour, og:/twitter: tags from the page's own title and description; WebSite schema and a HomeAndConstructionBusiness (a kind of LocalBusiness) schema with logo, phone and address on the home page only) and `site/site.webmanifest` are written by the command below. Rerun it after adding a page or changing a title or description. It's safe to rerun. In Git Bash keep the `MSYS_NO_PATHCONV=1` prefix.
  `MSYS_NO_PATHCONV=1 python "D:\Claude\Website-Manager\move-domains\tools\search_tags.py" --root site --url https://shaunbrake.com --name "SB Construction South West" --short-name "SB Construction" --type HomeAndConstructionBusiness --telephone "07866 925114" --street "Santolina, Enfield Drive" --locality Evercreech --region Somerset --postcode "BA4 6LL" --svg-icon /favicon.svg --theme "#121417"`
- 404 and thank-you (noindex) get the icons only.
- **Check before every push:** `node scripts/check.js`. It fails (exit 1) if a page loses its icon, manifest, og: or twitter: tags, the share image or schema logo isn't a real file, the home page has no WebSite schema, favicon.ico has no 48 px size, or an icon is the wrong size.
- Check it live: `node "D:\Claude\Website-Manager\check-sites\scripts\search-appearance.mjs" shaunbrake.com` (run from the check-sites folder).
- Google refreshes favicons and site names on its own schedule, often days to a few weeks.

## Working style
- Plain English, short sentences, UK spelling.
- Don't change the business's wording, prices or contact details without asking Rich.
- Keep it simple: static HTML, no frameworks, no third-party scripts.

## Contact / quote form
- Web3Forms account `hello@shaunbrake.com` (Free plan, made 2 Dec 2026), form "SB Construction contact form", access key in the HTML (public, not a secret). Enquiries go to hello@shaunbrake.com, then through the Cloudflare catch-all to Rich's Gmail, so Gmail replies come from hello@shaunbrake.com (Send mail as via SMTP2GO). The old account `shaunbrake@richietaylor.net` and its key are no longer used.
- On `/contact-us/` and at the bottom of the home page. Fields: name, contact number, email, details. Posts straight to **Web3Forms** (no script); after sending, visitors go to `/thank-you/`. A hidden `botcheck` box catches spam bots. A hidden `page` field says which page it was sent from.
- The privacy notice names Web3Forms and Cloudflare Web Analytics. Change it if either changes.

## Known issues (from the WordPress site, not changed)
- Typos in the business's own wording, e.g. "UNDER OUT BELTS", "WE SPECALIZE", "Groundsworks", "real stone times". Ask Rich before fixing.
- The portfolio photos all had one of two bathroom alt texts in WordPress; they now have the neutral "Finished project by SB Construction South West".
- Terms and conditions say "This website is owned and operated by Richard Taylor" (Complianz template). Its "download as PDF" section was removed (the PDF was a WordPress plugin).
- The area pages use some photos of the towns (Glastonbury Abbey, Kilver Court etc.) that came from elsewhere. Check their licences if that matters.
