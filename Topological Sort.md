## Problem Statement
Compute a topological ordering of a given directed acyclic graph (DAG) with 𝑛 vertices and 𝑚 edges.

## Input Format
First line is space separated values n and m where 𝑛 is the number of vertices and 𝑚, edges. The next m lines contains two vertices(space separated) 𝑢 and 𝑣 of the m edges respectively.

## Constraints
**Size**: 1 ≤ 𝑛 ≤ 10<sup>5</sup>; 0 ≤ 𝑚 ≤ 10<sup>5</sup>;  
**Time Limit**: 10ms (for Python)  
**Memory Limit**: 512 MB

## Output Format
Output any topological ordering of its vertices.

## Sample
### Input  
```
4 3
1 2
4 1
3 1
``` 
### Output
```
4 3 1 2
```

## Solution
Find the code [here](https://github.com/anuva312/Coding-Problems-and-Solutions/blob/main/Graphs/topological%20sort.py).

<!-- ## References
[Algorithms on Graphs](https://www.coursera.org/learn/algorithms-on-graphs/home/welcome) Course on Coursera -->