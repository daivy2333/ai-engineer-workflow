# Blast radius

Find what a change could break somewhere else, before it ships. Use for "blast radius of X", "what could this break", or reviewing a small diff you don't trust yet.

Listing callers is only the start. The useful work is finding breakage that a call-site search misses.

## Trace the safety assumptions

1. Read the change: the diff, the symbols it adds or modifies, and what the new behavior is. Note anything the diff does not spell out.
2. Find the one or two assumptions the change's safety depends on, such as "this call only drops already-dead cache entries". If that assumption holds, most risky cases clear at once.
3. Look where grep stops. Read the source of the libraries called, their pinned versions, and any local patches. Check runtime ordering: microtasks, unmount/teardown, framework lifecycles. Follow data shapes that symbol search misses: API responses, DB columns, wire formats, another language reading the same bytes, feature flags, and code several hops downstream.
4. Separate confirmed risks from checked-and-cleared concerns. Give each risk a concrete failure mechanism, a real `file:line`, likelihood, cost, and a way to check it. A search with no hits is still a useful result; never invent a caller or API.
5. When an assumption is cheap to check, run a small script or test against the real code and use what it shows. Reproducing in a running app is useful when the bug depends on runtime state.

For a large or cross-cutting change, asking another reviewer or model the same narrow question can surface assumptions you missed.

## What to report

- **What changed.** Include the non-obvious behavioral change.
- **Key safety assumptions.** State each assumption, whether it was checked, and the concrete `file:line` or runtime result. If an assumption remains uncertain, say so directly.
- **Risks.** Failure mechanism, `file:line`, likely impact, and how to verify it.
- **Cleared concerns.** What was checked and why it is fine.
- **Useful test.** The cheapest test or repro that would catch a real bug in this change.

Write in plain prose, cite real code, and strip anything private before sharing.
