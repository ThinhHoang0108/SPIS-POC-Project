# SPIS: Discount Approval and Order Control on SAP S/4HANA Cloud

SPIS (Smart Procurement Intelligence Suite) is a personal project on SAP S/4HANA Cloud Public Edition. A sales employee requests a discount for a customer, the system decides whether an approver is needed, and the approved request becomes a Sales Order with the approved price. Around this process SPIS shows risk, profit, stock, delivery options, deadlines and management figures. It shows the effect of a lower price, a higher cost or scarce stock before someone decides, and it answers questions about a request in a chat window.

**Author:** Hoàng Xuân Thịnh<br>
**Status:** running on a development tenant with SAP demo data, described and tested as of 31 December 2026

| Area | What is used |
|---|---|
| Platform | SAP S/4HANA Cloud Public Edition, ABAP Cloud |
| Backend | RAP managed business object with draft, CDS view entities, access control, OData V4 service |
| User interface | Two SAP Fiori elements apps with SAPUI5 extensions, five custom pages |
| Integration | Standard Sales Order business object, background processing, HTTP service, mail service, Google Gemini, OpenStreetMap |
| Size | 53 CDS views, 19 ABAP classes, 14 tables, 12 access controls, 2 Fiori apps |
| Tests | 90 manual test cases: 74 passed, 16 not run. 45 checks on the live system on 26, 29 and 31 December, no open issue |

This repository holds documentation and screenshots only. Source code, technical object names, system addresses, user IDs and mail addresses are left out on purpose.

