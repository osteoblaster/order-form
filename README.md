# Sticker / Keychain Order Form

A one-page order form, with no server needed. It's built to run free on **GitHub Pages**.
Orders are emailed to you through [FormSubmit](https://formsubmit.co), which is free and needs no account. Every customer also gets a copy-paste order summary and an "Open in email app" button, so an order still reaches you if the auto-send ever fails.

## Put it online (about 5 minutes)

1. Sign in to GitHub → **New repository** → name it (for example `order`) → Public → **Create**.
2. Click **Add file → Upload files**, drag in `index.html` (and an `images/` folder if you have product photos), then **Commit**.
3. Go to **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, folder `/ (root)` → **Save**.
4. After a minute your form is live at `https://YOUR-USERNAME.github.io/order/`.

## Make it yours

Open `index.html` on GitHub (pencil icon to edit) and change the **CONFIG** block near the bottom:

| Setting | What it does |
|---|---|
| `shopName`, `tagline`, `contactEmail` | The header text and the contact email |
| `orderEmail` | The address orders are sent to. Leave it `""` to use copy-paste/mailto only |
| `terms`, `agreeText` | The Step 1 terms page and its required checkbox |
| `categories` | The collapsible product sections, in display order |
| `products` | Name, description, size, category, image or emoji, and `options` (variants, each with `price`, `max` per order, and `stock`: `null` = unlimited, `0` = sold out) |
| `shippingOptions` | Shipping choices and their prices |
| `coupons` | Codes: `percent`, `flat` or `freeship` |
| `paymentMethods` | Payment choices, the instructions shown for each, and an optional % `surcharge` |
| `requirePaymentProof` | Makes the transaction ID field required |

Colors are at the top in `:root` (the default is the same deep red and cream theme).

## First order: activate email delivery

The first time someone submits the form, FormSubmit sends **you** an activation email. Click the link in it once, and every order after that goes straight to your inbox. Send yourself a test order right after you publish so this step is done.

> Note: stock counts don't decrease automatically, because there's no database. Edit `stock` in CONFIG when something sells out.
