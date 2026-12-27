# waybill.ge for Claude Code

The financial connector for businesses in Georgia. This plugin connects
Claude Code to [waybill.ge](https://waybill.ge), so you can issue and
track RS.GE e-waybills and e-invoices, ask read-only questions about
your Balance.ge or 1C (OneSoft) accounting, your QuickShipper deliveries,
your GeoNav vehicles and your Bank of Georgia, TBC Bank and ProCredit
Bank accounts, and check companies in the public registry and the official NBG exchange
rates, in plain language.

## What it does

- **RS.GE e-waybills:** look up counterparties by TIN, draft waybills,
  activate them after you confirm (several approved drafts in one go, or
  save and activate in one step), find issued and received waybills by
  buyer or supplier, date, amount or text in the comment (such as an
  order number), with totals, or read one by the number printed on it.
  List the goods lines of up to a year of waybills in one call, and see
  which waybills and e-invoices changed since your last check.
  Close delivered waybills, confirm or reject incoming ones, and create
  invoices from waybills. When a transporter company carries the goods,
  draft a carrier waybill and send it to the transporter after you
  confirm; the transporter adds its own driver and vehicle. For a
  return, suggest the waybill it sends goods back from, matched by goods
  (RS.GE keeps no link between them). Confirm changes before editing a
  saved draft, then confirm the updated draft before activation.
  Correct an active or closed waybill (quantities, prices,
  goods lines, addresses, driver) after you confirm the change, and see
  what was corrected on a waybill, when and (where RS.GE records it) by
  whom.
- **RS.GE special invoices:** view issued and received invoices for petroleum
  products, including fuel and bitumen, with their goods and amounts. As
  the buyer, confirm or reject (with a reason) an invoice a supplier sent,
  or confirm the supplier's cancellation, after you confirm the action.
- **RS.GE tax account card:** see the company's tax debt and
  overpayment today (fines and interest included), the balance of each
  tax on a date, and the card's entries for a period (accruals,
  payments, refunds and offsets). The connected RS.GE user needs the
  *აღრიცხვა ანგარიშგება* read right.
