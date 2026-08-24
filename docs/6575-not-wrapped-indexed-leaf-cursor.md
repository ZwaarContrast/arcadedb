# Issue #6575 - SelectExecutor.filterWithIndexesFinalNode() would build a wrong cursor for a NOT-wrapped indexed leaf

## Root cause

`SelectExecutor.filterWithIndexesFinalNode()` builds an index cursor for any leaf that has
`node.index` set, special-casing only an `or` parent (both sides must be indexed) and an `and`
parent (unique-index preference between siblings). It has no special case for a `not` parent.

`isTheNodeFullyIndexed()` walks through a `not` node the same way it walks through `and`/`or`
(`return leftIsIndexed;`), which sets `node.index` on the leaf under `not` exactly as it would for
an un-negated leaf.

Put together: for a where-tree shaped `NOT (a = 'x')` with a standalone index on `a`,
`filterWithIndexesFinalNode()` builds `node.index.get(new Object[]{"x"})` - a cursor of the
records where `a = 'x'` **is true**, i.e. the exact opposite of what `NOT (a = 'x')` should
select. `evaluateWhere()` then re-checks `NOT (a = 'x')` against each candidate and rejects every
one of them (they all satisfy `a = 'x'` by construction of the cursor), so the query silently
returns **zero rows** instead of "every record where `a != 'x'`".

## Affected components

- `engine/src/main/java/com/arcadedb/query/select/SelectExecutor.java`
  (`filterWithIndexesFinalNode()`)

## Reachability today

`SelectOperator.not` has no fluent entry point on the `Select` builder (no `.not()` method exists
on `SelectWhereLeftBlock`/`SelectWhereOperatorBlock`/etc.), and `Select.json()`'s
`parseJsonCondition()` - the only other path that can reach `setLogic(SelectOperator.not)` - is
only ever invoked from test code, not from any HTTP handler or wire-protocol module. So the buggy
code path is currently unreachable by any real client. It was spotted during code review on #6571
and filed proactively so it is not forgotten if either path (a future `.not()` builder method, or
`Select.json()` being wired into a handler that accepts client-supplied condition JSON) opens up.

Two existing hand-built-tree tests already probe adjacent `not` handling but do **not** cover this
defect:
- `Issue6565SelectIndexCandidateLimitTest.notLeafIsNeverTreatedAsExactlyIndexed` only asserts the
  `indexCandidateLimit` cap stays `-1`; it never asserts the returned cursor is `null`.
- `SelectCompositeIndexTest.compositeIndexNotUsedWithNotInTheConjunction` returns a `null` cursor
  only because neither property in that test has a *standalone* index - not because the code
  excludes leaves under `not`.

## Fix

`filterWithIndexesFinalNode()` now refuses to build a cursor for a leaf whose parent operator is
`not`, mirroring how `is_null`/`is_not_null` leaves are already excluded in
`isTheNodeFullyIndexed()`. This is the "simplest" of the two remediations the issue proposed
(refuse the cursor vs. build the complementary cursor shape) - `not` is not reachable today, so a
full-table-scan fallback is not a real-world performance regression, and it is the safe default the
issue author explicitly called out.

## Test

`SelectNotWrappedIndexedLeafTest` (new) builds the where-tree by hand (as the other two related
tests already do, since there is no fluent `.not()` yet) for `NOT (indexed-property = value)`
against a real indexed dataset and asserts:
- `SelectExecutor.lookForIndexes()` returns `null` (no wrong cursor is built, so execution falls
  back to a full scan).
- Running the select end-to-end (via a manually-assembled `not` tree evaluated by hand, since
  `SelectOperator.not.eval()` itself does not evaluate its subtree - see "Related but out of scope"
  below) is not required for this fix: the defect and the fix are both in the cursor-selection
  layer, which the `lookForIndexes()` assertion exercises directly and is the same technique the
  two adjacent existing tests already use.

Before the fix, the new test's `lookForIndexes()` assertion fails: a non-null cursor is returned,
wrapping the wrong "positive" cursor for the un-negated leaf.

## Related but out of scope

While tracing this, `SelectOperator.not.eval()` itself looks separately broken:

```java
not("not", true, 2) {
  @Override
  Object eval(final Document record, final Object left, final Object right) {
    return left == Boolean.FALSE;
  }
},
```

Unlike every other logic operator (`and`, `or`), it does not call
`SelectExecutor.evaluateValue(record, left)` to evaluate its child subtree first - it compares the
raw, unevaluated `left` field (typically a `SelectTreeNode` instance) against `Boolean.FALSE` by
reference, which is essentially always `false`. This means `not` is not just unreachable through
any fluent entry point today - even if reached (e.g. through `Select.json()`), it would not
evaluate correctly either. This is a pre-existing, separate defect from #6575 (which is scoped to
the index-cursor layer) and is not fixed here; it should be filed as its own follow-up before any
future work adds a fluent `.not()` entry point.
