# Osteo Shop Order Form

A one-page order form, with no server needed. It runs free on **GitHub Pages**.

**How orders work:** the customer fills out the form and taps **Create Order Email**. That builds a full order summary with a **Copy order** button and an **Open in email app** button. The customer sends that email to the shop's address, which is `orderEmail` in CONFIG. The order isn't placed until that email arrives.

Live at: https://osteoblaster.github.io/order-form/

## Make changes

Open `index.html` on GitHub, click the pencil icon, and edit the **CONFIG** block near the bottom:

| Setting | What it does |
|---|---|
| `shopName`, `tagline`, `contactEmail` | The header text and the contact email |
| `orderEmail` | The address customers email their orders to |
| `terms`, `agreeText` | The Step 1 terms page and its required checkbox |
| `categories` | The collapsible product sections, in display order |
| `products` | Name, description, size, category, image or emoji, and `options` (variants, each with `price`, `max` per order, and `stock`: `null` = unlimited, `0` = sold out) |
| `shippingOptions` | Shipping choices (one option = flat rate, picked automatically) |
| `coupons` | Codes: `percent`, `flat` or `freeship` |
| `paymentMethods` | Payment choices, with instructions, a copyable `address` and an optional % `surcharge` |
| `requirePaymentProof` | Makes the transaction ID field required |

Commit the change, and the site updates in about a minute.

> Note: stock counts don't decrease automatically. Edit `stock` in CONFIG when something sells out.
