# WeQueue — Roadmap

## Before code

- [ ] Pick a telephony provider and confirm missed-call webhooks work at a price that fits
      ₹2,000/month pricing. If none does, cut missed-call recovery from v1 and say so.
- [ ] One pilot venue of each type: one clinic, one salon. They differ more than they look.
- [ ] Measure each pilot's current baseline: walk-ins per day, average wait, abandonment.
      Without a before, there is no after.

## Milestone 1 — A queue that works in one shop

- [ ] Venue, resource, ticket model. Transitions serialised per resource.
- [ ] Staff view: add, call, start, complete, no-show. Works on a cheap tablet.
- [ ] Customer view: join by QR, live position, updates in realtime.
- [ ] Position-only display. No time estimates yet.
- [ ] Paper fallback for customers without a phone.

**Exit:** one salon runs a full day on it without the paper book.

## Milestone 2 — Telling people when

- [ ] Service duration recorded on every completion.
- [ ] Rolling median estimator with minimum sample size.
- [ ] Range estimates, shown only once a resource has enough history.
- [ ] Estimate error tracked; auto-disable times for venues above the error threshold.
- [ ] "You're next" notification, once per ticket.
- [ ] Delay broadcast when a resource slips.

**Exit:** 80th-percentile estimate error under 50% at the pilot venue for two weeks.

## Milestone 3 — Not losing the caller

- [ ] Missed-call detection via the chosen provider.
- [ ] Auto-reply within 60 seconds with position and booking link.
- [ ] Booking from the reply.
- [ ] No-show grace period and automatic release.

**Exit:** a measurable share of missed calls convert into a booking at the pilot clinic.

## Milestone 4 — Many venues

- [ ] Self-serve onboarding: a shop sets itself up without WEFIK present.
- [ ] Venue settings: services, staff, hours, travel-in buffer, languages.
- [ ] Owner dashboard: volume, wait times, abandonment, estimate accuracy.
- [ ] Billing and per-venue messaging cost reporting.

## Not scheduled

Full practice management, prescriptions, medical records, inventory, staff payroll,
multi-location chains, reason-for-visit capture. The last one in particular is a deliberate
"not yet" rather than an oversight — see the spec.