- **RS.GE e-invoices:** find invoices you issued or received by
  counterparty, date, RS.GE number, amount or comment text, add up a month's output
  and input VAT in one step, confirm the received invoices you name as
  their buyer after you see them and say yes, ask the sellers of
  waybills you received for their missing invoices (one request per
  seller and month, sent after you confirm), issue an advance invoice
  for a prepayment or a regular invoice without a waybill, send it to
  the buyer after you confirm, and complete an advance by offsetting its
  VAT against the final invoice. Correct an invoice you already sent (a
  new price or quantity, returned goods, a canceled operation): Claude
  prepares the correction, shows the old and new lines and the VAT
  change, and sends it only after you confirm. This is also how a
  waybill that already has an invoice is fixed. Invoice several waybills
  at once, or a waybill's goods together with services such as labour,
  a call-out or transport, and rename, add or remove lines on a saved
  invoice (for example to add the client's order number) before it is
  sent. Delete saved drafts that were never sent, after you confirm
  which ones, or give a saved draft a new comment (it becomes a new
  draft with a new ID).
- **Balance.ge accounting:** clients and vendors, items
  (found by code, barcode or name), stock levels, prices, the fixed-asset
  register (where each asset is and who holds it), sales, returns,
  purchases, transfers (a sale's lines and its RS.GE waybill), the
  waybills Balance issued and cash receipts (with the sale each pays, when
  Balance recorded one), an
  item's movement history by date, who owes you and whom you owe, the general ledger and monthly cash flow. The one
  write is a sale's or purchase's comment, added after the existing one
  once you say yes. Nothing is ever posted to your ledger.
- **QuickShipper deliveries (read-only):** live delivery quotes for a
  route, your recent orders by date or status, and one order's status
  history and tracking link. Nothing is booked, changed or canceled.
- **GeoNav fleet tracking (read-only):** ask where your vehicles are,
  how far each drove on a day, its trips, route and GeoNav alerts, with
  fuel and engine readings. Nothing changes in GeoNav and no command
  reaches a vehicle.
- **1C accounting (read-only):** your own 1C publication (for example one
  hosted by OneSoft): items, customers and suppliers, a counterparty's
  contracts, stock, prices, receivables and payables, cash, exchange
  rates, one document's lines, account turnovers and the trial balance,
  documents by period and customer with their author, the newest
  postings, sales per customer with ABC classes, a counterparty's
  contacts and the 1C users. Nothing is created, changed or posted in 1C.
- **Bank of Georgia accounts (read-only):** current balances,
  transactions filtered by direction, counterparty, amount or payment
  purpose, and period totals with daily balances, for the accounts you
  choose. One question can search all your connected banks at once,
  and money moved between your own accounts is marked, so it can be
  kept out of income and spending. waybill.ge cannot make payments or
  transfers, or sign anything at the bank.
- **TBC Bank accounts (read-only):** current balances (with the
  overdraft limit where TBC states one), transactions and period totals
  for the accounts you choose. When you connect, Find my accounts
  suggests the accounts with recent movements that your key can read.
  The list can miss accounts, so add any other one by its IBAN on the
  connection's page. Same rule: no payments, transfers or signing at the
  bank.
- **ProCredit Bank accounts (read-only):** current balances,
  transactions and period totals for the accounts you choose, over the
  last 90 days (ProCredit Bank states no available balance). Same rule:
  no payments, transfers or signing at the bank.
- **Public registry and NBG rates (read-only):** check a Georgian
  company in the National Agency of Public Registry (NAPR): its status
  and legal form, the liens recorded against it, and the registration
  applications for a property by cadastral code. Get the National Bank
  of Georgia's official exchange rates for any day, or for a range of up
  to a year (an older range can take a few requests: the first answer can list
  days not filled yet in `missing_days`). These read public
  sources and need no connection. They look up companies and property,
  not people.

The plugin adds one remote MCP server, `waybill`, at
`https://waybill.ge/mcp`, and two skills. The `waybill-safety` skill
has Claude show you a waybill or e-invoice draft and wait for an
explicit yes before editing a saved draft or a binding RS.GE action (activate, close, correct,
send to a transporter, confirm, create invoice, correct, send or delete an
e-invoice, offset an advance, attach invoices to a VAT declaration), treat QuickShipper
quotes as prices rather than bookings, keep slow 1C trial balance windows
narrow, treat the bank and GeoNav tools as read-only, never search the
public registry for people or report a guess when a public source is
down, and never ask for your RS.GE, Balance.ge, QuickShipper or 1C
passwords, your Bank of Georgia, TBC Bank or GeoNav API key or your
ProCredit Bank service user's password in chat. A second skill, `waybill-setup`,
helps you sign in, connect a system and fix a connection that stopped
working.

The waybill.ge server serves the same two skills itself, to apps that load
skills from MCP servers (Skills over MCP, in beta in Claude and Claude
Code), so you get them without the plugin too.

## Install

In Claude Code:

```
/plugin marketplace add sepivip/waybill-claude-plugin
/plugin install waybill@waybill-ge
```

Or from a terminal:

```
claude plugin marketplace add sepivip/waybill-claude-plugin
claude plugin install waybill@waybill-ge
```

## Sign in

Sign-in is OAuth. The plugin contains no API keys, tokens or passwords.

1. After installing, run `/mcp` in Claude Code, select `waybill` and
   choose **Authenticate**. You can also run `claude mcp login plugin:waybill:waybill`
   from a terminal.
2. Your browser opens waybill.ge. Sign in with your email (a one-time
   code) and approve access.
3. In the waybill.ge dashboard, connect your RS.GE service user and,
   if you use them, your Balance.ge companies (turn on web-service export
   and create a separate Balance.ge user first; the
   [Balance.ge setup guide](https://waybill.ge/dashboard/integrations/balance/setup)
   shows each step and where the 4-digit App ID is), QuickShipper accounts,
   1C publications (with a dedicated read-only 1C user; the
   [1C setup guide](https://waybill.ge/dashboard/integrations/onesoft/setup)
   lists the one-time steps inside 1C) and bank accounts. For Bank of
   Georgia, you create a Business Online API client (Client Credentials
   Flow) for waybill.ge and choose the accounts Claude may read; the Bank
   of Georgia section of
   [Business integrations](https://waybill.ge/dashboard/integrations#bog)
   opens the connect page with the step-by-step guide. For TBC Bank,
   you create an API integration for waybill.ge in TBC Business Internet
   Banking that may only view transaction history and statements, and
   paste its client ID and secret on the
   [TBC Bank connect page](https://waybill.ge/dashboard/integrations/tbc/connect),
   which finds your accounts; the
   [TBC Bank guide](https://waybill.ge/dashboard/integrations/tbc/setup)
   walks through it. For ProCredit
   Bank, you add a synchronization service user in ProCredit Internet
   Bank; the
   [ProCredit Bank guide](https://waybill.ge/dashboard/integrations/procredit/setup)
   walks through it. For GeoNav, your GeoNav administrator creates an
   API user with a read-only role and you paste its API key on the
   [GeoNav connect page](https://waybill.ge/dashboard/integrations/geonav/connect),
   which shows each step. These credentials are stored encrypted on
   waybill.ge (for QuickShipper only the login token QuickShipper
   issues) and never reach Claude. Disconnecting a bank connection
   deletes its key or service user from waybill.ge.

New accounts start on the Free plan: 300 actions a month, every tool,
no end date. Plans and limits:
[waybill.ge](https://waybill.ge/#pricing). How many bank connections
(Bank of Georgia, TBC Bank and ProCredit Bank together) you can add
depends on your plan.

When waybill.ge's tools change, the server asks Claude Code to fetch the
tool list again. If the tools still look outdated after an update (an old
parameter default or description), run `/mcp`, select `waybill` and
reconnect, or start a new session.

## Example prompts

1. **Check RS.GE credentials**

   > Check that my RS.GE connection still works.

2. **Taxpayer lookup, then draft a waybill Tbilisi to Batumi**

   > Look up TIN 111111111. If they are an active VAT payer, draft a
   > general transport (type 2) waybill to them from our warehouse at
   > 12 Aghmashenebeli Ave, Tbilisi to their store at 5 Rustaveli St,
   > Batumi: 10 pcs of mineral water at 12.50 each, by car AA-000-DEMO,
   > driver personal ID 01001000001.

   Claude saves a draft, shows it to you and waits for your yes before
   activating it.

3. **Seller waybills for the last 7 days with totals**

   > Show the waybills we issued in the last 7 days, with the total
   > amount and a breakdown by status.

4. **Balance client balances and cash flow this month**

   > In Balance, who owes us money right now, and what is our cash flow
   > so far this month?

5. **Advance invoice for a prepayment**

   > Issue an advance invoice to TIN 111111111 for September: 1180 GEL
   > including VAT, "advance for consulting services".

   Claude saves the invoice as a draft, shows it to you and sends it to
   the buyer only after your yes.

6. **QuickShipper orders this month**

   > How many QuickShipper orders did we send this month, and how many
   > were canceled?

   Claude reads the counts from QuickShipper; nothing is booked or changed.

7. **A customer's contracts and debt in 1C**

   > In 1C, which contracts does our customer Vake Market have, and how
   > much do they owe us on each?

   Claude finds the customer, lists its contracts and reads the
   receivable per contract. Nothing is posted in 1C.

8. **Where the vans were yesterday**

   > In GeoNav, how far did each vehicle drive yesterday, and which one
   > is moving right now?

   Claude reads the trips and the live status from GeoNav; nothing
   changes there.

9. **Bank balances and last week's money in and out**

   > What is the balance on our Bank of Georgia, TBC Bank and ProCredit
   > Bank accounts, and how much came in and went out of the TBC GEL
   > account last week?

   Claude reads the balances at every bank and the TBC GEL account's
   statement summary. Nothing is paid, transferred or signed
   at the bank.

10. **Check a new customer in the public registry, and today's USD rate**

   > Before I invoice a new customer, check in the public registry that
   > their company is active and has no liens, and give me today's
   > official NBG rate for USD.

   Claude looks the company up by its 9-digit identification code (the
   same number as its TIN), checks its liens and reads the National Bank
   of Georgia's rate. No connection is needed for these lookups.

11. **Find an e-invoice without its number**

    > Find the e-invoice we received at the end of August for 210.70 GEL,
    > and show its lines.

    Claude searches the received invoices in one call and reads the
    match. Nothing is changed in RS.GE.

12. **A month's VAT from the e-invoices**

    > What is October's VAT: output, input and the difference?

    Claude adds up October's issued and received e-invoices in one call,
    counting each invoice once (a correction replaces the invoice it
    corrects), and says that the VAT return can still differ. Nothing is
    changed in RS.GE.

13. **Fix the price on a waybill that already has an invoice**

    > Waybill 0987666077 should have been 25 GEL, not 125. Fix it.

    Claude reads the waybill, sees it is linked to an invoice (RS.GE does
    not edit such a waybill), and prepares a correction of that invoice
    with the new price. It shows you the old and new lines and the VAT
    change and saves the correction only after you confirm; it sends it
    to the buyer only after a second yes.

14. **Invoice a waybill's parts together with the labour**

    > Invoice waybill 1011410902 and add 2 hours of labour at 120 GEL and a
    > 50 GEL call-out, both with VAT. Put order PO-118 on the first line.

    Claude first checks the invoice without saving anything and shows
    you every line, where it came from, its VAT and the total. On your
    yes it saves one draft invoice with the waybill's goods and the two
    service lines, bound to the waybill. It renames the first line, and sends the
    invoice to the buyer only after you confirm.

## Links

- Documentation: <https://waybill.ge/developers>
- What's new: <https://waybill.ge/changelog> (or ask Claude "what's new in waybill.ge?")
- Privacy policy: <https://waybill.ge/privacy>
- Support: [hello@waybill.ge](mailto:hello@waybill.ge)

## License

[MIT](LICENSE).

waybill.ge is not affiliated with rs.ge, Balance.ge, QuickShipper, OneSoft,
1C, GeoNav, Bank of Georgia, TBC Bank, ProCredit Bank, the National Agency of
Public Registry or the National Bank of Georgia.
