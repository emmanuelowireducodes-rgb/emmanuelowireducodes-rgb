# Emmanuel Owiredu

**Junior software engineer focused on offline-first apps and business operations.**

I build software for the work that happens after a sale, a booking, or a delivery.

I’m studying software engineering at IPMC in Ghana. Before building these tools, I coordinated school operations and managed orders, payments, and deliveries at a block factory. That experience still shapes how I build: make the next action obvious, and keep a record people can trust.

[Watch the four project walkthroughs](https://github.com/emmanuelowireducodes-rgb/emmanuelowireducodes-rgb/releases/tag/portfolio-walkthroughs) · [See screenshots and engineering notes](https://github.com/emmanuelowireducodes-rgb/emmanuelowireducodes-rgb/tree/main/portfolio)

## Selected engineering work

### [Order Book](https://github.com/emmanuelowireducodes-rgb/order-book) · Offline-first seller tools
A seller can take a deposit, reserve stock, and mark an order delivered without treating those as the same event. The reports separate cash collected from order value and keep currencies apart. The repository includes a runnable browser demo, regression tests, and a screenshot with fictional orders. [Android release](https://orderbooknexora.pages.dev/) · [Bug case study](https://github.com/emmanuelowireducodes-rgb/order-book/blob/main/docs/my-shop-back-regression.md) · [Android demo build](https://github.com/emmanuelowireducodes-rgb/order-book/releases/tag/android-demo-source-0.9.19) · [Test runs](https://github.com/emmanuelowireducodes-rgb/order-book/actions)

### [Design Pot Logistics](https://github.com/emmanuelowireducodes-rgb/design-pot-logistics) · Role-based dispatch
A Django application that moves a booking through quote, dispatch, delivery proof, and cash-on-delivery reconciliation. Admins, clients, riders, and drivers have different workspaces. The repo documents the role boundaries and what’s covered in the local demo versus what needs production verification. [Verified booking-to-delivery test](https://github.com/emmanuelowireducodes-rgb/design-pot-logistics/tree/main/docs/booking-verification).

### [Block Factory Management](https://github.com/emmanuelowireducodes-rgb/BlockFactory_Management) · Operations dashboard
A React and Vite app that brings sales, outstanding customer balances, production, stock, and expenses together. Start at the owner dashboard, then drill into inventory to find what needs attention. The frontend uses a Google Apps Script API.

**Also:** [De-Aim High public demo](https://de-aim-high-school-preview.partedcider128.chatgpt.site), a school office walkthrough with fictional pupils, fees, attendance, and academics.

## What I owned on Order Book

I set the product direction and reviewed the app through seller scenarios: quick entry at the counter, orders that are paid but not yet delivered, reminders for early pickups, and reports that separate cash received from the value of new orders. When a first-time viewer couldn’t tell what the app did from its landing page, I changed the explanation to start with the seller’s problem. A follow-up question about fully paid orders pushed the product beyond debt reminders and toward order tracking and shop reports. This is early feedback, not an adoption or revenue claim. [See the seller pilot and how I’ll measure results](https://github.com/emmanuelowireducodes-rgb/order-book/blob/main/docs/user-feedback.md).

I use AI-assisted development. The project notes distinguish the decisions I drove from the behavior demonstrated by a test or a working build.

## How I work

- Model the real workflow first. A delivered order can still be unpaid; cash received is not profit.
- Test the awkward paths: partial payments, cancellations, role permissions, and returning to the right screen.
- Document what can be reproduced locally and what still needs verification.

**Tools I’ve worked with:** JavaScript, TypeScript, React, Python, Django, SQL, PostgreSQL, Supabase, and Git.

**Open to remote junior software engineering roles.** [Connect on LinkedIn](https://www.linkedin.com/in/owiredu-372568346/)
