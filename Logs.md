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
## Part B — File Logs (`var/log`)

Log files:
* `var/log/qliroone.log`
General Qliro One activity log. Contains informational messages, debug details, and normal process flow records such as API requests/responses, status updates, and configuration checks.
* `var/log/qliroone_error.log`
Error-level log. Records issues, failed API calls, exceptions, and any abnormal conditions encountered by the module.
> [!NOTE]  
> Both logs are plain text and append-only. They follow Magento’s logging level conventions and can be rotated by OS-level tools (e.g., logrotate).

### Download logs
Both log files can be downloaded here:
Stores → Configuration → Sales → Payment Methods → Qliro One Checkout → Debugging → Download Logs

### Viewing logs
Tail logs live (during testing):
```console
# Live activity log
tail -f var/log/qliroone.log

# Live error log
tail -f var/log/qliroone_error.log

# All together
tail -f var/log/qliroone_error.log var/log/qliroone.log
```

View last N lines:
```console
tail -n 200 var/log/qliroone.log
tail -n 200 var/log/qliroone_error.log
```

### Searching logs

Find a Qliro reference or order ID:
```console
grep -i "Q-REF-12345" var/log/qliroone.log
grep -i "Q-REF-12345" var/log/qliroone_error.log
```

Search across rotated and compressed logs:
```console
zgrep -i "Q-REF-12345" var/log/qliroone.log* 2>/dev/null
zgrep -i "Q-REF-12345" var/log/qliroone_error.log* 2>/dev/null
```
### When to use each log
* `qliroone.log` — Use for general debugging, verifying Qliro One flows, and tracing events across a transaction. Helpful when confirming the order of operations or seeing raw API payloads.
* `qliroone_error.log` — Use when investigating failures (payment not captured, status mismatch, communication issues). Focused on entries that require attention.

## Tips
* In Developer mode, both logs may contain more verbose detail. In Production mode, verbosity depends on the configured log level.
* To correlate file logs with database logs (qliroone_log table), match on Qliro reference ID and timestamp.
* Regularly review and rotate these files to prevent them from growing excessively.

> [!IMPORTANT]  
> Don't forget about magneto logs (system, exception). If you see the error in qliro - it doesn't mean that the error is in qliro module. Very often, some 3-rd party module can affect the flow. Investigate other magento logs within the same timeline to get extra information. 