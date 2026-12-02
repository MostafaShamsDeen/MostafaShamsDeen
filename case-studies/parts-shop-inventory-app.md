# Case study: inventory, sales and profit for a diesel-parts shop

**Client:** a shop selling car, truck and heavy-machinery diesel parts
**Built with:** React, TypeScript, Vite (installable web app), Firebase (Auth, Firestore, Hosting)
**Status:** sold as a yearly subscription, in daily use, and I support it

![The shop dashboard: net profit, sales, spend, quick actions and profit by category](images/parts-dashboard.png)

<sub>All screenshots come from the app's built-in demo mode, which runs on made-up products and sales. The shop's name and real data do not appear.</sub>

## The problem

The shop sells parts whose cost changes from one shipment to the next. The same filter might cost 11 in one batch and 14 in the next, and some parts sell at a negotiated price inside a range. With a notebook and a spreadsheet, the owner could see what was sold but not **what each sale actually earned**, which items were sitting on the shelf for months, or when a fast-moving part was about to run out.

Counting stock by hand was slow, and mistakes at the counter (the wrong price, the wrong item, a return that never got recorded) went unnoticed.

## What I built

An app the owner and staff use on their phones and on a computer at the counter.

- **One barcode per physical item, not per product.** Every unit gets its own label when it is received, carrying its own cost. When it is scanned at the counter, profit is calculated on that exact unit, so changing supplier prices never blur the numbers.
- **Scanning with the phone camera,** on Android and iPhone, working offline. A USB or Bluetooth scanner works too.
- **Receiving, labels and printing.** Scan to receive stock, print labels in one go, and see which new items still have no label ("5 labels to print").
- **Price ranges.** A part can have a fixed price or a range; the sale cannot be completed until a price inside the range is entered, and anything outside it is flagged.
- **Returns that keep the books right.** A returned item goes back on the shelf or is written off as damaged, with an expense recorded automatically, and every return can be undone.
- **Stock levels and alerts.** Each product has its own alert number; the app warns about low or sold-out stock, slow movers, items sold below cost and labels waiting to be printed.
- **Excel reports with live formulas.** Sales, stock, expenses and returns exported with filters, totals and barcode pictures, ready for the accountant.
- **Locked down.** Google sign-in only, an allow-list of the people who work there, strict database rules on every field, and strict browser security headers.

| Stock levels | On the phone | Labels to print |
|---|---|---|
| ![Stock levels with low and OK products and editable alert numbers](images/parts-levels.png) | <img src="images/parts-phone-home.png" alt="Phone home screen with profit and quick actions" width="260"> | <img src="images/parts-phone-labels.png" alt="Labels waiting to be printed on the phone" width="260"> |

## The result

- The owner sees real profit per sale, per product and per category, not an estimate.
- Stock is counted by scanning instead of by hand, and low stock is flagged before it runs out.
- Mistakes at the counter are caught by the app (prices outside the range, items already sold, returns) instead of at the end of the month.
- The shop pays for it as a yearly subscription, and I keep supporting and improving it.

## What I'd point out as a product decision

The obvious design is one barcode per product. I chose **one barcode per physical item**, which costs a little more labelling but answers the question the owner actually cares about: "how much did I make on this sale?" The rest of the app (receiving, returns, profit reports) follows from that one decision.
