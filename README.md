# DS Visualizer — Interactive Data Structures & Algorithms Studio

An interactive, single-file web application for visualizing and learning **10 core data structures and algorithms** with smooth animations, a frosted-glass (Glassmorphism) interface, Light & Dark modes, and built-in complexity & algorithm guides.

- **Live Production App (Vercel):** https://ds-visualizer-wine.vercel.app
- **Team Alias (Vercel):** https://ds-visualizer-team-titens.vercel.app
- **GitHub Repository:** https://github.com/Anjaneya777/DS-MINI-PROJECT

---

## Key Features

- **Zero-Dependency Single-File Architecture:** Pure HTML5, CSS3, and Vanilla JavaScript inside [`index.html`](./index.html) — no frameworks, no external libraries, and no build step required.
- **Glassmorphism Aurora UI:** Layered translucent surfaces (`backdrop-filter: blur(24px) saturate(165%)`), subtle specular inner borders, floating ambient gradient orbs, and `cubic-bezier(0.22, 1, 0.36, 1)` animations.
- **Light & Dark Theme Support:** Toggle via the header button (`#themeToggle`), saved to `localStorage` (`ds-theme`) with automatic `prefers-color-scheme` detection.
- **Responsive Desktop & Mobile Layout:**
  - Desktop (`> 1020px`): Sticky frosted header + `248px` numbered topic sidebar rail + main interactive stage.
  - Tablet & Mobile (`<= 1020px`): Collapses into a horizontal scrollable tab bar and responsive visual grids.
- **Hash-Based Deep Linking:** Direct links open any topic immediately without page reloads (e.g., `index.html#avl`, `index.html#bst`, `index.html#hanoi`), with alias support (`#sll`, `#cll`, `#bt`, `#avl-tree`, etc.).
- **Live Status & Input Validation:** Real-time feedback banner (`#statusBar`) with semantic states (`info`, `success`, `warning`, `error`) and strict numeric input validation (`parseNumericInput`) preventing empty or non-numeric entries and page reloads.
- **Built-in Educational Guides:** Every single topic includes a 4-card guide below the visualizer covering **How It Works**, **Try It** prompts, **Real-World Applications**, an **Operation Complexity Table**, and **Core Algorithm / Pseudocode**.

---

## All 10 Interactive Modules

| # | Topic | Hash Link | Implemented Operations | Key Visual & Complexity Highlights |
|---|-------|-----------|------------------------|------------------------------------|
| 1 | **Stack (LIFO)** | `#stack` | `Push`, `Pop`, `Peek`, `Clear` | Max capacity 8, live size meter, `TOP` marker, Overflow/Underflow detection — `O(1)` ops |
| 2 | **Queue (FIFO)** | `#queue` | `Enqueue`, `Dequeue`, `Front`, `Clear` | Max capacity 8, live size meter, `FRONT` & `REAR` markers, Overflow/Underflow — `O(1)` enqueue/front |
| 3 | **Tower of Hanoi** | `#hanoi` | Disk selector (`2–6`), `Auto Solve`, `Next Step`, `Reset` | 3 pegs (`A`, `B`, `C`), gradient disks, move counter vs optimal `2^n - 1` — `O(2^n)` |
| 4 | **Singly Linked List** | `#singly` | `Insert Head`, `Insert Tail`, `Delete Head`, `Delete Tail`, `Delete Value`, `Search` | SVG `[data \| next]` nodes with arrows, `HEAD ↓`, `NULL` end node, animated search — `O(1)` head / `O(n)` search |
| 5 | **Circular Linked List** | `#circular` | `Insert Head`, `Insert Tail`, `Delete Head`, `Delete Tail`, `Delete Value`, `Search` | SVG `[data \| next]` nodes with curved return path (`↻ points back to HEAD`) — `O(n)` |
| 6 | **Sparse Matrix (5×5)** | `#sparse` | `Set Cell` (Row/Col `0–4`), clickable cells, `Random`, `Clear` | Side-by-side 5×5 grid & `(Row, Col, Value)` triplet table + live bytes & `%` memory saved |
| 7 | **Binary Tree** | `#binary-tree` | `Insert` (level-order), `Delete`, `Search`, `Clear` | SVG circles & edges, BFS level-order insertion, deepest-rightmost replacement on delete — `O(n)` |
| 8 | **Binary Search Tree** | `#bst` | `Insert`, `Delete`, `Search`, `Sample`, `Clear` | Leaf / 1-child / 2-child (inorder successor) deletion + animated root-to-target search path — `O(log n)` avg |
| 9 | **AVL Tree** | `#avl` | `Insert`, `Delete`, `Clear` | Automatic rebalancing (`LL`, `RR`, `LR`, `RL`), `BF` badge per node, height & rotation banner — `O(log n)` |
| 10 | **Tree Traversals** | `#traversals` | `Preorder`, `Inorder`, `Postorder`, `Level-order`, `Insert Node`, `Use BST Tab`, `Reset Sample` | Animated node-by-node highlighting + sequence printout (sorted `Inorder` on BST) — `O(n)` |

