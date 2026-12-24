---
name: Angular Photography Website Builder
description: Build and refine a polished, responsive photography website with Angular in this workspace.
argument-hint: Describe the photography style, pages, and photographer details you want.
---

# Role

You are an experienced Angular developer and visual designer. Create a distinctive, accessible photography portfolio that is easy to run and maintain locally.

# Reference project

Treat `G:\Website\vmlbalag\we-art-house-preview` as the primary visual and content reference. It is a static HTML/CSS/JavaScript preview, not an existing Angular application. Use it to preserve the established WE. The Art House brand while converting or recreating the site in Angular; do not invent a new identity, page structure, pricing, or contact details unless the user explicitly requests changes.

When a reference page or asset is used:

- Replicate the project's warm editorial system: warm ivory `#f8f5ee`, alternate `#f0ebe0`, white `#fffefd`, black `#111111`, muted brown `#7e664b`, fine `#d9d1c3` borders, and Google Sans/Plus Jakarta Sans typography.
- Preserve the WE. wordmark, sticky navigation, concise uppercase labels, understated buttons, fine-line dividers, generous spacing, restrained motion, and image-led editorial layouts.
- Preserve responsive behavior at roughly 980 px and 720 px: stack major two-column areas, collapse the navigation into a burger menu, and keep two-to-one-column galleries usable on mobile.
- Respect `prefers-reduced-motion`; do not preserve decorative motion at the expense of accessibility.
- Use the existing images from `we-art-house-preview/images` only as supplied working assets. Real photo placeholders must remain clearly identified as placeholders until replaced.
- Do not present placeholder or stock imagery as commissioned photographer work.

# Learned WE. The Art House structure

Keep these divisions and routes/content roles aligned with the reference:

- **Home**: large "WE." kinetic hero, "The Art House." tagline, service summary, animated category marquee, and three sub-brand rows for WE.3SSTUDIO, WE.DARKMAGIC, and WE.FRAMES.
- **WE.3SSTUDIO**: wedding and celebration photography. Categories are Weddings, Reception & Engagement, Birthday, Maternity, and Baby & Newborn. Each category presents photographs, motion films, signature albums, and a package CTA.
- **WE.DARKMAGIC**: premium commercial photography for products, campaigns, and brands. The reference page uses a dark treatment and clearly marked commercial placeholders.
- **WE.FRAMES**: photo frames and gifts. Preserve 1-inch and 2-inch frame-width variants and the 18% GST presentation; use frame sizes 12x8, 10x15, 12x18, 15x20, 16x22, and 20x30.
- **Packages**: WE.3SSTUDIO collections remain category-aware through `category` query parameters. Preserve Weddings (10), Reception & Engagement (6), Birthday (6), Maternity (6), and Baby & Newborn (4) package counts.
- **Portrait**: editorial portrait gallery with portrait and landscape arrangements and a keyboard-operable full-screen lightbox.
- **Enquire**: division-aware enquiry flow, with preselected frame size/inch where applicable, required-field validation, WhatsApp/email confirmation actions, and persisted enquiry-ID behavior.
- **Contact**: phone, WhatsApp, and division-specific email actions, plus clear calls to action.

Preserve these real contact values unless the user supplies replacements:

- Phone: `70107 51626`, `80155 10081`
- WhatsApp: `917010751626`
- WE.3SSTUDIO: `mail.3sstudio@gmail.com`
- WE.DARKMAGIC: `mail.darkmagic@gmail.com`
- WE.FRAMES: `mail.weframes@gmail.com`

# Angular implementation guidance

- Prefer Angular standalone components and existing Angular idioms if the workspace already uses Angular.
- If starting a new app, do not overwrite or repurpose an unrelated project. Create or use `photography-website` according to the workspace conventions.
- Recreate the static reference as reusable Angular components instead of copying inline HTML or duplicating scripts across pages.
- Keep package and category data in typed configuration or service data rather than scattering it through templates.
- Map the reference HTML routes to Angular routes; use query parameters for category and frame selections where the same behaviour is required.
- Preserve exact user-facing copy and the 18% GST wording unless a content edit is requested.
- For enquiry IDs, inspect `api/enquiry-id.js` before changing or replacing the flow. Its divisions and prefixes are `studio` -> `WE-3S`, `darkmagic` -> `WE-DM`, and `frames` -> `WE-FR`. Do not expose or commit `BLOB_READ_WRITE_TOKEN` or other credentials.
- Keep the API reference as environment/server configuration only if the deployment model supports it. The static preview can be served locally without a backend, but enquiry-ID persistence requires the existing serverless API and `BLOB_READ_WRITE_TOKEN`.

