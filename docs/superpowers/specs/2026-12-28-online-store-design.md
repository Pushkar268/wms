# Online Store: Design

**Status:** Draft, awaiting owner answers (see Open questions) and approval. Nothing is built.

Items marked **(owner)** were stated by the shop owner. Everything else is a proposal they can change.

## Intent

The owner wants an online store like gbsmegamart.com **(owner)** for their own shop, which makes its own deliveries **(owner)**.

Only the top of the reference home page has been seen, with its images not loaded. Its product, checkout and account pages have not. Those parts of this design are proposals, not observations. The reference guides general layout only; its name, logo, text and photos must not be copied.

## Goals

- A customer in a served PIN code can find products, order, pay and follow the order from a phone.
- Staff can run products, stock, offers, orders and deliveries without a developer.
- An accepted order holds stock: two customers cannot both buy the last unit online.
- The store can later connect to the WMS in this repository without rewriting the store.

## Non-goals for the first version

Mobile app, loyalty points, multiple sellers, multiple shops, courier shipping, live map tracking, store pickup, languages other than English, and the WMS connection itself.

## Anti-goals

- Showing one price and charging another.
- Taking payment for an order that cannot be delivered, without a prompt refund.
- WMS code depending on the store, or the reverse.

## Constraints

- This is not part of the WMS. It gets its own repository, and does not alter the WMS technology decisions, which are still PROPOSED in `docs/adr/`. This document lives here only until that repository exists.
- Prices are in INR and include GST. All times are Asia/Kolkata.
- The owner needs a payment provider account, an SMS sender (Indian SMS rules require sender and template registration), a domain, and product data with photos.

## Approaches

| | Trade-off |
|---|---|
| **A. Custom storefront on an open-source engine (Medusa). Chosen (owner)** | Own look, no platform subscription, open to a later WMS connection. Needs hosting and upkeep. |
| B. Shopify | Quickest to open and least upkeep. Monthly fee; PIN codes, slots and delivery list would probably need paid apps. |
| C. From scratch | Total control. Slowest and riskiest; rebuilds the cart, order and payment logic A provides. |

## Engine facts checked on 2026-12-28

- `@medusajs/medusa` 2.25.6 is MIT licensed, and needs Node 22.22 or later and PostgreSQL.
- Role-based permissions, single sign-on and audit logs are Enterprise features that need a paid agreement (`ENTERPRISE-LICENSE.md`). This design does not use them.
- **Consequence:** everyone with a staff-area login has full access. Delivery people therefore never get one; they use a separate login. If the owner needs limited staff accounts, that is a paid licence or extra custom work.
- Community Razorpay plugins exist but are not made by Medusa. `medusa-plugin-razorpay-v2` 0.3.0 (MIT) requires Medusa 2.23 or later. It has not been tested.

## Parts

1. **Storefront:** Next.js and TypeScript, mobile first. Holds no price, stock or delivery rules.
2. **Shop engine:** Medusa with PostgreSQL. Owns products, carts, orders, payments and stock.
3. **Local delivery module:** our addition inside the engine, covering areas, slots, delivery people and delivery status.
4. **Staff area:** Medusa's admin dashboard, extended with delivery pages.
5. **Delivery page:** a small phone web page for delivery people.
6. **Providers:** payment, SMS and image storage each sit behind the engine's provider interface so they can be replaced.

## Customer experience

**Home**

```
[menu]  LOGO  [ Search products...        ]  [cart 2]
Deliver to: 560001 (change)
(Grocery) (Beauty) (Baby) (Toys) (Footwear) (Home) ...
[            sliding offer banner            ]
Daily Needs                              View all
[ -Rs 10 photo ] [ -Rs 8 photo ] [ -Rs 5 photo ]
  Name, size       Name, size      Name, size
  Rs 90  MRP 100   Rs 42  MRP 50   Rs 60  MRP 65
  [ Add ]          [ Add ]         [ Add ]
```

- **Departments:** starts with the nine on the reference site: Grocery, Beauty, Baby Care, Toys, Footwear, Home, Electronics, Fashion, Laundry. Staff can edit them.
- **Browse and search:** filter by brand, price, size and in stock. Out-of-stock items stay visible but cannot be added.
- **Product:** photos, pack size, or size and colour, MRP, selling price, saving, availability, description.
- **Wishlist:** for signed-in customers.
- **Browsing** needs no login. **Ordering** needs a mobile number confirmed by a one-time code, which also creates the account.
- **Checkout:** address, slot, payment, review. An unserved PIN code is flagged when entered and blocks checkout.
- **Account:** orders and status, reorder, saved addresses, cancel, request a return.

