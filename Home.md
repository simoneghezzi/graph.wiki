### Introduction to Graph Theory
[UC San Diego - Coursera](https://www.coursera.org/learn/graphs)
  
  
- Objects: Vertices (sing. Vertex) = Nodes  
- Relations: Edges  
  
Objects: {A,B,C,D}  
Relations: {{A,B}, {B,C}, {C,D}}  
This example with the curly brackets allows relations to be both directions.  
  
Objects: {A,B,C,D}  
Relations: {(A,B), (B,C), (C,D)}  
Instead, this example with parentheses only allows relations in the order they are written  
Graphs that allow one way only are caled *directed*, and their edges are called **directed edges** or **arcs**.
  
Important: graphs can be disentangled, meaning you can draw them in different ways, but simpler is usually better:
<img width="485" height="303" alt="image" src="https://github.com/user-attachments/assets/f69e0da3-2ef3-4eae-9976-ec11c6682f03" />

A **walk** is a sequence of edges where each (except from the first one) starts with a node where the previous edge ended. A walk can take the same edge several times.
A **path** is a walk where all edges are distinct (although a path can go to the same vertex sevral times).
A **simple path** is a path where all vertices are distinct.




