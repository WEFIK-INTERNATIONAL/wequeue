# WeQueue — task backlog

---

## T0 — Before code

- [ ] **Telephony provider for missed-call webhooks in India.** Confirm it works and costs
      something that survives ₹2,000/month pricing. If none does, cut S4 from v1 and record
      that here. **Does not block T1.**
- [ ] One pilot clinic and one pilot salon. They differ more than they look.
- [ ] **Measure each pilot's baseline before installing anything:** walk-ins per day, average
      wait, abandonment. Without a before there is no after, and this cannot be captured
      retrospectively.

---

## T1 — A queue that works in one shop
**Depends on:** a pilot venue. **Size:** large. **Decisions:** ADR-0002, 0006, 0007.
**Skills:** `superpowers:test-driven-development`.

- [ ] Venue, resource, ticket model. Location id on every row from the first migration.
- [ ] Transitions serialised per resource; concurrent advance is a no-op, not an error.
- [ ] Staff view: add, call, start, complete, no-show. Works on a cheap tablet.
- [ ] Customer view: join by QR, live position, updates without polling.
- [ ] **Position only. No time estimates in this milestone.**
- [ ] Paper fallback: printed number, still visible in the staff view.
- [ ] Offline at the desk: state held locally, transitions queued, reconciled on reconnect.

**Acceptance:** one salon runs a full day on it without the paper book.

**Test the races:** two staff calling next simultaneously, a ticket cancelled while being
called, the desk going offline mid-transition and coming back.

---

## T2 — Telling people when
**Depends on:** T1 and at least a week of recorded service data.
**Size:** medium. **Decisions:** ADR-0003.

- [ ] Service duration recorded on every completion.
- [ ] Rolling median per (resource, service type) with a 20-service minimum.
- [ ] Range estimates, shown only once the minimum is met.
- [ ] Estimate error tracked; auto-disable above the venue error threshold.
- [ ] "You're next", once per ticket, on the measured travel-in buffer.
- [ ] Delay broadcast, once per delay event.

**Acceptance:** 80th-percentile estimate error under 50% at the pilot venue for two weeks.

**Do not** ship a time display that bypasses the sample-size gate.

---

## T3 — Not losing the caller
**Depends on:** T0's provider answer, T1. **Size:** medium. **Decisions:** ADR-0004.
**Implements:** S4.

- [ ] Missed-call detection behind a provider interface.
- [ ] Auto-reply within 60 seconds: position, next slot, booking link.
- [ ] Booking from the reply.
- [ ] No-show grace period, quiet nudge, automatic release.

**Acceptance:** a measurable share of missed calls convert into a booking at the pilot clinic.

---

## T4 — Many venues
**Depends on:** T2. **Size:** large. **Implements:** S5.
**Skills:** `ui-consistency:finding-patterns` → `planning` → `implementing` → `verifying`.

- [ ] Self-serve onboarding: a shop sets itself up without WEFIK present.
- [ ] Venue settings: services, staff, hours, travel-in buffer, languages.
- [ ] Owner dashboard: volume, wait times, abandonment, estimate accuracy.
- [ ] Billing and per-venue messaging cost reporting.
- [ ] Retention: 90-day auto-delete, regulars list opt-in with customer disclosure.

---

## Never

Full practice management, prescriptions, medical records, inventory, payroll, multi-location
chains, reason-for-visit capture (ADR-0005).
