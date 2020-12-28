## Problem Statement
A maze is a rectangular grid of cells with walls between some of adjacent cells. You would like to check whether there is a path from a given cell to a given exit from a maze where an exit is also a cell that lies on the border of the maze.  
For this, you represent the maze as an undirected graph: vertices of the graph are cells of the maze, two vertices are connected by an undirected edge if they are adjacent and there is no wall between them. Then, to check whether there is a path between two given cells in the maze, it suffices to check that there is a path between the corresponding two vertices in the graph.  

## Task
Given an undirected graph and two distinct vertices 𝑢 and 𝑣, check if there is a path between 𝑢 and 𝑣.

## Input Format
An undirected graph with 𝑛 vertices and 𝑚 edges. The next line contains two vertices 𝑢
and 𝑣 of the graph.

## Constraints
**Size**: 2 ≤ 𝑛 ≤ 10<sup>3</sup>; 1 ≤ 𝑚 ≤ 10<sup>3</sup>; 1 ≤ 𝑢, 𝑣 ≤ 𝑛; 𝑢 ̸= 𝑣.  
**Time Limit**: 5ms (for Python)  
**Memory Limit**: 512 MB

## Output Format
Output 1 if there is a path between 𝑢 and 𝑣 and 0 otherwise.

## Sample Output
### Input  
```4 4    
1 2    
2 3    
4 3
1 4  
1 4
``` 
### Output
`1`

## Solution
Use adjacency list to represent the nodes.
Explore the graph in a depth first mode, starting from the source node. Return 1 when you find the destination node in the adjacency list of some particular node.
Return 0, if you have traversed all reachable nodes and was unable to find the destination node.
### Algorithm for Explore(v)
```
visited(v) ← true
for (v, w) ∈ E:
   if not visited(w):
      Explore(w)
```

Find the code [here](https://github.com/anuva312/Coding-Problems-and-Solutions/blob/main/Graphs/exit%20from%20maze.py).
<!-- ## References
[Algorithms on Graphs](https://www.coursera.org/learn/algorithms-on-graphs/home/welcome) Course on Coursera -->