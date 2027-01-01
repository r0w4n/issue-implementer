# Issue implementer: Central test catalogue

Spec: [issue #1](https://github.com/r0w4n/issue-implementer/issues/1), including the adopted Astra amendments and the owner's [model ladder](https://github.com/r0w4n/issue-implementer/issues/1#issuecomment-8274580282) and [controller/pool](https://github.com/r0w4n/issue-implementer/issues/1#issuecomment-8274850132) amendments. Central source: [`3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1`](https://github.com/r0w4n/central-ai-workflow/tree/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1). Source numbers after a file link are lines at that revision.

The dispositions in the source tables are the original Central inventory labels. The **Standalone classification** below supersedes them: a Central behavior can be retired, while its underlying invariant survives as a partner obligation or a negative test. Scope was selected from Central's 83 Python and 41 shell suite files using test inventory and source assertions. A row represents a scenario family, not one test function. No standalone tests or hosted drills were run for this catalogue.

**Inventory:** 82 mined families across 61 pinned Central test files: 69 originally marked must-pass and 13 originally marked obsolete. Sixteen rows flagged specification decisions (15 `gap:` cells plus T11 `Gap:`); issue #1 now resolves those decisions. G01–G12 describe required standalone evidence missing from the pinned Central sources. They refine existing behavior and do not imply twelve extra features.

The latest amendments govern three important differences: the executor runs one attempt on one assigned model; the controller owns escalation and aggregate state. Review starts after ready promotion and the executor resolves **no** threads. The trusted publisher uses a dedicated executor App with no bypass.

## Standalone classification

`Direct` is an assertion about the cited Central behavior, not a standalone result. `Analogue` means a different contract or component supplies only partial evidence. `Wiring` means static configuration or source inspection, even if the row also cites behavioral tests. `Recorded` denotes historical drill records alongside fixture tests. `Missing` means no matching Central evidence for the whole obligation. No row is certified by the standalone executor yet.

`Canary` applies to the fixed-candidate hosted proof where specified. `v1` is release-blocking before general rollout. `Partner` is verified at the named integration boundary. `Conditional` applies only if that path is used. `Negative` requires explicit refusal or no side effect. `Retired` preserves provenance without making the old behavior a requirement.

| IDs | Responsible component | Central evidence | Release applicability and narrowing |
| --- | --- | --- | --- |
| A01–A02 | Controller + executor | Analogue | Canary + v1 negative: immutable authority, distinguish unauthorised wake from unreadable authority. |
| A03–A04 | Controller + executor | Analogue | v1; also fixture grant identity in canary. Freeze requirements; reject inconsistent effective scope. |
| A05–A07 | Controller + publisher | Analogue | Canary: duplicate/recovery and hold; v1: fences and replacement across generations. No Central release-marker contract. |
| A08 | Caller + controller | Wiring | Conditional on caller technology. |
| A09 | Executor + publisher | Analogue | v1 negative: untrusted text confers no authority. |
| T01 | Executor + publisher | Analogue | Canary: pinned base; v1: isolation from mutable checkout. |
| T02 | Publisher + installer | Direct | Canary + v1: trusted code and exact revision. |
| T03–T04 | Installer + gateway + publisher | Wiring/analogue | Canary: verify no provider credentials in fixture publisher and no privileged candidate code; v1: prove all runtime domains. |
| T05–T06 | Publisher | Direct | Canary + v1 negative: no unsafe execution or protected change. |
| T07 | Publisher + owner | Analogue | v1 negative: refuse protected candidates. Protected proposal machinery retired. |
| T08–T09 | Publisher | Direct/analogue | v1 negative; any canary candidate must already satisfy the narrow text/path/identity contract. |
| T10 | Publisher | Direct | Canary + v1; never claim empty initial work as delivered. |
| T11 | Publisher | Direct | v1 negative: reject unsupported binary/encoding; require lossless accepted text, not binary transport. |
| T12 | Executor + publisher + gateway | Direct | Canary + v1 diagnostics; no inference in the fixed fixture. |
| P01–P03 | Publisher | Direct/analogue | Canary + v1. Reconcile exact identity including closed history; do not copy early empty drafts or treat the mock response as proof of provenance. |
| P04–P05 | Publisher | Direct | Canary: recover an uncertain effect; v1: bound lag and repair reporting without replay. |
| P06 | Publisher + completion authority | Analogue | Canary + v1 partner; independent current-head approval, link-only by default, exclude foreign keywords. |
| P07–P09 | Publisher + controller | Analogue | Canary + v1: correct draft/ready transition, exact evidence and hold. Do not inherit Central's post-review promotion predicate. |
| P10–P11 | Publisher + controller | Direct/analogue | v1 bounded maintenance; zero inference even for conflict. |
| P12 | Controller + publisher | Analogue | Canary + v1 negative: no stack or foreign base. |
| B01 | Executor + gateway | Direct/wiring | v1 bounded agent loop. |
| B02–B05 | Controller + executor + gateway | Direct/analogue | v1; check evidence belongs to executor/consumer, aggregate accounting to controller/gateway. |
| B06–B07 | Gateway + executor | Analogue | v1 substrate gate; use the chosen protocol, not Central routing or reviewer stream format as API. |
| B08 | Controller + executor | Analogue | v1 bounded stall persisted across attempts. |
| F01–F04 | Controller + publisher | Analogue | Canary: recover confirmed candidate/remote result; v1: preserve exact identity with immutable records. Arbitrary dirty edits and auxiliary refs retired. |
| F05–F06 | Controller + publisher | Analogue | Canary + v1 cancellation, duplication and uncertain writes. No scheduler inside the executor. |
| F07–F09 | Executor + publisher + controller | Direct/analogue | Canary + v1 legibility, ordered reports and bounded retries. Distinguish GitHub throttling from provider rotation. |
| R01–R04 | Reviewer + controller + executor | Analogue | v1 partner; one active attempt per action, with explicit authorised replacement after failure. Preserve findings and safe framing. |
| R05–R07 | Publisher + controller | Direct/analogue | v1 same ready PR, trusted rejection evidence and frozen scope. |
| R08–R11 | Consumer CI + controller | Analogue | v1 partner; classify failures and deduplicate. R10 never waits for a post-ready check before ready. |
| R12–R14 | Consumer CI + publisher | Direct/analogue | Partner; R12 conditional on external reuse. Canary requires real CI steps, not an empty-draft optimization. R14 does not require a QA manifest interpreter. |
| C01 | Installer + publisher + reviewer + consumer CI | Recorded/analogue | Canary release evidence; observe actual ready, merge, downstream run and closure. Any manual policy release is reported. |
| C02 | Controller + publisher + reviewer | Recorded/analogue | Canary cancellation recovery; v1 genuine blocking revision. |
| C03 | Controller + installer | Analogue | Canary foreign wake; v1 hosted fork/public refusal. |
| C04 | Release owner | Direct/analogue | Canary + v1 evidence attribution. |
| C05 | Release owner + controller | Analogue | v1 paired real-model evidence for surviving configurations. |
| O01 | Controller | Direct | Retired label/title scheduling; v1 still checks live authorization. |
| O02 | Controller | Direct | Retired watchdog admission; retain bounded interrupted-attempt reconciliation. |
| O03 | Controller | Analogue | Retire exhausted autonomous retries; permit explicit same-generation resume only within original allowance. Source proves resume, not budget replenishment. |
| O04 | Controller + executor | Direct/wiring | Retire defaults and implicit model choice; v1 negative for executor overrides, required controller rotation. |
| O05 | Reviewer + controller | Direct | Retire fixed Central cap; retain partner reviewer idempotency and v1 controller rung/total bounds. |
| O06 | Publisher + reviewer | Analogue | Canary ready before review; v1 negative for draft review and redrafting for revisions. |
| O07 | Executor + reviewer | Direct/analogue | v1 negative for executor thread writes; reviewer resolution remains partner-owned. |
| O08–O09 | Controller + publisher | Direct/analogue | v1 negative for inferred conflict fixes and stacks; retain bounded native branch maintenance. |
| O10 | Publisher + reviewer + GitHub | Direct/analogue | Canary + v1 negative for executor merging, arming and direct closure; positive native lifecycle is partner-owned. |
| O11 | Installer + publisher | Wiring | Canary + v1 negative for shared/fallback credentials or App bypass. |
| O12 | Controller | Direct | Retire human-command parsing; retain authenticated holds and release. |
| O13 | Installer + executor | Direct/analogue | Retire integrations; retain v1 sandbox isolation for any setup or context. |
| G01 | Controller + executor | Missing | Canary grant/fixture IDs; v1 live planner validation and authority races. |
| G02 | Controller + publisher | Missing | Canary lost create acknowledgement and cancellation; v1 full write/fence fault matrix, including closed/reopened PRs. |
| G03 | Gateway + controller | Missing | v1, before real implementation inference. |
| G04 | Installer + sandbox + publisher | Missing | Canary safe fixture and dedicated App; v1 runtime three-domain proof. |
| G05–G07 | Gateway + executor + publisher | Missing | v1 bounds, protected/unsafe candidate rejection and untrusted input effects. |
| G08 | Completion authority + publisher | Missing | Canary current-head attestation and observed closure; v1 negative for stale, partial, foreign and parent closure. |
| G09 | Reviewer + controller + executor | Missing | Canary ready before peer; v1 corrections, charge-on-inference and thread immutability. |
| G10 | Controller | Missing | v1 pool/ladder proof, including canonical identity, replacement and restart. |
| G11 | Substrate owner | Missing | v1 feasibility before real inference and paired trials. |
| G12 | Release owner + installer | Missing | Separate isolated canary and migration trials; any reusable caller resolution is conditional. |

Other acceptance cases from #1: withdrawal after arming or during an in-flight write (controller/consumer/publisher), racing CI and review wakes (controller), drift of policy or model identity (controller/reviewer), suppressed events (installer), green checks with no executed tests (consumer), and stale closing keywords after head movement (publisher). These cases require standalone evidence.

## Input and authority

| ID | Scenario | Invariant | Central source test | Spec section or gap | Disposition |
| --- | --- | --- | --- | --- | --- |
| A01 | Wrong principal or bogus issue | Require authority for both dispatcher and slice author; a closed issue, PR masquerading as an issue, or missing requirements cannot start inference. Central uses logins here; stand-alone uses immutable IDs. | [authorise] 62–75, 138–165; [issue-contract] 276–298 | Input; Astra authority | Must-pass |
| A02 | Stale wake-up or live-read error | Re-read authority and issue state; revoked authority, stale deliveries and unreadable evidence cannot authorize work. A read failure is legible and distinct from a deliberate ignore. | [impl-gate] 95–103, 120–134, 180–207; [authorise] 167–193 | Input; Failure; Astra authority | Must-pass |
| A03 | Issue edited after claim | The original frozen requirements remain the implementation and revision contract; a body edit alone cannot redefine the authorized scope. | [issue-contract] 170–179, 611–634; [requirements] 212–227 | Astra delivery authorization | Must-pass |
| A04 | Missing, edited, duplicate or tampered authorization | Missing or inconsistent provenance and changed effective requirements fail closed. An ambiguous record is not granted authority. | [issue-contract] 180–190, 325–338, 785–810; [requirements] 390–405 | Input; Astra authorization | Must-pass |
| A05 | Duplicate or concurrent start | A repeat reconciles the same claim; conflicting claims cannot establish a competing contract. Central's claim tests are an analogue for exclusive execution, not a runner fence. | [issue-contract] 191–203, 585–610, 800–842 | Failure; Astra exclusive execution | Must-pass |
| A06 | Replacement after release | Stale, forged or unauthorized release evidence and an open competing PR do not authorize a replacement. Unknown branch-read failures differ from confirmed absence. Apply the generation fence at the controller/executor boundary. | [issue-contract] 668–688, 733–784 | Astra generation and supersession | Must-pass |
| A07 | Trusted requirements with a live hold | A frozen contract does not override a later owner hold. A published PR is preserved and held; it does not silently resume or promote. Sources exercise the hold decision rather than every transition. | [requirements] 412–439; [draft-ownership] 314–335; [router] 433–627 | Astra authority revalidation | Must-pass |
| A08 | Broken caller or dispatcher contract | Missing input, undeclared/missing secret, insufficient permission, dropped field and wrong payload type are legible preflight failures. Test static caller wiring if using a reusable workflow. | [caller] 55–79, 144–189, 243–253, 459–485, 543–552 | Input; Substrate feasibility | Must-pass |
| A09 | Issue text masquerades as configuration | Text cannot choose a different model, alter scope or mint an authoritative record; reject invalid configuration without executing it. Central tests two narrow surfaces. | [model] 78–87, 126–142; [review-recovery] 104–139 | Trust boundaries; Input | Must-pass |

## Sandbox, trusted execution and publication validation

| ID | Scenario | Invariant | Central source test | Spec section or gap | Disposition |
| --- | --- | --- | --- | --- | --- |
| T01 | Wrong working tree or moving checkout | Sandbox starts from the authorized repository and pinned commit; edits cannot alter the trusted Git state or capture base. | [snapshot] 20–63; [workflow] 436–454 | Trust boundaries; Astra sandbox | Must-pass |
| T02 | Foreign or drifted trusted automation | Publisher runs the resolved trusted code; wrong repository or mismatched revision stops before use. Central ref names and tag conventions are not requirements. | [trusted-checkout] 10–17; [trusted-version] 22–33 | Astra publisher; Substrate feasibility | Must-pass |
| T03 | Credentials cross trust domains | Sandbox has no publisher or reusable provider credentials; gateway uses only the assigned provider credential; no inherited checkout credential reaches execution. Central verifies selected credentials and no GitHub token in its agent step, not the stronger three-domain isolation. | [workflow] 448–467; [provider] 66–84; [publish-safety] 94–105 | Input; Astra trust domains | Must-pass |
| T04 | Candidate-controlled automation | Publisher credentials are available only to trusted code. A candidate event/ref or checkout cannot determine privileged executable code. Central's policy tests are static analogues. | [trigger-security] 52–90; [workflow] 469–528, 614–635 | Trust boundaries; Astra publisher | Must-pass |
| T05 | Untrusted Git execution during publish | Source-controlled Git settings cannot run code or read the token during authenticated operations. No persisted credential helpers or token-bearing remote URLs. | [publish-safety] 64–105; [workflow] 623–635 | Trust boundaries | Must-pass |
| T06 | Protected paths or changes to the gate | An ordinary candidate touching a protected path or trusted validator cannot publish; the protected root itself and renames from it are checked. | [validate] 121–155, 185–200 | Trust boundaries | Must-pass |
| T07 | Inspection confused with owner approval | Inspecting held changes cannot create publishable output. If owner handling is supported, exact paths and current approval are checked again before any privileged write. | [validate] 137–168, 438–458; [protected-proposal] 65–80 | Trust boundaries; Astra authority | Must-pass |
| T08 | Unsafe file type or repository metadata | Reject unsafe candidate-added links, submodules and repository-metadata paths before replay; a pre-existing symlink alone does not block an unrelated checkpoint. | [validate] 272–380; [checkpoint-resume] 268–290 | Trust boundaries; **gap:** unsafe path/type handling | Must-pass |
| T09 | Corrupt artifact or wrong binding | Incomplete metadata, wrong issue/branch/base, integrity failure or an unappliable change prevents publication and all pushes. Use the candidate format chosen by the substrate. | [validate] 381–437; [publish-safety] 107–126, 260–287 | Trust boundaries; **gap:** candidate provenance and integrity | Must-pass |
| T10 | Dirty, empty or divergent initial candidate | Never claim unexported changes as delivered or publish an empty initial implementation as complete. Preserve approved base and logical commit order; native updates are a separate transition. | [export] 79–152; [impl-lifecycle] 320–339 | Output contract | Must-pass |
| T11 | Binary change through the publication boundary | Central tests binary round-trip. Standalone v1 rejects unsupported formats and requires identical accepted text bytes after replay. | [export] 153–174 | **Gap:** supported change types and fidelity | Must-pass |
| T12 | Credentials in diagnostics or redaction failure | Redact literal dummy credential values even when they resemble patterns; missing keys must not corrupt output. Do not emit unsafe diagnostics if redaction or verification fails. This is log safety, not a diff secret scan. | [redact] 29–end; [provider] 92–104 | Trust boundaries; Failure; **gap:** diagnostic redaction | Must-pass |

## Branch, PR and ready promotion

| ID | Scenario | Invariant | Central source test | Spec section or gap | Disposition |
| --- | --- | --- | --- | --- | --- |
| P01 | First valid publication | Publish the task branch and a draft against the authorized target only. The default branch is not written and the executor never merges. | [publish-safety] 187–257; [workflow] 705–740 | Purpose; Output; Astra publisher | Must-pass |
| P02 | Existing PR or orphan branch | Confirm the authoritative branch/PR before writing. A duplicate rerun preserves it; recover a branch-only partial result only when provenance is established. | [impl-lifecycle] 159–180, 259–274, 313–318; [publish-safety] 328–347 | Failure; Astra one authoritative PR | Must-pass |
| P03 | PR-create response lost | Find the existing same-generation PR via authoritative reads and keep the branch; no second PR while the result is uncertain. | [publish-safety] 288–327 | Failure classification | Must-pass |
| P04 | Push verified through a lagging projection | Bounded reads may confirm the intended head through lag; a different head, closed PR or unreadable result cannot be treated as success. Central verifies the post-write read, not all ambiguous push cases. | [publish-recovery] 14–43 | Failure classification | Must-pass |
| P05 | Push lands but status publication fails | Record a pending reconciliation outcome; do not replay landed work. Transient retry is bounded and failure detail remains sanitized. | [publish-recovery] 44–60; [draft-ownership] 266–299 | Failure; **gap:** post-push status repair | Must-pass |
| P06 | Generated copy contains closing language | Trusted publication controls closing keywords. Neutralize generated references that would close unrelated issues; link the slice without closing it when completion is unverified. Central tests unrelated keyword stripping and the positive complete path, not partial-slice enforcement. | [publish-safety] 194–231, 551–557; [review-merge] 178–193 | Output contract | Must-pass |
| P07 | Completion signal on a different head or incomplete checkpoint | Only trusted completion on the current head can make the draft reviewable. The positive transition is ready before independent review; preserve the exact-head guard from Central. | [impl-lifecycle] 320–339; [branch] 635–745 | Output; Astra ready promotion | Must-pass |
| P08 | Owner deliberately restores draft; timeline unreadable | Respect the owner hold; ambiguous draft ownership must not be promoted by the executor. | [draft-ownership] 308–335, 527–539; [branch] 676–697 | Astra withdrawal; **gap:** distinguish owner draft from working draft | Must-pass |
| P09 | Ready transition fails or evidence becomes stale | Reconcile promotion against current authority and exact snapshot; a stale completion is a no-op. Repair a transient ready failure without rerunning successful inference. Central uses post-review evidence; carry over only transition safety. | [branch] 790–856 | Failure; Astra readiness and recovery | Must-pass |
| P10 | Clean base update races another update | Verify authoritative target and expected head, preserve existing history, and converge with zero inference. A stale head gets no write; test both rapid additive advances and an actual divergence. | [branch] 200–249, 471–482, 624–634, 967–1008 | Revision; Astra branch maintenance | Must-pass |
| P11 | Base rewind, deleted base or real conflict | Old/missing refs cannot authorize writes; distinguish clean, conflicting and unknown states on the exact pair. Report confirmed conflict and do not send it to inference in v1. | [revision-publish] 248–283; [branch] 538–623 | Revision; Astra no automated conflicts | Must-pass |
| P12 | Stacked or foreign base proposed | v1 uses the authorized default branch in the target repository. A PR head cannot become the base merely because it exists. | [stacked] 43–81; [export] 134–152 (branch safety) | Output; Astra default-branch target | Must-pass |

## Execution limits and model boundary

| ID | Scenario | Invariant | Central source test | Spec section or gap | Disposition |
| --- | --- | --- | --- | --- | --- |
| B01 | Agent reaches the local limit | The limit trips on the boundary, a valid final allowed step can succeed, and an earlier success stops the loop. Exercise actual timeout and checkpoint behavior with a fake agent. | [checkpoint] 52–end; [workflow] 283–336 | Execution bounds; Testing §1 | Must-pass |
| B02 | Command hangs or repeats | Bound command execution and stop repeated no-progress commands across attempts. Genuine source changes can justify a focused retry; an equivalent checkpoint commit cannot reset it. | [diagnostic] 32–54, 72–90 | Execution bounds; Failure | Must-pass |
| B03 | Unrelated check passes after a validation failure | A focused blocker clears only on relevant successful validation; changing the tree during a check is not proof for the final tree. | [diagnostic] 55–71, 91–115 | Output checks; **gap:** evidence freshness/attribution | Must-pass |
| B04 | Budget expires or pricing/limits are invalid | Enforce the bound and stop further calls. Unknown usage stays unknown and cannot credit the budget. Central's post-use ceiling and reporting tests are only partial evidence for pre-request reservation. | [spend] 33–78; [observe] 51–69, 178–end | Execution bounds; Astra budget | Must-pass |
| B05 | Untrusted metrics or incomplete telemetry | Sandbox cannot forge the authoritative accounting sink. Deduplicate known usage without treating absent jobs or malformed data as zero. Central's sink check is static. | [spend] 79–86; [observe] 25–83, 178–end | Astra budget and trust domains | Must-pass |
| B06 | Provider variant, tool continuation and auxiliary model calls | Honor the assigned model and permissions across the entire session; include tool follow-ups and auxiliary requests in per-attempt accounting. Central's opt-in local HTTP fixture proves routing for those calls, not budget enforcement. | [provider] 33–65, 105–end; [model-telemetry] 49–69, 94–end | Input; Execution bounds; Substrate feasibility | Must-pass |
| B07 | Malformed, incomplete or oversize stream | Intermediate or valid-looking partial text is not a successful completion; errors, missing terminal evidence and oversized output fail closed. Reviewer NDJSON is an analogue, not executor SSE coverage. | [review-stream] 57–101, 109–end | Execution bounds; Testing §1 | Must-pass |
| B08 | Actual stall versus a newly printed status | Identical failures and stale run IDs do not advance the progress clock. Report a bounded stall with attributable evidence. Central's test observes the state from outside the worker. | [liveness] 232–241; [invariants] 448–476; [failure-evidence] 26–79, 150–177 | Failure classification | Must-pass |

## Restart, cancellation and legible failure

| ID | Scenario | Invariant | Central source test | Spec section or gap | Disposition |
| --- | --- | --- | --- | --- | --- |
| F01 | Cancel after edits, before successful completion | Retain confirmed candidates and identify when no durable candidate exists. Wrong branch or unsafe candidate cannot resume. Incomplete work cannot advance the reviewable head. | [checkpoint] 1–50; [checkpoint-resume] 263–290; [revision-publish] 81–123 | Failure; Testing §1–2 | Must-pass |
| F02 | Resume same checkpoint through a rerun | Trusted exact-head checkpoint plus live authority allows resume within the original bound. Forged/mismatched records or exhausted allowance stop; accepted revision and implementation cannot write concurrently. | [impl-lifecycle] 209–257; [checkpoint-resume] 100–133, 166–197 | Failure; Astra fencing and budget | Must-pass |
| F03 | Resume verifies the checkpoint without new edits | Successful verification keeps the same commit SHA and existing PR, without inventing a change or trusting a zero-count artifact carrying extra changes. | [publish-safety] 435–557 | Output; Failure; **gap:** verified no-delta recovery | Must-pass |
| F04 | Competing checkpoint creation | Recovery cannot overwrite an already confirmed checkpoint, including a race after the read. Transfer the invariant to the chosen storage; auxiliary state is not a second delivery branch or PR. | [revision-publish] 81–151 | Astra exclusive execution; **gap:** checkpoint write fence | Must-pass |
| F05 | Cancel with work saved or with nothing saved | Recovery classifies the two cases distinctly; do not treat cancellation or an exhausted attempt as success. A controller-authorized replacement stays on the original generation and allowance. | [liveness] 1322–1419; [diagnosis] 117–147 | Failure; Testing §2; owner controller amendment | Must-pass |
| F06 | Duplicate, reordered or lost events around an uncertain write | An already confirmed operation is not repeated across restart; recover within a bound after observable state converges. Central exercises recovery dispatch, an analogue for publication and request intent. | [invariants] 224–367, 477–522; [liveness] 1733–1817 | Failure; Testing §1 | Must-pass |
| F07 | Rejected continuation versus unsolicited wake | Started authorized work fails visibly with a job-log reason. An unsolicited trigger is a legible no-op. Failure of the reporter cannot make the attempt green. | [workflow] 745–780; [notify] 34–123 | Failure classification | Must-pass |
| F08 | Missing or stale status evidence | A late blocker must not overwrite completed status; absent evidence is unknown. Preserve stage, cause and run identity on failures rather than substituting a notification result. | [impl-lifecycle] 275–311; [failure-evidence] 26–79; [diagnosis] 103–147 | Failure; **gap:** monotonic, attributable reporting | Must-pass |
| F09 | GitHub transient or rate-limited read/write | Wait/retry within a bound based on the affected operation; permanent/unknown failure is legible and a duplicated wake does not reset the wait. These are GitHub API tests, not provider model rotation. | [publish-recovery] 22–59; [throttle] 43–88, 89–156; [liveness] 1147–1187 | Failure; **gap:** API throttle repair | Must-pass |

## Revision and consumer CI

| ID | Scenario | Invariant | Central source test | Spec section or gap | Disposition |
| --- | --- | --- | --- | --- | --- |
| R01 | Stale, edited or forged reviewer evidence | Reconcile a wake-up against trusted reviewer output bound to repo, PR, authorized scope and exact head. Changed head, edited input or provenance mismatch fails before remediation. | [review-chain] 246–304; [handoff] 175–222; [review-event] 777–810; [revision] 78–121 | Revision; Astra authoritative output | Must-pass |
| R02 | Duplicate review wake-up or reservation | One active attempt per revision identity, with explicitly authorised replacement after failure. Reread current state on delayed or repeated wake-ups. Central tests reservation/de-duplication at reviewer and draft handoffs. | [review-event] 116–162, 304–319, 786–791; [draft-ownership] 237–265 | Revision; Astra dedupe | Must-pass |
| R03 | Only advisory findings or malformed action evidence | Do not start remediation on advisory-only text; blocking feedback is actionable only when authoritative and structured. Reviewer owns categorization. | [review-chain] 106–129, 246–304; [handoff] 223–end | Revision; Astra authoritative output | Must-pass |
| R04 | Multiline trusted feedback | Preserve all substantive feedback end to end; encoding or control characters cannot split the surrounding decision protocol. Central uses human comments as a transport fixture. | [revision] 122–169; [feedback] 65–105 | Revision; **gap:** lossless handoff and safe framing | Must-pass |
| R05 | Consecutive fixes and concurrent PR writer | Both accepted fixes extend the same PR history with no second PR; a changed remote head prevents stale publication. No ready-state force rewrite. | [revision-publish] 152–204 | Output; Revision | Must-pass |
| R06 | Failed publish or scope validation during remediation | Typed, bounded and attributable rejection reaches the next authorized attempt; untrusted agent output cannot impersonate trusted policy feedback, and repeated rejection ends visibly. | [revision-rejection] 96–194, 266–325, 373–end | Failure; **gap:** rejection evidence across attempts | Must-pass |
| R07 | CI fixes stray beyond the frozen slice | Evaluate candidate history and tree against the original authorized scope; an already polluted head or later issue edit cannot widen it. Missing baseline, malformed declarations and stale snapshots fail closed. | [remediation-scope] 25–60, 73–175 | Revision; Astra requirements identity | Must-pass |
| R08 | CI event for foreign, stale or held PR | Treat the event as a hint; verify ownership, exact head and live holds. An owner hold applied while CI settles stops dispatch. | [router] 381–627, 671–680; [ci-retry] 54–72 | Revision; Astra authority revalidation | Must-pass |
| R09 | Infrastructure or cancellation looks like a code failure | A rate-limited or cancelled dependency, unrelated failure, or stale job must not consume a coding attempt by itself. If rerun is triggered externally, it names the actual failed run and deduplicates. | [router] 182–361, 736–745; [ci-retry] 7–72; [failure-signature] 22–79 | Revision CI; **gap:** triage infrastructure vs code failure | Must-pass |
| R10 | Pending, inaccessible or stale checks appear green | Missing, pending or unreadable evidence is distinct from a passing check; a concurrent head move, unresolved conflict or active write prevents a false ready claim. | [remediation] 313–399, 400–514 | Output; Revision CI | Must-pass |
| R11 | Same CI problem survives several fixes | A pushed descendant or duplicate event does not replenish CI remediation allowance. Spent attempts remain spent and stop at the bound. Central's unrelated-head reset is not transferable across one generation. | [remediation] 191–244; [review-event] 372–386 | Execution bounds; Revision; owner controller amendment | Must-pass |
| R12 | Unsafe reuse of earlier green checks | Any reuse is for the proven exact head/base and authoritative job attempt. Same-named unrelated jobs, stale base and unknown lineage cannot satisfy coverage. Consumer CI owns execution. | [validation] 139–165, 201–300, 310–357 | Output checks; **gap:** evidence reuse semantics | Must-pass |
| R13 | CI never validates the first substantive push | An optimization for empty drafts cannot suppress checks for a non-empty push or unknown metadata. A real consumer must show the App-authored push wakes CI. | [validation] 90–138; [router] 717–735 | Astra consumer CI prerequisite; Testing §2 | Must-pass |
| R14 | Baseline QA modified to make evidence appear green | Where a consumer defines test registrations, a correction preserves still-valid coverage and verifies the replacement from the candidate tree. The executor must not own any particular test manifest format. | [remediation-scope] 299–423, 446–end | Revision fixes only; **gap:** protect consumer verification integrity | Must-pass |

## Release and cross-component canary evidence

| ID | Scenario | Invariant | Central source test | Spec section or gap | Disposition |
| --- | --- | --- | --- | --- | --- |
| C01 | Hosted happy path | Observe one attributable draft → ready PR, exact-head CI, clean independent review, native protected merge, downstream workflow and actual issue closure when the slice is complete. Each transition needs observable evidence. | [drill] 95–130, 181–226; [recipes] 92–139; [drill-notes] R1, R7 | Testing §2 | Must-pass (hosted; partner-owned transitions) |
| C02 | Hosted blocking review and cancelled attempt | Observe one actionable revision on the existing ready PR with preserved ancestry and no executor thread mutations. Cancel after durable state and verify resumption without a second PR or replenishment. | [revision-publish] 152–204; [invariants] 289–367; [drill-notes] R2, R4 | Testing §2; Astra revision | Must-pass (hosted; analogues) |
| C03 | Hosted fork or public-author refusal | Real events exercise the authorization boundary before secret preflight or inference; no publication. | [authorise] 62–75, 138–175; [router] 381–405; [trigger-security] 26–62 | Input; Testing §2 | Must-pass (hosted; analogues) |
| C04 | Canary evidence missing, stale or misattributed | Record immutable candidate and exact PR/head/base/run evidence. Missing, unclear or wrong-candidate evidence cannot pass; duplicate observations cannot inflate coverage. | [drill] 95–162, 227–275; [recipes] 92–106, 125–140 | Testing §2–3; Astra canary isolation | Must-pass |
| C05 | Real-model trial with incomplete telemetry | Paired trials must account for actual costs, failure/unknown denominators and observable quality; fixture success is not evidence of real-model convergence. | [observe] 25–83, 128–178; [reliability] 182–218, 357–379 | Testing §3; Astra Stage B; owner pool amendment | Must-pass (real model; reporting analogues) |

## Central expectations superseded or owned elsewhere

| ID | Scenario | Central expectation and standalone boundary | Central source test | Spec section | Disposition |
| --- | --- | --- | --- | --- | --- |
| O01 | Apply `ai-task`, move status, assign owner, or satisfy title dependency | Central admission rules choose eligibility; executor validates a supplied authorization. No label/status/dependency scheduler inside it. | [authorise] 77–121, 167–175; [impl-gate] 86–157, 208–241; [issue-contract] 204–275 | Purpose; Deferred; owner controller amendment | Obsolete |
| O02 | Dispatch a new claim or recover via watchdog | Central's watchdog/scheduler can mint admissions and queue repository-wide recovery. Preserve explicit failure reporting, not a shadow controller or a watchdog that masks executor failures. | [liveness] 1479–1520, 1541–1670; [decisions] 94–114 | Failure; owner controller amendment | Obsolete |
| O03 | Same-generation owner rerun after the limit | Central permits an owner dispatch to resume blocked work. The cited test does not establish a new aggregate budget. A standalone recovery may proceed only within the original allowance. | [impl-lifecycle] 237–250 | Astra budget and replacement | Obsolete |
| O04 | Default model, issue label selection or internal escalation | Central uses complexity/defaults, labels, variables and workflow-selected escalation. Executor uses the controller-supplied rung per attempt; absent configuration fails. | [model] 57–125, 145–178; [escalation] 30–end | Input; owner ladder and controller amendments | Obsolete |
| O05 | Fixed three-round review stop or same-head review re-serve | Those mechanics belong to Central's reviewer chain. Controller owns rung/total caps; executor consumes only its supplied per-attempt bound and dedupes actionable revision identity. | [review-cap] 13–end; [review-event] 320–371 | Astra revision; owner ladder amendment | Obsolete |
| O06 | Review and revisions on an automation draft | Central routes drafts to review, can redraft for revision and requires a passing review to promote. Standalone promotes once reviewable and revises in ready state. | [draft-ownership] 352–378; [branch] 91–123, 635–789; [publish-safety] 435–482 | Output; Astra ready promotion | Obsolete |
| O07 | Resolve fixed or obsolete threads | Central reviewer resolves prior reviewer threads. Executor updates work and supplies evidence; it must resolve neither reviewer nor human threads. | [review] 1768–1789 | Astra revision | Obsolete |
| O08 | Dispatch automated conflict fixes | Central has sticky conflict remediation reservations and publishes model-resolved two-parent merges. Executor v1 reports conflict; clean native branch updates remain applicable. | [branch] 336–410, 483–521; [revision-publish] 284–end | Astra branch maintenance | Obsolete |
| O09 | Advisory review may accept an open PR head as its base | Advisory review recognizes stacks. A standalone delivery branch has one authorized default-branch target. | [stacked] 26–42 | Output; Astra default-branch target | Obsolete |
| O10 | Direct merge, arming and post-merge issue closure | Central may perform these in separate jobs. Executor controls its PR's linking text but must never enable/bypass merge or directly close the slice. Hosted tests still observe partner lifecycle results. | [review-merge] 265–348, 631–659; [decisions] 69–76, 123–128 | Purpose; Astra boundary; Testing §2 | Obsolete |
| O11 | Fallback publisher credentials or a shared App | Central's optional App wiring and original spec's shared-App text are superseded. A dedicated, explicitly provisioned, no-bypass publisher is required. | [workflow] 729–736 | Input; Astra trust domains | Obsolete |
| O12 | General human-comment classification and owner redrive commands | Central accepts natural-language requests and command-specific redrive. This executor's automatic revisions consume authoritative reviewer/CI evidence; no general comment-command router is required. | [feedback] 31–64, 106–end; [redrive] 168–end | Revision; Astra wake-up semantics | Obsolete |
| O13 | Dependabot revisions, project setup bridges and optional graph context | Separate bot-PR adoption, Central-specific local action fallback, and optional graph injection are not the one-slice executor contract. Generic sandboxed tools remain in scope. | [dependabot] 52–end; [setup] whole suite; [graph-context] whole suite | Purpose; Input; Astra sandbox | Obsolete |

## Gaps

**Historical specification gaps:** The `gap:` annotations show where the original draft lacked precision. Issue #1 now supplies the decisions; use the standalone classification above to distinguish tests for those decisions from Central behavior being retired.

**In Central evidence:** the cited tests do not establish the following standalone requirements. Each is a must-pass gap at the named boundary; the links identify the closest evidence, not a matching test.

| ID | Missing coverage / test obligation | Spec section | Closest Central test |
| --- | --- | --- | --- |
| G01 | Reject stale/invalid planner entries, and repo/issue/generation/requirements/base/policy/budget identity mismatches, before inference. Exercise immutable principal IDs against same-looking names and recheck revocation at start, publish, revise, ready and recovery. | Input; Astra authority | [issue-contract] 325–338, 585–634, 733–810 |
| G02 | Inject crashes and concurrent/stale workers before inference, after acquiring execution rights, before publish and after ambiguous push or PR-create. Show a superseded runner cannot publish, and a restart recovers only the authoritative branch/PR for that generation. | Failure; Astra exclusivity | [publish-safety] 288–347; [revision-publish] 181–204; [invariants] 340–367, 477–487 |
| G03 | Reserve maximum liability durably before **every** provider call, including tool continuations and auxiliary calls; settle confirmed usage, retain unknown liability, enforce hard caps where available and prove restart/rung changes cannot refill allowance. | Execution; Astra budget; owner pool amendment | [spend] 33–86; [provider] 105–end |
| G04 | Prove the three trust domains and network allowlist with a real sandbox: no reusable credentials, no arbitrary egress, no privileged caches or candidate code in publication, and the dedicated App cannot bypass protection. Verify bootstrapping preserves consumer CI safety. | Trust; Astra trust domains and feasibility | [snapshot] 20–63; [workflow] 448–528; [publish-safety] 64–126 |
| G05 | Test every quantitative cap and its boundary (calls, tool invocations, turns, input/output, wall time, inactivity, cost), headroom over the internal wall limit and one source of limits across docs and implementation. Simulate provider silence, invalid/incomplete streams and terminal data for the chosen protocol. | Execution bounds; Testing §1 | [diagnostic] 116–139; [checkpoint] 131–end; [review-stream] 57–end |
| G06 | Test numeric patch/file-count caps and credential material in actual candidate diffs, including metadata or commit text if policy permits them through the boundary. Check `.github/`, rulesets and secrets configuration separately. | Trust boundaries; Testing §1 | [validate] 121–207, 381–437; [redact] 29–end |
| G07 | Test semantic prompt injection from issue text, repository files and model output: unauthorized label/scope/workflow actions have no side effects, generated mentions/control markers are neutralized, and rejection is logged without leaking the input. | Trust boundaries; Testing §1 | [model] 126–142; [review-recovery] 104–139; [publish-safety] 221–231 |
| G08 | Verify deterministic PR body for complete and partial slices: canonical link, acceptance mapping, trusted record of checks actually run, explicit unverified items, and no closing keyword on partial work. Clarify which trusted evidence permits the keyword without executor self-acceptance. | Output; Astra no self-judgment | [publish-safety] 194–231, 551–557; [review-merge] 178–193 |
| G09 | Prove ready-before-review and ready-state revision in one sequence, exact-head authoritative revision identity and charge-on-inference (not wake/admission), and zero thread-resolution mutations for any thread type. | Output; Astra revision | [branch] 635–745; [review-event] 116–162; [review] 1768–1789 |
| G10 | Prove controller transitions at exhaustion and non-convergence: five blocking verdicts or thread survival across three heads; one durable rotation/escalation, complete handoff packet, no own-work review on any rung, paid rung last, per-rung and total caps, no restart rollback. Clarify how the earlier repeated-finding stop and max-five-round text interact with the later ladder. | Owner ladder/pool; Astra revision | [escalation] 30–end; [review-cap] 13–end |
| G11 | Run the selected substrate's feasibility checks before paired real-model trials: capture runtime credential/accounting/publication evidence and show default stacking/fallback paths are disabled. Static workflow checks cannot certify the selected substrate. | Astra Stage A/B; owner substrate lean | [workflow] 448–528, 705–740; [provider] 105–end |
| G12 | Run separate hosted trials for isolation and migration/coexistence. Show Central and the new controller cannot claim or mutate the same generation, and capture real events for CI, review, merge, closure, cancellation and fork/public refusal. If using reusable calls, record installed resolution by trigger, rerun and changed head. | Testing §2–3; Astra canary and caller-resolution correction | [drill] 227–274; [recipes] 92–139; [caller] 590–647 |

[authorise]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-authorise.sh
[impl-gate]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-implementation-gate.sh
[issue-contract]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_issue_contract.py
[requirements]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_requirements_context.py
[draft-ownership]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_draft_ownership_semantics.py
[router]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/ci-remediation/test-router.sh
[caller]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_caller_compatibility.py
[model]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-model-selection.sh
[review-recovery]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_adversarial_review_recovery.py
[snapshot]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-snapshot-agent.sh
[workflow]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-workflow.sh
[trusted-checkout]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-verify-trusted-checkout.sh
[trusted-version]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-trusted-version.sh
[provider]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_openrouter_provider.py
[publish-safety]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-publish-safety.sh
[trigger-security]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_policy_trigger_security.py
[validate]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-validate-changes.sh
[protected-proposal]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_protected_proposal_lifecycle.py
[checkpoint-resume]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_checkpoint_resume.py
[export]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-export-changes.sh
[impl-lifecycle]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-implementation-lifecycle.sh
[redact]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-redact.sh
[publish-recovery]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-publication-recovery.sh
[review-merge]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_adversarial_review_merge.py
[branch]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_branch_lifecycle.py
[revision-publish]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-revision-publish.sh
[stacked]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_stacked_base.py
[checkpoint]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-checkpoint.sh
[diagnostic]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-diagnostic-guard.sh
[spend]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_spend_guard.py
[observe]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_delivery_observability.py
[model-telemetry]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_model_telemetry.py
[review-stream]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_adversarial_review_stream.py
[liveness]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_delivery_liveness.py
[invariants]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_lifecycle_invariants.py
[failure-evidence]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_failure_evidence.py
[diagnosis]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_delivery_diagnosis.py
[notify]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-notify-failure.sh
[throttle]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_throttle_recovery.py
[review-chain]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_adversarial_review_chain.py
[handoff]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_review_handoff_snapshot.py
[review-event]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_review_event_recovery.py
[revision]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-revision.sh
[feedback]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-feedback-classify.sh
[revision-rejection]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_revision_rejection_feedback.py
[remediation-scope]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_remediation_scope.py
[ci-retry]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-ci-retry.sh
[failure-signature]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_failure_signature.py
[remediation]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-remediation.sh
[validation]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_validation_eligibility.py
[drill]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_integration_drills.py
[recipes]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_integration_drill_recipes.py
[drill-notes]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/docs/integration-drill-recipes.md
[reliability]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_reliability_baseline.py
[decisions]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_decision_ownership.py
[escalation]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_escalation_model.py
[review-cap]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_review_loop_cost_cap.py
[review]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_adversarial_review.py
[redrive]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/tests/test_redrive.py
[dependabot]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-dependabot-artifacts.sh
[setup]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-consumer-setup-actions.sh
[graph-context]: https://github.com/r0w4n/central-ai-workflow/blob/3fa1a2d7bafc4257df84bf31208ef0262d4ad3e1/scripts/opencode-ai-task/test-graphify-context.sh
