# Audit — linear-programming-intro — 2026-06-03 (post-refine)

## Summary
- 0 errors, 2 warnings, 3 info

All DAG integrity and plan.yaml checks pass. One structural error (missing 2×2 systems prereq) was resolved by inserting node 06-solving-systems-2x2.

---

## Warnings

- [nodes/04-graphing-half-plane.md, 05-feasible-region.md, 07-corner-points.md, 08-objective-function.md: Sources] **Vague source: "Any Algebra 2 textbook."** Not actionable. Replace with a specific title or a specific Khan Academy unit name. Low priority — Khan Academy unit names provided alongside are sufficient for now.

- [nodes/08-objective-function.md: Metacog — Connection] **Weak cross-link.** The Connection check doesn't name `05 feasible-region` by node ID. All other Connection checks name specific nodes by module ID.

---

## Info / suggestions

- [nodes/01-graphing-a-line.md, 02-linear-inequality-one-var.md: Sources] Khan Academy unit names given without section anchors or URLs. Not blocking.

- [plan.yaml: node 07-corner-points] `tier: mixed`, but fluency exercises depend on 06 (solving systems). If 06 fluency isn't solid first, 07 will feel schema-heavy. Ensure 06 fluency is at floor before starting 07.

- [plan.yaml: node 06-solving-systems-2x2] Entry node (no prereqs) — can be worked in parallel with the 01→05 track from day 1. Recommend starting it alongside 02.

---

## DAG integrity — PASSED

- All 9 nodes in plan.yaml have corresponding `nodes/NN-<slug>.md` files (yes)
- All prereq/enables references resolve to existing node IDs (yes)
- DAG is acyclic (yes)
- Goal node `09-optimize-lp` is reachable from entry nodes (01, 02, 06) (yes)
- No orphans (yes)

## plan.yaml integrity — PASSED

- All required top-level keys present (yes)
- All nodes have id, prereqs, enables, tier, metacog (yes)
- All fluency_specs have topic, count, difficulty (node 09 correctly null) (yes)
- All tier values valid (yes)
- All metacog arrays include [explanation, transfer, connection] (yes)

## Node content — PASSED

- All 9 nodes have Prereqs, Enables, Sources, Fluency exercises (>=\3 or fluency-light), Schema-building (>=\2), Metacog with all three types (yes)
