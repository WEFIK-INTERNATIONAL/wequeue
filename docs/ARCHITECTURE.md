# WeQueue — Architecture

Draft.

## Shape

```
 Customer phone            Front desk / staff
  (web, no app)             (web, tablet)
       │                          │
       └────────────┬─────────────┘
                    ▼
         ┌─────────────────────┐
         │   WeQueue API +     │
         │   realtime channel  │
         └──────────┬──────────┘
                    │
      ┌─────────────┼──────────────┬───────────────┐
      ▼             ▼              ▼               ▼
 ┌─────────┐  ┌──────────┐  ┌────────────┐  ┌────────────┐
 │Postgres │  │  queue   │  │ messaging  │  │  telephony │
 │         │  │ (delayed │  │ (WhatsApp/ │  │  (missed-  │
 │         │  │  jobs)   │  │    SMS)    │  │ call hook) │
 └─────────┘  └──────────┘  └────────────┘  └────────────┘
```

## Stack

| Layer | Choice | Why |
|---|---|---|
| Customer view | Installable web app, no store presence | The entire premise is "no app download". |
| Staff view | Same app, staff role | One codebase. Works on the shop's old tablet. |
| Realtime | Server-sent events or websockets | Position must move the instant service starts. Polling is visibly wrong here. |
| Database | Postgres (Supabase) | Same as the rest of the WEFIK stack. |
| Delayed jobs | Durable queue | No-show grace, nudges, delay broadcasts. |
| Hosting | Cloudflare Workers + Pages | Matches `wekids`. |
| Tests | Playwright e2e | Matches `wekids`. |

## The parts that need care

### 1. Queue position is a derived value, never a stored one
Storing `position` on a ticket guarantees it will drift the first time two staff members act
at once. Position is computed from ticket order and status. The order is explicit and
reorderable; the position is not a column.

### 2. Concurrent staff actions
Two people at the desk will call the next customer simultaneously. Transitions are
serialised per resource. Calling an already-called ticket is a no-op, not an error dialog.

### 3. Estimates are a measurement problem, not an algorithm problem
Service duration is recorded on every `IN_SERVICE → DONE` transition. The estimator is a
rolling median per (resource, service type) with an explicit minimum sample size before it
is allowed to produce a number at all. Start simple and measure the error; a better model is
worthless until the measurement exists.

### 4. Offline at the desk
Shop wifi fails. The staff view holds its state and queues transitions locally, reconciling
when the connection returns. A queue that stops working when the internet hiccups sends
everyone back to paper permanently.

### 5. Telephony is the risky dependency
Missed-call detection is provider-specific and the least portable part of the system. It
sits behind an interface with one implementation per provider, and the product is designed
so that **everything except missed-call recovery works without it.**

## Repository layout (planned)

```
app/          Web app — customer view and staff view
api/          API, realtime, webhook handlers
packages/
  queue/      Domain model, transitions, estimator
  messaging/  WhatsApp and SMS adapters
  telephony/  Missed-call provider adapters
  db/         Schema, migrations, RLS
tests/
docs/
brand/
```

## Open questions

1. Telephony provider for missed-call webhooks in India. **Blocking for that feature.**
2. Do salons need appointment booking in v1, or is walk-in-only enough to start? Clinics
   likely need both; salons may not.
3. Multi-location: out of scope for v1, but does the schema carry a location id from the
   first migration? (Recommendation: yes. Same reasoning as multi-tenancy.)
