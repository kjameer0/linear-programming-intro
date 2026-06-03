# Concept Graph

## DAG

```
01 graphing-a-line ─────────────────────────────┐
                                                 ↓
02 linear-ineq-one-var ──► 03 linear-ineq-two-var ──► 04 graphing-half-plane
                                                              ↓
                                                       05 feasible-region
                                                          ↙         ↘
                                             07 corner-points   08 objective-fn
                                                 ↑                   ↓
                                    06 solving-systems-2x2       ↗
                                                          ↘     ↗
                                                       09 optimize-lp  ← goal
```

Node 06 (solving 2×2 systems) is an independent entry node — it can be started at any time in parallel with the 01–05 track.

## Edge rationale

| Edge | Why the prereq is necessary |
|---|---|
| 01 → 04 | Graphing a half-plane starts from graphing the boundary line |
| 02 → 03 | The one-variable case builds the sign intuition and notation used in two variables |
| 03 → 04 | Shading requires knowing which side satisfies the inequality; learned by testing points |
| 04 → 05 | A feasible region is the intersection of multiple shaded half-planes |
| 05 → 07 | Corner points are vertices of the feasible region; you need the region first |
| 05 → 08 | The objective function is evaluated only within the feasible region |
| 06 → 07 | Finding corner points requires solving pairs of boundary equations simultaneously |
| 07 → 09 | The optimum always occurs at a corner; you need to find all corners |
| 08 → 09 | You need to know what you're optimizing and how to evaluate it |

## Fluency vs schema

- **Fluency-heavy** (01, 02, 03, 06, 08): automaticity frees working memory for the harder nodes
- **Mixed** (04, 05, 07): fluency needed but conceptual understanding is equally important
- **Schema peak** (09): no fluency drill — only end-to-end problem solving

## Parallel tracks

Node 06 (solving systems) is independent of the inequalities track (01–05). You can work both tracks simultaneously:
- Track A: 01 → [02 → 03] → 04 → 05
- Track B: 06 (standalone)
- Both merge at 07, then → 08 → 09

## Notes on AoPS Vol 1

AoPS Vol 1 (inequalities chapter) is a strong source for nodes 02 and 03. For nodes 04–09, use Khan Academy — AoPS Vol 1 does not cover graphical LP.
