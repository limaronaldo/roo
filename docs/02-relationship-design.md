# 2. Relationship design: from arrows to enforceable contracts

A diagram shows connectivity. A Relationship Contract describes what each
connection permits, retains, and risks. This chapter is the **canonical
definition** of the ROO contract, compact notation, and adoption procedure.
Other chapters apply it; they do not define alternative versions.

Write a contract when a relationship crosses a **lifecycle, process,
transaction, or trust boundary**, or carries an invariant whose coordinator is
unclear. A plain local value with no consequential boundary rarely needs its
own worksheet. Split a contract when access modes have different obligations.

## 2.1 The eight-field Relationship Contract

First name the scenario, relationship/cardinality, allowed and forbidden
outcomes, and the invariant's observation boundary. Then answer these fields:

| Field | Compact key | Required question |
|---|---|---|
| Owner / resource custodian | Custodian | Who retains the state or resource, and who releases it? |
| Stable identity | Identity | What identifies the target across replacement or restart, with what scope, version, reuse, and deletion rules? |
| Invariant coordinator | Coordinator | Which operations and component preserve the invariant when state changes? |
| Authorization | Authorization | Which principal may request each operation, under what policy and revocation rule? |
| Access regime | Access | What may be observed, resolved, changed, copied, shared, or transferred, and which aliases are allowed? |
| Validity horizon | Horizon | When does access expire or an observation become stale in memory, business lifecycle, or freshness terms? |
| Execution domain | Execution | Where are overlapping operations coordinated, including suspension, reentrancy, processes, and transactions? |
| Failure boundary | Failure | Which effects survive rejection, cancellation, or partial failure, and who retries, reconciles, or compensates? |

Custody retains a resource; coordination protects a rule; identity recognizes
an entity; authorization permits a principal to act. Even when one component
fills all four roles, record them separately. Capability possession, a mutable
borrow, and knowledge of an ID are not substitutes for a caller policy.

Use `not applicable` with a reason or `not implemented` with its consequence.
An unknown field is an open design issue. Evidence and assumptions accompany
the eight decisions; they are not additional relationship fields.

**Change from v0.1.0:** the first edition used seven fields and grouped coordination with
caller permission under “Mutation authority.” This edition splits those roles.
The tagged first edition remains available with its original wording.

## 2.2 Compact notation

Use this one-line-per-field format in a PR or ADR. These keys map directly to
the table above; they are review text, not executable syntax.

**Local example.** The first contract is deliberately local: no principal,
process, or external effect crosses its boundary.

```text
Relationship: Order -> LineItem [0..n]
Invariant: positive quantity; one currency; checked total
Custodian: Order retains line values until removal or order release
Identity: line identity is local to its order; no independent lifecycle
Coordinator: Order.add/remove/reprice validates before installing changes
Authorization: caller policy is outside this local example and must be supplied
Access: callers read line views; mutation passes through Order operations
Horizon: views end with the operation; submission freezes commercial facts
Execution: one loaded-order coordinator; durable writers need store coordination
Failure: reject an invalid candidate without changing the order
Evidence: private representation, runtime validation, and invariant tests
Open: revisit identity if returns or fulfillment require independent line tracking
```

**Why the notation is review text.** Compact notation is intentionally a
lightweight artifact that an engineer or a CI job can read in a PR or ADR, in
any language, without tooling. ROO does not define an executable grammar or
schema (for example EBNF or JSON Schema) for it. A parsed record would invite
checking the shape of an answer instead of its truth, would tie the method to
one toolchain, and could be mistaken for evidence that the code agrees with the
contract. The structural checks that exist are small:
[`scripts/check_vocabulary.py`](../scripts/check_vocabulary.py) rejects retired
contract labels, and the [worksheet](../templates/relationship-contract.md)
provides a blank form with the eight fields in order. Neither establishes that a
decision is correct for the implementation.

