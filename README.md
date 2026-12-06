# Pujan Concepts Private Limited

Website for Pujan Concepts Private Limited, live at https://www.pujanconcepts.in. The source is stored here and in the private GitHub repository. Vercel deploys every push to `main` automatically. The apex domain `pujanconcepts.in` redirects to `www`.

## Local preview

```bash
python3 -m http.server 4173
```

Then open `http://localhost:4173`.

## Open items

Add the registered office address and a contact phone number to the footer and legal pages (company websites in India should show the name, registered office address, CIN, phone, and email). Confirm the final company description.

Directors: Heli Viradiya is shown by name and title only ("Director"). Do not add a bio, photo, profile link, or other personal details for her. The registered email is `pujanconcepts@gmail.com`, the incorporation date is 16 September 2026, and the CIN is `U56302GJ2026PTC183711`.

Vercel project: `pujan-concepts-website` (Hobby plan). The `vercel.json` file sets clean URLs, security headers, and long caching for `/assets`.

The site includes Terms of Use, Privacy Policy, Cookie Policy, and General Disclaimer pages. These drafts describe the current informational website and should receive professional legal review before launch or before adding transactions, forms, analytics, advertising, accounts, or payments.

The Newsletter page is a public collection of short company and brand updates. It has no subscription form or email collection. Add new notes directly in `newsletter.html`, with a publication date and a source link when a note refers to a separate brand website.

The Careers page mirrors the P.S. Coffee role tracks as cards that link to the matching sections of https://www.pscoffee.in/join (anchors `#baristas`, `#operations`, `#specialists`, `#founders`, `#investors`, `#trade`). That page cannot be embedded because it sends `X-Frame-Options: DENY`. Update the cards here when P.S. Coffee changes its roles.

The share image is `assets/og-card.png` (1200 x 630). `assets/og-card.svg` is the source design.
