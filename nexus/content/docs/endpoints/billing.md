+++
title = "Billing"
weight = 3
description = "Manage billing information, subscriptions, and invoices"
+++

## Overview

The Billing API provides operations for managing subscriptions, viewing past invoices, and updating payment methods. Access to these endpoints requires the \`billing:admin\` scope and is restricted to organization owners or billing administrators.

## Base URL

\`\`\`
https://api.nexus.io/api/v2/billing
\`\`\`

## Endpoint Reference

| Method | Path | Description | Required Scope |
|--------|------|-------------|----------------|
| GET | /invoices | List past invoices | billing:admin |
| GET | /subscription | Get current subscription details | billing:admin |
| PUT | /subscription | Update subscription plan | billing:admin |
| POST | /payment-methods | Add new payment method | billing:admin |

## Status

- <span class="text-emerald-400 font-semibold">OPERATIONAL</span> -- All billing endpoints are fully functional
- Payment processing latency: < 500ms

---

## GET /invoices

Retrieve a paginated list of past invoices for the current organization.

### Request

\`\`\`bash
curl -X GET "https://api.nexus.io/api/v2/billing/invoices?limit=10" \
  -H "Authorization: Bearer eyJhbGciOiJSUzI1NiI..."
\`\`\`

### Response -- 200 OK

\`\`\`json
{
  "data": [
    {
      "id": "inv_8x9y0z1a",
      "amount": 250.00,
      "currency": "USD",
      "status": "paid",
      "periodStart": "2026-03-01T00:00:00Z",
      "periodEnd": "2026-03-31T23:59:59Z",
      "paidAt": "2026-04-01T08:15:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 24,
    "pages": 3
  }
}
\`\`\`

## Error Codes

| Code | Status | Description |
|------|--------|-------------|
| payment_declined | 402 | The provided payment method was declined |
| invalid_plan | 400 | The requested subscription plan does not exist |
| forbidden | 403 | Insufficient permissions for billing operations |
