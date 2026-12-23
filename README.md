# Clinic website demo

A four-page static website built as a sample for small business owners in Adipur and
Gandhidham who have no website on their Google listing.

- Pages: `index.html` (home), `treatments.html`, `about.html`, `contact.html`
- `style.css` — the whole design, driven by the custom properties at the top
- `site.js` — mobile menu, scroll reveal, and the contact form that builds a WhatsApp message
- `hero.jpg`, `room.jpg`, `doctor.jpg` — replace these three files to re-skin

Mobile first. Every page carries a WhatsApp button, the clinic address, opening hours
and a Google Maps link.

## Re-skinning

1. Edit `site.config.json` (clinic name, doctor, phone, address, map query, WhatsApp text).
2. Replace the three photos in `img/` (keep the file names).
3. Edit the copy in `src/pages/*.html`; shared markup lives in `src/partials/`.
4. `node build.mjs` writes the flat deployable site to `dist/`.

The files at the root of this repo are the contents of `dist/`.

## Sample content

The clinic, the doctor, the reviews, the prices and the phone number are placeholder
copy for the demo. The phone number `+91 90000 00000` is not a real number and the
WhatsApp link does not reach anyone until it is replaced with the client's own.