**Worked contract with caller authorization, suspension, and partial failure.**
The local example leaves Authorization to its caller. The next contract crosses
a process and trust boundary: an `Order` asks a payment component to place a
hold and capture funds under a caller's revocable permission, the caller's task
suspends while an external provider responds, and the provider's outcome can be
unknown. All eight decisions are filled; Invariant, Evidence, and Open
accompany them. The limits and values are teaching assumptions, not a
production payment design.

```text
Relationship: Order -> Payment [1..n]
Invariant: at most one captured charge per approved attempt; Order never shows
  "captured" without a recorded provider confirmation; an unknown outcome is
  never presented as success or as failure
Custodian: the payment component retains attempt state, provider correlation,
  and audit entries through the reconciliation window and the stated
  post-window audit/refund retention period; Order retains only
  PaymentAttemptId and a status observation
Identity: PaymentAttemptId, scoped to one OrderId and stable across retry and
  restart; never reused after deletion; provider reference recorded once known;
  the amount snapshot names the Order version it was taken from
Coordinator: only the payment component's submit/capture/cancel/refund/reconcile
  operations write attempt state; Order status changes by conditional update on
  Order version
Authorization: principal role "order approver" (refund: "payment operator")
  under the policy owned by the deploying service's identity provider; checked
  when the command is created and rechecked after any pre-dispatch suspension
  or queue wait, strictly before the attempt is durably persisted as
  "unknown/pending" and dispatched to the provider; revocation observed before
  dispatch rejects the command and installs nothing; revocation observed after
  dispatch does not undo or discard the provider request and is handled under
  Failure; the staleness bound of the policy source is stated, because a
  revocation not yet visible cannot be enforced
Access: Order sends an owned command (OrderId, Order version, amount, currency,
  attempt id); the payment component returns a status view; no guard or
  mutable Order reference is held across the provider call
Horizon: the command is valid for its Order version until the pre-dispatch
  permission recheck and durable attempt persistence; once dispatched, the
  persisted attempt record (not the caller's command) governs reconciliation
  and post-dispatch handling; a status view is stale once the attempt version
  changes or the reconciliation window ends; attempt records outlive the
  reconciliation window through the audit/refund retention period
Execution: local guards are released before any queue wait or provider call
  (an async await or a process hop); after a pre-dispatch wait, recheck Order
  version and Authorization before persisting the attempt as "unknown/pending"
  and calling the provider; once the attempt is persisted and dispatched,
  resuming from the provider call records the confirmed outcome or retains
  "unknown/pending" under the persisted attempt (never discarding a confirmed
  or uncertain remote effect on Order-version drift or caller revocation) and
  routes any post-dispatch revocation through Failure; the attempt row is
  coordinated by the payment store, not by a loaded Order
Failure: validation or revoked-before-dispatch rejects without effects; the
  payment component durably persists attempt intent as "unknown/pending" under
  its reconciliation key (attempt id, plus provider reference once known)
  before calling the provider, so a timeout, lost response, or crash leaves
  that durable record for a reconciler that queries the provider until a
  terminal state; revoked-after-dispatch records "revoked-after-dispatch"
  without discarding the provider effect, requests cancellation or void if the
  provider supports it, otherwise schedules a compensating refund, and appends
  an audit entry (principal, revocation time, dispatch time, attempt id);
  dropping the local task or lock rolls back nothing remote
Evidence: executable revocation traces for the order-approval case live in the
  authorization case study; provider deduplication, store atomicity, and
  policy-source latency are unverified assumptions here
Open: provider cancellation semantics after capture; who may override a
  revoked-after-dispatch hold; exact post-reconciliation archival/retention
  duration
```

This worked contract is review text, not a proof. The
[worksheet](../templates/relationship-contract.md) provides a blank form.
A complete [payment-recovery example](../case-studies/orders-payments/adoption/relationship-contract.md)
records the decision before its implementation mappings. The [design case](../case-studies/orders-payments/DESIGN.md) introduces the states and failure outcomes without a toolchain.
Add longer explanations only where a consequential tradeoff needs them.

