# Ledgerline

> **Doing the Opex Labs challenge? Start here.**
> 1. Click **Use this template → Create a new repository**, in your own account, set to **Private**. Don't fork (forks are public).
> 2. In your copy: **Settings → Collaborators** → add `opex-reviewer`.
> 3. Then read [CHALLENGE.md](CHALLENGE.md). Never open issues or PRs on this repo; it's public.
>
> **Time:** the challenge should take about **2 to 3 hours**, but there is **no deadline**. Final-round interviews are held on a rolling basis.

Ledgerline keeps customer wallet balances for a consumer app. A customer tops up
their wallet by paying through **PayRail** (our payment provider). PayRail tells us the
outcome through signed webhooks; we update the top-up and the wallet, then notify the
mobile app so it can push "Your $20 top-up arrived" to the customer.

It's a small service that's been in production for a few months. It has grown quickly
and has few tests.

## Setup (one command, no Docker)

```bash
make setup     # creates .venv and installs deps (Python 3.11+)
make run       # http://127.0.0.1:8000  (docs at /docs)
make test
```

State lives in a local SQLite file (`ledgerline.db`, override with `LEDGERLINE_DB`).
Delete it to reset.

Try it end to end:

```bash
curl -s -XPOST localhost:8000/topups -H 'content-type: application/json' \
  -d '{"customer_id":"cus_1","amount_cents":2000}'
python scripts/send_webhook.py payment.succeeded <topup_id>
curl -s localhost:8000/wallets/cus_1
```

## Layout

| File | What it does |
| --- | --- |
| `app/main.py` | HTTP routes, `create_app()` factory |
| `app/webhooks.py` | PayRail signature check and event handling |
| `app/topups.py` | Top-up state machine |
| `app/wallet.py` | Wallet balances |
| `app/notifier.py` | Notifications to the mobile app |
| `app/db.py` | SQLite schema and connections |
| `app/config.py` | Settings |
| `PAYRAIL_WEBHOOKS.md` | Excerpt of the provider's webhook docs |

## Public contract (do not break)

Other teams and PayRail depend on these. Internals are yours to change.

| | |
| --- | --- |
| `POST /topups` | body `{customer_id, amount_cents, currency="USD"}` → `201` top-up object |
| `GET /topups/{id}` | top-up object incl. `status`, `amount_cents`, `refunded_cents` → `404` if unknown |
| `GET /wallets/{customer_id}` | `{customer_id, balance_cents}` (integer cents) |
| `POST /webhooks/payrail` | PayRail events, see `PAYRAIL_WEBHOOKS.md`; `401` on bad signature |
| `create_app(db_path=..., notifier=...)` | keyword args must keep working (used by integration tests) |
| `Notifier.send(event: str, payload: dict)` | raises on failure |
| Notification event names | `topup.paid`, `topup.failed`, `topup.refunded` |
| Env vars | `LEDGERLINE_DB`, `PAYRAIL_WEBHOOK_SECRET`, `LEDGERLINE_NOTIFY_URL` |

Top-up statuses: `pending → paid | failed`, `paid → partially_refunded | refunded`.
