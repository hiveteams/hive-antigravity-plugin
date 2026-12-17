---
name: hive-revenue-services-ops
description: >-
  Build and run Hive workflows for revenue operations, customer handoffs,
  services delivery, time tracking, approvals, billing worksheets, and finance
  operations. Use when connecting pipeline, delivery, resourcing, or invoicing
  in Hive. Don't use for creative proofing rounds (use hive-approvals-proofing),
  general task/project updates (use hive-workflows), or executive dashboard
  rollups (use hive-reporting).
---

# Hive Revenue, Services & Finance Operations

Use this skill when Hive work connects pipeline handoffs, client delivery, resourcing, time tracking, approvals, billing preparation, or Hive Finance workflows.

## Revenue Operations

Use for customer handoffs, CRM-aware workflows, post-sale implementation onboarding, expansion follow-ups, and customer-risk operations.

1. **Identify the sales event**: New deal, stage change, closed-won handoff, expansion opportunity, or renewal risk signal.
2. **Identify the Hive outcome**: Onboarding project, milestone actions, owner assignments, notifications, or account summary.
3. **Separate trigger from execution**: Keep ownership, stage context, and next steps visible directly in Hive rather than buried in an external CRM connector.

## Services Delivery & Billing Prep

Use for capacity/resourcing, time tracking, approval queues, billing worksheets, retainers, and invoice preparation.

1. **Identify the delivery flow**: Time tracking/timesheets, approval rounds, project budget review, billing worksheet review, or capacity/resourcing summary.
2. **Identify Hive control points**: Projects, actions, timesheets, resource assignments, dashboards, and approval stages.
3. **Build the operating loop**: Capture work and time, surface exceptions or overdue approvals, summarize billable/delivery signals, and generate concrete follow-up actions.

## Finance Reads vs. Ledger Writes (Safety Gate)

- **Read operations** (for example checking invoices, overdue payments, `getVendorPayments`, billing worksheets, and retainers) are read-only and safe to run directly. Keep sensitive finance arguments out of logs.
- **Ledger mutations** (`destructiveHint: true` tools that post journal entries or record/void financial transactions — such as `createVendorPayment`, `postVendorPaymentRun`, `createReceipt`, `postJournal`, `postCustomerInvoice`, `sendCustomerInvoice`, `postVendorBill`, `voidCustomerInvoice`, `voidVendorBill`, or activating retainers/connections) **require explicit user confirmation** showing exact amounts, accounts, dates, and target records before execution.
- Read back modified finance records after a confirmed write to confirm the exact resulting state.

## Integration Readiness & Graceful Degradation

- Verify whether external connectors (such as Salesforce, QuickBooks, Stripe, email, or cloud storage) are actually configured in the user's Hive workspace before assuming connector-dependent steps can run automatically.
- If an external connector is unavailable, deliver the complete Hive-side workflow or summary and note the missing connector prerequisite clearly instead of abandoning the task.