The [authorization design case](../case-studies/orders-payments/authorization/DESIGN.md)
defines a caller-permission policy with revocation after observation but before
execution. Under that policy, an earlier observation cannot authorize a later
order approval. The [laboratory](../case-studies/orders-payments/authorization/README.md)
provides implementation and test evidence for that narrower scenario; this
chapter does not claim that those traces exercise the post-dispatch revocation
or reconciliation branches above, which remain unverified design text until a
check is linked.

**Operational addendum.** For operationally significant relationships, record
scenario-specific requirements for diagnostic correlation, queue/resource
bounds, and degraded service behavior. Link a relevant protocol, limit, owner,
and observed check through the contract's decisions and Evidence; record a gap
explicitly if the current vocabulary cannot express it. These are additional
requirements to assess, not three new canonical fields: the eight canonical
fields run from `Custodian` to `Failure`, and an optional `Operational addendum:`
block sits beside `Evidence:` and `Open:` without becoming a ninth, tenth, or
eleventh field.

```text
Relationship: Order -> Payment [1..n]
Custodian .. Failure: the eight decisions, as in the worked contract above
Evidence: ...
Open: ...
Operational addendum (optional; assessed, not a field; values illustrative):
  Correlation: attempt id and request id appear in logs and provider calls;
    they carry no permission
  Bounds: at most 32 queued payment commands per Order shard; a full queue
    rejects new commands with an explicit "busy" result
  Degraded: provider unavailable -> keep attempts "unknown/pending", accept no
    new capture, show "payment pending"
```