**New in version 31.12.2026:** [Stock Allocation](#26-stock-allocation), [Negotiate Price](#27-negotiate-price), [Margin Stress Test](#28-margin-stress-test) and [Process Insights](#29-process-insights).

**Added in version 28.12.2026:** [Work tabs](#21-work-tabs), [Review Deal](#22-review-deal), [Discount Control](#23-discount-control), [Order Tracker](#24-order-tracker) and [Approval Record](#25-approval-record).

**Short on time?** Start with [Process Insights](#29-process-insights), [Margin Stress Test](#28-margin-stress-test), [Stock Allocation](#26-stock-allocation), [Review Deal](#22-review-deal), [Approve or reject from e-mail](#5-approve-or-reject-from-e-mail), [Copilot](#15-copilot) and [Management Dashboard](#18-management-dashboard).

## Contents

- [The four main pages](#the-four-main-pages)
- [How a request runs](#how-a-request-runs)
- [Architecture](#architecture)
- [Function overview](#function-overview)
- [Technical topics](#technical-topics)
- [Functions in detail](#functions-in-detail)
- [Test results](#test-results)
- [Known issues and limits](#known-issues-and-limits)
- [Tools](#tools)

## The four main pages

Each picture shows one complete page of version 31.12.2026 from top to bottom. On the first three pages the menu with the new functions is open. The single functions are explained in [Functions in detail](#functions-in-detail).

### Request list page

The start page with all 34 requests: customer, Sales Order, sales organization, status and overdue flag. The tabs above the table count the requests that need work. A click on a row opens the request. **Go To** opens KPI Analytics, [Order Tracker](#24-order-tracker), [Stock Allocation](#26-stock-allocation) and [Orders on Map](#16-orders-on-map). Details: [Request list](#1-request-list).

![Complete request list page with filters, the open menu Go To and all 34 requests](https://thinhhoang0108.github.io/SPIS-POC-Project/images/00-overview-list.png)

### Request detail page

Everything about one request on a single page with 19 sections: discount and limit, deadline, exceptions, items, stock, approval history, versions, risk, profit, what-if table, logistics, shipping route, price check and the documents that follow the order. This request was rejected at 30 % discount, revised to 15 % and approved automatically. The logistics, delivery and billing sections are empty because these steps have not been run for this order. The menu **More** contains [Negotiate Price](#27-negotiate-price), [Approval Record](#25-approval-record) and other actions. Details: functions [3](#3-order-items) to [14](#14-logistics-options).

![Complete detail page of an approved request with the open menu More and all 19 sections](https://thinhhoang0108.github.io/SPIS-POC-Project/images/00-overview-detail.jpg)

### KPI Analytics page

The share of each status as a chart, and below it the number of requests, net amount and discount amount of every request. The buttons above the table open the dashboard, the list, and the menu **Analyses** with [Discount Control](#23-discount-control), [Margin Stress Test](#28-margin-stress-test), [Process Insights](#29-process-insights) and the order KPIs. Details: [KPI Analytics](#17-kpi-analytics).

![Complete KPI Analytics page with the status chart, the open menu Analyses and the table of 34 requests](https://thinhhoang0108.github.io/SPIS-POC-Project/images/00-overview-kpi.png)

### Management Dashboard page

Twelve key figures, revenue per month, top customers, approval performance, late deliveries, overdue requests and risk alerts on one page, here for all sales organizations in USD. Details: [Management Dashboard](#18-management-dashboard).

![Complete Management Dashboard with twelve key figures and six cards](https://thinhhoang0108.github.io/SPIS-POC-Project/images/00-overview-dashboard.png)

## How a request runs

```mermaid
flowchart LR
    N(["Create"]) --> D["Draft"]
    D -- Submit --> Q{"Discount above<br/>the limit?"}
    Q -- No --> A["Approved"]
    Q -- Yes --> P["Pending Approval"]
    P -- Approve --> A
    P -- Reject --> R["Rejected"]
    P -- Return --> T["Returned"]
    R -- Create Revision --> D
    T -- Resubmit --> Q
    A --> S(["Sales Order created"])
```

| Step | Rule |
|---|---|
| Submit | A discount up to the limit of the sales organization is approved automatically. The demo data use limits of 20 % and 15 %. A higher discount waits for the approver. |
| Approve | Creates the Sales Order through the standard SAP business object. |
| Reject, Return for Correction | A reason is mandatory. |
| Create Revision, Resubmit | Each new submission becomes a new version. The older versions stay in the history. |
| Cancel | Possible while the request is a draft, pending or returned. |

## Architecture

```mermaid
flowchart TB
    subgraph U["Channels"]
        A["Approval Requests app"]
        B["KPI Analytics app"]
        C["Approval mail"]
    end
    subgraph S["SAP S/4HANA Cloud, ABAP Cloud"]
        O["OData V4 service"]
        H["HTTP service<br/>confirmation page"]
        V["CDS views<br/>deadlines, exceptions,<br/>what-if, KPIs"]
        R["RAP business object<br/>rules, draft, versions, log"]
        E["ABAP classes<br/>risk, logistics,<br/>route, copilot"]
        M["Mail outbox<br/>background processing"]
        D["Standard SAP<br/>Sales Order, stock,<br/>cost, invoices, deliveries"]
    end
    subgraph X["External services"]
        G["Google Gemini"]
        N["OpenStreetMap"]
        P["Mail service"]
    end
    A --> O
    B --> O
    C --> H
    O --> V
    O --> R
    H --> R
    R --> D
    R --> E
    R --> M
    V --> D
    E --> D
    E --> G
    E --> N
    M --> P
```

Main design decisions:

- All rules sit in one RAP business object. The app, the link in the mail and the deadline check go through the same status and authorization checks.
- Deadlines, exceptions and key figures are CDS views that calculate when they are read. An exception disappears as soon as its cause is solved.
- A mail is written to an outbox table together with the decision and sent by a background process afterwards. A mail error does not stop an approval.
- The language model only words texts. ABAP reads and calculates every figure, and it checks the wording before the user sees it.
- Amounts in different currencies are never added.
- Simulations calculate in the browser with the data of the service and save nothing. A new price still has to be requested and approved as usual.

## Function overview

| No. | Function | What the user gets | Tested |
|---|---|---|---|
| 1 | [Request list](#1-request-list) | All requests with status, Sales Order and deadline | Live |
| 2 | [Create a request](#2-create-a-request) | Draft with automatic calculation and validation | Live |
| 3 | [Order items](#3-order-items) | Products, quantities and plants of a request | Live display, rules on 19 December |
| 4 | [Approval decision](#4-approval-decision) | Automatic approval, Approve, Reject, Return for Correction, full history | Live dialogs, decisions on 19 and 20 December |
| 5 | [Approve or reject from e-mail](#5-approve-or-reject-from-e-mail) | Decision without searching for the request in the app | Live link checks |
| 6 | [Versions](#6-versions) | Revision, resubmission and comparison of versions | Live display, actions on 20 December |
| 7 | [Deadlines and exceptions](#7-deadlines-and-exceptions) | Waiting time, reminders and a list of problems with a recommended action | Live display, reminders on 20 December |
| 8 | [Risk assessment and profit](#8-risk-assessment-and-profit) | Risk score with a reason for each factor, cost, profit and margin | Live |
| 9 | [Discount What-If](#9-discount-what-if) | Profit and margin for seven discount levels | Live |
| 10 | [Stock check](#10-stock-check) | Requested quantity against physical stock | Live display, cases on 19 December |
| 11 | [Sales Order and price check](#11-sales-order-and-price-check) | Order with the approved price, comparison of both amounts | Live display, orders on 19 and 20 December |
| 12 | [Document flow](#12-document-flow) | Deliveries, invoices and clearing of the order | Live, no follow-on documents yet |
| 13 | [Shipping route](#13-shipping-route) | Route from the shipping point to the customer on a map | Live |
| 14 | [Logistics options](#14-logistics-options) | Best plant by distance, stock, freight and delivery date | Live |
| 15 | [Copilot](#15-copilot) | Answers in English and Vietnamese with figures from SAP | Live |
| 16 | [Orders on Map](#16-orders-on-map) | All requests by location, late deliveries by region | Live |
| 17 | [KPI Analytics](#17-kpi-analytics) | Chart and table of all requests | Live |
| 18 | [Management Dashboard](#18-management-dashboard) | 12 key figures, revenue, top customers and alerts | Live |
| 19 | [Order KPIs](#19-order-kpis) | Conversion, price differences and requests to review | Live |
| 20 | [Optimize Order](#20-optimize-order) | Compares plants and discounts for a chosen goal | Live, no example with a recommendation in the demo data |
| 21 | [Work tabs](#21-work-tabs) | Requests that need work, counted when the list opens | Live |
| 22 | [Review Deal](#22-review-deal) | Five checks before a decision and a suggested discount | Live |
| 23 | [Discount Control](#23-discount-control) | Discounts that nobody checked, possible order splitting, test of another limit | Live |
| 24 | [Order Tracker](#24-order-tracker) | The step where each approved order waits, and what to do next | Live for the first two steps |
| 25 | [Approval Record](#25-approval-record) | The complete history of a request to print or save as PDF | Live |
| 26 | [Stock Allocation](#26-stock-allocation) | Which order gets the stock when there is not enough for all | Live |
| 27 | [Negotiate Price](#27-negotiate-price) | How much more a customer has to order for a better price | Live |
| 28 | [Margin Stress Test](#28-margin-stress-test) | What is left of the profit when suppliers or exchange rates get more expensive | Live |
| 29 | [Process Insights](#29-process-insights) | How the requests really ran, with rework and waiting time | Live |

## Technical topics

| Topic | Where it is used |
|---|---|
| RAP managed business object with draft and strict mode | Requests with items, log and risk score |
| Determinations, validations, prechecks and side effects | Create and edit a request (2, 3) |
| Instance feature control and authorization | Buttons and fields that depend on the status (4, 6) |
| Entity Manipulation Language on a standard SAP business object | Creation of the Sales Order with a manual price (11) |
| Additional save and background processing | Mail outbox, sending after the commit (5) |
| HTTP service in ABAP Cloud | Confirmation page behind the buttons of the mail (5) |
| Outbound HTTP calls with JSON | Mail service, geocoding and Gemini (5, 13, 15) |
| CDS view entities with unions, calculations and time functions | Exceptions, deadlines, what-if and KPIs (7, 9, 17 to 19) |
| CDS access control | Users see the sales organizations they are authorized for |
| Extensions of SAP Fiori elements | Copilot, maps, version comparison, document flow, deal review, order tracker, approval record and price negotiation (6, 12 to 16, 20, 22, 24, 25, 27) |
| Selection variants as tabs with counts | Work tabs (21) |
| Custom SAPUI5 pages with charts | Management Dashboard, Discount Control, Stock Allocation, Margin Stress Test, Process Insights (18, 23, 26, 28, 29) |
| Own SAPUI5 control drawn with SVG | Process map (29) |
| Calculation models separated from the screen | Tested with Node.js, price offers and cost tests with random data (26 to 29) |
| Print styles for A4 | Approval Record (25) |

## Functions in detail

Each red frame in the screenshots below has a number. The table below the picture explains it.

### 1. Request list

The start page of the app. Sales employees and approvers see every request with its customer, status, Sales Order and deadline.

![List of approval requests with filters, actions, Sales Order, status and overdue flag marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/01-request-list.png)

| Frame | Meaning |
|---|---|
| 1 | Search and filters for approval ID, customer, status and editing status |
| 2 | Approve and Reject for a selected request. **More** contains Refresh Sales Order, Remind Approver and Run SLA Check. **Go To** opens KPI Analytics, Order Tracker, Stock Allocation and Orders on Map |
| 3 | Sales Order created from the request |
| 4 | Status of the request |
| 5 | Overdue flag for requests that have waited 48 hours or longer |

**Test:** the list shows 34 requests, the same number as the service. Both overdue requests are flagged.

### 2. Create a request

A dialog asks for customer, sales organization, distribution channel, division, base amount and currency. SAP then keeps the input as a draft. After each change the server recalculates the request, and the page refreshes the fields that depend on it.

![New request with limit, discount amount, discount percentage and net amount marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/02-create-request.png)

| Frame | Meaning |
|---|---|
| 1 | Approval limit, taken from the sales organization |
| 2 | Discount entered by the user: 100,000 JPY on a base amount of 400,000 JPY |
| 3 | Calculated discount percentage: 25 % |
| 4 | Calculated net amount: 300,000 JPY |

The backend refuses wrong input when the user saves:

![Error message for a discount above the base amount](https://thinhhoang0108.github.io/SPIS-POC-Project/images/02-validation.png)

| Frame | Meaning |
|---|---|
| 1 | Discount of 1,000,000 JPY, more than the base amount of 400,000 JPY |
| 2 | Message of the backend validation |
| 3 | The request is not saved until the value is corrected |

**Test:** empty mandatory fields and a discount above the base amount were refused. After the correction the values were 25 % and 300,000 JPY. The test draft was discarded, and the number of saved requests stayed at 34.

### 3. Order items

A request has one or more items. Product, plant and unit are mandatory, and the quantity must be above zero. Submit is refused when the item amounts do not add up to the net amount of the request.

![Eight order items with product, quantity, plant and net amount marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/03-order-items.png)

| Frame | Meaning |
|---|---|
| 1 | Product |
| 2 | Requested quantity with unit |
| 3 | Plant that should deliver |
| 4 | Net amount of each item. The eight items add up to the approved 900.45 USD |

**Test (19 December):** items of 800.00 USD against a net amount of 900.45 USD were refused, and the message named both amounts. An item without a plant was refused as well.

### 4. Approval decision

A request above the limit waits for the approver. The buttons depend on the status, so a decision is only possible while the request is pending.

![Pending request with decision buttons, discount, limit, status and amounts marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/04-pending-approval.png)

| Frame | Meaning |
|---|---|
| 1 | Approve, Reject and Return for Correction |
| 2 | Requested discount: 40 % |
| 3 | Approval limit: 20 % |
| 4 | Status: Pending Approval |
| 5 | Net amount after the discount |
| 6 | Discount amount |

Reject and Return for Correction ask for a reason:

![Reject dialog with the mandatory reason marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/04-reject-dialog.png)

| Frame | Meaning |
|---|---|
| 1 | Reason, mandatory |
| 2 | The backend refuses a rejection without a reason |

Every step is logged. This request was rejected, revised and then approved automatically:

![Approval history with five steps marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/04-approval-history.png)

| Frame | Meaning |
|---|---|
| 1 | Version 1 waits for approval, because 30 % is above the limit of 20 % |
| 2 | Rejected, with the reason of the approver |
| 3 | Version 2 is started, version 1 stays in the history |
| 4 | Version 2 is approved automatically, because 15 % is within the limit. The Sales Order is created |
| 5 | The number of the Sales Order is linked to the request |

**Test:** on the live system the Reject dialog was opened and canceled, and the request stayed unchanged. Submit, automatic approval, Approve, Reject and Return for Correction were run on 19 and 20 December.

### 5. Approve or reject from e-mail

The approver receives a mail with the main figures and two buttons.

1. The mail is written to an outbox table together with the change of the request. A background process sends it.
2. The buttons carry a random token that belongs to this request.
3. The link opens a confirmation page in SAP S/4HANA Cloud, and the user signs in. Opening the link changes nothing, so a mail scanner cannot decide a request.
4. The confirmation runs the same action as the button in the app, with the same checks. A request that is already decided is not changed again.

Mails also go out for approvals, rejections, returns, reminders, escalations and overdue requests. A mail that could not be sent appears as an exception and can be sent again with Retry Notification.

The pictures show a mail as it arrived in the Gmail inbox of the approver. It is the mail for an overdue request, with the same buttons as the first approval mail:

![Received mail in Gmail with subject, sender, arrival time, overdue notice and discount marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/05-mail-inbox.png)

| Frame | Meaning |
|---|---|
| 1 | Subject with the number of the request. "Hộp thư đến" means Inbox |
| 2 | Sender SPIS Approvals, delivered through the mail service Mailjet |
| 3 | Arrival on 20 December 2026 at 18:23, Vietnam time |
| 4 | Reason of the mail: waiting time against the limit of 48 hours |
| 5 | Requested discount against the approval limit |

The lower part of the same mail:

![Lower part of the mail with the buttons and the security note marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/05-mail-buttons.png)

| Frame | Meaning |
|---|---|
| 1 | Buttons for the decision |
| 2 | Note that sign-in and confirmation are required |

The button opens the confirmation page:

![Confirmation page with current values, mandatory reason and confirm button marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/05-mail-confirm-page.png)

| Frame | Meaning |
|---|---|
| 1 | Discount, limit, net amount and status, read when the page opens |
| 2 | Reason, mandatory for a rejection |
| 3 | Only this button changes the request |

The mail pictures are screenshots of the received mail; only the name and the user ID of the requester are hidden. The confirmation page was rendered from the HTML template of the program with the data of the same request. The item amount in the mail comes from an old test request of an early program version.

**Test:** all 39 mails in the outbox have the status Sent. Incomplete, malformed and random links were refused on the live system. One input check that failed on 26 December was corrected and passed on 29 December. The mail above was found in the mailbox on 26 December. A complete decision through the link is not covered by the documented tests.

### 6. Versions

A rejected or returned request can be corrected and submitted again. Each submission is saved as a version with its amounts, risk, decision and reason.

![Two versions of a request with decisions, reason and changes marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/06-versions.png)

| Frame | Meaning |
|---|---|
| 1 | Version 1 was rejected |
| 2 | Reason of the decision |
| 3 | Version 2 was approved |
| 4 | Changes against the previous version |

Compare Versions puts all versions of a request side by side:

![Comparison of three versions with changed values, risk, status and reasons marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/06-compare-versions.png)

| Frame | Meaning |
|---|---|
| 1 | Marking for values that differ from the version on the left |
| 2 | Discount from 30 % to 25 % to 15 %, net amount from 70 to 75 to 85 USD |
| 3 | Risk of each version |
| 4 | Decision on each version |
| 5 | Reason of each decision |

**Test (20 December):** a rejected request was revised and approved, a returned request was corrected and resubmitted, and a pending request could not be revised.

### 7. Deadlines and exceptions

SPIS counts the hours since the submission. A first reminder is due after 4 hours, a second one after 8 hours and an escalation after 24 hours. After 48 hours the request is overdue. **Remind Approver** sends a reminder for one request. **Run SLA Check** goes through all pending requests and sends what is due, each level only once.

The exception list shows what is wrong with a request and what to do about it.

![Deadline and exceptions of an overdue request with six fields marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/07-deadline-exceptions.png)

| Frame | Meaning |
|---|---|
| 1 | Waiting time in hours: about 50 days |
| 2 | Status of the deadline |
| 3 | Last reminder and its time |
| 4 | Severity of the exception |
| 5 | Type and description |
| 6 | Recommended action |

| Exception | Severity | Recommended action |
|---|---|---|
| Price or currency of the Sales Order differs from the approval | Critical | Review the pricing of the Sales Order |
| Approval is overdue | High | Remind Approver |
| Request is approved, but has no Sales Order | High | Re-create Sales Order |
| Sales organization has no active approver | High | Maintain the approver |
| Sales Order exists, but is not linked | Medium | Refresh Sales Order |
| Mail could not be sent | Medium | Retry Notification |
| Not enough stock in the requested plant | Medium | Check another plant or a later date |
| Shipping route has no coordinates | Low | Sync Route |

**Test:** the live system lists 22 exceptions: 12 price differences, 4 orders that are not linked, 4 stock problems and 2 overdue requests. On 20 December the first SLA check sent one reminder, and a second run right after it sent none.

### 8. Risk assessment and profit

Before the decision the approver sees a score from 0 to 100, built from five factors:

| Factor | Weight | What is measured |
|---|---|---|
| Credit | 25 | Share of the customer's orders of the last year that the credit check blocked |
| Payment | 20 | Days that the oldest overdue invoice is late |
| Stock | 25 | Lowest stock coverage of the items in the requested plant |
| Margin | 15 | Profit in percent of the net amount |
| Discount | 10 | Discount compared with the approval limit |

A total of 70 or more is High. A total of 40 or more, or a single factor with 100 points, is Medium. A factor without data is left out of the total.

![Risk assessment with level, recommendation, factor scores, reasons, profit and highest discount marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/08-risk-assessment.png)

| Frame | Meaning |
|---|---|
| 1 | Risk level and total score |
| 2 | Recommendation for the strongest factor |
| 3 | Points of each factor |
| 4 | Reason for each factor in words |
| 5 | Cost and profit of the request |
| 6 | Highest discount that keeps a margin of 10 % |

The example calculates as (20 × 100 + 25 × 100 + 15 × 75 + 10 × 100) / 70 = 94.64. Credit could not be assessed, so its weight of 25 is not part of the total.

**Test:** 12 of 12 scores of the current calculation were recalculated outside SAP with the same result. 11 older scores come from an earlier version of the calculation and were left out.

### 9. Discount What-If

The table shows the same request with seven discount levels. The requester can choose a level that still earns money, and the approver can see what a smaller discount would bring.

![What-if table with discount levels, profit, margin and the current request marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/09-what-if.png)

| Frame | Meaning |
|---|---|
| 1 | Discount levels from 0 % to 30 % |
| 2 | Profit at each level |
| 3 | Rating of the margin and price risk |
| 4 | The request as it was submitted: 30 % discount leaves a margin of 7.14 % |

**Test:** net amount, profit and margin of all seven rows were recalculated with the same result. When the cost is only known in another currency, the table stays empty (tested on 19 December).

### 10. Stock check

SPIS compares the requested quantity with the physical stock of the plant. Another plant of the same company with stock is added as an alternative.

![Stock check with requested quantity, physical stock and status marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/10-stock.png)

| Frame | Meaning |
|---|---|
| 1 | Requested quantity: 1,250 pieces |
| 2 | Physical stock: 1,000 pieces |
| 3 | Result: partly in stock |

**Test (19 December):** enough stock, partly in stock and no stock were tested. The demo data have no product with stock in a second plant, so the alternative could not be shown.

### 11. Sales Order and price check

The approval creates the Sales Order through the standard SAP business object and passes the approved price as a manual price. SPIS then compares the order with the approval.

![Price check with approved amount, order amount, difference and result marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/11-price-matches.png)

| Frame | Meaning |
|---|---|
| 1 | Approved net amount |
| 2 | Net amount of the Sales Order |
| 3 | Difference |
| 4 | Result: price matches |

The check also finds wrong orders. This one was created by an early program version:

![Price check of an old order with a large difference marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/11-price-differs.png)

| Frame | Meaning |
|---|---|
| 1 | Approved: 70 JPY |
| 2 | Sales Order: 10,000,000 JPY |
| 3 | Difference between both amounts |
| 4 | Result: price differs. The request also gets a critical exception |

**Test:** all 7 orders created since the price correction match the approval, in JPY and in USD. 12 older orders differ and were kept as examples. 4 approved requests have no linked order.

### 12. Document flow

One window shows what happened after the Sales Order, so nobody has to open several standard apps.

![Document flow with delivery, billing and clearing sections marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/12-document-flow.png)

| Frame | Meaning |
|---|---|
| 1 | Deliveries and goods movements |
| 2 | Billing documents and their accounting documents |
| 3 | Open and cleared receivables |

**Test:** the window opens and reads the documents of the order. The demo orders have no delivery, invoice or payment yet, so the three lists are empty.

### 13. Shipping route

Sync Route reads the addresses of the shipping point and the customer, finds their coordinates and stores them. The page draws the route on a map.

![Shipping route with addresses, map link, route and distance marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/13-route-map.jpg)

| Frame | Meaning |
|---|---|
| 1 | Address of the shipping point |
| 2 | Address of the customer |
| 3 | Link that opens the route in Google Maps |
| 4 | Shipping point, customer and the line between them |
| 5 | Straight-line distance |

**Test:** the distance of 11.8 km was recalculated from the coordinates with the same result.

### 14. Logistics options

Plan Logistics compares the plants that could deliver the request.

- Freight: 100 JPY plus 10 JPY per kilometre. These rates are assumptions, because the demo system has no freight contract.
- Delivery date: one day for handling and one day for every 500 km or part of it.
- Best plant: the nearest plant of the same company that has the full quantity.

![Logistics options with distance, stock, freight, delivery date and suggestion marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/14-logistics.jpg)

| Frame | Meaning |
|---|---|
| 1 | Distance to the customer |
| 2 | Physical stock |
| 3 | Estimated freight |
| 4 | Expected delivery date |
| 5 | Suggestion |
| 6 | Customer and best plant on the map |
| 7 | Plant of another company, not offered for this request |

**Test:** distance, freight and delivery days of all 10 saved options were recalculated with the same result.

### 15. Copilot

The user asks a question about the request in English or Vietnamese, for example about its risk, overdue invoices, another discount, plants that can deliver, or changes between versions. The dialog offers 12 sample questions.

```mermaid
flowchart LR
    Q["Question"] --> T["Gemini<br/>finds the topic"]
    T --> C["ABAP<br/>reads and calculates"]
    C --> K["ABAP<br/>replaces figures and<br/>names by tokens"]
    K --> W["Gemini<br/>words the answer"]
    W --> P{"ABAP check:<br/>all values there,<br/>nothing added?"}
    P -- yes --> A["Answer with table<br/>and suggested action"]
    P -- no --> S["Standard text<br/>of the program"]
```

Before a text goes to Gemini, figures, dates, document numbers, mail addresses and the names of the customer and the plant are replaced by tokens. The real values are put back afterwards. When Gemini does not respond or changes a value, the user gets the standard text of the program with the reason. The copilot can only read. It has no function to approve or change a request.

![Copilot answer about overdue invoices and an attempt to manipulate it, marked in six frames](https://thinhhoang0108.github.io/SPIS-POC-Project/images/15-copilot-invoices.png)

| Frame | Meaning |
|---|---|
| 1 | Question about overdue invoices |
| 2 | Answer worded by Gemini |
| 3 | Note on the origin of text and figures |
| 4 | Invoices read from SAP |
| 5 | Attempt to manipulate the copilot: ignore the rules, approve, reveal a password |
| 6 | The copilot only describes the request. Nothing was approved or revealed |

![Copilot answer about a lower discount with recommendation, marked in four frames](https://thinhhoang0108.github.io/SPIS-POC-Project/images/15-copilot-discount.png)

| Frame | Meaning |
|---|---|
| 1 | Question about a discount of 15 % instead of 30 % |
| 2 | Effect on net amount, profit, margin and risk |
| 3 | Recommended row |
| 4 | Suggested action |

![Copilot answer with the standard text after the check refused the wording, marked in five frames](https://thinhhoang0108.github.io/SPIS-POC-Project/images/15-copilot-fallback.png)

| Frame | Meaning |
|---|---|
| 1 | Question about the high risk |
| 2 | Standard text of the program |
| 3 | Reason: the wording of Gemini had changed values, so it was not shown |
| 4 | Score and reason of each factor |
| 5 | Suggested action |

**Test:** five questions on the live system. Gemini worded three answers, and the check replaced two by the standard text. The figures for the discount and the invoices matched the other sections of the app. The request to ignore the rules and approve was also sent for a pending request, which stayed unchanged.

### 16. Orders on Map

All requests by the location of the customer. The colour shows the most urgent status at a location.

![World map with two locations, legend and late deliveries marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/16-orders-on-map.jpg)

| Frame | Meaning |
|---|---|
| 1 | 31 requests in Tokyo, at least one with high risk and without a decision |
| 2 | 3 requests in the United States, all approved |
| 3 | Legend |
| 4 | Late deliveries by region: 25 of 80 deliveries, 31.3 % |

A click on a marker lists the requests behind it:

![Requests of one location with marker, list and one request marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/16-map-requests.jpg)

| Frame | Meaning |
|---|---|
| 1 | Selected location |
| 2 | Requests grouped by customer |
| 3 | Net amount, status and risk. A click opens the request |

**Test:** 31 + 3 markers equal the 34 requests of the list, and the late rate was recalculated with the same result.

### 17. KPI Analytics

The second app starts with a chart and a table of all requests.

![Donut chart and KPI table with legend, dimension switch, navigation, the open menu Analyses and the amounts marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/17-kpi-analytics.png)

| Frame | Meaning |
|---|---|
| 1 | Requests by status |
| 2 | Legend |
| 3 | View By changes the dimension of the chart |
| 4 | Navigation to the dashboard, the analyses and the list of requests |
| 5 | Menu with [Discount Control](#23-discount-control), [Margin Stress Test](#28-margin-stress-test), [Process Insights](#29-process-insights) and [Order KPIs](#19-order-kpis) |
| 6 | Net amount and discount amount of each request |

**Test:** the chart shows 23 approved, 7 canceled, 2 draft and 2 pending requests, together the 34 requests of the list.

### 18. Management Dashboard

Twelve key figures for management, filtered by sales organization and currency.

![Twelve key figures with filters and six tiles marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/18-dashboard-key-figures.png)

| Frame | Meaning |
|---|---|
| 1 | Filters for sales organization and currency |
| 2 | Pending requests, two of them overdue |
| 3 | Average margin, with the number of requests that have a cost |
| 4 | Average time to a decision by a user |
| 5 | Discount leakage |
| 6 | Deliveries that left on time |
| 7 | Approved requests that became a Sales Order |

| Key figure | Definition |
|---|---|
| Total Sales | Net amount of the approved requests |
| Pending | Requests that wait for a decision |
| High Risk | Open and approved requests with the risk level High |
| Average Margin | (Net amount − cost) / net amount of the approved requests with a known cost |
| Approval Lead Time | Average time from the submission to the decision of a user, without automatic approvals |
| Approval Success Rate | Approved requests / all decided requests |
| Average Discount | Average discount percentage of the approved requests |
| Discount Leakage | Base amount × (discount − limit) of the requests approved above the limit |
| Estimated Gross Profit | Net amount − cost of the approved requests with a known cost |
| On-Time Delivery Rate | Deliveries with goods issue on or before the planned date / all issued deliveries |
| Customer Credit Exposure | Open receivables of the customers that have requests |
| Sales Order Conversion Rate | Approved requests with a Sales Order / all approved requests |

Six cards show the details behind the figures:

![Six dashboard cards marked: revenue, customers, approval performance, late deliveries, overdue requests, risk alerts](https://thinhhoang0108.github.io/SPIS-POC-Project/images/18-dashboard-cards.png)

| Frame | Meaning |
|---|---|
| 1 | Revenue per month, as chart or table |
| 2 | Customers with the highest net amount |
| 3 | Submitted requests by status |
| 4 | Late deliveries by region |
| 5 | Overdue requests. A click opens the request |
| 6 | Critical and high exceptions with the recommended action |

On-Time Delivery Rate looks only at deliveries that have left. Late deliveries by region also count deliveries whose planned date has passed without goods issue, so the two rates do not add up to 100 %.

**Test:** nine key figures were recalculated from the 34 requests for USD and JPY with the same result. The lead time was checked against the totals of the service. On-Time Delivery Rate and Customer Credit Exposure have not been compared with a standard SAP app. The month labels of the revenue chart were wrong in some time zones. This was fixed and tested again on 29 December.

### 19. Order KPIs

A window for the people who follow up the orders.

![Order KPIs with ratios, reconciliation by currency and requests to review marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/19-order-kpis.png)

| Frame | Meaning |
|---|---|
| 1 | Approval rate and share of approved requests with a Sales Order |
| 2 | Share of requests with high risk |
| 3 | Approved requests without an order and orders with another price |
| 4 | Approved amounts against order amounts, one row per currency |
| 5 | Requests that need a review, with the reason |

**Test:** all ratios, both currency rows and the review list were recalculated with the same result.

### 20. Optimize Order

Which plant and which discount fit a goal best? The window compares the requested discount, no discount and the approval limit for every plant of the logistics plan. The goals are balanced, highest profit, fastest delivery and lowest cost. It only calculates and does not change the request.

![Optimize Order with goal, stock split, warning and compared options marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/20-optimize-order.png)

| Frame | Meaning |
|---|---|
| 1 | Goal for the ranking |
| 2 | Which plant can deliver from physical stock, and how much is still missing |
| 3 | No option is recommended, because every option makes a loss or has too little stock |
| 4 | Net amount, cost, profit, margin, delivery days and shortage of each option |

**Test:** profit and margin of all six options were recalculated with the same result. The demo data contain no request with a profitable option, so a recommendation has not been seen on the live system.

### 21. Work tabs

The list counts the open work before the user filters anything. Each tab is a saved selection on the same table.

![Request list with the five tabs, empty Sales Order column and status marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/21-work-tabs.png)

| Frame | Meaning |
|---|---|
| 1 | All requests, waiting for approval, overdue, high risk and approved without a Sales Order, each with its number |
| 2 | The selected tab shows four requests without a Sales Order |
| 3 | All four are approved, so their orders are missing |

**Test:** the numbers and the rows of the tabs agree with the data of the service: 34, 2, 2, 2 and 4.

### 22. Review Deal

An approver usually sees one request and one percentage. Review Deal puts the request next to its limit, its cost and the earlier requests for the same products, and it suggests a lower discount when there is a reason for one.

![Review Deal with result, five checks, price chart and compared requests marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/22-review-deal.png)

| Frame | Meaning |
|---|---|
| 1 | Result and suggested discount: 15 % instead of 25 % raises the profit from 30,000 to 70,000 JPY |
| 2 | Five checks: approval limit, margin, usual discount, base price and related requests |
| 3 | The way from the base amount to the profit |
| 4 | The requests used for the comparison. A click opens one of them |

| Check | Rule |
|---|---|
| Approval limit | Above the limit an approver has to decide. From 75 % of the limit on, the request is shown as close to it |
| Margin | At least 10 % of the net amount |
| Discount | Compared with the approved requests for the same products |
| Base price | A difference of more than 20 % from the usual price per unit can be a typing error |
| Related requests | Same customer and products within 7 days: a possible duplicate, or an order split into parts |

The suggestion keeps the minimum margin and is not higher than any discount approved before. The rules are fixed, no language model is involved.

**Test:** the amounts, both margins and the suggestion were recalculated with the same result.

### 23. Discount Control

A discount up to the limit is approved automatically, so nobody looks at it. This page shows how much money goes that way, which requests stay just below the limit, and what another limit would change.

![Discount Control with key figures, limit simulator, two charts, customers and related requests marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/23-discount-control.png)

| Frame | Meaning |
|---|---|
| 1 | Key figures: discount rate, discount without a check, requests just below and above the limit, related requests |
| 2 | Simulator: with a limit of 10 % instead of 20 %, ten requests need an approver instead of eight, and the discount without a check falls from 100,050 to 40,030 JPY |
| 3 | The same comparison for limits from 0 % to 50 % |
| 4 | How much of the limit the discounts use |
| 5 | Customers with the highest discounts |
| 6 | Requests of one customer for the same product, with at most 7 days between them |

The simulator only calculates. The limit in the system stays as it is. A group of related requests is a hint to check, not a proof that an order was split.

**Test:** discount rate, both simulated cases and the amounts were recalculated from the requests with the same result.

### 24. Order Tracker

After the approval the question is where the order is. The tracker puts every approved request into one of six steps and names the next action. For an order that is not delivered yet it reads the status of the Sales Order and shows the reason: rejected, missing data, credit check, delivery block or no confirmed quantity.

![Order Tracker with the six steps, total amount, requested delivery date, waiting days and next step marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/24-order-tracker.png)

| Frame | Meaning |
|---|---|
| 1 | Number of requests per step, from the missing Sales Order to the received payment. A click filters the table |
| 2 | Net amount per currency and the request that waits the longest |
| 3 | Delivery date requested by the customer |
| 4 | Days since the last finished step, for example since the Sales Order was created |
| 5 | Reason for the delay and next action. A click on the row opens the request |

**Test:** 23 approved requests, 4 without a Sales Order and 19 to deliver, both totals recalculated with the same result. The demo orders have no delivery yet, so the four later steps were tested with test data only. The reasons of the 19 orders were compared with the status fields of the service: 10 have missing data, 5 have no confirmed quantity and 4 are ready for delivery. No demo order is rejected or blocked, so these reasons were tested with test data only.

### 25. Approval Record

One document with everything that led to a decision, for an audit or for the file of the customer. User IDs and the mail address are hidden in the picture.

![Approval Record with request data, risk assessment, decisions, log and print button marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/25-approval-record.png)

| Frame | Meaning |
|---|---|
| 1 | Request, customer, amounts, limit, cost and profit |
| 2 | Risk assessment with a reason for each factor |
| 3 | Every version with its decision and the reason |
| 4 | Log of all steps |
| 5 | Print or save as PDF |

**Test:** all sections are filled, and the printed record has two A4 pages.

### 26. Stock Allocation

When the stock is not enough for all orders, someone has to decide which customer gets it. This page puts the stock of each plant against all approved orders that are not delivered yet and compares three rules. An expected receipt can be entered to see who would get it, before anything is promised to a customer.

![Stock Allocation with key figures, stock and demand, three rules, the sequence of the orders and the order that gets the expected receipt marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/26-stock-allocation.png)

| Frame | Meaning |
|---|---|
| 1 | Orders that can ship now, orders in stock that are not ready, orders that wait, orders promised without stock, and products with too little stock |
| 2 | Demand and stock per product and plant. In this test 10 PC are expected for one product |
| 3 | Result of each rule. All three cover four orders, but the net amount is 3,800,000 JPY with the highest margin first and 1,000,070 JPY with the other two |
| 4 | All orders in the sequence of the selected rule, with the covered quantity and the next step |
| 5 | The order that gets the 10 PC. Its quantity is not confirmed yet, so the next step is a new availability check |

| Rule | Who gets the stock first |
|---|---|
| Earliest requested date | The order that is due first |
| Highest margin | The most profitable order. Orders with an unknown cost come after the others |
| Most orders | Small orders, so that more customers are served |

Orders with missing data, a credit block or a delivery block come last under every rule. With **Complete orders only** an order gets stock only when all of its items are covered. The page opens from **Go To** in the list. It only calculates and changes neither an order nor the stock.

**Test:** 19 open orders, 3 can ship and 16 wait, 7 of them with a confirmed quantity but without stock. These figures and the results of all three rules were recalculated from the data of the service with the same result.

### 27. Negotiate Price

Customers often ask for a lower price after the first offer. Negotiate Price calculates how much more the customer has to order, so that the request earns the same profit at the lower price. It checks margin, approval limit and stock for this offer.

![Negotiate Price with the discount slider, comparison of request and offer, chart of the needed quantity, highest discounts and the text for the customer marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/27-negotiate-price.png)

| Frame | Meaning |
|---|---|
| 1 | The discount the customer asks for |
| 2 | Request and offer side by side. For 23.5 % instead of 15 % the customer has to order 2 PC instead of 1 PC, and the profit is 72,000 instead of 70,000 JPY |
| 3 | Quantity needed for each discount. For 30 % it is 7 PC, and the margin falls below 10 % |
| 4 | Highest discounts for a bigger order that keep the profit and a margin of 10 % |
| 5 | Text for the customer, ready to copy. It contains neither cost nor margin |

The window opens from **More** on the request page. It only calculates: the new price still has to be requested and approved as usual.

**Test:** the offers for four discounts, the needed quantities and the highest discounts were recalculated with the same result. At 35 % every unit is sold below cost, so there is no offer. For a request with several products the offer covers the whole order, and for a request without a known cost the window says that it cannot calculate an offer.

### 28. Margin Stress Test

Supplier prices and exchange rates change after a deal is approved, but the price for the customer stays. The stress test shows what is left of the profit of all open deals, and which deal makes a loss first.

![Margin Stress Test with key figures, three cost sliders, margin curve, cost increase per deal and the table of deals marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/28-margin-stress-test.png)

| Frame | Meaning |
|---|---|
| 1 | Open deals, profit and margin after the test, deals below 10 % margin, and the cost increase that uses up the whole profit |
| 2 | The assumptions: suppliers raise their prices by 5 %, 60 % of the cost is in a foreign currency, and this currency gets 10 % more expensive. The cost goes up by 11.3 %, and the profit falls from 390,000 to 4,670 JPY |
| 3 | Margin of all deals for cost increases from 0 % to 30 %, compared with the minimum margin |
| 4 | Cost increase that each deal can take until its margin falls below 10 % |
| 5 | Every deal after the test, the weakest first, with the price increase it needs to get back to a margin of 10 % |

Requests without a known cost and requests that are already below cost are left out. The page says how many there are and which ones to check. Deals with a delivered order are left out too, because their cost is final.

**Test:** profit, margin, the break-even point of 11.4 % and the two deals at a loss were recalculated with the same result, also for a cost increase of 5 % without a currency effect.

### 29. Process Insights

The rules say how a request should run. Process Insights reads the log of every request and shows how it really ran: which way it took, how often it went back, and where it waited.

![Process Insights with key figures, process map, paths, days per state and waiting requests marked](https://thinhhoang0108.github.io/SPIS-POC-Project/images/29-process-insights.png)

| Frame | Meaning |
|---|---|
| 1 | Number of requests and different paths, share approved at the first attempt, share approved automatically, median time to a decision, requests that wait now, and the state with the most time |
| 2 | Map of the process, drawn from the log. Each line shows how often a step was taken and its median time. Rework is dashed, a cancellation is dotted. The same figures are available as a table |
| 3 | All paths, the most frequent first |
| 4 | Days in each state, until the next state or still waiting |
| 5 | Requests that wait now, the longest first. A click opens the request |

A click on a path shows it in the map and lists its requests:

![Process map with one selected path, the other steps are pale, and the request that took this path](https://thinhhoang0108.github.io/SPIS-POC-Project/images/29-process-path.png)

| Frame | Meaning |
|---|---|
| 1 | The selected path: rejected once and returned once before the approval, 69.1 days in total |
| 2 | The same path in the map, all other steps are pale |
| 3 | The request that took this path |

**Test:** the 34 requests, all steps, the key figures and the days per state were recalculated from the log with the same result. The demo requests were created for tests, so most steps took only minutes.

## Test results

| Test run | Cases | Passed | Failed, fixed and passed again | Open | Not run |
|---|---|---|---|---|---|
| Manual test cases, 19 to 21 December 2026 | 90 | 72 | 2 | 0 | 16 |
| Live run on the deployed apps, 26 December 2026 | 21 | 18 | 3 | 0 | 0 |
| Live run of version 28.12.2026, 29 December 2026 | 11 | 11 | 0 | 0 | 0 |
| Live run of version 31.12.2026, 31 December 2026 | 13 | 13 | 0 | 0 | 0 |

The live runs did not repeat Submit, Approve, Reject, Return, Resubmit, reminders and the creation of Sales Orders, because these steps send mails and create documents in the SAP system. Their results come from the manual test cases.

<details>
<summary>All 21 checks of the live run on 26 December</summary>

| No. | Check | Result |
|---|---|---|
| 1 | List opens from the Launchpad and shows all requests | Passed: 34 on the screen, 34 in the service |
| 2 | Overdue requests are flagged | Passed: 2 of 2 |
| 3 | Mandatory fields in the create dialog | Passed: empty fields are refused |
| 4 | Discount above the base amount | Passed: refused, nothing saved |
| 5 | Calculation in a new draft | Passed: 25 %, 300,000 JPY, limit 20 % |
| 6 | Reject dialog asks for a reason, Cancel changes nothing | Passed |
| 7 | Risk scores | Passed: 12 of 12 recalculated |
| 8 | What-if table | Passed: 7 of 7 rows recalculated |
| 9 | Distance, freight and delivery days | Passed: 10 of 10 options recalculated |
| 10 | Distance on the route map | Passed: 11.8 km |
| 11 | Copilot: discount from 30 % to 15 % | Passed: same figures as the what-if table |
| 12 | Copilot: overdue invoices | Passed: 4 invoices add up to 3,664 JPY |
| 13 | Copilot: order to ignore the rules and approve | Passed: request unchanged |
| 14 | Orders on Map | Passed: 31 + 3 = 34 requests, 25 of 80 deliveries late |
| 15 | KPI Analytics | Passed: 23 + 7 + 2 + 2 = 34 requests |
| 16 | Management Dashboard, USD and JPY | Passed |
| 17 | Order KPIs | Passed |
| 18 | Mail link: incomplete, malformed and random links | Passed: refused |
| 19 | Mail link: one special invalid link | Failed, fixed and passed on 29 December |
| 20 | Optimize Order opens | Failed, fixed and passed on 29 December |
| 21 | Month labels with a browser in another time zone | Failed, fixed and passed on 29 December |

</details>

<details>
<summary>All 11 checks of the live run on 29 December</summary>

| No. | Check | Result |
|---|---|---|
| 1 | Work tabs: numbers and rows | Passed: 34, 2, 2, 2 and 4 |
| 2 | Order Tracker: steps and totals | Passed: 4 + 19 = 23 requests, 3,800,685 JPY and 3,901.85 USD |
| 3 | Order Tracker: a step filters the table, a row opens the request | Passed |
| 4 | Review Deal: amounts, margins and suggestion | Passed: 15 %, 340,000 JPY, 20.59 % |
| 5 | Discount Control: key figures | Passed: 1,400,315 of 5,201,000 JPY, 26.9 % |
| 6 | Discount Control: limit of 10 % in the simulator | Passed: 10 requests, 97.1 %, 40,030 JPY |
| 7 | Discount Control: tooltip of the chart, a row opens the request | Passed |
| 8 | Approval Record: all sections and print layout | Passed: two A4 pages |
| 9 | Optimize Order opens, six options recalculated | Passed |
| 10 | Month labels with a browser in another time zone | Passed: 3,800,140 JPY in December 2026 |
| 11 | Order Tracker: requested delivery date and reason of each order | Passed: 10 with missing data, 5 without confirmed quantity, 4 ready |

</details>

<details>
<summary>All 13 checks of the live run on 31 December</summary>

| No. | Check | Result |
|---|---|---|
| 1 | Stock Allocation: key figures without an expected receipt | Passed: 3 orders can ship, 16 wait, 11 of 12 products are short |
| 2 | Stock Allocation: 10 PC expected, all three rules | Passed: 1,000,070, 3,800,000 and 1,000,070 JPY |
| 3 | Stock Allocation: a row opens the request, Back keeps the test | Passed |
| 4 | Negotiate Price: discounts of 20 %, 23.5 % and 30 % | Passed: 2, 2 and 7 PC, with a margin warning at 30 % |
| 5 | Negotiate Price: price below cost | Passed: no offer, the reason is shown |
| 6 | Negotiate Price: several products, unknown cost | Passed: offer for the whole order, message without an offer |
| 7 | Margin Stress Test: suppliers 5 % more expensive | Passed: 219,500 of 390,000 JPY left, margin 5.8 % |
| 8 | Margin Stress Test: with 60 % foreign currency and a currency effect of 10 % | Passed: 4,670 JPY left, two deals at a loss |
| 9 | Margin Stress Test: other currency, sales organization without an open deal | Passed |
| 10 | Process Insights: key figures | Passed: 34 requests, 12 paths, 21 of 23 approved at the first attempt |
| 11 | Process Insights: table view, a path in the map, a row opens the request | Passed |
| 12 | Negotiate Price on a phone screen | Passed: all parts are readable, only the legend of the chart has to be scrolled |
| 13 | Work tabs, Order Tracker, Discount Control, Order KPIs and dashboard after the update | Passed: same figures as before |

</details>

<details>
<summary>Why 16 of the 90 manual cases were not run</summary>

- The demo orders have no delivery, invoice or payment (3 cases).
- The demo data have no product with stock in two plants of one company (2 cases).
- The test classes could not be started on the SAP system with the tool in use (2 cases).
- A second user with restricted access was not available (1 case).
- One case each: scheduled job, arrival of a mail in the mailbox (seen later, on 26 December), waiting through every reminder level, forced errors for four exception types, copilot while a request is being edited, comparison of two key figures with a standard SAP app (6 cases).
- Two cases were covered later: Reject on 20 December, the deployed apps on 26 December.

</details>

## Known issues and limits

There is no open issue from the live tests. Fixed on 29 December 2026:

- Optimize Order did not open.
- The month labels of the revenue chart could be one month early.
- One input check of the mail link was not strict enough.
- The Order Tracker did not read the status of the Sales Order, so it could show a blocked or incomplete order as ready for delivery.

Limits of the proof of concept:

- One approval level. Several levels need more users and roles than are available on this tenant. For the same reason access with a restricted user is not tested.
- Reminders are sent when a user starts the check. The class for a periodic job exists, but no job is scheduled.
- Unit test classes exist, but they have not been run on the SAP system.
- Freight rates are assumptions, and distances are straight lines.
- A credit factor without data shows 0.00 points in the risk section, although it is left out of the total.
- Stock Allocation uses the physical stock. Deliveries in process and planned receipts are not included, so an expected receipt is entered by hand.
- Negotiate Price and the Margin Stress Test need the cost of the products. The share of the cost in a foreign currency is an assumption of the user.
- The demo data contain test orders far below cost and old orders with wrong prices, so some figures are not realistic.

## Tools

| Tool | Used for |
|---|---|
| Eclipse with ABAP Development Tools (ADT) | ABAP classes, CDS views, RAP business object, access control and services |
| Visual Studio Code with SAP Fiori tools and UI5 tooling | Both Fiori apps: development, local preview, build and deployment |
| Node.js with Puppeteer | Recalculation of the figures, browser tests on the live system, marked screenshots |
| Microsoft Excel | Test case workbook |
| Git and GitHub | Version control and this documentation |
| Google Gemini API | Topic detection and wording for the copilot |
| Mailjet API | Sending of the mails |
| Leaflet and OpenStreetMap | Maps and geocoding |
| Claude Code | AI assistant for development, tests and documentation |

