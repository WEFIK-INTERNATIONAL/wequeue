# WeQueue — decision record

---

## ADR-0001 — The barbershop queue and the clinic missed-call tool are one product
**Status:** accepted.

Both are a walk-in business with one scarce resource, a line invisible to the person in it,
and revenue lost when someone gives up. The domain model is identical; only the notification
copy differs.

**Consequence:** one codebase serves clinics and salons. Resist forking them.

---

## ADR-0002 — Queue position is derived, never stored
**Status:** accepted.

A `position` column drifts the first time two staff members act concurrently, and a wrong
position shown to a waiting customer is the product's core failure. Order is explicit and
reorderable; position is computed from order and status.

---

## ADR-0003 — The honest-estimate rule
**Status:** accepted. **The decision the product lives or dies by.**

- Estimates from the venue's own measured service times only.
- Position-only until a resource has 20+ completed services.
- Ranges, never points.
- Estimate error tracked; times auto-disabled for a venue above 50% 80th-percentile error.

An estimate wrong twice destroys credibility permanently. A true "you are 4th" beats a
plausible "about 25 minutes" that turns out to be 70.

**Consequence:** the first install shows no times for its first day or two. This is correct.
Do not add a bypass.

---

## ADR-0004 — Everything except missed-call recovery works without telephony
**Status:** accepted.

Missed-call detection is provider-specific, is the least portable part of the system, and the
provider is not yet chosen. It sits behind an interface with one implementation per provider,
and the queue — the actual product — does not depend on it.

**Consequence:** build the queue first and ship it standalone. If no provider works at a price
that fits the pricing, cut S4 from v1 and say so plainly rather than quietly shipping something
unreliable.

---

## ADR-0005 — No reason-for-visit field in v1
**Status:** accepted, deliberately revisitable.

It is the obvious next feature and it converts a light queue product into one holding health
data, with the consent, retention and regulatory weight that follows.

**Consequence:** not an oversight. Changing this is a deliberate decision that rewrites the
privacy section of the PRD first.

---

## ADR-0006 — The desk works offline
**Status:** accepted.

Shop wifi fails. The staff view holds state and queues transitions locally, reconciling on
reconnection. A queue that stops when the internet hiccups sends the venue back to paper and
they never come back.

---

## ADR-0007 — The paper fallback is a feature
**Status:** accepted.

A customer who will not use a phone gets a printed number and still appears in the staff view.
They are a minority and they still deserve to be served in order.
