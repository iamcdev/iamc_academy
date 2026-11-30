# IAMC static website

A dependency-free, responsive one-page site for the International Academy of Maritime & Cruise Training. It uses only local assets and browser JavaScript; there is no server-side code, form collection, analytics, or third-party font request.

## Files

- `index.html` — page content, metadata, and educational organization structured data
- `assets/css/styles.css` — responsive layout and visual styles
- `assets/js/main.js` — mobile menu and current footer year
- `assets/images/` — favicon, carousel photos, and section photography
- `robots.txt` — allows search crawlers
- `_headers` — security headers for static hosts that support Netlify-style headers files

## Preview

Open `index.html` directly, or serve this directory with any static web server. No build step or package installation is required.

## Before publishing

1. Set the production domain, then add a matching canonical URL, absolute Open Graph image URL, and `url` in the JSON-LD data in `index.html`.
2. Create `sitemap.xml` using that production domain and add its URL to `robots.txt`.
3. Add IAMC's verified email address and admissions dates if they should appear on the site. The phone number is taken from the supplied promotional posters.
4. Confirm fees, course availability, package inclusions, placement terms, and STCW/Indian CDC details with IAMC before publication.
5. Serve the site over HTTPS. `_headers` follows the plain-text header-file convention used by Netlify-compatible static hosting; configure equivalent headers if using another host.

## Content source

Program names, durations, fee figures, and the detailed Surat address were transcribed from the supplied IAMC brochure. The phone number, course phases, listed package inclusions, and listed credentials came from the supplied promotional images. Page copy describes career support; one supplied gallery poster visibly advertises an “international placement guarantee.” Confirm the current written terms for that claim before publishing.

The hero carousel starts with the original IAMC hero image and normally advances every three seconds. After a previous/next arrow click, the next automatic change occurs after eight seconds. Its kicker, headline, supporting text and links change with each photo, and it respects reduced-motion preferences.

Three supplied IAMC promotional posters are included in a responsive training and career gallery. Because the artwork is displayed as provided, its original placement and certification claims remain visible within the images.
