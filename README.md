# DSA Visualizer

Interactive, animated visualizations of core data structures and algorithms. Built with **Next.js 14 (App Router) + TypeScript + React Flow + Framer Motion + Tailwind**.

## Run it

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## What's included

| Route | Visualizer | Status |
|-------|-----------|--------|
| `/` | Landing page | ✅ |
| `/visualizer/stack-queue` | Stack (LIFO) & Queue (FIFO) with push/pop/enqueue/dequeue | ✅ |
| `/visualizer/linked-list` | Insert head/tail, click-to-delete, re-linking pointers | ✅ |
| `/visualizer/binary-tree` | BST insert + animated in/pre/post-order traversal (React Flow) | ✅ |
| `/visualizer/graph` | BFS / DFS traversal over a live node graph (React Flow) | ✅ |

## Project structure

```
src/
  app/
    layout.tsx            # root layout + nav
    page.tsx              # landing page
    globals.css           # theme + React Flow overrides
    visualizer/
      stack-queue/page.tsx
      linked-list/page.tsx
      binary-tree/page.tsx
      graph/page.tsx
  components/
    Nav.tsx               # top navigation
    Panel.tsx             # reusable Panel / Btn / NumberInput
  lib/
    catalog.ts            # visualizer registry (drives nav + landing)
    bst.ts                # BST insert / traverse / layout helpers
```

## How to add a new visualizer

1. Add an entry to `src/lib/catalog.ts` — it automatically appears in the nav and on the landing page.
2. Create `src/app/visualizer/<slug>/page.tsx` and start it with `"use client"`.
3. Reuse `Panel`, `Btn`, and `NumberInput` from `@/components/Panel` for a consistent control layout.
4. For node/edge diagrams use React Flow (see `binary-tree` and `graph`); for linear structures use Framer Motion `layout` animations (see `stack-queue` and `linked-list`).

## Extending toward the original

Planned next: **Dijkstra / weighted shortest path**, **AVL rotations**, **sorting algorithms**, and **hash tables**. The graph page already isolates its adjacency data (`ADJ`) and step sequencing, so adding weighted edges + a priority queue is the natural next step.
