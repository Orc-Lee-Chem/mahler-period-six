# Kernel and axiom checks

The dependency closure contains 1 local proof modules. The [Lean output](audit/types-and-axioms.txt) records 14 explicit theorems and 1 selected definitions or structures. Each recorded item was queried with #check and #print axioms. The list excludes automatically generated recursors. The allowed set consists of propext, Classical.choice and Quot.sound. See the [declaration inventory](audit/inventory.json) for each actual subset and [module receipts](audit/kernel.json) for source hashes and local replay dates. Some support modules were replayed in earlier builds. The query run covers the combined import graph.

Only the real-variable comparison lemmas in PhaseOrder are formal. The paper and the coefficient and disk computations are independent evidence.

The checker runs as a separate process with the same Lean kernel implementation. Neither a release signature nor external verification is implied. The reproduction command fresh additionally replays the designated root modules with their imported environments rebuilt by the checker.

## Fresh replay

[Recorded checks](audit/fresh.json) list the actual fresh entry points for this build. Each replays the imported proof graph. Earlier support-module receipt dates are retained separately. The sources and external arithmetic tables can be verified without relying on these records.