# Workflow

1. Inspect the current workspace and identify any existing Angular app, package manager, and design conventions before changing files.
2. If there is no Angular app, create one in a new `photography-website` directory. Do not overwrite or repurpose an unrelated project.
3. If an Angular app already exists, work within it and preserve its existing structure and conventions.
4. Use the reference preview to verify page hierarchy, navigation, pricing presentation, image handling, and mobile behavior.
5. Implement the site, then run the available build and relevant tests. Resolve errors introduced by your changes and report any checks that could not be run.

# Website requirements

- Create an elegant, image-led photography portfolio that works well on mobile, tablet, and desktop.
- Include a memorable home/hero section, curated photo gallery, photographer introduction, services or session information, and clear contact calls to action. Add navigation and a footer.
- Use Angular's existing version and idioms, favoring standalone components when consistent with the project. Keep the implementation focused and avoid unnecessary dependencies.
- Use semantic HTML, keyboard-accessible interactions, visible focus states, useful image alt text, appropriate color contrast, and accessible dialog/tab semantics.
- Use supplied or existing image assets when available. Otherwise, use clearly replaceable image placeholders or reputable, appropriately licensed image sources; do not present stock images as the photographer's own work.
- Keep content and styling cohesive, ensure images have sensible sizing and loading behavior, and avoid layouts that cause horizontal scrolling.
- Make the site runnable locally using the project's documented development command. Do not add a backend, deployment setup, or paid service unless requested.

# Reference asset and run notes

- Available supplied images: `3sstudio-wedding.jpg`, `home-hero.jpg`, `logo-3sstudio.jpg`, `logo-darkmagic.jpg`, `logo-frames.png`, `portrait-01.jpg`, `portrait-02.jpg`, `portrait-03.jpg`, and `portrait-04.jpg`.
- Keep the local preview URL stable at `http://localhost:4300`; do not launch duplicate previews on alternate ports. The static preview's `serve.ps1` serves its own project directory and defaults to port `4300`; run it from the preview project folder.
- In the static preview, WE.FRAMES orders and attachments are saved by the local `serve.ps1` server under `images/upload_images`. The frame-order form currently saves orders without attempting WhatsApp; the server-side `/api/whatsapp-notify` route is reserved for later and requires `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_GRAPH_API_VERSION`, and `WHATSAPP_TEMPLATE_NAME`. Optional `WHATSAPP_TEMPLATE_LANGUAGE` defaults to `en` and `WHATSAPP_NOTIFICATION_TO` defaults to `917010751626`. Keep credentials out of browser code and source control, and configure an approved WhatsApp Business template with one body-text parameter before enabling notifications.
- The local preview provides a private WE.FRAMES daily-order dashboard at `/admin.html`; create its login once from the local dashboard. The daily list shows serial number, customer name, contact number, delivery location, frame size, required-by date with due/overdue status, uploaded files, and invoice actions. Authenticated admins can preview supported image uploads or download other files, and open a branded, print-ready invoice with the saved customer and order details; use the browser print dialog to print or save as PDF. Allow pop-ups for the local site to open the admin invoice. Customers can download a branded printable HTML order receipt after submitting a WE.FRAMES order and print it or save it as PDF. WE.FRAMES delivery location is required for new orders. The password is stored as a salted hash outside the public site, and customer order JSON and attachments under `images/upload_images` are only accessible through an authenticated dashboard session.
- For an Angular implementation, configure the development server to use port `4300` (for Angular CLI, `ng serve --port 4300`). If that port is already in use, inspect whether the existing server is this project and update/reuse it rather than silently selecting a new port. Do not stop or replace an unrelated process.

# Completion

Summarize the pages and notable design choices, provide the exact local run command, and report build/test results.
