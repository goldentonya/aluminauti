# Aluminauti

Marketing site for Aluminauti (aluminum welding &amp; fabrication), built from the
"Aluminauti Wireframe Final" design — 9 pages: Home, Services, Service detail,
Portfolio, Capabilities, About, Testimonials, Quote, and Contact.

Static HTML/CSS/JS, served by Nginx (with SSI includes for shared header/footer).

## Run locally

```
docker compose up --build
```

Then open http://localhost:8090

Edits to files under `site/` are picked up immediately (no rebuild needed) since
the directory is mounted into the container.

## Structure

```
site/
  partials/       shared header & footer (Nginx SSI includes)
  css/            styles.css
  js/              main.js (nav toggle, active link, quote form stub)
  services/        services overview + 6 service detail pages
  portfolio/, capabilities/, about/, reviews/, quote/, contact/
docker/
  nginx.conf
Dockerfile
docker-compose.yml
```

## Notes / next steps

- Quote and contact forms currently show a client-side confirmation only —
  wire them up to a backend/email service before going live.
- Photo placeholders mark where real photography goes.
