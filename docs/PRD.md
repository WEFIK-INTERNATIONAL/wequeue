# WeQueue — product requirements

Version 0.1. Owner: WEFIK. Status: planning, no code.

## 1. Problem

A walk-in business fills up. People sit on a bench with no idea when their turn is, get bored,
and leave. A paper token tells them a number but not a time. And the business loses a customer
every time the phone rings out, because the caller simply calls the next place.

Two framings in the source material — a barbershop queue and a clinic missed-call tool — are
the same product: a walk-in business with one scarce resource, a line invisible to the person
in it, and revenue lost at the moment someone gives up.

## 2. Who it is for

Single-location walk-in businesses, roughly 20–200 customers a day: clinics, dental practices,
salons, barbershops, diagnostic labs, small service centres.

| User | Needs |
|---|---|
| **Customer** | To know where they are in the line and when to come, without sitting on a bench |
| **Front desk** | To run the line without fielding "how long?" every two minutes |
| **Owner** | Fewer walkouts, and to know how many there were |

## 3. Core model

A **venue** has **resources** (a doctor, a chair, a bay). Each resource has a queue of
**tickets**. A ticket moves `WAITING → CALLED → IN_SERVICE → DONE`, or exits via `NO_SHOW` or
`CANCELLED`.

That is the whole domain. Everything else is notification policy on top of it.

## 4. User stories with acceptance criteria

### S1 — Joining a queue
- [ ] QR at the counter: name and phone, nothing else.
- [ ] Front desk can add a walk-in who will not use a phone. Always available.
- [ ] Shared link for regulars.
- [ ] A customer without a phone gets a printed number and still appears in the staff view.

### S2 — The live queue
- [ ] Position updates for everyone the moment a service starts. Not polled — visibly live.
- [ ] Two staff advancing simultaneously cannot corrupt the order or double-advance.
- [ ] The desk keeps working with the internet down, and reconciles on reconnection.

### S3 — Knowing when to come
- [ ] Service duration recorded on every `IN_SERVICE → DONE`.
- [ ] Rolling median per (resource, service type), with a 20-service minimum before any time is shown.
- [ ] Ranges, never points.
- [ ] "You're next" once per ticket, timed to that venue's measured travel-in buffer.
- [ ] Delay broadcast when a resource slips: once per delay event, to everyone affected.
- [ ] Estimate error tracked; times auto-disabled above the error threshold.

### S4 — Missed-call recovery
- [ ] An unanswered call to the venue triggers a reply within 60 seconds.
- [ ] The reply carries when they called, how many are ahead, the next free slot, a booking button.
- [ ] Booking from the reply.
- [ ] No-show grace period, then automatic release with a quiet nudge first.

### S5 — The owner's view
- [ ] Volume, wait times, abandonment, estimate accuracy.
- [ ] Self-serve setup: services, staff, hours, travel-in buffer, languages.

## 5. Notification rules

| Moment | Message |
|---|---|
| Joined | Position, service, live link |
| One ahead | "You're next — head over now" |
| Called | "It's your turn" |
| Resource delayed | Once per delay event, with the new estimate |
| Missed call | Within 60s: position, next slot, booking button |
| No-show grace | A quiet nudge before release |

- Channel: WhatsApp where the venue has it, SMS fallback. The live link is a self-updating web
  page — most customers keep it open, which is cheaper for everyone.
- Never more than one "you're next" per ticket.
- Quiet hours apply to marketing, not queue events.
- Every message names the venue. A customer in three queues must tell them apart.

## 6. Privacy

- Name and phone only. **A clinic queue reveals that a person visited a doctor, which is
  sensitive by itself even with no medical data attached.**
- No reason-for-visit field in v1 (ADR-0005).
- Customer records auto-delete 90 days after last visit, unless the venue opts into a regulars
  list, which the customer is told about.
- Leaving the queue removes the customer from the live view immediately.

## 7. Out of scope

Full practice management, prescriptions, medical records, inventory, staff payroll,
multi-location chains.

## 8. Success measures

| Measure | Target |
|---|---|
| Abandonment | Measurably down against the venue's own baseline, **measured before install** |
| 80th-percentile estimate error | Under 50% |
| Front desk adoption | Used unprompted on day 3, with no WEFIK in the room |
| Missed-call reply latency | Within 60s, 95% of the time |

## 9. Pricing

₹1,500–4,000 per venue per month by resource count, messaging passed through or capped.

The source material is unusually honest here and it sets expectations for this whole category:
a single clinic pays roughly ₹2,000–4,000 a month; the business is fifty clinics paying every
month, not one. Its author also noted their own build had earned nothing and had never run in
a real clinic. That is the normal starting point and should be planned for.

Validate with five real venues before publishing a price.

## 10. Open questions

1. **Which Indian telephony provider gives reliable missed-call webhooks at a price that
   survives ₹2,000/month pricing?** Decides whether S4 ships at all. Investigate before
   promising it in a sales conversation.
2. Do salons need appointment booking in v1, or is walk-in-only enough? Clinics likely need
   both; salons may not.
3. Multi-location is out of scope for v1 — but does the schema carry a location id from the
   first migration? Recommendation: yes.
