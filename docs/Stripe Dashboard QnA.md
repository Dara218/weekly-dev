# Stripe Dashboard Q&A: Customers, Product Catalog, Invoices

> **Purpose:** Study notes on how the Stripe Dashboard sections relate to the Laravel code. Read with the [Stripe Checkout Implementation Guide](Stripe%20Checkout%20Implementation%20Guide.md).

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
