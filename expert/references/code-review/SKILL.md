---
name: code-review
description: Review code changes and run specialized quality/security reviews. Use when asked to review a PR/diff/commit, evaluate whether a suspected bug or vulnerability is real, assess blast radius, perform a strict maintainability audit, or scan an agent skill for security issues. Triggers on "review this PR", "review my changes", "code review", "is this bug real", "blast radius", "thermo-nuclear review", "scan a skill".
---

# Review

Code review catches real defects and structural regressions and leaves the codebase healthier. Reviewers inspect the code and behavior directly and report findings tied to concrete paths.

## Default review

### 1. Context

Understand what the change is trying to accomplish, the spec/task it implements, and the expected behavior change. Read the full modified files, not just the diff; code that looks wrong in isolation may be correct given surrounding logic. Trace trust boundaries when touching inputs, auth, storage, networking, rendering, or secrets. Check project convention files (`CLAUDE.md`, `AGENTS.md`, `CONVENTIONS.md`, `.editorconfig`).

### 2. Tests first

- Do tests exist? Do they test behavior through public interfaces rather than implementation details?
- Are edge cases and error paths covered? Are names descriptive?
- **Would the tests catch a regression?** Judge without editing the worktree: ask whether inverting a condition the change adds (dropping a negation, swapping `&&`/`||`) would fail a test. If a mutation check is worth running, recommend it to the caller (invert, run the suite, restore from a copy) instead of modifying files yourself. A mutation that stays green is a finding: name the missing test case.

### 3. Five axes

- **Correctness:** matches spec; edge cases (null, empty, boundaries); error paths; off-by-one, race conditions, state inconsistencies; suspicious guards/branches and swallowed errors.
- **Readability & simplicity:** clear consistent names; straightforward control flow; no nested ternaries or deep callbacks; no clever tricks; could it be done in fewer lines? Do abstractions earn their complexity? Dead code, no-op variables, shims, `// removed` comments. A new conditional bolted onto an unrelated flow is a design smell, not a nit; repeated conditionals on the same shape signal a missing model/dispatcher.
- **Architecture:** follows existing patterns or justifies a new one; clean module boundaries; no duplication; dependencies flow correctly; appropriate abstraction level. Count concepts a reader must hold: does a refactor reduce complexity or relocate it? Feature logic must not leak into shared/general modules. Make type boundaries explicit instead of hiding unclear invariants behind `any`/casts/silent fallbacks.
- **Security:** user input validated/sanitized; secrets out of code/logs/VCS; authn/authz at the real boundary; parameterized SQL; output encoding; dependencies trusted; external data (APIs, logs, config, user content) treated as untrusted and validated before use. For each security finding, state the attacker-controlled input, missing control, and concrete impact. Deeper checklist: [references/checklists/security-checklist.md](references/checklists/security-checklist.md).
- **Performance:** N+1 patterns, unbounded loops or fetching, sync work that should be async, unnecessary re-renders, missing pagination, large objects in hot paths. Only flag obviously problematic cases. Deeper checklist: [references/checklists/performance-checklist.md](references/checklists/performance-checklist.md).

### 4. Findings and severity

Before reporting, check the finding against callers, guards, and tests that reach the changed code; drop it if they rule it out. Label defects already present in the base separately from regressions this change introduces. Zero findings is valid; do not invent one.

Label every comment:

| Prefix | Meaning | Suggested handling |
|---|---|---|
| *(none)* | Issue to fix | Address in this change |
| **Critical:** | High-impact defect | Security vulnerability, data loss, or broken functionality |
| **Nit:** | Minor polish | Optional |
| **Optional:** / **Consider:** | Suggestion | Worth considering, not required |
| **FYI** | Information only | No action needed |

Order findings by leverage: correctness/security first, then structural regressions and missed simplifications, then everything else. A few high-conviction comments beat a long list of nits. If there is one structural problem and ten nits, the structural problem is the review. Be certain: do not flag pre-existing unchanged code, hypothetical problems without a realistic scenario, or style preferences unless they violate established conventions. Be direct, matter-of-fact, not accusatory or flattering; avoid "Great job"; avoid softening real bugs.

### 5. Structural remedies and change sizing

