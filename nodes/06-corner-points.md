# 06 — Corner Points

## Prereqs
- `05 feasible-region`
- Solving a system of two linear equations (external prereq)

## Enables
- `08 optimize-lp`

## Sources
- Khan Academy: "Linear programming — corner point theorem"
- Any Algebra 2 textbook: "Vertices of a feasible region"

## Key idea
Every vertex (corner point) of the feasible region is the intersection of exactly two boundary lines. Find all corners by solving every relevant pair of boundary equations as a 2×2 system. Then verify each solution is actually inside the feasible region (some intersections fall outside it).

## Fluency exercises (the floor)

For each system, find all corner points of the feasible region.

1. `x + y = 6` and `x = 0` — solve the 2×2 system (the boundary intersection).
2. For the system: `x + y ≤ 6`, `x ≥ 0`, `y ≥ 0` — list all 3 corner points.
3. Find the intersection of `2x + y = 8` and `x + 3y = 9`.
4. For the system: `2x + y ≤ 8`, `x + 3y ≤ 9`, `x ≥ 0`, `y ≥ 0` — list all corner points (there are 4).
5. Find the intersection of `y = x + 2` and `y = -x + 1`.
6. For the system: `y ≤ x + 2`, `y ≥ -x + 1` — list the corner points.

## Schema-building exercises (the flight)

1. **Why corners?** A linear function f = ax + by is flat (no curves). Argue informally why its maximum and minimum over a bounded polygon must occur at a vertex and not in the interior. (Hint: what happens as you move in any direction from an interior point?)
2. **Spurious intersections.** Two boundary lines always intersect (unless parallel). But not every intersection is a corner point of the feasible region. Give an example where two boundary lines intersect outside the feasible region, and explain how to detect and discard it.
3. **How many corners?** A system with n constraints has at most C(n,2) pairwise intersections, but usually far fewer valid corners. For the 4-constraint system in exercise 4, draw the 6 possible pairwise intersections and show which 4 are valid corners.

## Metacog checks
- **Explanation**: Describe the algorithm for finding all corner points of a feasible region (step by step, no assumed knowledge).
- **Transfer**: Given a new system with 5 constraints, how many pairwise intersections would you need to check at most? How would you verify each one?
- **Connection**: Why does this node depend on `05 feasible-region`? Why do you need the region before you can identify its corners?
