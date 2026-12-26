---
cssclasses:
  - ga
---
> Voronoi diagrams are named after the Russian Georgy Voronoy, Георгий Вороной, and aren't pronounced Voronuà as if it was French.

Space partitioning: something we've been doing since the beginning of the course. But now it's special.

The interesting thing is that the same thing is called by different people's name in different fields, because during the last two centuries, it was invented independently more than once. In computational geometry (though of course this field didn't exist then), we call it **Voronoi diagrams**, in other fields they're called **Dirichlet tessellations**.

The idea is very simple. Let's start from an example, like an art gallery again.

## Concept

> Suppose you're in charge of the IT sector of a supermarket.
> You're asked by your boss: we have a supermarket ==🔴here==, ==🟠there==, ==🟢there==, ==🔵there==. You must tell me where I can open the next supermarket to maximise profits (of course, that's what capitalism is for, not to make things better).
> How do you reason to satisfy your boss?

Let's make some assumptions: all the shops are selling the same goods at the same price, so the best shop for you is **the closest**; so all customers are shopping "near home", a proxy for this property is the ==euclidian distance== (of course you actually follow the streets but let's assume a perfectly spherical cow).

So all the points closer to $s_i$ than to any other shop $s_j$ belong to the "area of influence" of $s_i$.

## Definition

The main point is computing the area of influence, and that's the ==Voronoi diagram== built on the set of, in this case shops, points.

Now we can give the definitions of Voronoi diagram:

> **==Voronoi diagram==**
> Given a set $P = \{p_1,p_2,\ldots,p_n\}$ of $n$ points in the plane called *sites*, $\mathcal V(P)$ is the partition of the plane where each point $q$ belongs to the face $\mathcal V(p_i)$ if and only if $q$ is closer to $p_i$ than to any other site of $P$.

We immediately know this partition is a subdivision of the plane, which is made by vertices, edges and faces. We already know how many faces our diagram has, that's $|P|$. Immediate property:

- $\mathcal V(P)$ has $n$ faces.

### Example

What's the simplest example?
- With $0$ sites, .
- With $1$ sites, the face is the whole plane.
- $2$ sites is the simplest real example.

First question: can I connect the sites with a segment? Yes. Find the midpoint of the segment. Half of the segment belongs to $\mathcal V (p_1)$ and half to $\mathcal V (p_2)$, divided by the midpoint. How do I extend it to the whole plane? Draw a line perpendicular to the segment passing through the midpoint. That is, a line made by points equidistant to $p_1$ and $p_2$. That line is called the ==bisector== of the pair $(p_1, p_2)$.

![[Pasted image 20261226014825.png]]

Let's call one halfplane ==🔵$h(p_1,p_2)$== (points closer to $p_1$), and the other ==🔴$h(p_2,p_1)$==. Just that line is the Voronoi diagram of these two sites.

We can start to think that all these operations can be done in constant time.

What's the next simplest case? Three sites. What we can do is trace the bisectors.

![[Pasted image 20261226015345.png]]

Oh, funny, the bisectors intersect in one point. Of course, it's a coincidence, right?

> Prove that it's not a coincidence (assuming the sites aren't colinear):
> Two lines $l_{1,2}$ and $l_{1,3}$ always intersect at one point, called $q$.
> $D(q,p_1)=D(q,p_2)$ because it's on the $l_{1,2}$ bisector.
> $D(q,p_1)=D(q,p_3)$ because it's on the $l_{1,3}$ bisector.
> By transitive property, $D(q,p_2)=D(q,p_3)$, so $q$ is on the $l_{2,3}$ bisector.
> So, $q$ is on all three bisectors.

We get six slices. Each slice is part of three half-planes. You can give each slice three labels, one per half-plane. For each slice, two labels will be the same, you can assign a slice to a site based on the one that repeats twice.

![[Pasted image 20261226020231.png]]

![[Pasted image 20261226020543.png]]

this is now a graph with three faces, three edges and one vertex. Do you remember the Euler formula for planar graphs? $v-e+f=2$, in our case that's $1-3+3=1$, it seems this is not a planar graph: our lines have only one endpoint. We're missing at least one vertex. Let's add it.

![[Pasted image 20261226020803.png]]

Easy. Nice trick.

## Generalizing

### Bruteforce algorithm

Let's say you wanna do that with six sites. To find the face corresponding to each site, you have to take all the half-planes it forms with other sites, and find their intersection:$$\mathcal V (p_i) = \bigcap \limits _{j \in [1,n]}^{j \neq i}h(p_i, p_j)$$
Now we have an algorithm. Does it work? Yes. Is it efficient? Maybe not. I have $n$ sites, $n-1$ pairs for each site, and as is tradition for brute-force algorithms, the complexity is $O(n^2)$.

### Efficiency

Why should I not be enough satisfied? Unfortunately, someone proved that the computation of the Voronoi diagram has the same computational complexity as sorting: $O(n \log n)$.

We can also think something else. Wait a moment. We have six sites, and the face we computed has five edges. So we can learn something from this experience, let's try to write it down.

> Each face can have $n-1$ edges.
> We have $n$ faces.

So. Let's make some simple computation. $n^2-n \in O(n^2)$ edges.

Wait a moment, wait a moment. You tell me that we can find $O(n^2)$ edges in $O(n \log n)$ time? How come? It's impossible! So there is something wrong. I have to prove that there are $O(n)$ edges.

#### Proving that there are $O(n)$ edges

#todo: capire

Suppose we have $\mathcal V(P)$ computed. It has $n$ faces, but it has also a certain number of edges, $n_e$, and a certain number of vertices, $n_v$. Can we say that Euler's formula applies? No. But we can do the same trick, which is geometrically impossible but morphologically possible, we add a vertex and can apply the Euler formula. $n_v+1-n_e+n=2$. How many edges have two vertices? Eh? Ha scritto $2n_e = \sum deg(v_i)$.

Also, for each vertex, $deg(v_i)\geq3$. So, $2n_e \geq 3(n_v+1)$. I want to derive an upper bound for the number of vertices and the number of edges.

- $(n_v+1)-n_e+n=2$
- $n_e=-2+n_v+n+1$
- $n_e = n+n_v-1$

Let's substitute:

- $2(n+n_v-1) \geq 3(n_v+1)$

Now I can find an upper bound for $n_v$.

- $2n+2n_v-2 \geq 3n_v + 3$
- $2n_v-3n_v \geq 3+2-2n$
- $-n_v \geq 5-2n$
- $n_v \leq 2n-5$

So $n_e \leq 3n-6$. So both $n_v$ and $n_e$ are $\in O(n)$.

### Fortune's algorithm

It'd be nice to be able to use a sweeping line algorithm, but as we'll see, we can't do that. What we can do is use a *beach line*, a union of parabola arcs, which we will define based on the sweeping line.

[[20261202]]

[[Fortune's algorithm|See the algorithm more in depth.]]

## Actually building the diagram

[[20261215]]