# Relationship Contract worksheet

Use this compact record in a PR, issue, or architecture decision. Start with
one relationship that crosses a lifecycle, process, transaction, or trust
boundary, or whose invariant is difficult to explain.
The [canonical fields and procedure](../docs/02-relationship-design.md#21-the-eight-field-relationship-contract)
define the method; this worksheet is its fill-in form.

```text
Relationship: Source -> Target [cardinality]
Invariant: allowed outcome; forbidden outcome; when state must agree

Custodian:
Identity:
Coordinator:
Authorization:
  (if revocable: what happens when revocation arrives after an external
  effect has started? Cross-check with Failure.)
Access:
Horizon:
Execution:
  (if callbacks or reentry are possible: which coordinator guard or lock
  ordering applies?)
Failure:
  (late revocation: cancel, compensate, or record `unknown` and reconcile;
  state which, and who owns the follow-up.)

Evidence: mechanism, observed check, and reference
Open: unresolved decisions and assumptions
```

Write one operational sentence per field. Use `not applicable` with a reason,
or `not implemented` with the consequence; an empty authorization field must
not look like permission. Split a record when modes have different custody,
validity, or failure rules.

## Realization, when needed

| Language, runtime, store, or protocol | Selected mechanism | Check that supports it |
|---|---|---|
| | | |

Keep the relationship decision constant when comparing languages, runtimes,
stores, and protocols. Record mechanisms and their evidence afterward; an
interface name or storage feature is not a complete contract.
Add detail only for a consequential question: deletion and reuse, reverse
navigation, snapshot freshness, capacity, cancellation, or provider retention.

Delete the parenthetical prompts you do not need. Each is a prompt within an
existing field, not a ninth field.

Try one success and one counterexample before accepting the decision. Compare
with the [completed payment-recovery record](../case-studies/orders-payments/adoption/relationship-contract.md),
then capture the tradeoff in the [architecture decision](architecture-decision.md)
and review it with the [design review](design-review.md).

## Optional operational addendum

For an operationally significant relationship, add supplemental operational
checks only where the scenario requires them. They are not canonical
relationship fields (see [compact notation](../docs/02-relationship-design.md#22-compact-notation));
link each through `Evidence:` and the decisions it supports.

```text
Operational addendum (optional; assessed, not a canonical field):
  Correlation: how related events are traced across the boundary
  Bounds: queue/resource limit, owner, and behavior when the limit is reached
  Degraded: what callers observe when a dependency is slow or down
```

Record a gap explicitly if a check is missing. A trace identifier does not
confer permission, and a bound alone is not a complete resource or cost policy.
