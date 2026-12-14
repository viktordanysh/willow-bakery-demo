# Willow Bakery: insurance quote to purchase

An interactive prototype of a small-business insurance journey, from the first quoting question to purchase confirmation.

**Live demo:** https://willow-bakery-demo.vercel.app

> This is a design prototype built for a Corgi Design Engineer work trial. It is not a real insurance service.
> Rating, payment and policy issuance are simulated in the browser. No data is sent anywhere, no money moves and no policy is created.
> The Corgi name and logo belong to Corgi and are used here only because the trial brief asked for the brand kit.

## What it shows

- The whole journey in one screen flow: business type, details, cover, quote, a corrected answer, acceptance, test payment, confirmation and receipt.
- Every awkward state, not just the happy path: validation, leave and resume, a failed quote, an invalid or cancelled edit, a failed recalculation, a failed payment.
- One rule holds it together: a price belongs to the exact answers it was calculated from. Change an answer and the price is marked out of date, acceptance is cleared and checkout stays locked until a new price arrives.
- Desktop and mobile layouts, night and light mode, keyboard access, and status that never relies on colour alone.
- A still screen on phones: every step fits, nothing scrolls or jumps while you type.

## A note on night mode

The prototype opens in light mode, in Corgi's own colours. Please try night mode too: the **moon icon** in the top bar switches. I lean towards light interfaces myself, but a lot of people look at things like insurance on their phone in the evening, after the shop has closed, and for them a dark screen is simply kinder. So I built it from the same palette: the same orange, the same Geist, the same logo. `?theme=dark` opens night mode directly.

## How it is built

One self-contained `index.html`: plain HTML, CSS and JavaScript. No build step, no dependencies, no network calls. Open the file or serve the folder from any static host.

## Try it

In an empty field, press **→** (or double-click the field) to fill in the expected answer.

| Step | Answer |
|---|---|
| 1 · Business | Food and drink → **Retail bakery** (selling bread, cakes and pastries), or search "bakery" |
| 2 · Details | Willow Bakery · 2023 · One leased shop · 24 Willow Lane, Bristol, BS1 4QA · Alex Morgan · alex@willowbakery.example |
| 3 · Cover | Select **both**: public liability and business equipment |
| 4 · More | Turnover £180,000 · Employees **2** · Claims: None · Start 7 December 2026 |
| 5 · Check | Review, then **Get my quote** → **£65 a month** |

On the quote, press **Change** next to Employees and enter **4**. The price becomes **£82 a month**, shown beside the previous £65 with the reason. Then **Review and accept** → tick the box → **Continue to payment** → **Pay £82**.

The checkout is labelled TEST and comes prefilled: card `4242 4242 4242 4242`, expiry `12/29`, CVC `123`, name Alex Morgan. Any other card number is refused.

### Reset

**Demo controls** (top right) → **Start over and clear saved answers**, or **Start a new quote** on the confirmation screen.

### Trigger each state

Failures are switched on in **Demo controls** (top right; on a phone the button reads **Demo**). Each one fails once, then works on retry.

| State | How to trigger | What should happen |
|---|---|---|
| Validation | Press **Continue** with fields empty | An error appears at each field: under it on desktop, in place of its label on a phone. Other entries stay. |
| Leave and resume | Reload or reopen the tab at any point | The draft returns at the next unfinished step. No sign-in. |
| Generation failure | Tick **Quote generation**, then **Get my quote** | Answers are kept, **Try again** is offered, and no price is shown until it succeeds. Repeated clicks create one quote. |
| Invalid employee count | Leave it blank, or type `-1` or `2.5` | Error under the field; what you typed stays for correction. |
| Cancelled edit | **Change** → type 4 → **Cancel** | Still 2 employees and £65. |
| Recalculation failure | Tick **Recalculation**, then change 2 → 4 | The count stays 4. £65 is struck through and marked out of date. Checkout is blocked until the update succeeds. |
| Payment failure | Tick **Payment**, then **Pay £82** | Clear error and retry. The accepted quote and card details are kept. The retry creates one policy. |

### Deliberate limits

The brief supplied two prices only, so the prototype refuses rather than guesses: only the retail bakery can be quoted, employees can be 2 or 4, and with only one cover chosen the summary offers to add the other before pricing. The draft lives in the browser's local storage, so it resumes in the same browser only.

## Reflection

**What I noticed.** The brief looks like a form, but it is really about one number changing: 2 employees becomes 4, and £65 becomes £82. Almost every state in it asks the same question from a different angle: which price is true right now, and what exactly did the customer agree to? The happy path was the easy part. Keeping the interface honest through edits, failures and reloads was the real work.

**The main decision.** I gave the prototype one rule and applied it everywhere: a quote belongs to the exact answers it was priced on. If any answer changes, the price is marked out of date, the earlier acceptance is cleared, and checkout stays locked until a new price arrives. Cancelled edits, failed recalculations, a closed tab mid-update and edits after acceptance all follow from that one rule, so I did not need a special case for each.

**Other decisions.**

- *Correct in context.* The employee count is edited in a small dialog on the quote itself, so the owner sees the old price, the new price and the reason in one place. Every other answer has its own **Change** link too.
- *Explain the change in plain words.* "Your price went up by £17 a month because you now employ 4 people instead of 2. Your cover hasn't changed."
- *A still screen.* The card and the activity feed keep one size for the whole journey. When a step holds more than fits, the card's content is drawn a little smaller instead of scrolling, so a phone never scrolls, bounces or jumps while you type.
- *First question built around Corgi's customers.* Sectors come from Corgi's own industry list plus the small businesses a business owner's policy serves, with a search across all of them. It also understands a word typed in the wrong keyboard layout.
- *Motion with a budget.* Only two moments get the full animation: the quote arriving and the policy being bought. Everything else gets quiet feedback.
- *Status is never colour alone.* Errors carry an icon and text, the old price is struck through and labelled, and completed steps show a tick.

**Trade-offs.**

- A glass-like interface is a bolder reading of the brand than Corgi's flat white-and-orange pages. I kept the logo, the orange and Geist exact, and it opens in Corgi's light colours; night mode is one tap away.
- Fitting every step to the screen means that on the smallest phones the longest screens are drawn smaller. I chose that over scrolling, and would test it with real customers.
- A single file of plain JavaScript is easy to open and review, but it is not how I would structure production code.
- Refusing unsupported inputs (other trades, 3 employees) is accurate to the brief, but a real customer would hit those walls. In production these would be real prices.
- The quick-fill hints and the activity feed under the card are there to make review faster. The feed can be swiped back to read its history and returns to the newest line by itself. I would test whether real customers want either.

**What I would do next.** Test the cover step wording with real shop owners, especially "excess" and the stock-spoilage exclusion. Run a full screen-reader pass. Add address lookup, and a "continue on another device" link by email. Then break the screens into components and connect a real rating service.
