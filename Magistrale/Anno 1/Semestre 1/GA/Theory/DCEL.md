---
cssclasses:
  - ga
date: 2026-11-03
---
**[[DCEL#The DCEL|Skip to content]]**

Rather unusually, this time we're talking about a data structure instead of an algorithm. DCEL is a data structure to store polygons. What does "DCEL" mean? Stay tuned to find out.

Niklaus Wirth, designer of Pascal, wrote in a famous book that "algorithm + data = program", $A+D=P$, which extremely summarizes the core concept of what computer science does.

You design the ==algorithm==, but you also design or pick the correct ==data structures== to make the algorithm work efficiently. Let's make it clear, we aren't just looking for an algorithm that solves the problem, we're looking for a good **computational complexity**, and in that sense we are in debt to the algorithmists that make them possible.

> Algorithmists study algorithms theoretically, Scateni isn't one.

It turns out that there's a data structure that's really useful for our algorithms, and that's the **DCEL**..

## Recap

### Problem solving

[[Polygon triangulation]], a function, that we can now define as:$$\begin{matrix*}
PT:&DCEL&\to&DCEL \\
& P &\mapsto& trian_P
\end{matrix*}$$
The input is a polygon, the output is the same polygon plus some diagonals. What are the geometric entities in the input? ==Edges== and ==vertices==. In the output we have a set of triangles added to the polygon, basically a set of polygons: each of these can be called a ==face==.

Think of a graph: a graph is formed by ==🔴nodes== and ==🟢edges==, and can contain ==🔵cycles==. ==🔴Vertices==, ==🟢edges== and ==🔵faces==. It's just another way to think about relations between entities.
### Data structure

We have some important relations in graphs. Two of them are ==incidence== and ==adiacency== \[sic\].

* ==Incidence== is a relation between entities of different types.
* ==Adjacency== is a relation between entities of the same type.

So we can have two adjacent vertices, two adjacent edges, two adjacent faces. Or a face incident on an edge, an edge incident on a face, and so on.

Why are these relations important? Because we can call our output a triangle mesh, which is very important for computer graphics, because triangles are always convex, That's important, because you can get a property of a point inside the triangle using linear interpolation of its vertices, useful for example for textures.

> Have you ever used a *video game*? Video games use textures, and everything in video games is made of triangles.
## Storage

### Naïve method

> ==**Goal**==
> Find a "good" way to store a collection of vertices, edges and faces to efficiently ==navigate== them.

> **Definition**
> ==Mesh==: A collection of vertices, edges and faces.

A vertex is a $0\ \text D$ object, an edge is a $1\ \text D$ object, a face is a $2\ \text D$ object. We're working on a plane. We *could* work in a space, but then we'd have to deal with volumes, let's just stay on a plane.

How do we store our entities?

Let's start from the simplest one, a vertex. What is the information we need to store a vertex? For a vertex ==🔴$V$==, we only need a very simple data structure (call it a structure, call it a record, whatever) where you have two fields: ==🔴$x$== and ==🔴$y$==, its coordinates. It's an ordered pair, and to store multiple vertices you can just use an array of pairs, and then you'd have ==🔴$v_0$, $v_1$, $v_2$, $\ldots$==.

==🔴$$\begin{matrix*}[r]
V:\\
& x: \mathbb F \\
& y: \mathbb F
\end{matrix*}$$==
We now have a collection of vertices. Can we describe a polygon with just a collection of vertices? No, but we can describe a cloud of points, which was the input for the [[Convex hull algorithm|convex hull algorithm]].

An edge, ==🟢$E$==. Simple, a pair of vertices. **But**, there's already an immediate smarter solution: because we're using ==🟢open== edges and ==🟢open== faces, I'm obliged to use vertices as endpoints of edges, meaning we don't have to store all our vertices again. But let's ignore that for now.

==🟢$$\begin{matrix*}[r]
E:\\
& start: V \\
& end: V
\end{matrix*}$$==
A face, ==🔵$F$==. You could list all edges and vertices of the face. Could we store less? Could we just store the vertices and deduce the edges from those? It's easier to store the edges and deduce the vertices. So a face can just be a list of edges.

==🔵$$\begin{matrix*}
F:\\
& 0: E \\
& 1: E \\
& 2: E \\
& 3: E \\
& \vdots
\end{matrix*}$$==
So now we can store a triangulation, that's a list of faces, where each face is itself a list of pairs of pairs, and each list in the list can have its own length.

### Usefulness

**What am I actually doing?** I want to query incidences and adjacencies.

My queries:

> ==**Q1**==
> Given a vertex $v_i$ which are the vertices adjacent to it?

Given our list of lists of pairs of floats, how do I answer that? Check every edge, and if one of the end points is $v_i$, add the other end point to the output list of the query. Great, so I can do it! How much does it cost. With $O(n)$ vertices, we have $O(n)$ edges and $O(n)$ faces, it's a search in an unsorted set, giving us $O(n)$ time.

We can do something to improve it.

One way is to modify our data structure to add a list of adjacent vertices, so that we can answer the query in $O(1)$.

> **==Q2==**
> Given a vertex $v_i$, find all the edges incident on it.

Is our list of adjacent vertices useful for this query? No.

Solution, add an incidence table. As in, when you save a vertex, save a list of adjacent vertices, incident edges and incident faces. And so on. But that's complex and redundant, I have the same information repeated several times, so if you want to, say, remove a vertex, it's a mess. And it also wastes memory. Same logic as avoiding magic numbers in code.

## Good method
### Wisdom

So, instead of encoding it explicitly, we can do it implicitly, so that we can efficiently find the answer to queries like this using the relation of incidence and adjacency implicitly encoded in our data structure. But... we should add something.

This remark should be trivial, but... the edges are ordered. If I describe my face with an ordered list of edges counterclockwise, I can say that "after this edge I can find that edge", and repeat until I'm back where I started. So for each edge I have a next edge and a previous edge.

Let's thus use a linked list of edges. Each edge stores its normal data, plus the next edge. But that means that to store a face, I can just store a single edge, because the whole face is stored implicitly in the list of edges, by paying just a little fee.

#todo: images

![[Pasted image 20261103120701.png]]

But I want to store lots of faces.

![[Pasted image 20261103120835.png]]

Oh no......................... In the face $f_i$, $e_i$ comes before $e_j$. But in the face $f_j$, they're reversed.

What's the solution?

Ah, ho provato a rispondere e Scateni mi ha stretto la mano.

> Because an edge is only incident on two faces, we can store two next edges, one for each face.

### The DCEL

To describe a face, in a DCEL, we don't use edges, but what DCELs call ==half-edges==. Some call it a "face edge", but "half edge" is really nice, because it's like you're cutting it in two:

#todo: image

![[Pasted image 20261103121239.png]]

And they always go in different directions. So a DCEL doesn't store edges, but always stores half-edges.

For each vertex, we store its coordinates and just one incident edge:
==🔴$$\begin{matrix*}[l]
V:\\
& x: \mathbb F \\
& y: \mathbb F \\
& E: inc
\end{matrix*}$$==For each half-edge, we store the origin vertex, the next edge, and the previous edge, but also its *twin* half-edge, and the one face it's incident on:
==🟢$$\begin{matrix*}[r]
hE:\\
& origin: \phantom hV \\
& next: hE \\
& prev: hE \\
& twin: hE \\
& inc : \phantom hF
\end{matrix*}$$==
A face is easy, a single half-edge since it defines a linked boundary (though the complete definition of a DCEL includes the possibility of holes, which we'll ignore):
==🔵$$\begin{matrix*}
F:\\
& inc: hE
\end{matrix*}$$==
If $v_i.inc = e_i$, then $e_i.origin=v_i$.

We only store actual positions, actual geometrical information in a vertex, everything else is topological relations.

To find the faces incident on a vertex, $v_i.inc.inc$. But that's only one face, we'll find the other faces later.

#### Our queries!

#damettereinordine

**==Q1==**:
* $v_i.inc.twin.origin$
* Then next, twin, origin, next, twin, origin, until you loop

``` JS
function findAdjacent(vi) {
	let list = [];
	let vj = vi;
	let ei = vj.inc;
	do {
		ei = ei.twin;
		vj = ei.origin;
		ei = ei.next;
		if(vj != vi) list.push(vj);
	} while (vj != vi)
}
```

Non proprio, ho fatto un casino.

**==Q2==**:

Same loop through incident edges we just did, except we save the incident faces instead of the origins. $f_i.inc.twin.inc$ is adjacent to $f_i$. $e=f_i.inc;\ f_i = e.twin.inc;\ list.push(f_i);$.

So, the code of the DCEL is to first encode implicitly adjacency and incidence. But importantly, **each record has a fixed size**!

## Why is it called the DCEL?

Scateni si stava dimenticando.

> **OH!** Right.

Doubly Connected Edge List. The core of the data structure is the doubly linked list of edges.