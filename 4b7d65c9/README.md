# Fietz — Social Media Justice Help Now landing page

Re-created Dec 8, 2026 from the user's uploaded files
(`index-286f2739.html`, `style-1326fdee.css`) with the client's edits applied.
This is the design-image case-review page rebranded to the Fietz campaign
(SuperAwesomeLawyer.com — Jeremy Fietz, Attorney, 401 Mendocino Ave Ste D,
Santa Rosa, CA 95401), live at https://thefamilyjusticefirm.com/4b7d65c9/.
Static HTML + CSS only. Pixel 1892970894327129 + ViewContent, MTAA CIPA
block, and the Typeform embed (data-tf-live 01KSWKH557QMZ30Y4QRF3VEABM)
carried over untouched. Stylesheet: `css/style.css?v=2`.

## Client edits applied

1. **Page title.** The live page's tab still reads "Social Media Justice
   Help Now | Weitz & Luxenberg" (checked Dec 8). The uploaded file's title
   already reads "Social Media Justice Help Now | SuperAwesomeLawyer.com -
   Jeremy Fietz, Attorney" and contains no Weitz & Luxenberg anywhere, so
   deploying this file fixes the tab. Because the client flagged link
   previews, matching `og:title` / `og:description` / `og:type` tags were
   added so previews show the Fietz title too (remove them if unwanted).

2. **Mobile form placement — both options done.** The photo figure was
   moved out of the copy column to after the form card in the DOM. On
   desktop it sits in the left column below the copy while the form card
   spans both rows on the right (same look as before); on mobile the grid
   stacks copy → form → photo, so the form card is above the photo, right
   under the headline block, instead of a screen and a half down. The
   header "Free case review" is now a teal button that jumps to `#form`
   (mobile header kept on one row: compact button, logo capped at 175px).

5. **Footer.** "agree to your Privacy Policy and Disclaimer" now reads
   "agree to **our** Privacy Policy and Disclaimer", and the Disclaimer
   link is back in the footer nav (Terms of Use / Privacy Policy /
   Disclaimer). NOTE: the Disclaimer href is `disclaimer.html`, the old
   page's relative target. The Terms and Privacy links point to
   masstortadagency.com; if the disclaimer lives there too, swap the href
   (one word). No standalone disclaimer page was found linked from the
   masstortadagency.com Terms footer, so no URL was guessed.

## Notes

- Items 3 and 4 were not in the client's message as forwarded (the list
  jumps 2 → 5). Send them over if they exist.
- Images are referenced but not in this folder: `images/logo.webp`
  (header + footer) and `images/mom1.png` (hero photo). Include them in
  `images/` when deploying — they are already on the live server.
- The form frame keeps its fixed heights (730px desktop / 480px mobile,
  internal scroll) as in the uploaded files; the Typeform embed sets its
  own 500px height inside it.