[Tracing and backpressure precedents](../research/literature.md#s67--tracing-and-stream-backpressure)
provide mechanisms, not universal coverage. A trace identifier does not confer
permission, and backpressure alone is not a complete resource or cost policy.

## 2.3 The six-step decision procedure

1. **Describe the scenario.** Name the allowed result, forbidden result, relevant
   failure, and state that must agree at a specified observation boundary.
2. **Triage the relationships.** Select lifecycle, process, transaction, and
   trust crossings; separate modes whose obligations differ.
3. **Complete the contract.** Answer all eight fields before selecting types,
   pointers, class hierarchies, locks, or queues. Record unknowns explicitly.
4. **Choose realizations.** Map the decisions to each language, runtime, store,
   and protocol. Compare alternatives against the same invariant.
5. **Check a counterexample.** Try deletion, stale state, duplicate request,
   cancellation after an external effect, or competing updates. Revise the
   contract if the boundary cannot preserve its promise.
6. **Record evidence and decide.** Link checks actually observed and unresolved
   assumptions; accept the tradeoff with its scope or leave the decision open.

A representation decision follows the contract. Compare policies before
selecting language or storage mechanisms:

| Requirement | Relationship policy | Cost or limitation to examine |
|---|---|---|
| Part exists only inside its whole | Whole retains and controls parts | Removal must preserve the whole's invariants |
| Read during one operation | Temporary observation | Provider retention, hidden effects, and freshness |
| Exclusive local update | One updater during the operation | Local exclusivity and caller permission are separate |
| Independent entity or graph edge | Resolve identity through its custodian | Missing targets, reuse, permissions, and versions |
| Independently retained observation | Retain a detached snapshot | Memory independence does not preserve freshness |
| Transfer to another coordinator | Transfer command custody | Rejection, cancellation, and acknowledgement |
| Shared retained data | Define retention and permitted changes | Aliasing, synchronization, cycles, and release |
| One mutation coordinator | Submit commands to a defined execution domain | Capacity, delivery, shutdown, and recovery |

The [Rust mapping](rust-relationship-mapping.md#candidate-representations)
provides concrete language candidates. [Technology selection](technology-selection.md)
asks the corresponding questions about runtimes, stores, and protocols.

## 2.4 Worked commerce relationship matrix

Assume a small ordering application, one currency per Order, local validation before persistence, and an external payment provider.
LineItems belong to one Order; Customers and Payments have independent durable identity.
The table below records illustrative caller-authorization boundaries for the
cross-service edges while leaving `Order -> LineItem`'s caller policy outside
the local example; concrete operation/revocation rules belong to the deploying
service's policy (the separate [authorization design case](../case-studies/orders-payments/authorization/DESIGN.md)
is one reference policy, not a prerequisite or universal requirement for every
domain model; see §2.7).
A submitted order retains commercial snapshots needed to explain its historical total.
Events are immutable descriptions of committed transitions, copied or transferred to consumers.
These are teaching assumptions, not universal commerce rules or a production payment design.

| Relationship | Custodian / Identity | Coordinator / Access | Authorization | Horizon / Execution | Failure / Consistency |
|---|---|---|---|---|---|
| Order → LineItem | Order owns item values; line ID local to Order if needed | Order coordinates mutation; callers get shared views | Caller policy supplied outside this local example | Until removal or release; commercial data frozen at submission; local operation | Reject invalid quantity/currency/overflow before installing change; persist aggregate consistently |
| Order → Customer | Order owns CustomerId and checkout snapshot; customer store owns customer state | Customer service mutates Customer; Order resolves a read view | Principal must be permitted to read customer data; checked at resolution | ID may outlive any loaded Customer; snapshot is intentionally historical | Missing/deleted customer has explicit policy; no automatic cascade from Order deletion |
| Order → Payment | Order retains PaymentId/status observation; payment component owns attempt state | Payment component controls payment hold (pre-auth)/capture/refund; Order requests commands | Principal role permitted per operation; rechecked after suspension and before dispatch; late revocation handled under Failure | Separate lifecycles; calls can cross tasks/processes | Timeout may mean unknown provider outcome; reconcile using stable attempt identity; revocation after dispatch needs cancellation, compensation, or `unknown` plus audit trail |
| Payment → Order | Payment stores OrderId and agreed amount snapshot | Lookup or message; no unrestricted mutable back-reference | Caller-policy decision boundary stated per command; a stored OrderId confers no permission | Durable correlation; order-status updates coordinated by the owning order store/coordinator | Reject amount/version mismatch; handle missing Order according to retention policy |
| Order → Event | Order operation produces event value; outbox/log takes custody if persisted | Event payload fixed after construction; publisher has delivery capability | Publishing is the service's own permission; event content grants readers nothing | Event retention independent of loaded Order | State and outbox require a real transaction if atomicity is claimed; duplicate delivery needs consumer policy |
| Event → Customer/Order/Payment | Event owns copied IDs and minimal necessary facts | Consumer resolves through its own API or uses historical facts | Consumer's own principal and policy apply on resolution | Durable fact, potentially stale relative to current state | Missing entity is representable; replay does not imply permission to repeat the original effect |

In this chapter `Authorization` means caller or principal permission only. The
payment gateway's own operations are called payment hold (pre-auth), capture,
and refund so that the two meanings do not collide.

The matrix shows why Customer navigation needs an access contract and why Payment need not be an Order-controlled mutable child.
Independent retention and failure semantics often make IDs and messages more accurate than long-lived pointers.
In a purely local application with no independent payment lifecycle, an owned Payment value may instead satisfy the actual requirements.
Record the requirement before adopting the teaching model.

An illustrative submission protocol is:

```text
load Order at version v
resolve an authorized Customer view and create needed checkout snapshot
validate Order and calculate checked total
persist submitted Order + payment-attempt request atomically, if supported
send payment request with stable attempt identity
record confirmed result or explicit unknown/pending outcome
publish committed transition events through the delivery mechanism
```

This is pseudocode for responsibilities, not a guarantee supplied by the lab.
Without a transaction joining the persisted Order and request record, there is a failure gap.
Without provider support and a defined deduplication policy, a stable request key alone cannot guarantee one charge.
Local memory mechanisms do not close those store or provider failure gaps.

## 2.5 Cycles and graphs

A cyclic domain graph does not require mutual resource retention. Navigation
can use identity lookup, checked handles, or links whose targets may expire.
If both ends retain each other, specify how the cycle terminates and resources
are released. The [Rust mapping](rust-relationship-mapping.md#cycles-suspension-and-cancellation)
examines concrete reference-counting and handle mechanisms.

When a store reuses positions, a bare position can name a replacement entity.
A checked handle may include store identity, position, and generation. Define
validation, exhaustion, serialization, and missing-target outcomes; a local
handle is not automatically a durable identifier.

Deletion also needs an edge policy: reject while referenced, remove incoming
edges, retain a tombstone, or allow a representable missing target. Memory-safe
lookup can still violate a business rule. Specify traversal limits, cycle
detection, and overlapping mutation where the graph requires them.

## 2.6 Lifecycle boundaries are not transaction boundaries

A business lifecycle defines when a participant may exist or change. A local
resource scope defines retention in one execution. A transaction defines which
changes become visible together under an actual storage contract. Align them
only when the implementation makes that alignment true.

Releasing a loaded Order does not delete stored state or undo a provider
charge. Exclusive local access does not coordinate another process updating
the same order. Choose a durable coordination protocol for that boundary.

For a rejected transition, state whether the original input is returned,
retained unchanged, partially changed, or consumed. If repair and retry are
required, preserve enough state to support them. A detached candidate can keep
validation separate from installation; the store must still establish its
claimed commit behavior.

## 2.7 Suspension, concurrency, and reentrancy

At each wait or handoff, identify retained state, active guards, and capabilities.
An operation may remain memory-valid while its business facts or permissions
change. Revalidate at the boundary named in the contract.

Keep slow external work outside local guards when the design permits it.
Holding a guard across external work requires a latency, cancellation, and
contention policy. Cancellation can end local execution after a remote effect
succeeded; retain and recover an explicit uncertain result.

A lock coordinates only participating access. Specify lock order and callback
reentrancy. A sequential coordinator still needs policies for queued work,
retries, shutdown, and partial external success. Platform threading and async
rules belong in the [implementation guides](implementations.md).

**Worked reentrancy scenario (illustrative; not implemented in this repository's laboratories).**
An `Order` notifies a status listener (a webhook or callback) when it is
approved. The listener reacts by calling back into the same `Order`, for
example to cancel it. The unsafe design invokes the listener while the
coordinator's guard or exclusive mutable access is held. With a non-reentrant
lock the callback deadlocks. With a runtime exclusive-borrow check (see the
[Rust mapping](rust-relationship-mapping.md) and
[concept atlas](03-concept-atlas.md#reentrancy-under-guards-and-callbacks))
conflicting re-entry is rejected or panics rather than exposing partial state.
With a reentrant lock or unguarded shared alias the callback proceeds and can
observe a half-installed transition; on any path that proceeds without
revalidation, it may also act under a permission that was revoked after the
original request. The safe pattern extracts an owned event, releases the guard,
and delivers the callback only after the state commit; a re-entering call is a
new operation that revalidates version and permission.

Illustrative protocol sketch and worked contract (design text, not compiled
code or observed laboratory evidence):

```text
unsafe: lock Order -> install transition -> call listener(order) while locked
        -> listener calls Order.cancel -> deadlock, runtime exclusive-access
        rejection, or partial-state observation (reentrant/unguarded)
safe:   lock Order -> validate + install transition -> build owned event ->
        unlock -> deliver event (or queue it) -> listener calls Order.cancel
        as a new operation -> lock -> revalidate version + permission

Relationship: Order -> StatusListener [0..n]
Invariant: a listener sees only committed order transitions; a re-entering
  call revalidates the current version and caller policy
Custodian: Order retains mutable domain state; the outbox/dispatcher retains
  the owned event snapshot until delivery
Identity: OrderId plus a monotonically ordered transition sequence
  (transition_seq) identify each published event
Coordinator: the Order coordinator commits the transition first and increments
  the version; a re-entering operation re-enters from the top under the
  coordinator lock
Authorization: the dispatcher holds the publish capability; any re-entering
  command (for example Order.cancel) checks current caller policy before
  acting
Access: the listener receives an owned event snapshot; no Order alias and no
  guard crosses the callback boundary
Horizon: the snapshot reflects the committed transition only and is stale
  against any subsequent transition; it ends at delivery or outbox retirement
Execution: the transition commits under the Order coordinator; the guard is
  released before any callback; a re-entering request is queued or run as a
  new coordinator operation
Failure: listener failure or panic never rolls back a committed transition;
  undelivered events stay with the outbox or are recorded as unknown; a
  re-entering call with a stale version or revoked principal is rejected
Evidence: illustrative required checks (not implemented in this repository's
  laboratories; none of StatusListener, transition_seq, Order.cancel, or
  callback reentrancy is exercised in src/ or case-studies/): reentrancy test
  (listener calls Order.cancel after approval) with no deadlock; stale-version
  and revoked-principal rejection tests; review of the guard-release point
Open: atomic commit between Order transition and outbox enqueue; listener
  retry/backoff and dead-letter policy; executable reentrancy verification in
  a concrete runtime
```

Reentrancy is acceptable under a guard only when the protocol says so. In that
case the contract names which operations may re-enter and which state they may
observe.

For authorization, name the principal, operation, policy, decision point, and
ordering with revocation. Revocation follows one of two regimes, depending on
when it is observed:

1. **Before the external call or state commit.** Abort or reject the operation
   without applying the transition. Nothing remote has happened, so no
   compensation is owed.
2. **After an external side effect was initiated or committed remotely.**
   Dropping a local lock, cancelling the local task, or rolling back local
   state does not undo the remote effect. The relationship's Failure boundary
   must define the handling: a cancellation request, a compensating action, or
   an explicit `unknown`/reconciliation state, together with an audit trail of
   the principal, the revocation time, and the dispatch time.

Which regime applies depends on when the checker could observe the revocation.
A revocation that has not yet reached the policy source cannot be enforced, so
state its staleness bound under Authorization. State what an earlier
observation permits, what an accepted operation may finish after revocation,
and how recovery is authorized. Rechecking every local transaction is one
[reference policy](../case-studies/orders-payments/authorization/DESIGN.md),
not a universal requirement imposed by the method.

## 2.8 The evidence ledger for invariants

Attach evidence at the boundary enforcing the claim. Keep language checks,
runtime checks, storage guarantees, protocol behavior, and human review
separate. Unverified expectations remain assumptions.

| Claim | Enforcement boundary | Evidence and unresolved assumptions |
|---|---|---|
| Access ends with a declared scope | Language/runtime API | Applicable static or runtime checks; unsafe escape paths |
| Only legal transitions are exposed | Domain API | Encapsulation review and allowed/rejected transition tests |
| A handle identifies its original target | Custodian lookup | Scope, generation/reuse checks, and exhaustion policy |
| Overlapping updates preserve the invariant | Actual execution/store coordinator | Controlled competing-update scenarios and coordination contract |
| Revocation orders with protected effects | Policy/effect decision boundary | Observation/revocation/execution scenarios and retained-effect checks |
| Recovery does not add another charge | Durable intent and provider boundary | Original fingerprint, provider lookup/deduplication contract, failure scenarios |
| State and event become visible together | Selected commit boundary | Documented atomicity plus failure/restart evidence |

The [Rust evidence mapping](rust-relationship-mapping.md#rust-evidence-and-its-boundary)
shows what a particular compiler can contribute. A successful compilation or
selected test is evidence for its checked property and candidate, with its
stated limits. It cannot certify unrelated storage, policy, or remote behavior.

## 2.9 Review exit criteria and open questions

### Check the decisions together

A persisted custodian and a short-lived read view are compatible: retention
and access freshness describe different things. Look for a conflicting
promise, not merely different intervals or different named participants.
For example:

- If Failure promises reconciliation for 30 days but Custodian deletes the
  only attempt record after one day, recovery lacks the information it needs.
- If Identity permits key reuse after deletion but Access accepts an old
  handle without a version/generation check, it can resolve a replacement as
  the original entity.
- If Authorization promises revocation before a transition takes effect but
  Execution checks permission only on an earlier snapshot, identify the
  coordination or revalidation that makes the promise true.
- If Authorization promises revocation but the operation has already started an
  external effect, apply the two regimes from section 2.7: reject before the
  effect; after it, require Failure to name cancellation, compensation, or an
  `unknown` state with an audit trail. A promise to "roll back" a remote effect
  by dropping local state contradicts both.

For each important invariant, trace the decision to its realization, an
observed check, and any remaining assumption. Check related contracts together:
several locally plausible records can still permit a global invariant to fail
or a workflow to stop making progress. Manual review can expose such conflicts;
ROO supplies no automatic composition or conflict detector.

#### Multi-contract composition and workflow progress checklist

Apply this to chained relationships such as `Order -> Customer`,
`Order -> Payment`, and `Order -> Event`. It is a review aid, not a validated
procedure.

- **Cross-contract invariants.** Name each invariant that spans contracts (for
  example, a submitted order has one live payment attempt and one committed
  submission event). Identify which Coordinator enforces each part; no part
  may lack a coordinator or have two that do not agree.
- **Handoffs.** For each edge, state what passes to the next contract:
  - Custodian: who retains the data or command after handoff;
  - Identity: how OrderId, PaymentAttemptId, and any provider reference map
    to one another across retry and restart;
  - Authorization: which principal's permission is carried or re-established,
    and that the downstream contract does not widen it;
  - Horizon: that the age or version bound of a handed-off observation fits
    the downstream retention and expiry;
  - Failure: which side retries, reconciles, or compensates.
- **Revocation chain.** Trace a revocation from the caller through
  `Order -> Payment` to `Order -> Event`. Before dispatch, nothing downstream
  changes. After dispatch, the payment contract holds the cancellation or
  compensation, Order status reflects it, and emitted events describe it
  without granting consumers permission to repeat the effect.
- **Compensation chain.** Each compensating action names its principal (a
  system role is not the revoked caller), is safe to repeat, has its own
  Failure rule, and does not trigger a further compensation cycle.
- **Unknown outcomes.** Every `unknown/pending` state has an owner, a durable
  reconciliation key, a deadline, and terminal states. Neighboring contracts
  say how they treat it (for example, no "paid" event while pending).
- **Workflow progress.** For every non-terminal state, name the operation or
  event that moves it forward and who invokes it. Check that no two contracts
  wait on each other, and that the reconciliation window fits within the
  retention the Custodian promises.

### Exit criteria

A relationship is ready for implementation when all eight fields have concrete answers and important invariants have named enforcement mechanisms.
A relationship is ready for production only after its real persistence, authorization, execution, and failure assumptions have been verified in that environment.
This edition's local lab cannot establish those production properties.

Distinguish two levels of readiness. **Per-relationship readiness** is the
test above applied to one contract. **Workflow-level readiness** additionally
requires the composition checklist: cross-contract invariants have coordinators,
handoffs preserve Custodian, Identity, Authorization, Horizon, and Failure,
revocation and compensation chains terminate, and no `unknown` outcome is
stranded. Per-relationship readiness does not imply workflow-level readiness.
Manual review (optionally assisted by a separate reviewer or model role) can
help expose cross-contract conflicts, without guaranteeing detection or proving
composition or liveness; ROO provides no automatic composition checker.

Open evaluation questions include how much notation teams will maintain, how contracts should evolve with schema versions, and which review metrics predict reduced defects.
The initial convention is to document significant relationships rather than every scalar field, and to update their contracts when custody, coordination, authorization, or failure behavior changes.
Evaluate ROO by whether another engineer can predict an operation's effects and failure outcomes from the contract and API.
Use that evaluation to improve the method without claiming that compilation alone validates the architecture.
