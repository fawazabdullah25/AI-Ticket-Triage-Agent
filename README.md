# AI Ticket Triage Agent

A small self-hosted automation that simulates how a support-ticket triage system might work inside an internal AI-agents platform: a ticket comes in, an LLM classifies it, and — depending on the category — an internal service is queried before the result is logged for review.

Built as a hands-on project to practice no-code/low-code agent orchestration, webhook-driven automation, structured LLM output, and internal API integration.

## Architecture

```
Webhook (ticket intake)
   -> Gemini API (classify: Ticket Type + Ticket Priority, schema-constrained JSON)
   -> IF: Ticket Type in {Refund request, Cancellation request}?
        -> yes: FastAPI mock order-service (order status + days since purchase)
        -> no: skip
   -> Set: needs_human_review = true if Priority in {Critical, High}
   -> Google Sheets (log every ticket, regardless of branch taken)
```

- **n8n** (self-hosted on my VPS) orchestrates the flow.
- **Gemini API** (`generateContent`, stable endpoint) classifies each ticket into one of 5 types and one of 4 priority levels, using a JSON schema with `enum` constraints so the model can only return valid values.
- **FastAPI** mock service (Dockerized, deployed via Dokploy behind Traefik) stands in for an internal "check order" system. It's only called for categories where checking the order is actually part of resolving the ticket — priority alone does not trigger it, since priority doesn't change whether order data is needed.
- **Google Sheets** logs every ticket that passes through, including ones where the FastAPI branch was skipped, so the log stays structurally consistent.

Dataset: [Customer Support Ticket Dataset](https://www.kaggle.com/datasets/suraj520/customer-support-ticket-dataset) (Kaggle). Only `Ticket Subject` and `Ticket Description` are ever sent to Gemini — the real `Ticket Type` and `Ticket Priority` labels are withheld from the model and used only afterward, for scoring.

## Evaluation

15 tickets, sampled across all 5 ticket types, run end-to-end through the live workflow. Predicted values (from Sheets) were compared by hand against each ticket's true label from the source CSV.

| Metric | Result | Baseline (random guess) |
|---|---|---|
| Ticket Type accuracy | 3/15 (20%) | ~20% (5 classes) |
| Ticket Priority accuracy | 6/15 (40%) | ~25% (4 classes) |

**Finding:** Ticket Type predictions collapsed almost entirely onto "Technical issue," regardless of true label — accuracy came out statistically indistinguishable from random guessing. Manually reviewing the source data explains why: descriptions across categories are heavily templated (e.g. most start with variants of *"I'm having an issue with the {product}..."*), so refund, cancellation, and technical-issue tickets often use nearly identical language. This is a limitation of the dataset's text, not a fixable prompt-engineering problem — no amount of prompt tuning gives a classifier signal that isn't present in the input.

Priority classification fared meaningfully better than its random baseline, suggesting some real urgency/severity signal survives in the description text even where category-specific signal doesn't.

**What I'd do differently in a production setting:** rely on structured intake fields (e.g. a dropdown for issue type) rather than free-text classification alone, and/or enrich the model's input with account/order context instead of description text in isolation.

**Process note:** this evaluation was done by manually reading 15 rows in the Sheets log against the source CSV, since Ticket ID wasn't included in the original logging setup. A rerun with Ticket ID logged (already fixed going forward) would allow this comparison to be scripted and scaled past 15 tickets.

## Notable edge cases handled

- FastAPI mock returns a proper `404` (not a silent `200`) for a ticket ID that doesn't exist, so failures are distinguishable from real data.
- The escalation flag (`needs_human_review`) is computed independently of whether the FastAPI branch ran, so a ticket that doesn't need an order lookup can still be flagged as urgent.
- Google Sheets logging handles both branches (FastAPI called / skipped) without breaking the log's column structure.
