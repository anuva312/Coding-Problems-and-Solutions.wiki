## Problem Statement
Check whether a given directed graph with 𝑛 vertices and 𝑚 edges contains a cycle.

## Input Format
First line is space separated values n and m where 𝑛 is the number of vertices and 𝑚, edges. The next m lines contains two vertices(space separated) 𝑢 and 𝑣 of the m edges respectively.

## Constraints
**Size**: 1 ≤ 𝑛 ≤ 10<sup>3</sup>; 0 ≤ 𝑚 ≤ 10<sup>3</sup>;  
**Time Limit**: 5ms (for Python)  
**Memory Limit**: 512 MB

## Output Format
Output 1 if the graph contains a cycle and 0 otherwise.

## Sample

### Sample 1
### Input  
```
4 4
1 2
4 1
2 3
3 1
``` 
### Output
```
1
```

### Sample 2
### Input  
```
5 7
1 2
2 3
1 3
3 4
1 4
2 5
3 5
``` 
### Output
```
0
```

## Solution
Find the code [here](https://github.com/anuva312/Coding-Problems-and-Solutions/blob/main/Graphs/check_cycles.py).

<!-- ## References
[Algorithms on Graphs](https://www.coursera.org/learn/algorithms-on-graphs/home/welcome) Course on Coursera -->