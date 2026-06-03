# Answer Key — Feasible Region — v1

1. System: `x + y <=\ 6`, `x >=\ 0`, `y >=\ 0`
   - Corner points: **(0, 0)**, **(6, 0)**, **(0, 6)**
   - 3 corner points forming a triangle

2. System: `2x + y <=\ 8`, `x + 3y <=\ 9`, `x >=\ 0`, `y >=\ 0`
   - Corner points: **(0, 0)**, **(4, 0)**, **(3, 2)**, **(0, 3)**
   - Found by: x-axis intercept of `2x+y=8` → (4,0); intersection of `2x+y=8` and `x+3y=9` → (3,2); y-axis intercept of `x+3y=9` → (0,3)

3. Point `(2, 3)`:
   - **System 1**: `2+3 = 5 <=\ 6` (yes), `2 >=\ 0` (yes), `3 >=\ 0` (yes) → **Yes, in region**
   - **System 2**: `2(2)+3 = 7 <=\ 8` (yes), `2+3(3) = 11 <=\ 9` (no) → **No, not in region** (violates second constraint)

4. System: `y <=\ x + 2`, `y >=\ -x + 1`
   - The two boundary lines intersect at `x = -1/2, y = 3/2`
   - Feasible region is the "wedge" between the two lines extending to the right of their intersection

5. System: `x + y <=\ 5`, `x - y <=\ 3`, `x >=\ 1`
   - Corner points found by intersecting boundary pairs:
     - `x=1` and `x+y=5` → (1, 4)
     - `x=1` and `x-y=3` → (1, -2)
     - `x+y=5` and `x-y=3` → (4, 1)
   - Triangular feasible region with corners (1,4), (1,-2), (4,1)

6. System 1 feasible region: **bounded** (it doesn't extend to infinity). It forms a **triangle** with vertices at the origin, (6,0), and (0,6). The constraints `x >=\ 0` and `y >=\ 0` are what make it bounded — without them, the region would extend infinitely.
