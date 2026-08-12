# Demy Landing Page

Public website for **Demy**, an all-in-one platform for academic and administrative academy management. It introduces the product, benefits, plans, testimonials, frequently asked questions, and contact channels, then connects visitors with the registration and sign-in flows in the web application.

![Demy landing page hero](./docs/screenshots/landing-hero-en.webp)

## Features

- Responsive content for desktop and mobile browsers.
- English and Spanish language switching backed by JSON translation catalogs.
- Product, benefits, testimonials, team, pricing, contact, and FAQ sections.
- Direct links to the registration, sign-in, and plan selection flows in `demy-web-app`.
- SEO metadata, favicon assets, and section-based navigation.

<details>
<summary>View product capabilities and benefits</summary>

![Demy product capabilities and benefits](./docs/screenshots/landing-features-en.webp)

</details>

## Technology

- HTML5 and CSS3.
- Tailwind CSS through its CDN build.
- JavaScript ES Modules.
- Custom internationalization using `fetch` and `public/locales/{en,es}.json`.

## Project structure

```text
public/
├── assets/       # Images, icons, and favicons
├── css/          # Global and section-specific styles
├── js/           # Interactions, DOM bindings, and internationalization
├── locales/      # English and Spanish translation catalogs
└── index.html    # Main document
```

## Run locally

The internationalization module loads JSON files over HTTP, so serve `public/` instead of opening `index.html` directly:

```bash
python3 -m http.server 4173 --directory public
```

Then open [http://localhost:4173](http://localhost:4173).

## Demy ecosystem

- [`demy-web-app`](https://github.com/smarteduhq/demy-web-app): Angular application for administrators and teachers.
- [`demy-web-service`](https://github.com/smarteduhq/demy-web-service): REST API and business logic.
- [`demy-report`](https://github.com/smarteduhq/demy-report): academic report and development evidence.

## License

This repository is distributed under the [MIT License](./LICENSE).
