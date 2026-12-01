# ZAYA website

Front-end prototype of the ZAYA website: a premium storefront for the ZAYA Smart Mirror combined with a subscription platform. The look is editorial and monochrome, inspired by Zara's site, with ZAYA's own wordmark.

Everything is in a single file, `index.html`, with no build step and no dependencies apart from Google Fonts.

## Run it

- **Locally:** open `index.html` in a browser.
- **GitHub Pages:** in the repo go to *Settings → Pages → Build and deployment*, choose *Deploy from a branch*, pick `main` and `/ (root)`, then save. The site goes live at `https://<user>.github.io/zaya-website/`.

## What's included

| Area | Pages |
|---|---|
| Public site | Home, Products, product detail pages, Smart Mirror, Pricing (with instalment calculator), What's New + articles, About us, Contact, Checkout |
| Customer account | Overview, My subscriptions (3-instalment timeline, upgrade/downgrade, auto-renewal), Billing (upcoming payments, invoices, payment method), My products (mirrors and device status), Account settings |
| Admin dashboard | Overview (ARR, instalments due, failed payments), Products (add/edit/delete, images, visibility), Plans and billing (prices, features, instalment months, renewal and retry rules, feature status), Customers, News (publish, schedule, drafts, covers), Orders and payments (mark paid/failed), Enquiries, SEO (sitemap.xml and robots.txt) |
| Languages | European Portuguese and English (toggle in the header) |

Demo access: go to **Log in** and use *Open customer account* or *Open admin dashboard*.

## The three-instalment model

- Each plan has an **annual price per store**.
- It's paid in **3 instalments**, each worth one third of the annual price. If the total doesn't split evenly in cents, the last instalment absorbs the difference (for example, €1,000 → €333.33 + €333.33 + €333.34).
- Instalments fall at the start date and then after **4 and 8 months** by default. The admin can change these months under *Plans and billing*.
- Changing plan applies from the next unpaid instalment. Paid instalments keep their amount.
- Renewal is automatic. It can be turned off until the notice period starts (30 days by default).
- A failed instalment shows a banner to the customer and is retried after 3 and 7 days by default.

## Prototype vs production

This is a working **front-end prototype**. The things below are simulated and need a backend before real customers use it:

- **Data**: products, plans, customers and articles are sample data kept in the browser's `localStorage`. *Admin → Overview → Reset demo data* restores the defaults.
- **Authentication**: the demo buttons replace real sign-in. Production needs secure authentication with customer and admin roles enforced on the server.
- **Payments**: checkout charges nothing. In production, use Stripe in test mode first. Equal instalments every 4 months fit a Stripe recurring price with `interval: month` and `interval_count: 4`. Custom payment months need Stripe Subscription Schedules or invoices created per instalment.
- **Invoices**: the invoices shown are samples. In Portugal they must be issued by AT-certified invoicing software.
- **Contact form**: enquiries are saved to the admin inbox in the browser; no email is sent.
- **SEO**: clean URLs (`/pt/produtos/...`, `/en/products/...`) are in `sitemap.xml`. The prototype itself uses `#hash` routes, so a production build should render each page at its clean URL on the server.

Sample content (prices, specs, customers, articles) is marked on the site and can all be edited in the admin dashboard. No ZAYA contact details are included on purpose.

## Files

```
index.html    the whole site (HTML, CSS, JS)
sitemap.xml   generated from the pages, products and articles
robots.txt    blocks account, admin and checkout from indexing
README.md     this file
```
