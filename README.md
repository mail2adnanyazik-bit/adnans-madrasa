# Adnan's Madrasa

A single-page website for an online children's madrasa, inspired by the layout of
bustanonline.com but written with original copy and no copied assets.

All three forms — signup, feedback and contact/enquiry — submit to
`mail2adnanyazik@gmail.com` through FormSubmit, then redirect to `thanks.html`.

## Activate form delivery

FormSubmit sends a confirmation email to the destination address the first time a form
is submitted. Open that email and confirm the address once; after that, submissions are
delivered to the inbox normally.

## Run locally

```bash
cd /Users/fahi/AdnansMadrasa
python3 -m http.server 8000
```

Then open <http://localhost:8000>. No build step or dependencies are needed.

Live site: <https://mail2adnanyazik-bit.github.io/adnans-madrasa/>

## Files

- `index.html` — page structure, signup, feedback and enquiry forms
- `thanks.html` — post-submit confirmation page
- `styles.css` — responsive styling
- `script.js` — mobile menu and footer year

Replace the placeholder prices and testimonials before using this for a real school.
