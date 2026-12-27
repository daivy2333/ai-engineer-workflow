# False-positive check

Use when asked whether a specific suspected bug is real, exploitable, or a false positive — not for hunting new bugs or general code review.

## Understand the claim

Restate the suspected bug concretely:

- the vulnerability claim and alleged root cause, with file, symbol, and line
- the trigger and the input an attacker controls
- the claimed impact, threat model, and execution context
- callers, upstream validation, and trust boundaries
- the bug class

If the claim cannot be restated coherently, explain what is missing or confused rather than guessing.

## Check the path

- Trace attacker input from source to sink. Note every validation, normalization, escaping step, and trust boundary.
- Confirm the input is attacker-controlled. Internal storage, compile-time constants, trusted configuration, and values set by privileged setup code are not.
- Check API contracts and language/framework guarantees. Many dangerous-looking calls enforce bounds, escape output, or manage memory safely themselves.
- Check reachability. Conditional logic, auth gates, feature flags, debug-only paths, or impossible states can make the alleged path unreachable.
- Check whether a primary control already prevents the claimed condition. Failure of a defense-in-depth layer is not a vulnerability when the primary protection holds.

## Check exploitability and impact

- **Integer and bounds issues:** work the inequalities imposed by the validation constraints. If a checked precondition guarantees the operation is in range, the overflow or underflow cannot occur.
- **Memory corruption:** confirm what is corrupted, whether the attacker controls the offset or contents, and whether the result is a useful primitive rather than only a crash. Account for the allocator and runtime hardening.
- **Races and TOCTOU:** confirm concurrent access or a value that can change between check and use. Check the actual threading model and synchronization.
- **Crypto:** check parameter choices, randomness sources, nonce uniqueness, padding behavior, and whether an attacker can make enough measurements for a timing attack.
- **Injection:** confirm the exact sink context and whether parameterization or escaping prevents the payload. Follow encoding, decoding, and transformations along the path.
- **Information disclosure:** check what data leaks, whether the attacker can actually observe it, and whether it is useful for further exploitation.
- **Denial of service:** check amplification ratio, whether resources are reclaimed, and whether recovery is automatic. A scary complexity bound that cannot be triggered is not a finding.
- **Deserialization:** confirm attacker control over serialized data and the presence of a usable gadget chain or equivalent primitive.

Keep real security impact (RCE, privilege escalation, auth bypass, data disclosure or tampering) distinct from robustness bugs, crashes, and cleanup failures. When a short test or script can settle an assumption cheaply, run it; a full exploit is not needed to reject a claim.

## References

- [false-positive-patterns.md](false-positive-patterns.md) — recurring reasoning errors: pattern matching, ignored validation, bounds, TOCTOU, API contracts, trust boundaries
- [bug-class-verification.md](bug-class-verification.md) — class-specific checks for memory corruption, logic bugs, races, integer issues, crypto, injection, information disclosure, DoS, and deserialization

## Output

State `TRUE POSITIVE` or `FALSE POSITIVE`, then give the concise reason: which condition fails or holds, with concrete `file:line` references. For multiple suspected bugs, handle each independently; mention an exploit chain only when the combined path actually crosses a trust boundary.
