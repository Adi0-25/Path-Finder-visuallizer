# 🗺️ PathFinder — Graph Algorithm Visualizer

> An interactive, browser-based tool to visualize classic pathfinding algorithms on a 2D grid. Built with **Vanilla JavaScript** and the **HTML5 Canvas API** — zero dependencies, no build step.

**[🔴 Live Demo](https://yourusername.github.io/pathfinder-visualizer/pathfinder.html)** &nbsp;|&nbsp; **[⭐ Star this repo](#)**

![PathFinder Screenshot](https://via.placeholder.com/900x400/0a0a0f/7c3aed?text=PathFinder+Visualizer)

---

## 📌 Table of Contents

1. [What This Project Does](#what-this-project-does)
2. [Algorithms Implemented](#algorithms-implemented)
3. [Data Structures Used](#data-structures-used)
4. [How It Works — Under the Hood](#how-it-works--under-the-hood)
5. [Time & Space Complexity](#time--space-complexity)
6. [Features](#features)
7. [How to Run](#how-to-run)
8. [Code Structure](#code-structure)
9. [Interview Q&A](#interview-qa)
10. [What I Learned](#what-i-learned)

---

## What This Project Does

PathFinder lets you:
- **Draw walls** on a grid (like obstacles in a maze)
- **Place a start and end node** anywhere
- **Run a pathfinding algorithm** and watch it explore the grid in real time
- **See the shortest path** highlighted at the end
- **Compare algorithms** — observe how they differ in the number of nodes explored and the path they find

The grid is treated as an **unweighted graph** where each cell is a node and its neighbors (up/down/left/right) are edges. Wall cells are simply removed from the graph.

---

## Algorithms Implemented

### 1. Dijkstra's Algorithm
- **Type:** Greedy / BFS on weighted graphs
- **Guarantees shortest path:** ✅ Yes
- **How it works:** Maintains a priority queue sorted by distance from the start. Always expands the node with the lowest known cost. Since all edges here have equal weight (cost = 1), it behaves like BFS but is the correct choice for weighted graphs.
- **Key insight:** It never revisits a node once finalized — once a node is popped from the priority queue, its shortest distance is confirmed.

### 2. A\* (A-Star) Search
- **Type:** Informed / Heuristic search
- **Guarantees shortest path:** ✅ Yes (when heuristic is admissible)
- **How it works:** Like Dijkstra's, but uses a **heuristic function** to estimate the remaining distance to the goal. It prioritizes nodes that are both close to the start *and* close to the goal.
- **Heuristic used:** Manhattan Distance — `|row_current - row_end| + |col_current - col_end|`
- **Key insight:** A\* explores far fewer nodes than Dijkstra's because it's guided toward the goal. It's the gold standard for pathfinding in games and maps.

### 3. BFS (Breadth-First Search)
- **Type:** Unweighted graph traversal
- **Guarantees shortest path:** ✅ Yes (on unweighted graphs)
- **How it works:** Uses a **queue (FIFO)**. Explores all neighbors at distance 1, then all at distance 2, and so on — like ripples expanding from a stone dropped in water.
- **Key insight:** Because it explores layer by layer, the first time it reaches the end node, it has found the shortest path. This only holds when all edge weights are equal.

### 4. DFS (Depth-First Search)
- **Type:** Unweighted graph traversal
- **Guarantees shortest path:** ❌ No
- **How it works:** Uses a **stack (LIFO)**. Dives as deep as possible down one path before backtracking.
- **Key insight:** DFS can find *a* path very quickly but it's rarely the shortest. It's included here to visually demonstrate why optimal algorithms matter — you'll see DFS wander far off course.

---

## Data Structures Used

| Structure | Where Used | Why |
|---|---|---|
| **2D Array** | The grid itself | O(1) access to any cell by row/column index |
| **Queue (Array as FIFO)** | BFS | Ensures level-by-level exploration |
| **Stack (Array as LIFO)** | DFS | Enables depth-first diving |
| **Priority Queue (sorted array)** | Dijkstra's, A\* | Always expand the lowest-cost node first |
| **Hash Map (Object)** | `prev`, `dist`, `g`, `f` scores | O(1) lookup of distances and parents |
| **Set** | Visited tracking in BFS/DFS/A\* | O(1) membership check |
| **Graph (Adjacency implicit)** | The grid as a graph | Each cell connects to ≤4 neighbors |

---

## How It Works — Under the Hood

### The Grid as a Graph

```
Each cell = a Node
Each cell's neighbor (up/down/left/right) = an Edge (weight: 1)
Wall cells = removed from the graph (no edges)
```

Internally, the grid is stored as a 2D array of objects:

```javascript
grid[r][c] = {
  r: 5,         // row index
  c: 10,        // column index
  wall: false,  // is this cell blocked?
  visited: false,
  path: false,
  frontier: false
}
```

### Path Reconstruction

All algorithms (except DFS — same logic) use a `prev` hash map to track **where each node was reached from**. Once the end node is reached, we walk backwards through `prev` to reconstruct the path:

```javascript
function buildPath(prev, start, end) {
  const path = [];
  let current = end;
  while (current && current !== start) {
    path.unshift(current);      // add to front
    current = prev[key(current)];
  }
  return path;
}
```

This runs in O(path length) time.

### Animation

The animation is done using `async/await` with `setTimeout`. Each node visit is an async operation that:
1. Marks the node as `frontier` (blue flash)
2. Renders the canvas
3. Waits 10ms (`await sleep(10)`)
4. Marks the node as `visited` (dark blue)

This makes the algorithm appear to run in slow motion without blocking the browser's main thread.

```javascript
async function animateVisit(node) {
  node.frontier = true;
  draw();                    // render frame
  await sleep(10);           // yield to browser
  node.frontier = false;
  node.visited = true;
}
```

### Canvas Rendering

The grid is drawn using the **HTML5 Canvas 2D API**. Every time state changes, the full canvas is redrawn:

```
clearRect → draw all cells → draw grid lines → draw Start/End labels
```

This is called a **"dirty render"** pattern — simple and effective for small grids.

---

## Time & Space Complexity

| Algorithm | Time Complexity | Space Complexity | Shortest Path? |
|---|---|---|---|
| Dijkstra's | O((V + E) log V) | O(V) | ✅ Yes |
| A\* | O(E) best case, O(V log V) worst | O(V) | ✅ Yes |
| BFS | O(V + E) | O(V) | ✅ Yes (unweighted) |
| DFS | O(V + E) | O(V) | ❌ No |

Where:
- **V** = number of cells = ROWS × COLS = 22 × 40 = 880
- **E** = number of edges ≈ 4 × V (each cell has ≤4 neighbors) = ~3520

In practice on this grid, all algorithms run in milliseconds — the animation delay is artificial to make the exploration visible.

---

## Features

- ✏️ **Draw walls** by clicking and dragging
- 🟢 **Move start/end nodes** to any cell
- 🧹 **Erase** individual walls
- 🎲 **Random maze** generator (30% wall density)
- ▶️ **Animated visualization** of node exploration
- 📊 **Stats bar** showing nodes explored and path length
- 🔄 **Clear path** without losing walls
- 📱 **Touch support** for mobile devices

---

## How to Run

**No installation needed.** This is a single HTML file.

```bash
# Option 1 — just open it
open pathfinder.html

# Option 2 — serve locally (optional)
npx serve .
# then visit http://localhost:3000/pathfinder.html
```

**Deploy to GitHub Pages:**
1. Push `pathfinder.html` to a GitHub repo
2. Go to Settings → Pages → Branch: `main` → Save
3. Visit `https://yourusername.github.io/repo-name/pathfinder.html`

---

## Code Structure

Everything lives in `pathfinder.html`. Here's how it's organized:

```
pathfinder.html
│
├── <style>          — All CSS (dark theme, layout, buttons)
│
├── <body>           — HTML structure
│   ├── <header>     — Title and badge bar
│   ├── <main>
│   │   ├── .toolbar       — Mode buttons, algorithm selector, action buttons
│   │   ├── .legend        — Color key
│   │   ├── #grid-wrap     — Canvas container
│   │   ├── #stats-bar     — Results after algorithm runs
│   │   └── .algo-cards    — Clickable algorithm info cards
│   └── <footer>
│
└── <script>         — All JavaScript
    │
    ├── CONFIG          COLS, ROWS, CELL size, color constants
    ├── STATE           grid[][], startN, endN, mode, running flag
    │
    ├── GRID            initGrid(), draw(), drawSpecial()
    ├── INTERACTION     posFromEvent(), applyMode(), mouse/touch events
    ├── CONTROLS        setMode(), selectAlgo(), clearPath(), clearAll(), randomMaze()
    │
    ├── HELPERS         neighbors(), key(), heuristic(), sleep(),
    │                   animateVisit(), animatePath(), buildPath()
    │
    ├── ALGORITHMS      dijkstra(), astar(), bfs(), dfs()
    │
    └── RUNNER          runAlgo(), showStats(), initGrid() call
```

---

## Interview Q&A

These are real questions interviewers ask about this kind of project.

---

**Q: Why did you use a 2D array for the grid instead of an adjacency list?**

A: For a grid graph, a 2D array gives O(1) access to any cell by its coordinates — I just do `grid[row][col]`. An adjacency list would be slower to index spatially and more memory-heavy. Since the neighbors of any cell are always the 4 cardinal directions, I compute them on the fly rather than storing them explicitly.

---

**Q: What's the difference between Dijkstra's and A\*?**

A: Both guarantee the shortest path. The difference is that Dijkstra's explores blindly outward in all directions — it has no idea where the goal is. A\* adds a heuristic (here, Manhattan distance) to estimate how far each node is from the goal. This guides the search toward the goal and dramatically reduces the number of nodes explored. A\* is strictly better than Dijkstra's when a good heuristic is available.

---

**Q: Why doesn't DFS guarantee the shortest path?**

A: DFS uses a stack and dives deep along one path before backtracking. It's essentially exploring the graph in an arbitrary order depending on which neighbor gets pushed first. There's no mechanism ensuring it takes the most direct route — it might go all the way around the grid before reaching the end.

---

**Q: Why is BFS optimal on this grid but Dijkstra's is better in general?**

A: BFS is optimal only when all edges have equal weight. On this grid, every move costs exactly 1 step, so BFS naturally finds the shortest path. But if cells had different costs (e.g. swamp costs 5, road costs 1), BFS would fail — it would treat a swamp hop the same as a road hop. Dijkstra's handles weighted edges correctly using a priority queue.

---

**Q: How did you animate the algorithms without freezing the browser?**

A: I used `async/await` with a `setTimeout`-based `sleep()` function. Each node visit is `await`-ed, which yields control back to the browser's event loop between frames. This lets the browser repaint the canvas and stay responsive. If I had used a regular loop, it would block the main thread and the browser would freeze until the algorithm finished.

---

**Q: What is the time complexity of your path reconstruction?**

A: O(P) where P is the path length — at most O(V). I walk backwards from the end node through the `prev` hash map, prepending each node to an array. The hash map gives O(1) lookup per step.

---

**Q: Why did you use a plain sorted array as a priority queue instead of a heap?**

A: For a grid of this size (880 nodes), the difference is negligible. A proper min-heap would give O(log V) extraction vs O(V log V) for sorting the array each time, but since V is small and the algorithm runs in milliseconds either way, a sorted array is simpler and more readable. In a production system with millions of nodes (like Google Maps), a binary heap or Fibonacci heap would be essential.

---

**Q: What is the Manhattan distance heuristic and why is it admissible?**

A: Manhattan distance is `|row_a - row_b| + |col_a - col_b|` — the number of horizontal + vertical steps between two points if there were no walls. It's admissible because it never overestimates the true distance (you can't get from A to B in fewer steps than the Manhattan distance on a 4-directional grid). An admissible heuristic guarantees A\* finds the optimal path.

---

**Q: How would you extend this to support weighted cells?**

A: I'd add a `weight` property to each cell (e.g. 1 for open, 5 for swamp). In the algorithm, instead of incrementing distance by 1, I'd increment by `neighbor.weight`. BFS would no longer be optimal — Dijkstra's and A\* would still work correctly. I'd also update the canvas rendering to show different colors for different weights.

---

**Q: How would you implement a maze generation algorithm?**

A: The current maze is just random walls (30% density), which doesn't guarantee a path exists. A proper maze can be generated using **Recursive Backtracking (DFS-based)**:
1. Start at a cell, mark it visited
2. Pick a random unvisited neighbor
3. Remove the wall between them
4. Recurse on the neighbor
5. Backtrack when no unvisited neighbors remain

This guarantees every cell is reachable — a "perfect maze."

---

## What I Learned

- How graphs underpin real-world problems like navigation, network routing, and game AI
- The practical difference between informed and uninformed search
- Why heuristics matter — A\* can be orders of magnitude faster than Dijkstra's
- How the HTML5 Canvas API works — pixel-level control over rendering
- How `async/await` enables non-blocking animations in JavaScript
- Priority queues as a data structure and where O(log n) extraction matters

---

## Tech Stack

| Tech | Purpose |
|---|---|
| HTML5 | Structure |
| CSS3 | Styling, dark theme, responsive layout |
| Vanilla JavaScript (ES6+) | All logic and algorithms |
| HTML5 Canvas API | Grid rendering and animation |
| Google Fonts | Typography (Space Mono + DM Sans) |

No frameworks. No build tools. No npm. Just one `.html` file.

---

## Future Improvements

- [ ] Weighted cells (swamp, water, road with different costs)
- [ ] Diagonal movement (Euclidean distance heuristic for A\*)
- [ ] Recursive backtracking maze generator
- [ ] Bidirectional BFS
- [ ] Speed control slider for animation
- [ ] Mobile-friendly wall drawing with touch gestures
- [ ] Save/load maze layouts

---

## License

MIT — free to use, modify, and share.

---

> Made as a **DSA portfolio project** to demonstrate graph algorithms, data structures, and interactive visualization skills.
