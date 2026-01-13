# Puzzle_Game

## 🧩 Image Adjacency Puzzle Game

This project is an **image-based puzzle game** where a picture is divided into an **N × N grid of tiles** (starting from 3×3 and increasing with levels). For each level, a **random high-quality image** is selected, split into tiles, and **shuffled across the grid**.

Unlike traditional tile puzzles that rely on fixed positions, this game is based on **relative adjacency**. Each tile knows its correct **top, bottom, left, and right neighbors**. When the player swaps tiles and two adjacent tiles are placed next to each other in the correct relative position, the boundary between them visually fades, revealing a connected portion of the image.

As more correct adjacencies are formed, tiles merge visually into larger connected sections. Internally, these connections are tracked using **graph-based logic**, where tiles are treated as nodes and correct adjacencies form edges. The puzzle is solved when all tiles become part of a single connected component, fully reconstructing the image.

This project is built to explore and learn:

* Grid systems and 2D array manipulation
* Image loading and slicing using the Canvas API
* Randomization and tile-swapping logic
* Adjacency detection and graph data structures
* Visual feedback driven by underlying game state

The game is designed to start simple and scale in complexity with higher grid sizes and levels.


