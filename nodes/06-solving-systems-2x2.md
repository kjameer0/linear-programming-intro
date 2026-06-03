# 06 — Solving a System of Two Linear Equations

## Prereqs
- Solving linear equations in one variable (external)
- Variables and algebraic expressions (external)

## Enables
- `07 corner-points` (every corner point is found by solving two boundary equations simultaneously)

## Sources
- AoPS Vol 1: Chapter on systems of equations (if present) or linear equations chapter
- Khan Academy: "Systems of equations" unit — specifically "Solving by substitution" and "Solving by elimination"

## Key idea
A system of two linear equations in two unknowns (x, y) has one solution (one point), no solution (parallel lines), or infinitely many solutions (same line). For LP, every pair of boundary lines intersects at exactly one point (assuming non-parallel) — that's the corner point. Two methods:

- **Substitution**: solve one equation for x (or y), substitute into the other.
- **Elimination**: add or subtract multiples of the equations to cancel one variable.

Both give the same answer. Substitution is cleaner when a variable has coefficient 1. Elimination is faster when coefficients are convenient multiples.

## Fluency exercises (the floor)
Goal: solve 8/8 correctly, method of your choice.

1. Solve: `x + y = 5` and `x - y = 1`
2. Solve: `2x + y = 7` and `x + y = 4`
3. Solve: `x + 2y = 8` and `x - y = 2`
4. Solve: `3x + y = 10` and `x + y = 4`
5. Solve: `2x + 3y = 12` and `x + y = 5`
6. Solve: `4x - y = 6` and `2x + y = 9`
7. Solve: `x = 0` and `2x + y = 8` (the x-axis intersection — a common LP boundary)
8. Solve: `y = 0` and `3x + 2y = 12` (the y-axis intersection — another common LP boundary)

## Schema-building exercises (the flight)

1. **Why substitution works.** In the system `x + y = 5` and `2x + y = 8`, rewrite the first as `y = 5 - x` and substitute. Show every algebraic step. Then explain: what does substituting do geometrically? (Hint: you're finding the x-coordinate where two lines cross.)
2. **Parallel lines — no solution.** Write a system of two equations where the lines are parallel. What happens algebraically when you try to solve it? Show the contradiction.
3. **Connection to LP.** In the LP system `2x + y = 8`, `x + 3y = 9`, `x ≥ 0`, `y ≥ 0` — how many pairs of boundary lines are there to intersect? Solve the pair `2x + y = 8` and `x + 3y = 9`. Verify the point satisfies both equations.

## Metacog checks
- **Explanation**: Explain the substitution method step-by-step to a peer who has never seen it, using a specific example.
- **Transfer**: Solve the system `5x + 2y = 16` and `3x - y = 5`. Which method did you choose, and why?
- **Connection**: How does this node directly unlock `07 corner-points`? Trace exactly which step in the corner-point algorithm requires this skill.
