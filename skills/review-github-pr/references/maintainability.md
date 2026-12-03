# Maintainability

Use for every changed implementation. Examine whether conditions are reachable in production, whether a simpler implementation would preserve the contract, and whether responsibilities sit with the right owner. Report defects with concrete risk; report nonblocking improvements only with a specific readability or maintenance benefit, never personal style preference alone.

## Conditions and production invariants

- For `if` conditions in or governing changed code, trace production callers, constructors, validation, stored data, and concurrent state changes to determine whether each branch can occur. A test-only state or an absent incident does not prove a branch unreachable; account for external callers and older persisted values.
- If a guard is proven unreachable under the current production contract, ask whether it merely repeats an invariant or silently masks its violation. Cite the invariant and call path. Suggest removing the branch, enforcing the invariant at its owner, or making a violation explicit. A redundant guard can be an `Info` simplification without a current runtime failure; raise its severity when it hides a reachable failure.
- Preserve defensive checks at genuine trust boundaries and fallback paths. Do not recommend removing a guard solely because normal inputs bypass it.

## Intent and boundaries

- Compare names and documentation with actual side effects, mutability, units, optionality, error categories, and domain meaning. A “validate” operation that writes state or a unit-ambiguous timeout can mislead callers; a merely different preferred name is not a defect.
- Check comments and public examples for contradictions with changed behavior. Missing rationale matters when an invariant, ordering constraint, or workaround becomes unsafe to maintain without it; comment density and TODO formatting alone are not automatic findings.
- Inspect placement and encapsulation when logic crosses ownership or layer boundaries. Explain which dependency, caller assumption, or invariant becomes harder to preserve.
- Additional exports, wrappers, or interfaces can be justified by consumers or test seams. Identify actual compatibility burden, hidden timeout/retry/transaction semantics, or coupling before requesting a smaller surface.

## Structure and duplication

- Compare changed logic with existing repository helpers and nearby implementations. Identify a better approach when it removes duplicated state or branching, preserves error and lifecycle semantics, or makes the production path easier to follow. Explain the trade-off rather than assuming fewer lines are better.
- Check whether each changed function or struct owns a coherent responsibility. Flag mixed persistence, orchestration, validation, or presentation concerns when the split obscures an invariant or forces callers to know another layer's internals. Suggest the smallest boundary change that resolves it.
- Extraction and abstraction depend on responsibilities and risk, not function length, nesting depth, or a fixed callsite count. Avoid replacing deliberate specialization with a helper that conflates distinct contracts.
- For positional data or primitive argument packs, check whether order/unit/polarity ambiguity can cause a concrete misuse; named types are one possible remedy.
- In changed maps, switches, registries, and test tables, inspect duplicate keys/IDs/cases for overriding, shadowing, or missing coverage. Compare both definitions and their effects.
- SQL tests differing in whitespace, case, quoting, or placeholder syntax may intentionally exercise lexical behavior. Do not normalize these distinctions away or infer redundancy without examining their assertions and purpose.
- Unrelated edits warrant concern when they introduce demonstrable risk or violate repository scope policy, rather than because a PR includes cleanup.
