# WeQueue — working notes for Claude

**Read this first.** Then `docs/PRD.md`, `docs/DECISIONS.md`, `docs/TASKS.md`.

## What this is

The waiting room moved to the customer's phone. Join a queue from a QR code, see your position
update live, get told when to walk in. Plus missed-call recovery: when a call to the business
goes unanswered, the caller gets a text back with their position and a booking link.

Clinics, salons, barbershops, labs — any walk-in business where the queue is the operation.

## State

**No code.** This is the smallest and cleanest scope of the WEFIK product set, which makes it
the shortest path to something genuinely finished rather than perpetually half-built.

## The honest-estimate rule

**This is the rule that decides whether the product survives.**

An estimate that is wrong twice destroys credibility permanently, and a customer who stops
trusting the time stops using the product.

- Estimates come from that venue's own measured service times, per service type and per staff
  member. No global defaults after the first week.
- Until a resource has **at least 20 completed services**, show position only and no time.
  "You are 4th" is always true. "About 25 minutes" might not be.
- Always a range, never a point.
- Estimate error is tracked as a first-class metric. If 80th-percentile error for a venue
  exceeds 50%, **times are disabled automatically for that venue.** This is the product
  protecting itself from a bad install.

Do not add a time display that bypasses the sample-size gate, however much a demo wants one.

## Design facts

- **Queue position is derived, never stored.** A `position` column drifts the first time two
  staff act at once. Order is explicit and reorderable; position is computed.
- **Transitions are serialised per resource.** Two people at the desk will call next
  simultaneously. Calling an already-called ticket is a no-op, not an error dialog.
- **The desk works offline.** Shop wifi fails. The staff view holds state and queues
  transitions locally. A queue that dies with the internet sends everyone back to paper
  permanently.
- **Everything except missed-call recovery works without telephony.** The telephony provider
  is the one unchosen dependency; the product must not be hostage to it. See ADR-0004.
- **The paper fallback is a feature.** A customer who refuses a phone still gets served, and
  still appears in the staff view.

## Things to refuse

- Showing a time estimate before the sample-size threshold is met.
- More than one "you're next" per ticket. Re-sending because the line moved back is how a
  customer learns to ignore you.
- Adding a reason-for-visit field. It converts a light product into one holding health data.
  See ADR-0005 — this is a deliberate "not yet", not an oversight.
- Applying marketing quiet hours to queue events. Someone in a queue at 21:30 wants to know
  it is their turn.

## How WEFIK builds

This section is the same in every WEFIK product repository. It is the house standard, set by
`wekids`, which is the most mature product in the organisation.

### Stack
- **Front end**: Vite + TypeScript, shipped as an installable PWA.
- **Services**: Node 20+, TypeScript, ES modules.
- **Database**: Postgres (Supabase) where one is needed; row-level security for tenancy.
- **Hosting**: Cloudflare Workers, Pages and R2.
- **Tests**: Vitest for units, Playwright for end-to-end.
- **TypeScript**: `strict`, plus `noUncheckedIndexedAccess` and `exactOptionalPropertyTypes`.
  Do not weaken these to make code compile. Fix the code.

### Conventions
- Named exports. No default exports.
- `type` over `interface` for unions and aliases; `interface` for object shapes that get
  implemented.
- No `any`, and no `as` cast that discards a real type error. If a cast is unavoidable,
  comment why on the line above.
- Comments explain *why*, never *what*. Code that needs a comment to say what it does should
  be renamed instead.
- A function that cannot do its job returns a typed failure or throws. It does not return a
  plausible-looking default. **Silent fallbacks are the house's least favourite bug.**

### Definition of done
A task is done when all of these hold. Not before.
1. `npm run typecheck` passes with no errors.
2. `npm test` passes, and the new behaviour has tests that would fail without the change.
3. Edge cases and failure paths are tested, not just the happy path.
4. No `TODO` left in code you wrote. Either do it or put it in `docs/TASKS.md`.
5. The README or docs are updated where the change makes them wrong.
6. You have actually run it, not only tested it.

### Honesty rules — these are not negotiable
- **Never report work as complete when it is not.** If tests fail, say so and show the output.
- **Never fabricate a result.** If something could not be verified, say it was not verified.
- **Never mock a result to make a test pass.** A test that asserts a stub is a test that
  asserts nothing.
- If a check cannot run, report it as inconclusive. "Could not tell" and "it is fine" are
  different answers and conflating them makes the product lie.
- If you disagree with a decision in `docs/DECISIONS.md`, say so and argue it. Do not
  silently build it the other way.

### Which skills to use
Invoke these rather than improvising. If one applies, it is not optional.

| When | Skill |
|---|---|
| Before planning any feature | `superpowers:brainstorming`, then `superpowers:writing-plans` |
| Working through an approved plan | `superpowers:executing-plans` |
| Writing any new logic | `superpowers:test-driven-development` |
| A bug whose cause is not obvious | `superpowers:systematic-debugging` |
| Before claiming anything is finished | `superpowers:verification-before-completion` |
| Anything a user will see | `ui-consistency:finding-patterns` → `planning` → `implementing` → `verifying` |
| Reviewing your own diff | `code-review` |
| Touching auth, payments or personal data | `security-review` |

Do not spawn subagents unless a task below says to. Work inline.

### Git
- Branch per task: `claude/<short-topic>`.
- Commit messages say what changed and why, in prose. No bullet-point dumps of file names.
- Do not push to `main` directly once the repository has real code.
- Do not commit `.env`, keys, certificates or credentials. Check before every commit.
