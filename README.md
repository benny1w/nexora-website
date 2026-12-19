# Nexora Website

Landing page for **Nexora**, a digital studio that builds websites, web apps, bots and SaaS products. Sections: services, selected work, process, pricing, testimonials (optional), about, FAQ and a contact form.

## Run it

It is a single file, `index.html`, with no build step and no dependencies.

- **Locally:** open `index.html` in a browser.
- **Online:** host it as a static site, for example with GitHub Pages (Settings → Pages → deploy from the `main` branch) or Vercel.

## Make it yours

Everything personal lives in the `CONFIG` block at the top of the `<script>` in `index.html`:

- `whatsapp`: your number in international format, digits only (enables the floating WhatsApp button and the form's WhatsApp fallback)
- `email`: your contact email
- `formspreeId`: optional, sends form submissions to your inbox through Formspree
- `socials`: Instagram, X, Telegram and GitHub links (empty ones are hidden)
- `projects`, `plans`: portfolio cards and pricing (confirm the prices before going live)
- `stats`, `testimonials`: leave empty until you have real numbers and real quotes; the sections stay hidden

## Project layout

```
index.html     The whole site (HTML, CSS and a small script)
og-image.png   Preview image shown when the link is shared
```