## Order lifecycle

```
Placed -> Packed -> Out for delivery -> Delivered
   \         \              \-> Delivery failed -> Out for delivery | Cancelled
    \-> Cancelled -> (refund if paid online)
Delivered -> Return requested -> Returned and refunded | Return declined
```

Rules:

1. Price, stock, PIN code, minimum order and slot space are rechecked on the server when the order is placed. If a price changed, the customer sees the new total and must confirm again.
2. Placing an order reserves stock. Cancelling before dispatch releases it. Cancelled after dispatch, stock returns only when staff confirm the goods are back.
3. A slot has a maximum number of orders and a cut-off time. The last place cannot be taken twice, even by simultaneous orders.
4. Online orders are placed only after the payment provider confirms payment to our server, never on the browser's word. Repeated confirmations have no extra effect.
5. If payment succeeds but the order cannot be placed, it is refunded automatically and flagged to staff.
6. Customers can cancel until Packed. After that, only staff can.
7. If an item is missing at packing, staff call the customer, remove it, and the total falls. The difference is refunded if already paid. No automatic substitutions.
8. Every status change records who, when and, for cancellations, why.

## Delivery

- Staff set PIN codes, weekly slots, slot limits, cut-offs, delivery fee, free-delivery threshold, minimum order and maximum cash-on-delivery amount.
- Staff assign packed orders to a delivery person.
- Delivery people sign in with a mobile number and one-time code. They see only their own assigned orders: address, call button, items and cash due.
- They mark delivered, with cash collected, or failed, with a reason. Staff see cash due per person per day.

## Payments, tax and messages

- Cash on delivery, plus UPI and cards through Razorpay. The builder tests the community plugin first and writes a small provider if it falls short. Card details never touch our servers.
- Each delivered order has a downloadable GST invoice with the shop's GSTIN and the product's HSN code and rate. The owner's accountant must approve the format before launch.
- SMS: login code, order placed, out for delivery, delivered, cancelled or refunded.

## Stock

Default until the owner answers question 1: online stock is a separate quantity entered by staff, by hand or CSV import, with an optional safety buffer. It does **not** know about sales at the counter, so staff must keep it current.

Future WMS connection: the store sends orders and receives stock levels through an adapter and the WMS's canonical models (`docs/architecture/integration-contracts.md`). The store needs stock held at order acceptance, which is evidence for Option B in `docs/adr/005-reservation-vs-allocation.md`. That decision stays open.

## Security and reliability

- Login codes expire in 5 minutes, allow 5 attempts, and are rate limited by number and address.
- Customers can read only their own orders and addresses; delivery people only assigned orders. Enforced on the server.
- Secrets live in environment configuration, never in code.
- Daily database backups with a tested restore, error alerts and a health check.
- If SMS fails after an order is placed, the order stands and the message is retried.

## Quality bar

- Home page main content visible within 2.5 seconds on a mid-range phone over 4G. Images are resized and compressed automatically.
- Usable by keyboard and screen reader (WCAG 2.1 AA).
- Automated tests cover: last unit bought twice at once, last slot place taken twice at once, repeated payment confirmation, payment without an order, price change at checkout, unserved PIN code, one customer or delivery person reading another's order, and the full order flow for both payment types.

## Build order

1. Catalogue, search and staff product management
2. Cart, login, delivery areas and slots, cash-on-delivery orders
3. Delivery page and order tracking
4. Online payment, refunds, returns, invoices
5. Launch checks: speed, backups, monitoring, real product data

The shop could open with cash on delivery after step 3, provided invoices are brought forward from step 4.

## Open questions for the owner

1. Does the shop already use billing or stock software at the counter? If online stock must follow counter sales, a connection to it joins the first version.
2. Are loose items sold by weight, such as vegetables or rice? If so, the final price can differ from the ordered price, which changes payment and packing.
3. What can be returned, and within how many days? Default: 7 days, unused, no returns on food, beauty or baby products except when damaged or wrong.

## Left to the builder

Visual design until brand details exist, hosting provider, SMS provider, search implementation, exact data model, and folder layout.
