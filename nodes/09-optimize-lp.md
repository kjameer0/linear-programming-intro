# 09 — Optimize a Linear Program (Schema Peak)

## Prereqs
- `07 corner-points`
- `08 objective-function`

## Enables
- (module goal — nothing downstream in this module)

## Sources
- Khan Academy: "Linear programming" (word problems)
- Khan Academy: "Linear programming word problems" (search for the practice exercises)

## Key idea — the full algorithm

1. **Identify variables.** Name x and y clearly.
2. **Write constraints.** Each real-world limit becomes a linear inequality.
3. **Write the objective function.** The thing to maximize or minimize.
4. **Graph the feasible region.** All constraints shaded; find the overlap.
5. **Find all corner points.** Solve every relevant pair of boundary equations.
6. **Evaluate the objective at each corner.** Compare — the best is your answer.
7. **State the answer in context.** Don't just write a number; say what x and y represent.

## Schema-building exercises (the flight)

No fluency drill for this node — only end-to-end problems.

---

**Problem 1 (structured setup given)**
Maximize `P = 5x + 4y` subject to:
- `6x + 4y ≤ 24`
- `x + 2y ≤ 6`
- `x ≥ 0`, `y ≥ 0`

Graph the feasible region, find all corner points, evaluate P at each, and state the maximum.

---

**Problem 2 (word problem, you write the model)**
A farmer has 10 acres and $1200. Wheat costs $100/acre to plant and yields $200 profit/acre. Corn costs $150/acre to plant and yields $250 profit/acre. How many acres of each should the farmer plant to maximize profit?

Write the variables, constraints (at least 3), and objective function. Solve completely.

---

**Problem 3 (minimization)**
A diet requires at least 8 units of vitamin A and at least 10 units of vitamin B per day. Food X provides 2 units A and 1 unit B per serving and costs $3. Food Y provides 1 unit A and 2 units B per serving and costs $2. Minimize daily cost.

---

**Problem 4 (ambiguous setup — requires judgment)**
Two products require machine time and labor. Product A needs 2 hours machine, 1 hour labor; product B needs 1 hour machine, 3 hours labor. There are 100 machine hours and 150 labor hours available. A sells for $40, B sells for $30. Maximize revenue.

Note: this problem has a non-trivial corner point. Show all your work.

---

**Problem 5 (construct your own)**
Write an original LP word problem with exactly 4 constraints (including non-negativity). Solve it. Then change one constraint and show how the optimal solution shifts.

## Metacog checks
- **Explanation**: Explain the corner point theorem to a peer — why does the optimum always occur at a vertex and never in the interior?
- **Transfer**: You've only done bounded feasible regions. What might happen to the optimal solution if the feasible region is unbounded? Can a maximization problem have no finite answer? Construct an example.
- **Connection**: How does every node in this module (01–07) contribute to being able to solve problem 2? Trace the dependency chain for each step of your solution.