When flagging a structural problem, propose the move, not just the problem: replace conditional chains with a typed model/dispatcher; collapse duplicate branches; separate orchestration from business logic; move feature logic to its owning package; reuse canonical helpers; make type boundaries explicit; delete pass-through wrappers; extract helpers or split large files. Prefer the remedy that removes moving pieces over one that redistributes the same complexity.

Target change sizes: ~100 lines good, ~300 acceptable for one logical change, ~1000 too large to review in one sitting. Watch file size too: around 1000 total lines in one file is an inspection signal, not a hard cap; when a change materially grows an already-large file, extract helpers/subcomponents/modules first. Separate refactoring from feature work unless the reviewer accepts a small cleanup. See [references/checklists/agent-first-clis.md](references/checklists/agent-first-clis.md) for parseable non-interactive static-analysis commands.

Every change needs a standalone description: imperative first line that makes sense in history ("Delete the FizzBuzz RPC", not "Deleting..."); body explains what and why, decisions, context, linked bugs/benchmarks/design docs, and shortcomings. Avoid "Fix bug", "Fix build", "Add patch", "Phase 1", "Moving code from A to B".

### 6. Tests and checkout state

Check what tests, build, and manual checks the author ran. Do not modify the worktree or create checkouts to run probes yourself; when a targeted probe is needed, specify the command and the clean revision for the caller to run.

### 7. Dead code, dependencies, disagreements

- **Dead code:** after refactoring/implementation, list unused code explicitly and ask before deleting: "Should I remove these now-unused elements: [list]?"
- **Dependencies:** prefer stdlib/existing utilities. Before adding: does the stack already solve it, size, maintenance, known vulns, license. Upgrading a dependency is a code change: read the changelog/migration notes (semver is not a guarantee), upgrade one package per change (or small related group), let green tests before and after decide, review the transitive lockfile diff, commit and never hand-edit the lockfile.
- **Disagreements:** technical facts/data override opinions; style guides are authority on style; design is judged on engineering principles, not preference; codebase consistency is acceptable if it doesn't degrade health. Do not accept "I'll clean it up later" unless it's a genuine emergency with a filed bug. Accept author override gracefully when they have full context; comment on code, not people.

### 8. Review checklist

Use the full checklist in your reasoning: context; correctness (spec, edge cases, errors, tests); readability (names, logic, complexity); architecture (patterns, coupling, abstraction, refactor reduces complexity, no feature logic in shared modules, healthy file size); security (no secrets, boundary validation, injection, auth, untrusted external data); performance (no N+1, unbounded work, missing pagination); verification (tests/build/manual). Lead with correctness and structural issues; keep optional suggestions concise.

## Specialized review modes

Load the mode reference when the task matches.

### Terse PR comments

One line per finding: `L<line>: <problem>. <fix>.` or `<file>:L<line>: ...` for multi-file diffs. Optional severity prefix: `🔴 bug:` (broken behavior), `🟡 risk:` (fragile: race, missing null check, swallowed error), `🔵 nit:` (style/naming/micro-optim), `❓ q:` (genuine question). Drop greetings, hedges, restatements, and long wind-ups; keep exact line numbers, symbol names in backticks, and concrete fixes. Switch to normal prose for security findings (CVE-class), architectural disagreements, and onboarding contexts where the why is needed. Scope: output paste-ready comments only; do not edit code or run linters. Full guide: [references/modes/terse-review.md](references/modes/terse-review.md).

### Two-axis standards and spec review

Review changes since a fixed point on two independent axes: **Standards** (documented repo standards + Fowler smell baseline) and **Spec** (does it implement the originating issue/spec?). Resolve the fixed point and include untracked files (`git ls-files --others --exclude-standard`). Identify the spec from issue references, a user path, or `docs/`/`specs/`/`.scratch/`; ask if missing. Search for standards files (`CODING_STANDARDS.md`, `CONTRIBUTING.md`, etc.). The smell baseline applies unless repo standards override it: Mysterious Name, Duplicated Code, Feature Envy, Data Clumps, Primitive Obsession, Repeated Switches, Shotgun Surgery, Divergent Change, Speculative Generality, Message Chains, Middle Man, Refused Bequest. Run both axes sequentially in the current context without sub-agents, present `## Standards` and `## Spec` separately without merging/reranking, and end with per-axis counts and worst issue. Full guide: [references/modes/two-axis-review.md](references/modes/two-axis-review.md).

