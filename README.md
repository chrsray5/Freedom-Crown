# Freedom Crown — website

Single-page site for Freedom Crown American Straight Bourbon Whiskey. Plain HTML, CSS and a little JavaScript: no build step, no framework.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole site: age gate, masthead, Our Creed, The Whiskey, Heritage, National Archives link, The Serve, Contact, footer |
| `thanks.html` | Page shown after someone sends the contact form |
| `assets/` | Logos, script lines, bottle shot, rickhouse photo, Great Seal image, flag video loop, icons, share image |
| `netlify.toml` | Netlify settings (publish the repo root, cache headers) |

## Deploying on Netlify

1. In Netlify: **Add new site → Import an existing project → GitHub**, pick this repo.
2. Leave the build command empty. Publish directory is `.` (already set in `netlify.toml`).
3. Deploy. Every push to `main` redeploys automatically.

## Contact form

The form uses **Netlify Forms** (`data-netlify="true"`). After the first deploy:

- In Netlify, go to **Forms** and confirm the form named `contact` appears (form detection must be enabled for the site).
- Under **Forms → Form notifications**, add an email notification so submissions are sent to your inbox.
- Spam protection: a hidden honeypot field is included; you can also turn on Netlify's spam filtering.

## Still to fill in

- Instagram and Facebook links in the footer (search `data-todo` in `index.html`).
- Optional: point a custom domain at the Netlify site.

## Notes

- **Age gate:** shown on first visit; a “Yes” is remembered in the browser (`localStorage`), so returning visitors are not asked again.
- **Script lines** (Adventures Unlimited Script) are images exported from Illustrator, so no font license is needed for the web.
- **Flag video** (`assets/flag-loop.mp4`) is a seamless 12.5 s loop, muted, ~1 MB. Visitors with “reduce motion” turned on see a still frame.
- The logo's foil shine and the flag video are both turned off for visitors who prefer reduced motion.
