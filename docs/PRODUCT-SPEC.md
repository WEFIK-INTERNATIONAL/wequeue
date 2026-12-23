# WeQueue — Product specification

Status: draft for review. Nothing here is built.

## 1. Core model

One **venue** has one or more **resources** (a doctor, a chair, a bay). Each resource has a
queue of **tickets**. A ticket moves `WAITING → CALLED → IN_SERVICE → DONE`, or leaves via
`NO_SHOW` or `CANCELLED`.

That is the whole domain. Everything else is notification policy on top of it.

## 2. How someone joins

| Path | Trigger | Notes |
|---|---|---|
| QR scan | Customer scans at the counter | Name + phone. Nothing else. |
| Front desk | Staff adds them | For walk-ins who won't use a phone. Always available. |
| Missed call | Unanswered call to the venue number | Auto-reply with position and a booking link. |
| Link | Shared by the venue | For regulars and repeat bookings. |

A customer who refuses a phone entirely still gets served. The paper fallback is a feature,
not a failure case — print a number, the staff view still shows them in the line.

## 3. Wait estimates — the honest-estimate rule

An estimate that is wrong twice destroys the product's credibility permanently. Rules:

- Estimates come from that venue's own measured service times, segmented by service type and
  by staff member. No global defaults after the first week.
- Until there are at least 20 completed services for a resource, show **position only** and
  no time. "You are 4th" is always true. "About 25 minutes" might not be.
- Show a range, never a point. "About 20–30 minutes."
- Estimates only ever move in a way the customer is warned about. If the line slips, send a
  delay notice — do not silently re-render a bigger number and hope.
- Track estimate error as a first-class metric. If the 80th-percentile error for a venue
  exceeds 50%, stop showing times for that venue automatically.

## 4. Notifications

| Moment | Message |
|---|---|
| Joined | Position, service, and the live link. |
| One ahead | "You're next — head over now." Timed to that venue's measured travel-in buffer. |
| Called | "It's your turn." |
| Resource delayed | Sent once per delay event, to everyone affected, with the new estimate. |
| Missed call | Within 60 seconds. Position, next slot, booking button. |
| No-show grace | A quiet nudge before the ticket is released. |

Channel: WhatsApp where the venue has it, SMS as fallback. The live link is a web page that
updates itself — most customers will keep it open rather than wait for messages, which is
cheaper for everyone.

### Rules
- Never more than one "you're next" per ticket. Re-sending because the line moved back is
  how a customer learns to ignore you.
- Quiet hours apply to marketing, not to queue events. If someone is in a queue at 21:30,
  they want to know it's their turn.
- Every message carries the venue name. A customer in three queues must be able to tell them
  apart.

## 5. Missed-call recovery

Needs a number that can receive calls and report unanswered ones — a virtual number in front
of the venue's line, or call-forwarding into one. This is the one piece of plumbing that is
not pure software, and it varies by telecom provider.

**Open question, blocking:** which Indian provider gives reliable missed-call webhooks at a
price that survives ₹2,000/month pricing? This decides whether the feature ships at all.
Investigate before committing to it in a sales conversation.

## 6. Privacy and data

- Name and phone only. A clinic queue reveals that a person visited a doctor; that is
  sensitive by itself even with no medical data attached.
- No reason-for-visit field in v1. It is the obvious next feature and it converts a light
  product into one holding health data. Not without a deliberate decision.
- Customer records auto-delete 90 days after their last visit, unless the venue opts into
  keeping a regulars list, which the customer is told about.
- A customer can leave the queue and be forgotten from the live view immediately.

## 7. Pricing

Per venue per month, in the ₹1,500–4,000 band depending on resource count, with messaging
costs passed through or capped. Reel 12's figures support the lower end of this. Validate
with five real venues before publishing a price.

## 8. Success criteria for v1

- Abandonment (joined queue, left without service) drops measurably against the venue's own
  baseline. Measure the baseline *before* installing.
- 80th-percentile estimate error under 50%.
- Front desk uses it unprompted on day 3 without WEFIK in the room.
- Missed-call reply lands within 60 seconds, 95% of the time.
