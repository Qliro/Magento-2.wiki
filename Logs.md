## Overview

Qliro One writes diagnostics to two places:
* Database log — the `qliroone_log` table (structured, easy to filter and join with orders/quotes).
* File logs — Magento’s standard `var/log/*.log` files (streaming/append-only, good for live tailing and cross‑module correlation).
Use them together: the DB log gives quick, targeted queries; the file logs provide full execution context across Magento.

## When to use which
* Start with DB (`qliroone_log`) when you know a reference ID, quote ID, or a time window. It’s the fastest way to see what the module did and when.
* Use file logs (`var/log`) to live‑tail during tests, correlate with core Magento or web server messages, or scan for unexpected errors.

## Part A — Database Log (`qliroone_log`)
What it contains (conceptually)
* A reference to the Qliro One flow (e.g., Qliro reference/quote link).
* A message and optional context (details of the event).
* Timestamps you can filter by time window.
* Process id, which you can use to track which logs were written within the same process 

### Common queries
1. Latest activity overall
```sql
SELECT *
FROM qliroone_log
ORDER BY date DESC
LIMIT 200;
```
2. By Qliro reference ID
```sql
SELECT *
FROM qliroone_log
WHERE reference = :reference_id
ORDER BY date DESC
```
3. By process ID
```sql
SELECT *
FROM qliroone_log
WHERE process_id = :process_id
ORDER BY date DESC;
```
4. By time window (incident window)
```sql
SELECT *
FROM qliroone_log
WHERE date BETWEEN '2025-08-15 09:00:00' AND '2025-08-15 10:00:00'
ORDER BY date ASC;
```
5. Quick keyword search (message/extra)
```sql
SELECT *
FROM qliroone_log
WHERE message LIKE '%capture%'
   OR extra LIKE '%capture%'
ORDER BY date DESC;
```
6. Correlate with quote/order
Use qliroone_link (the "glue" between the Magento quote and the Qliro reference) to find the right reference ID first, then pull logs:
```sql
-- Find the Qliro reference for a given quote
SELECT reference, qliro_order_status, message, updated_at
FROM qliroone_link
WHERE quote_id = :quote_id;

-- Then pull the logs for that reference
SELECT *
FROM qliroone_log
WHERE reference = :reference_id
ORDER BY date DESC;
```