# Lone Star Tan — Supply Order Form (web app)

A single-file, offline web version of the monthly **PBT Order Form** (`ORDER FORM MAY
2026.pdf`). Salons fill in inventory-on-hand and order quantities across every supply
category, then export structured data **and** an email-ready order — replacing the
hand-filled PDF that has to be re-keyed for stock-balancing reports.

## How to use

1. **Open** `index.html` by double-clicking it (any modern browser — Chrome, Edge, Safari).
   No internet, install, or server needed; it runs entirely on the device.
2. Fill in the **Salon Code** (required, e.g. `AUS001`), your name, the date (defaults to
   today), and your **District Manager's email** (used for the cc).
3. Work through the categories. Enter **Order Qty** for anything you need; some sections
   also have an **On Hand** column, and **Top Supply Items** has a **Notes** field.
   - Use the **search box** to jump to a specific item.
   - Rows you've filled highlight green; the top bar and each category show live counts.
   - Entries **auto-save** in the browser, so a refresh won't lose your work.

## Submitting an order

Buttons live in the bar at the bottom:

- **⬇ Download CSV** — structured file (`LST-order-{SALON}-{DATE}.csv`) with one row per
  ordered/counted item: Salon, Date, Completed By, Category, Group, Item, Pack Size, On
  Hand, Order Qty, Notes. This is the file for reporting / stock balancing.
- **✉ Email Order** — opens your email app to **orders@lonestarmgt.com**, cc's your DM, and
  pre-fills the subject and a grouped order summary. **Attach the downloaded CSV** before
  sending (email links can't attach files automatically).
- **📋 Copy Summary** — copies the text order to the clipboard (handy if the email button
  is blocked, or to paste elsewhere).
- **🖨 Print / PDF** — clean printout (or "Save as PDF") of the order.
- **🗑 Clear** — wipes the form (asks first).

## Notes baked into the form

- **Toilet paper:** note `Sofidel` (box of 96) or `Jumbo` (coreless, case of 6) in Notes.
- **Sunless backstock:** rotate so soonest-expiring product is used first.

## Editing the item list

All items live in the `FORM` array near the top of the `<script>` in `index.html`. Each
category sets a column layout via `cols`: `order` (Order Qty only), `onhand` (On Hand +
Order Qty), `notes` (Notes + On Hand + Order Qty), or `desc` (free-text write-in rows).
Add or rename items there and reload — nothing else needs to change.

> Source of truth: `…/Data & Reporting/Product Ordering and Stock Balancing/ORDER FORM MAY
> 2026.pdf`. This demo was transcribed from that file's fields and labels.
