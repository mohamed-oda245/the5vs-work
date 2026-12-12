# Rebuild against the review (preview page)

Source: `the5vs-preview-review-8fcaafdf.md`. Branch: `site-rebuild-review`. Nothing deployed.

## Order the work was done in

1. **"Selected Work" nav link cut.** It opened `the5vs-work.vercel.app`, which carries the four fabricated client cases. Nothing replaces it except the demos section on this page (`#demos`).
2. **Claims layer cut.** The comparison table with invented competitor prices and weaknesses, `MOST POPULAR`, "Most businesses start here", the SLA, the four-hour response promise, "every engagement closes with a number", the three-package ladder and the "hiring an analyst costs 15,000-25,000" line are gone. In their place: one offer, one price, and the "What it doesn't do" block.
3. **Visible defects fixed.** Lenis 1.0.42 (404 on every visit) is gone with the rest of the libraries; the flag emoji are gone (no currency switcher); the intro loader, custom cursor, three.js hero, GSAP reveals and lucide icon set are gone; Arabic is set with `letter-spacing: 0` and IBM Plex Sans Arabic; muted text is `#5A605D` on `#F7F4ED` (5.6:1); the language toggle is in the header at every width; first paint is about 295 KB instead of 1.7 MB.
4. **First screen rewritten.** It names the product, the audience and the next step in both languages. One primary CTA and one quiet WhatsApp link instead of four doors.
5. **A real artifact in the first screen.** A still of the clinic assistant mid-booking, captured from the live demo, with the caption saying it is a demo clinic and linking to it. The voice call is on the page as a 36-second recording; the real-estate assistant, ShiftRelay, the sheet-to-dashboard demo and the product-page sample are linked with one line each.
6. **The rest of the line-by-line and structural list.**

## Price

Published as instructed: 1,500 EGP a month for the WhatsApp assistant, no setup fee, first month starting when it goes live. Custom build work starts at 10,000 EGP, quoted in writing, half before and half at handover. **Note for the owner: this differs from the 10,000 setup + 1,500/month recorded on 10 Dec; the page now states no setup fee.**

## Second mobile

`+20 155 354 8127` is removed. One WhatsApp number (`+20 155 266 9559`) and the form.

## Deliberately left out

- The ROI "hours saved" slider: replaced with a calculator of what the questions cost now, using only the visitor's numbers and no savings claim.
- The quote estimator: it priced three tiers that no longer exist.
- The currency switcher: one price, in EGP.
- The theme toggle: one palette.
- Links to `the5vs.vercel.app`, `the5vs-work.vercel.app` and `the5vs.netlify.app`: `NOTES.md` says the netlify links were intended, but that site carries the same client claims.
- The co-founders' photos: nobody has confirmed a face for a public page, so the block carries names, roles and LinkedIn links only.

## Still to check before deploy

- The Horizon Services 5.0 review is on the page as a rating and what it was for, with no invented quotation.
- Franco-Arabic is not claimed; the assistant is described as Arabic and English.


## Round 2

- **Five co-founders named**, each with a role line and a LinkedIn link: Mohamed Ouda (CEO), Abdelrahman Fouad (CTO), Ziad Sherif (COO), Kerolos Thabet (Head of Delivery), Faisal Alahmadi (CMO). No photos.
- **Five FAQ answers added**, in both languages, on the owner's policy: the WhatsApp Business account sits in the client's name with their card on it, so Meta's per-message charge lands on the client; the number stays the client's; month to month with a month's notice and a fixed quote for custom work; it stops at the end of the paid month and the setup is kept 30 days; the account, number, price list and conversations stay the client's.
- **The booking card now has an English reading.** The demo's desk screen renders its labels in Arabic only (they are hard-coded in the demo page), so there is no English capture to take. Under the real capture the page prints the same card's fields in English, in one line, for the English reader.
- Hallmark gate 58 still fails on the FAQ band: 358 words in the 900px window, recorded in the CSS stamp as a dismissal with the reason.
