
# Social Network Influence Flow using the Edmonds–Karp Algorithm

## 📌 Project Overview
This project demonstrates how the **Edmonds–Karp algorithm** (a BFS-based implementation of the Ford–Fulkerson method) can be applied to **Social Network Analysis (SNA)**.  
Instead of traditional max-flow examples, we model a *social network* where edges represent **influence strength** between individuals.

The project computes:
- Maximum possible influence flow from one person to another
- Bottleneck connections in the network
- Visual representation of the network and edge capacities

---

## 🎯 Why Edmonds–Karp?
- Simple + well-known graph algorithm  
- Works excellently for **influence propagation**, **community detection**, and **bottleneck analysis**  
- Easy to understand and implement  
- Great for academic projects & GitHub portfolio work

---

## 🧠 Algorithm Summary

Edmonds–Karp repeatedly:
1. Uses **BFS** to find shortest augmenting paths
2. Finds the **minimum capacity** along the path
3. Sends flow through it
4. Updates residual capacities
5. Stops when no more augmenting paths exist

Time Complexity:  
**O(V * E²)**

---

## 🌐 Social Network Context

Nodes = People  
Edges = Strength of influence (capacity)

Example questions we can answer:
- “How much influence can A send to F through the network?”
- “Which edges limit influence propagation?”
- “How does the network structure affect flow?”

---

## 📌 Example Graph (Used in Code)

