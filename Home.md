## Introduction to Graph Theory
[UC San Diego - Coursera](https://www.coursera.org/learn/graphs)
  

### Module 1+2: Definitions

- Objects: Vertices (sing. Vertex) = Nodes  
- Relations: Edges  
  
Objects: {A,B,C,D}  
Relations: {{A,B}, {B,C}, {C,D}}  
This example with the curly brackets allows relations to be both directions.  
  
Objects: {A,B,C,D}  
Relations: {(A,B), (B,C), (C,D)}  
Instead, this example with parentheses only allows relations in the order they are written  
Graphs that allow one way only are caled *directed*, and their edges are called **directed edges** or **arcs**.

<img width="320" height="149" alt="image" src="https://github.com/user-attachments/assets/67ed3b8e-4353-4f38-8342-7550f8a0b232" />
  
Important: graphs can be disentangled, meaning you can draw them in different ways, but simpler is usually better:
<img width="485" height="303" alt="image" src="https://github.com/user-attachments/assets/f69e0da3-2ef3-4eae-9976-ec11c6682f03" />
  
The **degree** of a vertex is the amount of edges incident to (=touching) it. In the case of directed graphs, you have 2 degrees: **indegree** and **outdegree**.  
  
  


- A **walk** is a sequence of edges where each (except from the first one) starts with a node where the previous edge ended. A walk can take the same edge several times. The length of a walk is the number of edges.  
- A **path** is a walk where all edges are distinct (although a path can go to the same vertex sevral times).  
- A **simple path** is a path where all vertices are distinct.  
- An **eulerian path** is a path that visits every edge of the graph exactly once
- A **cycle** is a path where the first and last vertices are the same. (see how it's still a path, so all edges are distinct)  
- A **simple cycle** is a cycle where all vertices exctept first and last are distinct.  
- An **eulerian cycle** is a cycle that visits every **edge** of the graph exactly once
- A **hemiltonian cycle** is a cycle that visits every **vertex** of the graph exactly once
- A graph is **connected** if there is a path between every pair of its vertices
- A **connected component** is the maximum connected graph within a graph
- A **complete graph** is when every vertex is connected to all other vertices.
- a **bipartite graph** is where there are 2 groups of vertices with no connections between them, but only with vertices from the other group
  
- A **weighted graph** gives a weight to its edges, can be time, value, etc.  
- A **weighted path** is the sum of the weight of its edges.  
- The **shortest path** between 2 vertices is the path with the minimum weight.  
- The **distance** between 2 vertices is the length of the shortest path between them.  

- A **tree** is a connected graph without cycles; in other words, there is only one simple path between any 2 vertices, there are no alternatives one can choose.

i.e. tree:  
<img width="376" height="234" alt="image" src="https://github.com/user-attachments/assets/bf62c796-f012-4f8d-8df6-c2eb875d7c7c" />  
  
not a tree:   
<img width="379" height="247" alt="image" src="https://github.com/user-attachments/assets/9f04ee15-3e9a-41eb-989e-c8fee5256d5b" />  

In a tree you can define one node as the root, and then shape the tree as a pyramid with the root at the top:  
<img width="588" height="362" alt="image" src="https://github.com/user-attachments/assets/384dec51-e421-4d0e-a430-462c97e34931" />  
  
  
- A **DAG** (directed acyclic graph) is a directed graph with no cycles in it.  
In this example, on the left is a DAG, on the right a directed graph with a cycle:  
<img width="367" height="138" alt="image" src="https://github.com/user-attachments/assets/994aa21e-9ab1-49c6-87d2-ec6bbab7b81b" />

The citation graph, where one paper cites another, must be a DAG because a paper must be written before the other, so only the later can cite the previous. Page Rank from google is not a DAG instead, because 2 pages can link to each other.  
Every DAG has a sink, i.e. one or more last nodes.
Is a DAG connected? No  
Instead, in a directed graph, 2 nodes are connected only if there is a path from one to the other and viceversa, so some cycle.  
  



