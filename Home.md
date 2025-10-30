## Introduction to Graph Theory - UC San Diego
[(link to course)](https://www.coursera.org/learn/graphs)
  

### Definitions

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
  
Many definitions use minimum/maximum or minimal/maximal: typically the first is the absolute, the second is the local optimum.  
  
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
Is a DAG connected?
No: 2 nodes are connected only if there is a path from one to the other and viceversa; instead, a DAG is directed, so there can be points, from which you cannot go back, and there are no cycles in a DAG, so no other way to go back.
However, to check if a DAG has a path to all vertices, we use the concept of **weakly connected**, which means that, if we ignore edge directions, it is connected. 
  
  
### Trees  
  
If any of this conditions is true, then the graph is a tree:  
- a connected graph without cycles  
- a connected graph on n vertices and (n-1) edges  
- has a unique simple path between every pair of vertices  
  
Suppose the roads of your country have been destroyed, and you want to re-build some connection between the major cities in the cheapest way possible. This is where the concept of minimum spanning tree can be useful:  
- A **spanning tree** of a graph, is a subgraph which is a tree AND contains all vertices of the graph  
- The **minimum spanning tree** is the spanning tree of the smallest weight  
  
<img width="421" height="331" alt="image" src="https://github.com/user-attachments/assets/5f9c3ec9-f270-44eb-9687-688880142e6e" />  
  
**Kruskal's algorithm** easily finds the minimum spanning tree:  
- start with a Vertex and move on the edge with the smallest weight that doesn't create a cycle; repeat.   
  

### Bipartite Graphs  

A graph is bipartite if the graph can be divided into 2 sets such that:  
- every edge in the graph connects one vertex of one set to a vertex of the other set  
- no edge connects vertices of the same set  

As a consequence, a bipartite graph can only have cycles of even length
    
Bipartite graphs are useful i.e. when you want to assign members of one group to resources in the other group, i.e. assign students to classes.  

<img width="452" height="207" alt="image" src="https://github.com/user-attachments/assets/9d864cce-b899-4051-a10a-40a4cf9810c1" />  
  
To understand how, let's add 2 more concepts:  
- a **matching** is a set of edges without common vertices  
- a **maximal matching** is a matching that cannot be extended to a larger one, like a pareto-efficient situation, or a local maximum.  
- a **maximum matching** is a matching of the largest size, or a global maximum.

In the students / rooms problem, it is used to solve the problem of assigning the desired room to the maximum amount of students.  
= find the maximum matching in the graph above.  
We often want a matching that covers all vertices of one side, i.e. all students, or all rooms, depending on the goal.
  
<img width="200" height="265" alt="Screenshot 2025-09-29 at 16 05 05" src="https://github.com/user-attachments/assets/4ba78bf4-e20e-45aa-94c3-794b9caef58d" />  
  
**Hall's theorem** helps us understand if we can find a matching that covers all vertices of one side:
- given that a **neighborhood** of a set of vertices is all vertices connected to at least one of them
- all vertices on one side are covered if, for every subset of it (i.e. 1 vertex, 2, 3 or all of them) there is a neighbor that is greater than or equal to the size of the subset, in other words, every possible subgroup always finds at least an option on the other side.  
This helps an angorithm check if the problem can be solved, i.e. in the rooms problem, this subset shows that we cannot satisfy all students:  
<img width="293" height="336" alt="image" src="https://github.com/user-attachments/assets/e4be5d4d-0d9d-4382-8218-46cc0d830c80" />
  

### Planar Graphs 

A graph is planar if it can be drawn without intersecting edges. So if you untangle a graph you can make it sometimes planar.

When you design a microchip, or train line, you usually have to manage many connections and don't want connections to cross each other.  
  
<img width="240" height="160" alt="image" src="https://github.com/user-attachments/assets/86e7c39c-ace9-4127-90ea-52319bed8e92" />  
    
<img width="160" height="160" alt="image" src="https://github.com/user-attachments/assets/45a4d232-a60e-45a9-bce3-b968514085f5" />  
  
This graph is planar...  
<img width="292" height="221" alt="image" src="https://github.com/user-attachments/assets/c9f6faae-d572-4222-b894-99d8390e2a2a" />
  
..because it can ne drawn like this:  
<img width="298" height="260" alt="image" src="https://github.com/user-attachments/assets/7dc5fb36-f956-4600-a339-549f1e55600b" />  
  
**Maps are always planar graphs**: in this example, we connect neighbouring countries:  
<img width="260" height="351" alt="image" src="https://github.com/user-attachments/assets/30739dba-a4d3-450a-b0dd-e290b265ac15" />
  
There are ways to calculate if a graph is planar, based on the type, number of vertices and edges.  
  
### Graph coloring  

**The Four-Color Theorem (4CT)**: every planar graph (so every map) can be colored using 4 colors or less, so that no vertex is the same color as its neighbours.   
This is of course not the case for non-planar graphs, which can require more colors.  
This **minimum amount of colors** is called the **chromatic number**:  
so the chromatic number of a planar graph is 4; here below are examples of graphs with chromatic numbers of 2 and 3:  

<img width="160" height="150" alt="image" src="https://github.com/user-attachments/assets/da6eb9c2-d95b-4184-9137-30b538e50d73" />
<img width="320" height="51" alt="image" src="https://github.com/user-attachments/assets/934e50c3-7858-4cc1-9a88-7b179936b303" />
 
In a full graph, the chromatic number is equal to the amount of vertices:  
<img width="165" height="139" alt="image" src="https://github.com/user-attachments/assets/e09e4521-5682-4a5e-a458-53ff24a233e8" />

In a path graph, as seen above, 2:  
<img width="320" height="51" alt="image" src="https://github.com/user-attachments/assets/934e50c3-7858-4cc1-9a88-7b179936b303" />

In a cycle: 2 if vertices are even, 3 if odd:  
<img width="170" height="135" alt="image" src="https://github.com/user-attachments/assets/de592272-e2db-4dca-acaa-9971ea90fbc0" />
<img width="170" height="145" alt="image" src="https://github.com/user-attachments/assets/b8726d97-e84d-493e-8434-a3d93c58a4dc" />
  
In a bipartite graph: 2:  
<img width="147" height="134" alt="image" src="https://github.com/user-attachments/assets/1e949572-a0c9-4542-9b9f-58f65b4be644" />
 
Applications of graph coloring include scheduling (courses, flights, taxis, etc.), sudoku, and, in general, allocation of scarce resources, for example:
- given n students and m exams, students cannot make 2 exams in the same day. How many days do I need to do all the exams? You can draw a graph connecting exams that have 1 or more students taking both. Then the chromatic number is the number of days:  
<img width="280" height="145" alt="image" src="https://github.com/user-attachments/assets/f628660e-5b23-4035-a82b-8ff341fe832b" />

- Bandwidth allocation: you need to allocate wireless radio bands to different locations, so that stations that are near to each other use a different band to not cause interference. You can build a graph connecting the stations that are close to each other. The colors of this graph will give you the different bands to use:  
<img width="290" height="180" alt="image" src="https://github.com/user-attachments/assets/03d4750a-3c02-4d55-a8b1-3793f3f154ce" />

### Cliques  
We use the exampe of social graphs, where 2 vertices know each other is they are connected with each other (with a bi-directionsl edge).  
A clique is a full graph inside a graph: a sub-set where each vertex is connected to all the others, i.e. a group of friends that know each other.  
It can be useful to find the **maximum clique** = *clique number* within a graph:  
<img width="330" height="250" alt="image" src="https://github.com/user-attachments/assets/fd029262-bc68-40dd-bb27-da0c60c9373e" />  
  
In the same graph, it can also be useful to find the maximum **independent set** = *independence number* = the biggest group of strangers, who don't know each other = each vertex is not connected to any of the others within that sub-set of the graph.  
<img width="320" height="240" alt="image" src="https://github.com/user-attachments/assets/863d382f-5479-412d-9eb7-d84e44b87ec1" />  

Their relation is that one of the complement of the other:  
The maximum clique (or any clique) in a graph, corresponds to the maximum (or any) independent set in the complement of such graph.  
i.e. if an edge exists in a graph, it doesn't exist in its complement, and vice-versa.  
<img width="350" height="165" alt="image" src="https://github.com/user-attachments/assets/2b36ebfb-2e8e-40cf-8caa-7aad816f9004" />  
  
Do you see the connection between independent sets and graph coloring?
Each vertex with a certain color has no connections woth the other vertices of the same color: so **each color forms an independent set** within the graph.  
<img width="185" height="180" alt="image" src="https://github.com/user-attachments/assets/1d0fd946-0dc7-4043-a2d8-424b0fb9548d" />  
  
We can also prove the following theorem:
chromatic number x independence number >= vertices
minimum different colors x maximum independence set >= vertices

And **Mantel's theorem**:
If no triangles (=cliques of size 3), then a graph with n vertices has at most: floor(n square / 4) edges
where floor means that you round an eventual number with a comma, to the lower integer.
  i.e. 12 vertices, no triangles --> 12 square /4 = 144/4 = 36  
  In this case, this would be a bipartite graph.  

Turan's theorem is general and allows larger cliques:
if no cliques of size r+1, then a graph with n vertices has at most: (1 - 1/r)(n square / 2) edges
  i.e. 12 vertices, no triangles = r=2 --> (1-1/2)(144/2) = 1/2(72) = 36  

And **Ramsey's number**:  
A large enough graph always contains a clique or an independent set, whose size grows with the size of the graph.
More precise definition: the minimum number of vertices, so that, no matter the edges, you have a clique of size x or an independent set of size y.  
In particular: 
R(3, 3) = 6 --> a graph with 6 vertices will always contain a clique of size 3 or an indipendent set of size 3.
R(4, 4) = 18 --> 18 vertices mean a clique of 3 or I.s. of 3.
This rule can be generalized, even if the exact number of Ramsey number cannot be calculated yet.  
  
### Vartex covers  
Imagine you need to install antivirus on computers on a network, so that each connection among computers has at least one of the 2 computers with antivirus.
This is a vertex cover problem: a set of vertices so that every edge is connected to at least one of them.  
As often, assuming we are minimizing these antivirus licenses, we want the **minimum vertex cover**.
Once you find a vertex cover, the vertices which are not part of it are by definition an independent set. In fact, if they were connected, they would invalidate the vertex cover.  
**The minimum vertex cover + the maximum independent set always sum up to the number of vertices.**  

**Konig's theorem**: In a bipartite graph, the number of edges in a maximum matching equals the number of vertices in a minimum vertex cover.   
  

### Networks  
A network is composed of:  
- a graph  
- edge capacities  
- source and destination  






