# Concept Graph

## DAG

```
01 graphing-a-line ─────────────────────┐
                                        ↓
02 linear-inequality-one-var ──► 03 linear-inequality-two-var
                                        │
                                        ↓
                                 04 graphing-half-plane
                                        │
                                        ↓
                                 05 feasible-region
                                      /   \
                                     ↓     ↓
                            06 corner-points   07 objective-function
                                     \         /
                                      ↓       ↓
                                  08 optimize-lp  ← schema peak
```

## Edge rationale

| Edge | Why the prereq is necessary |
|---|---|
| 01 → 04 | Graphing a half-plane starts from graphing the boundary line |
| 02 → 03 | The one-variable case builds the sign intuition and notation used in two variables |
| 03 → 04 | Shading requires knowing which side satisfies the inequality; learned by testing points |
| 04 → 05 | A feasible region is the intersection of multiple shaded half-planes |
| 05 → 06 | Corner points are vertices of the feasible region; you need the region first |
| 05 → 07 | The objective function is evaluated only within the feasible region |
| 06 → 08 | The optimum always occurs at a corner; you need to find all corners |
| 07 → 08 | You need to know what you're optimizing and how to evaluate it |

## Fluency vs schema

- **Fluency-heavy** (01, 02, 03, 07): automaticity frees working memory for the harder nodes
- **Mixed** (04, 05, 06): fluency needed but conceptual understanding is equally important
- **Schema peak** (08): no fluency drill — only end-to-end problem solving

## Interleaving opportunities

Once 04–05 are stable: mix "graph the half-plane" and "test whether a point is in the feasible region" problems.
Once 06–07 are stable: mix "find corner points" with "evaluate the objective at a point" before hitting 08.

## Notes on AoPS Vol 1

AoPS Vol 1 (inequalities chapter) is a strong source for nodes 02 and 03. For nodes 04–08, use Khan Academy or an Algebra 2 text — AoPS Vol 1 does not cover graphical LP.
