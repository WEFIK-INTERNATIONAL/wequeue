# WeQueue

**The waiting room, moved to the customer's phone. No app to install.**

A clinic or a salon fills up. People sit on a bench for two hours, get bored, and leave.
Paper tokens don't help — a number on a slip tells you nothing about *when*. WeQueue sends
the number to the phone, keeps the line moving by itself, and tells the customer when to
walk in.

WeQueue is a WEFIK product.

## The two halves

The source material (Reels 7 and 12) describes what looks like two businesses — a barbershop
queue and a clinic missed-call recovery. They are the same product. Both are a walk-in
business with one scarce resource, a line that is invisible to the person in it, and revenue
lost at the moment someone gives up.

### 1. The live queue
Join from a QR code at the counter, or be added by the front desk, or be slotted in from a
missed call. The position updates for everyone the moment a service starts, and WeQueue
learns how long that shop's service actually takes — not a guess, a measured average per
service and per staff member. When one person is left ahead, the customer gets told to come
in. They wait at home, not on a bench.

### 2. Missed-call recovery
A walk-in business loses a customer the moment the phone rings out — they simply call the
next place. When a call to the business goes unanswered, WeQueue texts back within seconds:
when they called, how many people are ahead, the next free slot, and a button to book it.

The delay broadcast is the other half: when the doctor is running forty minutes late,
everyone holding a slot today is told, once, before they leave the house.

## What it does not do

- It does not replace the front desk. It removes the bench, not the person.
- It does not promise a time it cannot keep. An estimate the shop misses twice is worse than
  no estimate — see the accuracy rules in the spec.
- It is not a full practice-management or salon-management system. It holds a queue and the
  minimum identity needed to run one.

## Who it is for

Single-location walk-in businesses where the queue *is* the operation: clinics, dental
practices, salons, barbershops, diagnostic labs, small service centres. Roughly 20–200
customers a day.

## On the revenue claim in the source material

Reel 12 is unusually honest and worth repeating here, because it sets expectations for this
whole category: a single clinic pays roughly ₹2,000–4,000 a month for a tool like this. The
business is fifty clinics paying every month. One clinic is a pilot, not a company. Reel 12's
author also notes their own build had earned nothing yet and had never run in a real clinic.
We should not plan as if that is not the normal starting point.

## Status

**Planning.** No code yet. See [`docs/ROADMAP.md`](docs/ROADMAP.md) and
[`docs/PRODUCT-SPEC.md`](docs/PRODUCT-SPEC.md).