### Blast radius

Find what a change could break beyond the diff. Identify the one or two safety assumptions the change depends on and check them against real code paths; run a small test or script when that is cheap. Read library source, pinned versions, and local patches; follow runtime ordering (microtasks, unmount, teardown), data formats, DB columns, wire formats, and feature flags. Report what changed, the key safety assumptions with `file:line`, concrete failure mechanisms and likely risks, cleared concerns, and a targeted test when useful. Full guide: [references/modes/blast-radius.md](references/modes/blast-radius.md).

### False-positive security check

Use when asked whether a specific suspected bug is real, exploitable, or a false positive (not for hunting bugs or general review). Restate the claim, root cause, trigger, impact, threat model, execution context, callers, architecture, and bug class. Trace source-to-sink data flow and validation, confirm attacker control and reachability, check API contracts and environment protections, and assess actual security impact. Apply class-specific checks for memory corruption, logic bugs, races, integer issues, crypto, injection, information disclosure, DoS, or deserialization. Conclude true positive or false positive with concrete locations and reasoning. Full guidance: [references/fp-check/workflow.md](references/fp-check/workflow.md); class checks: [references/fp-check/bug-class-verification.md](references/fp-check/bug-class-verification.md); common pitfalls: [references/fp-check/false-positive-patterns.md](references/fp-check/false-positive-patterns.md).

### Strict maintainability review

"Thermo-nuclear" audit: be ambitious about structure and seek code-judo moves that make whole branches, helpers, modes, or layers disappear while preserving behavior. Do not let a PR push a file from under 1k lines to over 1k without a strong reason; treat new ad-hoc conditionals in unrelated flows, one-off flags, feature logic in shared modules, magical generic handling, thin wrappers, casts/optionality hiding invariants, copy-paste, wrong-layer logic, unnecessary sequential orchestration, and non-atomic partial updates as design smells. Flag opportunities to delete complexity rather than rearrange it. Focus on structural regressions, missed simplifications, file-size growth, branching complexity, and leaky or redundant abstractions. Full guide: [references/modes/strict-maintainability-review.md](references/modes/strict-maintainability-review.md).

### Skill security scan

Scan agent skills for prompt injection, malicious code, excessive permissions, secret exposure, and supply-chain risk. Run the bundled scanner from the code-review skill root: `uv run references/skill-scanner/scripts/scan_skill.py <skill-directory>` (fallback to manual analysis if it fails). Then validate frontmatter (`name` matches dir, justified `allowed-tools`, accurate description), analyze injection findings with intent awareness (a security skill documenting patterns is not an attack), check behavioral alignment/config poisoning/scope creep/structural attacks (symlinks, hooks, `!command`, test files, npm lifecycle hooks, image metadata), read scripts fully for exfiltration/credential theft/eval/config changes, assess supply chain URLs, and rate permissions by least privilege. Report findings with severity, confidence, location, evidence, risk, remediation; distinguish "Needs Verification" from confirmed findings; never flag legitimate security documentation at face value. Full workflow: [references/skill-scanner/workflow.md](references/skill-scanner/workflow.md); references: [prompt-injection-patterns.md](references/skill-scanner/prompt-injection-patterns.md), [dangerous-code-patterns.md](references/skill-scanner/dangerous-code-patterns.md), [permission-analysis.md](references/skill-scanner/permission-analysis.md).

## Reference index

- Checklists: [security-checklist.md](references/checklists/security-checklist.md), [performance-checklist.md](references/checklists/performance-checklist.md), [agent-first-clis.md](references/checklists/agent-first-clis.md)
- Modes: [terse-review.md](references/modes/terse-review.md), [two-axis-review.md](references/modes/two-axis-review.md), [blast-radius.md](references/modes/blast-radius.md), [strict-maintainability-review.md](references/modes/strict-maintainability-review.md)
- False-positive check: [workflow.md](references/fp-check/workflow.md), [bug-class-verification.md](references/fp-check/bug-class-verification.md), [false-positive-patterns.md](references/fp-check/false-positive-patterns.md)
- Skill scanning: [workflow.md](references/skill-scanner/workflow.md)
