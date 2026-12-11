# Notes for anyone editing this page

Rules this page has been held to, with the reason, so they do not get undone by accident.

## Do not add "with tests" back

The demo cards once said the demos were "with tests". Two of the five demo repos have
zero tests, so the claim was false and it was removed in 76d1131. It is a statement
about code, not about clients: no confirmation from the client side can make it true.
If a demo gains a test suite, the card may say so for that demo only, after checking
that repo.

## Keep the demo labels and the "Where it stops" lists

The demos run on invented clinics, invented prices and invented bookings. The labels
and the limits lists are what stop a fictional clinic reading as delivered client work.
They are true as written; do not soften or remove them to make the page look stronger.

## Do not link the co-founder's Vercel pages from here

the5vs-work.vercel.app and the5vs.vercel.app sit on another account and cannot be
edited from this side. A lane may send them directly in outreach, but nothing this page
serves should point at them: a correction there is not ours to make.

## Links to the outreach site are intended

The logo, the Book a Call buttons and the footer site and service links point at
the5vs.netlify.app on purpose. They were restored in 82dfe73 after the client results
on the marketing site were confirmed by the owner.

## The smooth-scroll library stays out

The page used to load lenis from cdnjs at version 1.0.42, which cdnjs does not
have: the URL answered 404 on every visit, so smooth scrolling never ran and the
page always scrolled natively. The tag and its init call were removed in 4b01718.
It was left out on purpose, not broken: do not add a scroll-hijacking library back
to this page.
