# Nexora Website

Landing page for **Nexora**, a digital studio that builds websites, web apps, bots and SaaS products. Sections: services, selected work, process, pricing, testimonials (optional), about, FAQ and a contact form.

## Run it

It is a single file, `index.html`, with no build step and no dependencies.

- **Locally:** open `index.html` in a browser.
- **Online:** host it as a static site, for example with GitHub Pages (Settings → Pages → deploy from the `main` branch) or Vercel.

## Make it yours

All site content (contact details, prices, projects, stats, testimonials) lives in `content.json`. You can edit it two ways:

- **Admin page:** open `/admin.html` on the live site, change anything, press **Publish**. It commits `content.json` to GitHub and Vercel redeploys in a minute or two. First time only: paste a GitHub fine-grained token with *Contents: Read and write* on this repo. It is saved only in your browser.
- **By hand:** edit `content.json` directly on GitHub.

Items marked `"sample": true` show a SAMPLE label on the site. Untick Sample (or set it to `false`) once the content is real.

## Project layout

```
index.html     The public site (HTML, CSS and a small script)
admin.html     Private-by-token editor for content.json (not indexed by search engines)
content.json   Contact details, prices, projects, stats, testimonials
og-image.png   Preview image shown when the link is shared
```
