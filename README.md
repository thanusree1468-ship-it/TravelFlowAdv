# TravelFlow - Smart Flight Booking & Management System (Java, DSA)

A console-based flight reservation platform built **only** with the
requested data structures and algorithms.

## Data Structures & Algorithms Used
| Area | Where it is used | File |
|------|------------------|------|
| Binary Tree traversals (in/pre/post-order) | Flight listing | `BSTFlights.java` |
| Binary Search Tree | Flight index by FlightID (insert/search/delete) | `BSTFlights.java` |
| AVL Tree (rotations) | Balanced booking database | `AVLBookings.java` |
| B-Tree | Multiway index of booking IDs | `BTreeIndex.java` |
| B+ Tree (leaf-linked) | Price range queries | `BPlusTree.java` |
| Segment Tree | Seat-availability range analytics | `SegmentTree.java` |
| Fenwick (BIT) | Cumulative booking statistics | `FenwickTree.java` |
| Graph + BFS + DFS + cycle detection | City/flight network | `FlightGraph.java` |
| Minimum Spanning Tree (Prim + Kruskal) | Optimal network design | `FlightGraph.java` |
| Dijkstra | Fastest route | `ShortestPaths.java` |
| Bellman-Ford | Dynamic-cost routes | `ShortestPaths.java` |
| Floyd-Warshall | All-pairs distances | `ShortestPaths.java` |
| Topological Sort | Service scheduling | `ShortestPaths.java` |
| Merge / Quick / Radix Sort | Ranking flights | `SortingSystem.java` |

## Run
```bash
cd src
javac *.java
java Main
```
Sample data files (`flights.txt`, `bookings.txt`, `connections.txt`) are
loaded automatically on start. Run from the folder that contains them
(copy them next to the compiled classes, or run from project root after
adjusting paths).
