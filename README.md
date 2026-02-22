Graph Representation in C (Adjacency List)

This project demonstrates how to represent a Graph using an Adjacency List in C.

The graph is implemented using:

✅ Linked Lists

✅ Array of pointers

✅ Dynamic memory allocation

🧾 Program Description

The program:

Defines a Node structure containing:

vertex

next pointer

Uses an array adj[5] to store adjacency lists.

Adds edges using the addEdge() function.

Displays the graph using the display() function.

The graph contains 5 vertices (0 to 4).

🧠 Concepts Used

Graph Data Structure

Adjacency List Representation

Linked List

Pointers

Dynamic Memory Allocation (malloc)

Arrays of Pointers

🔄 How Adjacency List Works

Each index of the array represents a vertex.

adj[0] → Linked list of neighbors of vertex 0
adj[1] → Linked list of neighbors of vertex 1
...

When an edge is added from u to v:

A new node is created.

It is inserted at the beginning of the linked list of vertex u.

📊 Graph Example Used

Edges added in the program:

0 → 1
0 → 2
1 → 3
3 → 4
📤 Sample Output
Vertex 0: 2 -> 1 -> NULL
Vertex 1: 3 -> NULL
Vertex 2: NULL
Vertex 3: 4 -> NULL
Vertex 4: NULL

(Note: Order may vary because insertion is done at the beginning.)

🚀 How to Run
🔹 Compile the Program
gcc main.c -o output
🔹 Run the Program
./output

(For Windows)

output.exe
📂 Project Structure
📁 graph-adjacency-list
 ├── main.c
 └── README.md
⚠️ Notes

This is a directed graph representation.

The number of vertices is fixed at 5.

Memory is not freed using free().

🔧 Possible Improvements

Make number of vertices dynamic.

Implement undirected graph (add reverse edge).

Add BFS and DFS traversal.

Free allocated memory before exit.

Create menu-driven graph program.

👨‍💻 Author


B.Tech Student

If you want, I can also provide:

⭐ BFS implementation

⭐ DFS implementation

⭐ Undirected graph version

⭐ Short lab submission version