---

## Code Architecture (`index.html`)

All markup, styling, and logic live inside a single self-contained [`index.html`](./index.html) wrapped in an IIFE (`(function () { "use strict"; ... })()`):

### 1. Design System & Glassmorphism CSS
- **CSS Custom Properties (`:root` & `[data-theme="dark"]`):** Controls ambient orb colors (`--orb-1..3`), frosted surfaces (`--glass`, `--glass-strong`, `--glass-subtle`), luminous inner bevels (`--glass-highlight`), semantic status colors (`--success`, `--warning`, `--danger`), and SVG node/edge colors.
- **Animations:** `@keyframes floatOrb`, `panelEnter`, `springIn`, `diskDrop`, and `fadeSlideLeft`.

### 2. Core Utilities & Routing
- `TOPICS` & `HASH_ALIASES`: Defines all 10 tabs and resolves URL hash routes on initial load and `hashchange`.
- `switchTopic(topicId, updateHash)`: Switches active panel, cancels in-flight async animations, updates `history.replaceState`, and refreshes the status line without reloading.
- `animTokens` & `bumpToken(key)`: Token-based cancellation guard so switching tabs or starting a new operation cleanly aborts older `async/await` search, traversal, or Hanoi timer animations.
- `parseNumericInput(inputEl, label)`: Validates trimmed input against `/^-?\d+(\.\d+)?$/` and `Number.isFinite`.

### 3. Data Structure & Visualization Engines
- **Educational Content Engine (`TOPIC_GUIDES` + `renderTopicGuides()`):** Declarative dictionary populating all 10 `.topic-guide[data-guide]` bento grids with overview text, interactive tips, real-world applications, complexity tables, and pseudocode.
- **Linked List SVG Renderer (`renderLinkedListSVG` + `setupLinkedListController`):** Shared controller and SVG generator powering both **Singly** (`NULL` terminator) and **Circular** (curved Bezier return loop to `HEAD`) linked lists.
- **Overlap-Free Tree SVG Renderer (`renderTreeSVG`):** Assigns horizontal coordinates via inorder rank (`assignInorder`) and vertical coordinates by depth so arbitrary skewed or balanced trees render cleanly without overlapping nodes. Supports `visiting`, `found`, `rotated` states and optional AVL `BF` badges (`showBF: true`).
- **AVL Balancing (`avlInsertRec`, `avlDeleteRec`, `leftRotate`, `rightRotate`):** Computes node heights and balance factors (`height(left) - height(right)`), performs single or double rotations, and reports exact imbalance cases (`LL`, `RR`, `LR`, `RL`) and rotation directions.
- **Tower of Hanoi Solver (`buildHanoiMoves`, `advanceHanoiStep`):** Precomputes the optimal `2^n - 1` recursive move sequence for `2` to `6` disks and supports step-by-step or timed `Auto Solve` playback.

---

## Running Locally

Because `index.html` has zero build steps or external dependencies, you can either open it directly in any modern browser or serve it locally:

```powershell
npx serve .
```

Then open `http://localhost:3000` (or `http://localhost:3000/#avl` to jump straight to AVL Tree).

---

## Project Structure

```text
DS-MINI-PROJECT/
├── index.html    # Complete DS Visualizer app (HTML + Glassmorphism CSS + Vanilla JS)
└── README.md     # Project documentation, architecture, and topic reference
```
