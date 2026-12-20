# Product walkthroughs and engineering notes

These captures are from running applications with fictional records. They do not contain customer or school data.

## Order Book: two things can be true at once

A cake order may be paid and still waiting for pickup, or delivered with money still owed. Order Book stores payment and fulfillment separately. It reserves stock for unfinished orders, records the cost at the time of sale, and keeps actual receipts distinct from the value of new orders. Reports never add amounts in different currencies.

[Source and regression tests](https://github.com/emmanuelowireducodes-rgb/order-book) · [My Shop screenshot](https://github.com/emmanuelowireducodes-rgb/order-book/blob/main/docs/my-shop.png) · [Public Android release](https://orderbooknexora.pages.dev/) · [Walkthrough (3:56)](https://github.com/emmanuelowireducodes-rgb/emmanuelowireducodes-rgb/releases/download/portfolio-walkthroughs/Order.Book.Walkthrough.mp4)

## Design Pot Logistics: who can act at each step?

A client submits a booking and sees the quote. Dispatch assigns the job. The rider sees assigned work and records the outcome. Admins can reconcile cash on delivery separately from marking a delivery complete. The local Django demo uses an isolated sample database; a rider trying to open the admin dispatch route was denied with HTTP 403.

[Source and local setup](https://github.com/emmanuelowireducodes-rgb/design-pot-logistics) · [Walkthrough (2:11)](https://github.com/emmanuelowireducodes-rgb/emmanuelowireducodes-rgb/releases/download/portfolio-walkthroughs/Design.Pot.Logistics.Walkthrough.mp4)

![Dispatch board with fictional deliveries](design-pot-logistics-dispatch.png)

<img src="design-pot-logistics-rider.png" width="350" alt="Mobile rider workspace with fictional assigned jobs">

## Block Factory Management: connect the counter to the yard

A production entry adds stock. A recorded sale reduces it. A partial payment can leave a balance. The owner dashboard gathers these records and operating expenses so the owner can check both cash and quantities. The screen captures use the actual React app with fictional Google Apps Script API responses, not a live backend.

[Source and setup](https://github.com/emmanuelowireducodes-rgb/BlockFactory_Management) · [Walkthrough (2:44)](https://github.com/emmanuelowireducodes-rgb/emmanuelowireducodes-rgb/releases/download/portfolio-walkthroughs/Block.Factory.Management.Walkthrough.mp4)

![Owner dashboard looking at fictional sales, cash, and stock](blockfactory-owner-dashboard.png)

![Stock drill-down showing quantities and low stock](blockfactory-stock-drilldown.png)

## De-Aim High: make school office work traceable

The school office can use one workflow for pupil records, fees and receipts, attendance, and academics. The walkthrough shows a recorded payment and a saved attendance entry in a separate demo. All pupils, receipts, and roles shown are fictional. The production school portal and private source are not part of this portfolio.

[Open the public demo](https://de-aim-high-school-preview.partedcider128.chatgpt.site) · [Walkthrough (2:16)](https://github.com/emmanuelowireducodes-rgb/emmanuelowireducodes-rgb/releases/download/portfolio-walkthroughs/De-Aim.High.Walkthrough.mp4)
