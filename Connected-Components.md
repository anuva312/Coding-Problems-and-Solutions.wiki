## Problem Statement
Given an undirected graph with 𝑛 vertices and 𝑚 edges, compute the number of connected components
in it.

## Input Format
First line is space separated values n and m where 𝑛 is the number of vertices and 𝑚, edges. The next m lines contains two vertices(space separated) 𝑢
and 𝑣 of the m edges respectively.

## Constraints
**Size**: 1 ≤ 𝑛 ≤ 10<sup>3</sup>; 0 ≤ 𝑚 ≤ 10<sup>3</sup>;  
**Time Limit**: 5ms (for Python)  
**Memory Limit**: 512 MB

## Output Format
Output the number of connected components.

## Sample Output
### Input  
```4 2   
1 2    
3 2
``` 
### Output
`2`

## Solution
Use adjacency list to represent the nodes.The vertices are always numbered from 1
to 𝑛.  
Explore the graph in a depth first mode, starting from the source node. Use a variable _cc_, initialized to 1  to keep track of number of connected components.
For every unvisited node _v_, the function _explore(v)_, will traverse through all reachable nodes from _v_ recursively and return. This forms one connected component. Increment _cc_ by 1.
### Algorithm for _explore(v)_
```
visited(v) ← true
for (v, w) ∈ E:
   if not visited(w):
      Explore(w)
```
### Algorithm for DFS(G)
```
for all v ∈ V mark v unvisited
   cc ← 1
   for v ∈ V :
      if not visited(v):
         Explore(v)
         cc ← cc + 1
```

Find the code [here](https://github.com/anuva312/Coding-Problems-and-Solutions/blob/main/Graphs/connected%20components.py).
<!-- ## References
[Algorithms on Graphs](https://www.coursera.org/learn/algorithms-on-graphs/home/welcome) Course on Coursera -->