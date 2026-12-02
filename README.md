# Project Nightingale lender packet, version 6.0: read before you deploy

Private. This file is not uploaded (it is listed in `.vercelignore`). Issued 1 December 2026.

## What this folder is

The lender packet for Manulife | Comvest Credit Partners, version 6.0, ready to deploy on Vercel and locked with a password.

- `index.html` is the packet: both views (the largest partner renews, and does not renew) in one file.
- `middleware.js` is the lock. Every address on the site returns a password page until the right password is entered.
- `vercel.json` tells search engines not to index the site and browsers not to cache it.
- `package.json`, `robots.txt` and `.vercelignore` support the three files above.

## The password

`Sleep2026`. It is the one readers already have. It is written here and in `middleware.js`, and nowhere else. Send it apart from the link.

Each reader is asked for it once for this version, and then not again for seven days on that browser.

## To deploy

1. Open Terminal.
2. Paste this as one line, then press Return:

   `cd "$HOME/Desktop/SLEEP - ONE CARE/Project-Nightingale-Comvest-Packet-v6.0/project-nightingale-comvest-v6.0" && npx vercel --prod`

3. When it asks whether to link to an existing project, answer yes, and give the name of the project the current link runs on. It is most likely `project-nightingale-comvest`, the name of the last folder. Linking to it keeps the address readers already have.
4. When it finishes it prints a Production link. Open that link in a private window.
5. The password page should appear, headed "Project Nightingale". Enter the password. The packet should open on "Stop the losses now and sell Sleep Media by March.", with `V6.0` small at the top right.

Until you deploy, the link shows the last version (30 November).

## What to know

- The lock exists only on the deployed site. `index.html` opened from this folder asks for nothing, so share the link and never the file.
- The last version locked the page inside the file itself. This one locks the site at the door, which is the current CreditSwan standard. Readers see a password page either way.
- A link that ends in `#walk`, sent with the last version, now opens the Presentation, which takes the Walkthrough's place.
- To show the other view, add `?view=no-renewal` to the address, or use the switch on the first slide.
- To present it, press `PRESENT` at the bottom right of the first tab. The arrow keys move, and Esc stops.
