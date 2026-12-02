# Retail Express AI Invoice Processor

A Windows application that turns supplier invoices into structured drafts for operator review. It handles scanned invoices and multipage PDFs and prepares reviewed entries for import into RetailXpress.

![Invoice review workflow showing the actual header and line-item editors with a fictional invoice](screenshots/invoice-review-workflow.png)

The editor screens were rendered offscreen from the application with fictional data. The workflow labels show where they fit in the review process.

## The workflow

1. **Capture.** Load the invoice pages and keep them associated with the source document.
2. **Extract.** Use OpenAI to draft the invoice header and line items, including quantities, prices, and tax.
3. **Review.** Check invoice details and totals, inspect validation issues, and correct items before applying the reviewed invoice.
4. **Import.** Send the approved invoice to SQL Server through the RetailXpress import workflow.

## What I worked on

I worked on a workflow that connects document extraction to a reviewable purchase invoice. Operators can inspect individual fields, correct line items, and resolve validation issues before the import changes purchasing records.

The desktop app uses C# and WinForms, with OpenAI for extraction, SQLite for local records, and SQL Server for purchasing data.

This repository contains the public case study. The application source is maintained privately.
