# Auto Transport Brokerage Automation

An automation workflow for an auto transport brokerage, covering the full order lifecycle from lead intake to delivery and payment. The workflow uses Google Sheets as the operational record and Gmail for customer and carrier communication.

> No secrets are stored in this repository. Keep API keys, passwords, tokens, and payment credentials in a secure secret manager or environment variables, never in source files or spreadsheets shared publicly.

## Workflow Overview

1. **Lead intake** - Capture the customer lead with contact details, vehicle information, pickup and delivery locations, preferred dates, and transport type (open or enclosed). Validate required fields before creating an order.
2. **Duplicate block** - Before creating a new order, check for an existing active lead or order matching the same customer, vehicle, route, and pickup window. Block or flag duplicates for manual review instead of creating a second order.
3. **Quote and booking** - Record the quoted price, deposit terms, and estimated pickup window. Send the booking confirmation to the customer by Gmail and log it in Google Sheets.
4. **Carrier assignment** - Match the order to an available carrier, record the carrier name, contact details, agreed carrier pay, and equipment type, and verify carrier documents before dispatch.
5. **Dispatch approval** - Require explicit dispatch approval before the carrier is dispatched. The approval step records who approved, when, the final price, and the pickup details sent to the carrier and customer.
6. **Tracking** - Track order status through pickup, in transit, and delivery. Update Google Sheets at each milestone and send Gmail status updates to the customer at pickup, during transit when needed, and at delivery.
7. **Date change** - When a customer requests a pickup or delivery date change, update the order, re-check carrier availability, obtain approval if price or carrier changes, and notify both customer and carrier by Gmail.
8. **Cancellation and refund** - On cancellation, record the reason, stop dispatch or notify the carrier, calculate any refund due under the cancellation terms, process the refund, and send a cancellation/refund confirmation by Gmail.
9. **Payment** - Record deposit and balance payments, payment method, amount, and date. Reconcile the customer payment against carrier pay and brokerage margin before marking the order closed.
10. **Close-out** - Confirm delivery, collect delivery confirmation, close the order in Google Sheets, and archive the Gmail thread references for audit.

## Tools

- **Google Sheets** - Lead, order, carrier, dispatch, tracking, date-change, cancellation/refund, and payment records.
- **Gmail** - Booking confirmations, dispatch notices, tracking updates, date-change notices, cancellation/refund confirmations, and payment receipts.

## Order Statuses

`New Lead` -> `Quoted` -> `Booked` -> `Carrier Assigned` -> `Dispatch Approved` -> `Picked Up` -> `In Transit` -> `Delivered` -> `Paid / Closed`

Side statuses: `Duplicate - Review`, `Date Change Requested`, `Cancelled`, `Refund Pending`, `Refunded`.

## Controls

- Duplicate orders are blocked or flagged before booking.
- No dispatch without recorded dispatch approval.
- Date changes, cancellations, and refunds require an updated record and customer/carrier notification.
- Payment is reconciled before an order is closed.
- No secrets, credentials, or payment card details are stored in this repository.

## Tests

Tests passed for the workflow scenarios covering lead intake, carrier assignment, dispatch approval, tracking updates, date change, cancellation and refund, payment recording, and duplicate blocking with Google Sheets and Gmail.
