# 2026-12-01: a timed-out call still has a claim on the budget

A small research team gives two workers a shared $10 daily limit for data purchases. The first worker starts a $7 request and loses the response. The second sees $0 in settled charges and starts a $6 request. If both charges arrive, the team has spent $13. The provider may be slow. The arithmetic is fast.

This follows the [preview and spend check](2026-11-30-preview-is-a-control-boundary.md) and the [usage reconciliation note](2026-11-26-usage-events-need-reconciliation.md/2026-11-26-usage-events-need-reconciliation.md). The extra control is an atomic reservation before dispatch. An unresolved reservation counts against the same cap as settled spend.

## What the operator should see

| Event | Pending | Settled | Available under the $10 cap |
| --- | ---: | ---: | ---: |
| Worker A reserves its $7 maximum | $7 | $0 | $3 |
| Worker A times out and worker B requests $6 | $7 | $0 | $3. Worker B waits |
| The final receipt confirms a $4 charge | $0 | $4 | $6. Worker B can reserve now |

Use one stable ID per business action and keep the original payload and maximum charge with it. When the provider documents idempotency for that endpoint, reuse the same provider key within its supported window. An unresolved request without that support needs reconciliation or an operator review. For example, Stripe documents different retry semantics for its v1 and v2 APIs. Verify your own provider's contract, including when a receipt is final. [Stripe API documentation](https://docs.stripe.com/api/idempotent_requests)

A late receipt or a definitive zero-charge outcome releases the unused reservation. A timer only changes how urgently someone should look at the record.

## Reproduce the reservation race

Run this block with Python 3 and its standard library. It creates a temporary SQLite database, uses two separate connections to model competing workers, and makes zero provider calls. Amounts are integer cents.

```python
import sqlite3
from concurrent.futures import ThreadPoolExecutor
from pathlib import Path
from tempfile import TemporaryDirectory
from threading import Barrier

CAP = 1000

def reserve(db, request_id, maximum):
    if maximum <= 0:
        raise ValueError("reservation must be positive")

    with sqlite3.connect(db) as con:
        con.execute("BEGIN IMMEDIATE")
        existing = con.execute(
            "SELECT maximum FROM spend WHERE request_id = ?", (request_id,)
        ).fetchone()
        if existing is not None:
            return "existing" if existing[0] == maximum else "conflict"

        used = con.execute(
            "SELECT COALESCE(SUM(COALESCE(actual, maximum)), 0) FROM spend"
        ).fetchone()[0]
        if used + maximum > CAP:
            return "wait"

        con.execute(
            "INSERT INTO spend (request_id, maximum) VALUES (?, ?)",
            (request_id, maximum),
        )
        return "reserved"

def record_final_receipt(db, request_id, actual):
    with sqlite3.connect(db) as con:
        con.execute("BEGIN IMMEDIATE")
        row = con.execute(
            "SELECT maximum, actual FROM spend WHERE request_id = ?", (request_id,)
        ).fetchone()
        if row is None or not 0 <= actual <= row[0]:
            raise ValueError("receipt needs operator review")
        if row[1] is not None and row[1] != actual:
            raise ValueError("conflicting final receipts")
        con.execute(
            "UPDATE spend SET actual = ? WHERE request_id = ?",
            (actual, request_id),
        )

with TemporaryDirectory() as directory:
    db = Path(directory) / "budget.sqlite"
    with sqlite3.connect(db) as con:
        con.execute(
            "CREATE TABLE spend (request_id TEXT PRIMARY KEY, "
            "maximum INTEGER NOT NULL, actual INTEGER)"
        )

    gate = Barrier(2)

    def worker(item):
        gate.wait()
        return reserve(db, *item)

    requests = [("a", 700), ("b", 600)]
    with ThreadPoolExecutor(max_workers=2) as pool:
        outcomes = list(pool.map(worker, requests))

    assert sorted(outcomes) == ["reserved", "wait"]
    winner = outcomes.index("reserved")
    pending, other = requests[winner], requests[1 - winner]

    assert reserve(db, *pending) == "existing"
    assert reserve(db, pending[0], pending[1] + 1) == "conflict"
    assert reserve(db, *other) == "wait"  # No final receipt at timeout.
    record_final_receipt(db, pending[0], 400)
    record_final_receipt(db, pending[0], 400)  # Duplicate final receipt.
    assert reserve(db, *other) == (
        "reserved" if other[1] <= CAP - 400 else "wait"
    )
    print("Concurrent allocation, retry, timeout and receipt checks passed.")
```

The checks above ran locally. This fixture covers one budget and a quoted maximum that the provider is assumed to honor. It leaves dispatch, receipt authentication, payload fingerprints and multi-day reconciliation to the application. An over-limit receipt in a real system still needs to be recorded as an actual charge and escalated. Rejecting it from the automatic path only protects the fixture's accounting assumptions.

The next test I would run is a crash after reservation and before dispatch. The recovery worker would need proof about the original attempt before it sends again or frees the budget. [AWS Builders' Library on safe retries](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)

Research, writing and the synthetic fixture were prepared with Codex assistance.
