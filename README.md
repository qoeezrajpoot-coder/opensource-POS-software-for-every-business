# OpenPOS — Open Source POS Software for Every Business

A free, open-source **Point of Sale (POS)** system that runs entirely in your
web browser. No installation, no server, no subscription, no account.
Just open `index.html` and start selling.

Built for small shops, cafés, grocery stores, bakeries, pharmacies,
stationery stores — any business that needs a fast, simple till.

## Features

- **Fast checkout** — click products to add them to the cart, adjust
  quantities, apply a percentage discount, and charge in seconds.
- **Barcode / SKU entry** — type or scan a barcode and press Enter to add
  the product instantly.
- **Categories & search** — filter the product grid by category or search
  by name/SKU.
- **Stock tracking** — inventory counts decrease automatically with every
  sale; out-of-stock products can't be sold.
- **Payments** — Cash (with amount tendered + change calculation), Card,
  or Other.
- **Tax support** — set your tax rate once in Settings; it's applied to
  every sale.
- **Printable receipts** — a clean receipt after every sale, ready to print.
- **Product management** — add, edit, and delete products with price,
  category, SKU/barcode, and stock quantity.
- **Sales dashboard** — today's sales, transaction count, all-time total,
  and a recent-sales history.
- **Your currency, your store** — set the store name and currency symbol
  ($, £, €, Rs, …) in Settings.
- **Works offline** — everything is stored locally in your browser
  (`localStorage`). Export a JSON backup any time from Settings.

## Getting Started

1. Download this repository (Code → Download ZIP) or clone it:
   `git clone https://github.com/qoeezrajpoot-coder/opensource-POS-software-for-every-business.git`
2. Open **`index.html`** in any modern browser (Chrome, Edge, Firefox, Safari).
3. Go to **Settings** and set your store name, currency, and tax rate.
4. Go to **Products** and add your catalog (sample products are included so
   you can try it immediately — edit or delete them).
5. Start selling from the **Point of Sale** tab.

That's it. No build step, no dependencies, no internet needed.

## Data & Privacy

All data (products, sales, settings) is stored **only in your browser** on
your own computer. Nothing is sent anywhere. Use **Settings → Export backup**
regularly so you always have a copy.

> Note: because data lives in one browser, use the same browser/computer
> for your till, and keep backups.

## Roadmap

- [ ] Import products from CSV
- [ ] Restore from backup file
- [ ] Customer accounts & credit (udhaar) tracking
- [ ] Daily/weekly sales reports with charts
- [ ] Multiple users / cashier login
- [ ] Receipt printer (ESC/POS) support

Contributions are welcome — open an issue or a pull request!

## License

[MIT](LICENSE) — free to use, copy, modify, and distribute, including for
commercial use.
