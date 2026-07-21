# -Kruskal-s-and-Prim-s-Algorithms
# Kruskal's and Prim's Minimum Spanning Tree (MST) Algorithms

This project implements **Kruskal's Algorithm** and **Prim's Algorithm** in Python to find the **Minimum Spanning Tree (MST)** of a weighted undirected graph.

## 📌 Overview

A **Minimum Spanning Tree (MST)** is a subset of edges that:
- Connects all vertices in the graph.
- Contains no cycles.
- Has the minimum possible total edge weight.

This project demonstrates two popular greedy algorithms for constructing an MST.

---

## 🚀 Algorithms Implemented

### 1. Kruskal's Algorithm
- Sorts all edges by weight.
- Selects the smallest edge that does not create a cycle.
- Uses the **Union-Find (Disjoint Set)** data structure for cycle detection.

**Time Complexity:** `O(E log E)`

---

### 2. Prim's Algorithm
- Starts from any vertex.
- Repeatedly selects the minimum-weight edge connecting the current tree to an unvisited vertex.
- Uses a **Min-Heap (Priority Queue)** for efficiency.

**Time Complexity:** `O((V + E) log V)`

---

## 📂 Project Structure

```
├── mst.py          # Python implementation
├── README.md       # Project documentation
```

---

## ▶️ How to Run

### Clone the repository

```bash
git clone https://github.com/your-username/your-repository.git
```

### Navigate to the project folder

```bash
cd your-repository
```

### Run the program

```bash
python mst.py
```

---

## 📥 Sample Input

The graph is defined inside the program.

Vertices: **7**

Weighted Edges:

```
0 --1 (7)
0 --3 (5)
1 --2 (8)
1 --3 (9)
1 --4 (7)
2 --4 (5)
3 --4 (15)
3 --5 (6)
4 --5 (8)
4 --6 (9)
5 --6 (11)
```

---

## 📤 Sample Output

```
=== Kruskal's MST ===
Edge (0 - 3) Weight: 5
Edge (2 - 4) Weight: 5
Edge (3 - 5) Weight: 6
Edge (0 - 1) Weight: 7
Edge (1 - 4) Weight: 7
Edge (4 - 6) Weight: 9
Total MST Cost: 39

=== Prim's MST ===
Edge (0 - 3) Weight: 5
Edge (3 - 5) Weight: 6
Edge (0 - 1) Weight: 7
Edge (1 - 4) Weight: 7
Edge (4 - 2) Weight: 5
Edge (4 - 6) Weight: 9
Total MST Cost: 39
```

---

## 💻 Technologies Used

- Python 3
- heapq (Priority Queue)
- Union-Find (Disjoint Set)

---

## 📚 Applications

- Computer Network Design
- Road and Railway Planning
- Electrical Grid Design
- Water Distribution Networks
- Cable and Optical Fiber Layout
- Network Optimization Problems

---

## 🎯 Learning Outcomes

- Understand Minimum Spanning Trees (MST).
- Compare Kruskal's and Prim's algorithms.
- Learn Greedy Algorithms.
- Implement Union-Find with Path Compression.
- Use Priority Queues (Min-Heaps) in Python.

---

## 📜 License

This project is intended for educational and learning purposes.
