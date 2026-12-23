# Ledgerline challenge: fix, harden, extend

Thanks for taking this on. This is a **90-minute, take-home, async** exercise on a small
existing service. No one is watching you code. We care about how you work with an
existing codebase and with AI agents, not about how many features you can produce.

**Use any AI tools you like** (Claude Code, Codex, Cursor, Copilot, anything). We expect
you to use them.

---

## Timeline

| | |
| --- | --- |
| Start | When you've made your private copy (see **Get your copy** below). Your clock starts at your first commit. |
| Build | **90 minutes**, aim to stop there. Going 10–15 min over to finish a thought is fine; say so in `DECISIONS.md`. |
| Write-up | Up to **15 minutes** more for `DECISIONS.md`, not counted in the 90. |
| Submit | Open a pull request from your branch into `main` of your own private copy. |

## Get your copy

1. On this repo's GitHub page, click **Use this template → Create a new repository**.
2. Create it in your own account and set it to **Private**. Don't fork: forks of a public
   repo are public.
3. In your copy, go to **Settings → Collaborators** and add **`opex-reviewer`**, so we
   can review it.
4. Clone your copy and work on a branch.

Never open issues or pull requests on this template repo: anything posted there is public.
All your work goes in your private copy.

## Setup

```bash
make setup && make test
```

Python 3.11+, SQLite, no Docker. If setup takes you more than 5 minutes, stop and email
us. That's our bug, not yours, and we'll pause your clock.

Read `README.md` (including the **public contract**), `PAYRAIL_WEBHOOKS.md` and
`TICKET-142.md`.

---

## Your three objectives (in this order)

### 1. Fix TICKET-142

A customer was credited twice for one payment. Find the root cause and fix it so it can't
come back. Read the PayRail docs carefully: the ticket shows one symptom, and the docs
describe how it can happen in more than one way.

While you're in there, you may find other problems. **Fix what you judge most important
in the time you have, and list the rest in `DECISIONS.md`.** Finding and clearly
documenting a problem you didn't have time to fix earns real credit.

### 2. Add reliable notifications with retries and a dead-letter queue

Today a notifier outage breaks webhook processing. Change that:

- `POST /webhooks/payrail` must return `2xx` once the event is safely recorded and
  applied, **even if the notifier is down**. The webhook request itself must **not** call
  the notifier.
- Notifications are delivered by a worker. Expose it as
  `POST /admin/outbox/run?now=<unix seconds>`, which processes all notifications due at
  `now` (default: current time) and returns `200`. `now` lets tests control time.
- When a delivery fails, retry with exponential backoff:
  `delay = min(BACKOFF_BASE_SECONDS * 2 ** (attempt - 1), BACKOFF_CAP_SECONDS)`, where
  `attempt` is the number of failed attempts so far. Put these constants in
  `app/config.py` with exactly these names and values:
  ```python
  MAX_NOTIFY_ATTEMPTS = 6
  BACKOFF_BASE_SECONDS = 10
  BACKOFF_CAP_SECONDS = 120
  ```
  No jitter for this exercise (mention in `DECISIONS.md` if you'd add it).
- After `MAX_NOTIFY_ATTEMPTS` failed attempts, the notification becomes a dead letter and
  is never retried automatically.
- `GET /admin/dead-letters` returns a JSON list. Each item has at least `id`,
  `event_type`, `payload`, `attempts` and `last_error`.
- `POST /admin/dead-letters/{id}/replay` puts it back in the queue, due now, with its
  attempt count reset. Return `404` for an unknown id.
- A notification that was delivered successfully must never be sent again.
- Admin endpoints need no auth for this exercise.

Don't break anything in the public contract in `README.md`.

### 3. Leave guardrails behind

Assume the next person to touch this repo is another AI agent with no context. Leave
the repo so it **can't quietly reintroduce the bug or break the contract**:

- A real CI pipeline in `.github/workflows/ci.yml` (the current one does nothing). It
  should fail loudly on anything that matters. It doesn't need to run green on GitHub
  during the exercise, but `make` targets that do the same locally must pass.
- A test suite that would catch regressions in the behaviour you fixed and built.
- A `CLAUDE.md` or `AGENTS.md` (or your tool's equivalent) with the project's invariants,
  for the next agent.

---

## Rules

- **Commit early and often, and don't squash.** We read your history: small commits with
  clear messages are part of what we look at.
- **Commit your agent config**: `CLAUDE.md`, `AGENTS.md`, `.cursor/rules`, hooks, custom
  commands, anything you created or used.
- Don't add infrastructure the task doesn't need (no Redis, Postgres, Celery or Docker).
  You may add Python libraries if you can justify them.
- Your work must be your own (plus your AI tools). Don't share the exercise, and keep
  your copy private, during and after.

## How we review (so there are no surprises)

1. We run your tests and CI targets.
2. We run **our own hidden integration tests** against the public contract and the spec
   above.
3. **We inject a few small, realistic regressions into your code and run your test
   suite.** If your tests stay green, your guardrails missed them.
4. We read your git history, your agent config, and `DECISIONS.md`.
5. If you move on, the final round is a call where you walk us through your PR and
   `DECISIONS.md`.

We don't expect everything done in 90 minutes. A focused, well-tested fix with honest
notes beats a large untested change.

## Submit

1. Push your branch and open a PR into `main` of your private copy. Check that
   `opex-reviewer` has been added as a collaborator.
2. Make sure `DECISIONS.md` is filled in.
3. Optional: a Loom walkthrough of 5 minutes or less, linked in the PR description.
4. Send us the PR link on your challenge page. The link to that page is in our email.

Questions during the exercise: email us. If something is ambiguous, make a reasonable
call, write it down in `DECISIONS.md`, and keep going. That's part of the job.
