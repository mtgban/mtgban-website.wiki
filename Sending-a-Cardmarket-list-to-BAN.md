# Sending a Cardmarket list to BAN

[cm-banner](https://github.com/mtgban/cm-banner) is a browser extension that reads the offers on a Cardmarket seller's page and hands them to BAN's [Uploader](https://www.mtgban.com/upload), which prices every card against the stores BAN follows. It can also save the same rows as a CSV you upload yourself.

The extension parses the page in your browser and sends your cards nowhere on its own. It opens BAN's upload page in a new tab and passes the rows to it, or hands you a file.

## What you need

- **A BAN login with a tier that includes the Uploader.** The list is priced in your own session, so a signed-out reader, or a tier without the Uploader, gets a page that says why instead of a priced list.
- **A Cardmarket login**, to read a seller's whole list. Signed out, Cardmarket shows only the first page, so the panel offers *this page only*.
- **Chrome, Firefox or Safari.** The extension is not in any browser store; it is loaded from its folder.

## Installing

Download or clone [mtgban/cm-banner](https://github.com/mtgban/cm-banner), then:

- **Chrome:** open `chrome://extensions`, turn on *Developer mode*, choose *Load unpacked* and pick the folder.
- **Firefox:** open `about:debugging#/runtime/this-firefox`, choose *Load Temporary Add-on* and pick `manifest.json`. Firefox drops a temporary add-on when it restarts, so this is redone each session.
- **Safari:** it needs an app wrapped around it, built with Xcode: run `xcrun safari-web-extension-converter .` in the folder, run the generated project once, then enable the extension in Safari's settings. An unsigned build also needs *Develop → Allow Unsigned Extensions*, which Safari resets when it quits.

## Using it

1. Open a seller's offers on Cardmarket: `cardmarket.com/<language>/<game>/Users/<seller>/Offers/…`, with any filters you like. A **CM BANNER** panel appears in the bottom right, for games BAN prices.
2. Pick what to send by clicking the panel's heading:
   - **CM BANNER - all offers** (the default) reads the seller's whole list, page by page, whichever page you are on.
   - **CM BANNER - this page only** takes just the rows on screen.
3. Press **Send to BAN**:
   - **This page only** sends in one click.
   - **All offers** takes two. The first click reads the pages, about one a second, with the count ticking up in the heading. When it is done the button reads **READY**, and the second click opens BAN and hands the rows over. Browsers only let a click open a tab for a few seconds, and reading a long list takes minutes, so the tab waits for that second click.
4. A BAN tab opens on **Receiving a card list**, says *Waiting for the card list…*, then *Pricing N rows…*, and lands on the Uploader's results, headed as a list from Cardmarket with a link back to the seller's page.

Each game goes to its own BAN site: Magic to `mtgban.com`, Pokemon to `pokemon.mtgban.com`, and likewise for Yu-Gi-Oh, Lorcana, One Piece, Flesh and Blood, Riftbound and Gundam.

**CSV** saves the same rows as `mkm-<game>-<date>.csv` instead, for the Uploader's file input. Rows already read for a Send are reused, so nothing is read twice.

Press **Escape** to stop a read; its rows are thrown away. While a read runs, and while rows read for a Send are waiting, Cardmarket asks before you leave the page, because leaving loses them.

## What to know about the result

- **Prices are converted to dollars**, since BAN's prices are, at the same exchange rate BAN uses.
- **Conditions fold** from Cardmarket's seven grades to BAN's five; both played grades land on HP.
- **Altered, signed and inked listings are skipped**: they are not a printing the catalog knows.
- **Non-English cards are priced as the English printing.** They are kept, so your own cards don't vanish from your valuation, and the panel says how many there are.
- **A card whose thumbnail had not loaded** is matched by name and set instead of Cardmarket's id, so it still lands.

Hover the panel's heading to see what was skipped or may be valued as something else.

## When something goes wrong

| What you see | What to do |
|---|---|
| *The upload page was blocked; use the CSV* | Your browser blocked the new tab. Allow pop-ups from cardmarket.com, or press **CSV**. The rows are kept, so nothing is read again. |
| *The upload page was closed; use the CSV* | The BAN tab was closed before it received the list. Press **Send to BAN** again. |
| The BAN tab says you need to log in | Log in there: you return to the same page and the list is still on its way. |
| The BAN tab says your tier does not include the Uploader | The list can't be priced on this tier. Save it with **CSV** instead. |
| The read stops part way with a warning | Cardmarket sometimes interrupts a long read with a check. Reload, clear the check as usual, and run it again. A partial list is still sent, and the heading says it is short. |
| No panel appears | It only shows on a seller's *Offers* page, for a game BAN prices. |

## Opening the page yourself

`/upload/handoff` on any BAN site is the page the extension hands the rows to. Opened by hand it receives nothing, and instead documents what it accepts, for anyone building another sender. To price a list yourself, paste or upload it at [/upload](https://www.mtgban.com/upload).
