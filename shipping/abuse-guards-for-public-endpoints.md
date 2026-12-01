# Abuse guards for public endpoints

Any endpoint reachable without an account that spends money (an AI model call), writes a row, or sends a notification needs these guards. Vibe-coded apps ship such endpoints all the time, and the first flood usually arrives within days of launch.

We learned this the direct way: two of our public tools were hit within a day of each other, and the second had less protection than the first had before it was attacked. One address went from "hello?" to eighty-seven copies of a URL in ninety minutes.

## Addresses are not identities

The most expensive assumption is that a per-IP limit bounds anything. It does not.

- One laptop on one mobile connection left through five different addresses within a few minutes while we were testing. Carrier pools hand out fresh addresses for free, and a phone gets a new one by toggling airplane mode.
- Twenty-four normal submissions arrived from nineteen addresses with nobody trying to evade anything.

So:

- A per-address limit is friction. Keep it, set it generously, expect it to leak.
- What actually bounds the damage is a global ceiling. Every paid endpoint needs a global per-hour and per-day cap.
- Never conclude "we are attacked from N machines" from N addresses.

## Read the client address correctly, once

Behind a platform proxy the client address arrives in a header, and which header you can trust depends on the platform. Getting it wrong silently disables every control that depends on it. Put the logic in one file per service with the reason written down, and verify it yourself: send forged `x-forwarded-for`, `x-real-ip` and the platform's own header together, and look at what arrives. On Vercel, prefer `x-vercel-forwarded-for`.

## The guards

1. One shared blocklist. A single table read by every service, because the same person tries more than one surface. Cache the read for about a minute, apply expiry on read, and fail open if it is unreadable, but log that, so a dead blocklist does not look like an empty one.
2. Durable counters. An in-memory map resets on every cold start and is per instance. Count rows in the database.
3. Book the spend before you spend it. Insert the accounting row before the paid call, not after, or a concurrent burst all reads "under the limit" and all spends.
4. Reuse identical work. Hash the normalised input and serve the stored result. Resubmitting the same text is the cheapest way to run up your bill, and this removes it. Mix a version into the hash so an old answer cannot outlive the data it refers to.
5. One refusal message. Never say which control tripped. "Blocked" versus "throttled" tells the abuser exactly what to change.
6. Do not let a flood own your notification channel. Announce the same question at most once an hour, keyed by the question, not the address. Every request is still stored; only the noise is suppressed. Never suppress a notification that carries a real contact.
7. Free is not unbounded. Cached answers rightly skip the money ceilings, but they still cost queries and rows. Keep one total-volume ceiling that counts everything, far above real traffic. We once had the cached path outside every counter, so the same question from rotating addresses passed every control.
8. Least privilege. Each service connects with its own database role, limited to its own schema plus read access to the shared blocklist. A public endpoint running as the database superuser turns one bug into access to everything.

## Verify against the real deployment

Green tests are not evidence. Before calling it done, against a real deployment and database:

- forge every forwarding header at once and check which address was stored;
- blocklist an address and confirm every endpoint refuses it while a clean address passes;
- fill the counter to the ceiling and confirm it refuses;
- send the same question twice and confirm the second comes from cache and is still recorded.

Then delete the test rows.

## Prompt

```text
Review every endpoint in this repo that is reachable without an account and spends money, writes a row or sends a notification. For each, add: a correctly read client address (verify which header this platform sets), a shared blocklist check, durable database counters with per-address limits and a global per-hour and per-day ceiling, accounting booked before the paid call, a cache of identical inputs keyed by a versioned hash, a single generic refusal message, deduplicated notifications, and a total-volume ceiling that also counts cached answers. Then show me how to verify each guard against the deployed service.
```

---

From how we work at [Trood](https://trood.com).
