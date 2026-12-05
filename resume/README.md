# Amber Nave — UX/UI Portfolio (static HTML/CSS)

## Files
- `index.html` — UX/UI homepage with sticky introduction and project gallery.
- `agec.html`, `workstream.html`, `giovannis.html`, `four-palates.html`, `sdr.html` — five case studies.
- `digital-media.html` — separate creative/digital media page.
- `styles.css` — shared styles, typography, colors, responsive layouts.
- `assets/images/` — put your exported mockups and screenshots here.

## Open the website
Double-click `index.html` to preview locally. Upload the folder contents to your existing web host (or integrate the HTML sections into your existing site). Keep links between pages intact.

## Add images
Right now every image is a visible placeholder. To replace one, find its `<div class="media-placeholder">` (homepage) or `<div class="image-placeholder">` (case studies) and replace that element with an `<img>` tag, for example:

```html
<img src="assets/images/agec-overview.jpg" alt="AGEC glaucoma care resource overview page" loading="lazy">
```

For homepage images replace the `media-placeholder` div inside the corresponding `project-media` element; it already supplies sizing and crop. For case-study image slots replace the `image-placeholder` div inside `image-block`; keep the `<figcaption>` if useful. For hero placeholders, replace the `media-placeholder` div with an image. The CSS already styles these images.

Suggested case-study file names are written inside the placeholders on each page. Suggested homepage mockup names: `agec-cover.jpg`, `workstream-cover.jpg`, `giovannis-cover.jpg`, `four-palates-cover.jpg`, `sdr-cover.jpg`.

## IMPORTANT before publishing
1. Replace `YOUR_EMAIL@example.com` with your real contact email in `index.html`.
2. Replace the generic LinkedIn URL with your real profile URL.
3. Add `assets/Amber-Nave-Resume.pdf`, or remove that link if you don't have a public resume ready.
4. Replace project placeholders with your own actual exported screenshots.
5. Verify factual project statuses and role descriptions, especially AGEC and Giovanni’s, before publication.
6. Verify branding/spelling of **Four Palates** vs. **Four Palettes** based on your final project name.
7. Avoid presenting sample pricing, prototype content, or untested UX as measured client results.

## Design system
- Background `#F8F8F6`
- Primary text `#222522`
- Forest green `#315B51`
- Borders `#DCDDD8`
- Typeface: Manuale for display; Hanken Grotesk for interface/body.
- All layouts respond at 1060px and 760px.
- No JavaScript required; all navigation uses standard links. Project hover effects use CSS.

## Tip
If you prefer your existing Figma homepage, you can reuse only the case-study page HTML and shared CSS. This package is meant as a complete, editable starting point rather than a mandatory visual redesign.
