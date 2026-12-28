# Stripe Dashboard Q&A: Customers, Product Catalog, Invoices

> **Purpose:** How to set up Stripe for this Laravel app from scratch, plus study notes on how the Stripe Dashboard sections relate to the code. Read with the [Stripe Checkout Implementation Guide](Stripe%20Checkout%20Implementation%20Guide.md).

You create the **Product** by hand in the Dashboard. The Laravel code creates **Customers** and **Invoices**.

---

## Setup order

| Step | Where | Who does it |
| --- | --- | --- |
| 1. Create the sandbox and copy the API key | Dashboard → Developers → API keys | You |
| 2. Create the "Tuition" Product with a ₱10,000 Price | **Product catalog** | You |
| 3. Put the key and product ID in `.env` | Code | You |
| 4. Run `stripe listen` and copy the `whsec_` into `.env` | Terminal | You |
| 5. Run `php artisan invoices:generate-monthly` | Terminal (or the scheduler) | You |
| 6. Customers appear | **Customers** | The code |
| 7. Invoices appear | **Invoices** | The code |

The steps below cover each row in detail.

---

## Setting up Stripe from scratch

### Step 1: Create the Stripe account and sandbox

1. Sign up at [dashboard.stripe.com/register](https://dashboard.stripe.com/register).
2. Open the account switcher (top left) and create a **sandbox**, for example "Weekly Dev sandbox". A sandbox is test mode: no real money moves, and you can't charge real cards.
3. Make sure the sandbox is selected before you do anything else. Everything below (keys, products, customers) belongs to the sandbox you're in.

> Sandbox and live mode have separate keys, products, and customers. A `prod_...` from the sandbox does not exist in live mode.

### Step 2: Copy the secret API key

1. Go to **Developers → API keys**.
2. Copy the **Secret key** (`sk_test_...`). Laravel uses it for every API call.
3. You don't need the **Publishable key** (`pk_test_...`). It's for Stripe.js in a browser, and this app sends payers to Stripe's hosted invoice page instead.

Never commit the secret key. It goes only in `.env`.

### Step 3: Create the Tuition product

1. Go to **Product catalog → + Add product**.
2. Name: `Tuition`.
3. Pricing: **One-off**, amount `10,000.00`, currency **PHP**.
4. Save.
5. On the product page, copy the **Product ID** (`prod_...`). The Price ID (`price_...`) is listed under Pricing. You only need it if you want to pin a specific price.

### Optional: Check which payment methods are offered

You don't create payment methods for customers. The payer types their card (or picks another method) on Stripe's hosted invoice page each time they pay. Nothing is saved on the customer, and the code never sends `payment_settings`. So the **Dashboard settings** decide what the hosted page shows:

1. Go to **Settings → Payments → Payment methods** to see which methods your account has turned on. Cards are on by default.
2. Go to **Settings → Billing → Invoices** to see which of those methods invoices offer by default.

For testing, the default (cards) is enough. Local methods such as e-wallets depend on the account's country and Stripe's support, so check the list in the Dashboard rather than assuming.

### Step 4: Install the Laravel package

The package is already in `composer.json`. On a fresh clone, install it inside the PHP container:

```bash
docker exec weekly_dev_php composer install
```

On a new project you would add it with `composer require stripe/stripe-php`.

### Step 5: Fill in `.env`

```dotenv
STRIPE_SECRET=sk_test_...            # from Step 2
STRIPE_WEBHOOK_SECRET=               # filled in at Step 7
STRIPE_CURRENCY=php
STRIPE_PRODUCT_ID=prod_...           # from Step 3
STRIPE_PRICE_ID=                     # optional; empty = product's default price

BILLING_TIMEZONE=Asia/Manila
BILLING_GENERATE_AT=00:05
BILLING_REMIND_AT=08:00
FRONTEND_URL=http://localhost:5173   # used in notification links
```

How these reach the code:

- `STRIPE_*` → [config/services.php](../config/services.php) → `config('services.stripe.*')`
- `BILLING_*` → [config/constant.php](../config/constant.php) → `BillingSettings`

Then clear the config cache and run the migrations:

```bash
docker exec weekly_dev_php php artisan config:clear
docker exec weekly_dev_php php artisan migrate
```

### Step 6: Install the Stripe CLI (WSL / Ubuntu)

The CLI forwards webhooks from Stripe to your local machine. Install it on the host (WSL), not inside Docker:

```bash
curl -s https://packages.stripe.dev/api/security/keypair/stripe-cli-gpg/public | gpg --dearmor | sudo tee /usr/share/keyrings/stripe.gpg
echo "deb [signed-by=/usr/share/keyrings/stripe.gpg] https://packages.stripe.dev/stripe-cli-debian-local stable main" | sudo tee -a /etc/apt/sources.list.d/stripe.list
sudo apt update && sudo apt install stripe
```

Log in once. It opens a browser to link the CLI to your account. Pick the sandbox when asked:

```bash
stripe login
```

### Step 7: Forward webhooks

```bash
stripe listen --forward-to http://localhost:8095/api/stripe/webhook
```

- Port **8095** is the `httpd` container. Forwarding to `:8000` gives "connection refused".
- The command prints `Your webhook signing secret is whsec_...`. Put it in `STRIPE_WEBHOOK_SECRET`, then run `php artisan config:clear` again.
- Keep this terminal open while testing. If it's closed, payments still succeed in Stripe, but the local database never hears about them.
- The `whsec_` stays the same between runs for the same CLI login, so you usually only set it once.

### Step 8: Generate invoices

Make sure at least one **active** student exists, then run:

```bash
docker exec weekly_dev_php php artisan invoices:generate-monthly
```

Check the result:

- **Customers** in the Dashboard: one `cus_...` per active student.
- **Invoices** in the Dashboard: one Open invoice per student, ₱10,000, due on the last day of the month.
- `invoices` table: one `UNPAID` row per student, with `stripe_invoice_id` and `stripe_hosted_invoice_url`.
- `stripe listen` terminal: `invoice.created` and `invoice.finalized` events, each with `[200]`.
- Mailhog ([localhost:8025](http://localhost:8025)): the "new invoice" email for the student and parent.

Running the command again creates nothing new. That's expected.

> The `weekly_dev_scheduler` container runs `php artisan schedule:work`, so the generate (00:05) and remind (08:00) jobs also run automatically while Docker is up. Running them by hand is only for testing.

### Step 9: Test a payment

1. Log in as the student or parent and open Fees, or call `POST /api/invoices/{id}/pay`.
2. Open the returned `invoice.stripe.com` URL.
3. Pay with card `4242 4242 4242 4242`, any future expiry date, and any CVC.
4. Watch `stripe listen` for `invoice.paid` with `[200]`.
5. The local invoice row is now `PAID`, and a `payments` row exists.

If the status didn't change, see "How does the local database learn that an invoice was paid?" under Invoices below.

### Step 10: Production (going live)

1. Switch the Dashboard to **live mode** and create the Tuition product again. Live mode has its own `prod_...`.
2. Use the live secret key (`sk_live_...`) in the server's `.env`.
3. Instead of `stripe listen`, go to **Developers → Webhooks → Add endpoint**:
   - URL: `https://<your-domain>/api/stripe/webhook`
   - Events: `invoice.created`, `invoice.finalized`, `invoice.updated`, `invoice.paid`, `invoice.payment_succeeded`
   - Copy that endpoint's **Signing secret** into `STRIPE_WEBHOOK_SECRET`.
4. Make sure the scheduler runs on the server: either the scheduler container, or a cron entry `* * * * * php artisan schedule:run`.
5. Run `php artisan config:clear` (or `config:cache`) after changing `.env`.

### Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| "Set STRIPE_PRICE_ID or STRIPE_PRODUCT_ID" | `.env` is missing the product ID, or the config cache wasn't cleared |
| "No active Stripe Price found" | The product has no active price, or the ID is from the other mode (sandbox vs live) |
| `No such customer: cus_...` | The customer was deleted in the Dashboard, or you switched sandboxes. Set `students.stripe_customer_id` to `NULL` |
| Webhook returns `400` | `STRIPE_WEBHOOK_SECRET` doesn't match the `whsec_` that `stripe listen` printed |
| `connection refused` in `stripe listen` | Wrong port. Use `8095` |
| Paid in Stripe, `UNPAID` locally | `stripe listen` wasn't running. Resend the event from Developers → Events |
| `.env` changes have no effect | Run `php artisan config:clear` |

---

## Product catalog

**Q: Do I create the Product first, before writing any code?**
Yes. The code never creates Products or Prices; it only reads them. If `STRIPE_PRODUCT_ID` is empty or wrong, invoice generation fails with "Set STRIPE_PRICE_ID or STRIPE_PRODUCT_ID".

**Q: What's the difference between a Product and a Price?**
A Product is *what* you sell ("Tuition"). A Price is *how much* (₱10,000, PHP, one-time). One Product can have many Prices, and one of them is its **default price**.

**Q: Which Price does the code use?**
The lookup in `resolveTuitionPriceId()` ([StripeCheckoutGateway.php](../app/Services/Payment/StripeCheckoutGateway.php)) goes in this order:

1. `STRIPE_PRICE_ID`, if it's set
2. The Product's default price
3. The first active Price on the Product
4. If none of those exist, it throws an error

**Q: Should the Price be "Recurring" or "One-off"?**
One-off is enough. The code only reads its `unit_amount`. "Recurring" mattered in the old Subscriptions design, and the monthly schedule now comes from the Laravel scheduler.

**Q: Is the invoice line item linked to the Product?**
No. The code reads the Price's amount, then creates the invoice item with a plain `amount` and a description like "Tuition fee for December 2026". So in the Dashboard the line shows that description, not the product name.

**Q: How do I change the tuition amount?**
You can't edit a Price's amount in Stripe because Prices are immutable. Instead:

1. Add a new Price to the Product.
2. Either set it as the default price, or put its ID in `STRIPE_PRICE_ID`.
3. Run `php artisan config:clear`.

Only invoices created after the change use the new amount. Invoices that already exist keep their amount.

**Q: Why do I need `STRIPE_PRODUCT_ID` in `.env` at all?**
The product ID is different in each environment (sandbox vs live), and keeping it in `.env` avoids hardcoding it.

---

## Customers

**Q: Do I create customers manually?**
No. They're created automatically by `ensureStudentCustomer()` ([StripeCheckoutGateway.php](../app/Services/Payment/StripeCheckoutGateway.php)) the first time a student gets an invoice.

**Q: When exactly does a customer get created?**
The first time `invoices:generate-monthly` bills that student. Registering a student does not create a customer. If you haven't run the command yet, the Customers page is empty, and that's normal.

**Q: Who is the customer, the student or the parent?**
The **student**. There's one Stripe Customer per student, even if a parent pays for several children. A parent with 3 kids means 3 customers.

**Q: How does Laravel know which customer belongs to which student?**
The link is stored on both sides:

- Laravel saves the ID in `students.stripe_customer_id` (`cus_...`).
- Stripe stores `metadata.student_id` on the customer. You can see it on the customer's page in the Dashboard.

**Q: Will running the command twice create duplicate customers?**
No. If `stripe_customer_id` is already filled, the code reuses it. If a request is retried after a crash, the idempotency key makes Stripe return the same customer instead of creating a new one.

**Q: What if I delete a customer in the Dashboard?**
The student's row still points to the deleted `cus_...`, so creating their next invoice fails. Fix it by setting `stripe_customer_id` to `NULL` for that student; the next run creates a new customer.

**Q: Do I need to create or attach a payment method (card) to each customer?**
No. The customers have no saved payment method. The payer enters their card on the hosted invoice page every time they pay. A saved payment method is only needed for automatic charging (`charge_automatically`, as in subscriptions), and this app uses `send_invoice`. The methods offered on that page come from the Dashboard settings (see "Optional: Check which payment methods are offered" above).

**Q: Does deleting a student in Laravel delete the Stripe customer?**
No. Nothing in the code syncs deletions to Stripe.

**Q: If a student changes their name or email, does the Stripe customer update?**
No. The name and email are only sent once, when the customer is created.

---

## Invoices

**Q: Who creates the invoices?**
The scheduled command `invoices:generate-monthly`, or you running it by hand. Opening the Fees page does not create them.

**Q: What do the Dashboard statuses mean, and how do they map to the database?**

| Stripe status | Meaning | Local `status` |
| --- | --- | --- |
| Draft | Still being built, has no payment link | (rarely seen, because the code finalizes immediately) |
| Open | Finalized, has a hosted URL, waiting for payment | `UNPAID` |
| Paid | Paid | `PAID` |
| Void | Cancelled (for example, replaced by a "Pay overdue" combined invoice) | `VOID` |
| Uncollectible | Written off | `UNCOLLECTIBLE` |

**Q: Why create a draft and then finalize it?**
Line items can only be added while the invoice is a draft. Finalizing locks it, assigns an invoice number, and generates the `hosted_invoice_url` that the user pays on.

**Q: Why doesn't Stripe email the customer?**
Two settings prevent it: `auto_advance: false`, and the code never calls Stripe's "send invoice". The app sends its own notifications instead. This still needs to be confirmed in a test-mode run.

**Q: What does `collection_method: send_invoice` mean?**
The customer pays manually through a link before the due date. The alternative, `charge_automatically`, charges a saved card, which is what subscriptions do.

**Q: The due date has passed. Does Stripe change the status?**
No. Stripe shows it as "Past due", but the status stays Open, and locally it stays `UNPAID`. The API adds `is_overdue: true` for the frontend.

**Q: How does the local database learn that an invoice was paid?**
Only through the webhook. If `stripe listen` isn't running locally, the invoice shows Paid in Stripe but stays `UNPAID` in your database. To fix it, start `stripe listen` and resend the event, either from the Dashboard (Developers → Events) or with `stripe events resend evt_...`.

**Q: If I click "Mark as paid" or "Void" on an invoice in the Dashboard, does Laravel notice?**
Yes, as long as webhooks are reaching the app. Those actions fire `invoice.paid` or `invoice.updated`, and the handler re-fetches the invoice and syncs it.

**Q: What if I create an invoice manually in the Dashboard?**
It's ignored, and the webhook still returns 200. It has no `metadata.student_id`, so the code can't tell which student it belongs to.

**Q: How do I test a payment?**
Open the hosted URL and pay with test card `4242 4242 4242 4242`, any future expiry date, and any CVC.

**Q: Where do I find an invoice's link to a student?**
Open the invoice in the Dashboard and scroll to Metadata. It shows `student_id` and `billing_period` (for example `2026-12`).

---

## The other menu items

- **Subscriptions** and **Checkout**: not used any more. They're left over from the older designs, so they'll be empty or show old test data.
- **Transactions** and **Balances**: where the money from paid invoices shows up. The code doesn't read either one.
- **Developers → Webhooks / Events** (under "More"): the most useful place for debugging. It shows every event Stripe sent and the response your app returned.
