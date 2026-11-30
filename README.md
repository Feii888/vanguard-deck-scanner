# Vanguard Deck Scanner

Reads Decklog deck codes from Cardfight!! Vanguard results images (tournament graphics, screenshots,
X / Twitter posts) and shows every deck, grouped by team placement and seat for team events.

Open it: https://feii888.github.io/vanguard-deck-scanner/

- **iPhone / iPad:** open the link in Safari, tap Share, then *Add to Home Screen*.
- **Android:** open the link in Chrome, then *Add to Home screen* or *Install app* in the menu.
- **Mac:** use the link, or download `Vanguard Deck Scanner for Mac.zip` from this repository.
- **Windows:** use the link, or save `index.html` and double-click it.

Images are read on your own device and are not uploaded anywhere. Deck pictures come from Decklog;
X post pictures are looked up through FxTwitter. The text reader (Tesseract.js) loads from jsDelivr.

**Share** makes a short link (`#s=` and a 10-character code). The shared decks, placements and seats are stored
by a small Cloudflare Worker under a code made from the results themselves, so the same results always get the
same link; nothing about who shared them is stored. If it can't be reached, Share falls back to a longer link that
carries the results itself, after the `#` (browsers never send that part to a server). The downloaded file and the
Mac app always make that longer link, pointing to the website, since the short-link service answers only the website.
Sharing is limited to 10 links a minute per browser, then pauses for 5 minutes.

The website copy counts visits and a few app actions (such as "scan started", "X link used" or "results shared")
with [GoatCounter](https://www.goatcounter.com/), including the public address of each X post that gets scanned
and, for troubleshooting, each share link made or opened (usually the short `#s=` link; opening it shows the
shared decks). No cookies, nothing personal, and never pictures or other links. The downloaded `index.html` and
the Mac app count nothing. A copy of the app on another website, or the app shown inside another website's page,
sends only that website's address, so they can be found.

© 2026 Feii888. All rights reserved. You're welcome to use the app and to download it for your own use, but please
don't copy it to another website or reuse its code: share the link instead. See `LICENSE`.