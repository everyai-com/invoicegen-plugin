---
name: invoicegen
description: Invoices for freelancers, fast with InvoiceGen's tools (create invoice, calculate totals, supported currencies, render invoice text). Use when someone asks for help with any of these.
---

# InvoiceGen

The plugin connects the `invoicegen` MCP server. Pick the tool that matches the question:

- **Create invoice** (`create_invoice`): Build a complete invoice as structured data: invoice number, issue and due dates, line items, discount, tax, total and payment terms.
- **Calculate totals** (`calculate_totals`): Compute subtotal, discount, tax and total for a list of line items (discount applied before tax, amounts rounded to 2 dp).
- **Supported currencies** (`supported_currencies`): List the currency codes InvoiceGen accepts for invoices (USD, EUR, INR, GBP, AED, SGD, AUD, CAD).
- **Render invoice text** (`render_invoice_text`): Build an invoice from the same inputs as create_invoice and return it as a plain-text document (header, line items, subtotal, discount, tax, TOTAL DUE, notes) ready to paste into an email or message.

## How to answer
- Lead with the tool's answer, then the figures that matter.
- Prices and times are estimates; say so, and never invent a figure a tool did not return.
- Nothing is booked, sent or paid on anyone's behalf; drafts are for the person to send.
