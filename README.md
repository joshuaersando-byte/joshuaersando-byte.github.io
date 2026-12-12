# Joshua Paul B. Ersando — Portfolio

A static GitHub Pages portfolio for virtual assistance, Shopify and e-commerce support.

## Pages

- `index.html` — introduction, selected work, services, experience and contact.
- `sleevelle.html` and `magnuslab.html` — client storefront examples and original screenshot archives.
- `creatives.html` — AI-assisted static ad concepts, categories and image previews.

## Editing

The portfolio uses plain HTML, CSS and JavaScript with no build step. Update shared navigation and contact details consistently across all four pages. Site-wide styles are in `assets/style.css`. Local fonts are declared in `assets/fonts.css`.

CV requests currently use an email link. Add a direct public PDF only after the owner explicitly approves that file for public publication. Keep role dates, responsibilities, titles and contact details aligned across the approved PDF and pages.

Creative gallery links preserve the PNG original in `href`. Set `data-preview` to the optimized display WebP in `assets/previews`. The native dialog uses the display image and keeps a separate original link.

The homepage and Sleevelle page reuse existing public images for social previews. New 1200 × 630 previews for MagnusLAB and Creatives are in `assets/social`. Keep titles, descriptions, canonical URLs, social fields and `sitemap.xml` aligned when adding or renaming pages.

## Before publishing

Check internal links and fragment IDs, CV request links, mobile navigation, image loading and errors, filters, keyboard arrows, Escape and focus return. Review narrower widths and increased text size. Keep client records private and use only supportable statements about past work. Do not add commercial metrics without evidence.

Changes to the publishing branch are built and deployed by GitHub Pages. Keep original client screenshots available when updating previews. Unrelated projects elsewhere in this repository are independent of these portfolio pages.

CSS and JavaScript references use a `?v=` content version. When changing these assets, update the version in all page references so returning visitors receive the matching styles and scripts.
