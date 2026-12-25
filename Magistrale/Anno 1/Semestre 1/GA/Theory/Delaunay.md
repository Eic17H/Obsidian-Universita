---
cssclasses:
  - ga
---
#todo **credo di aver messo in ordine questo documento sull'altro computer e non averlo committato, da controllare più avanti quando riavrò quel computer**.

> Delaunay was Russian, Делоне́, and it's pronounced as if it was French, Deloné.

A new, completely different method for triangulation, with less constraint.

Our old approach was to draw a diagonal whenever we could, without taking into account the quality of the triangluation. And indeed ==quality== is the main factor we should think about when we think of Delaunay triangulation.

## Example

Imagine you're building a digital terrain model. Let's simplify it to a plane. What can we measure in every single point on the surface of the Earth? Height above sea level (ignoring that sea level isn't constant). How do you wanna measure it? At every single point? Rather, at discrete points.

What we get isn't truly 3D data, it's 2.5D, as no two points can be vertically aligned, height isn't a real coordinate, so we can't represent caves or cliffs.

There are two options: a regular grid of samples or scattered samples.

A regular grid seems simpler. For every square, you have four data points, and you interpolate inside the square. That's perfectly fine for a top-down view, but with something like Google Earth you may wanna tilt it. And when you tilt it, you have to lift each point proportionately to its height. There are some problems with this:
- Trace a new shape based on those, and you may not end up with a square, or not even a convex quadrilateral.
- The points will very likely not be coplanar, so they may not form a polygon at all.
- The linear interpolation inside a quadrilateral is not unique based on vertices.
- You're giving the same information density to places with less variation and places with more variation, while a hilly plain may benefit from more resolution, while plains are adequately described with sparser samples.

#todo: immagine

To solve these problems, we can switch to triangles and sparse samples that vary in density. So the concept is:
- Given scattered sample points.
- Triangulate the set.
- Each point has an elevation.
- Project the whatever #slide 

Problem: The result depends on the underlying triangulation. How can we figure out if the real position on Earth of a point that is not a sample (a point inside a triangle) is correct? We didn't measure it, so we need to deduce it using interpolation.

#todo: immagine catena montuosa interrotta da diagonale t

![[Delaunay 2026-12-22 11.55.04.excalidraw]]
## Quality

> A triangulation has a ==good== quality when the triangles are regular as possible.

What's the most regular triangle possible? Equilateral triangles. But of course it's not possible to have only equilateral triangles.

Let's now really explain what a triangulation is:

> **Triangulation** of a set of points:
> A maximal planar subdivision.

Which means that you cannot add any edge to your subdivision that does not cross the existing one.

The triangulation stays in the convex hull. The edges of the convex hull are always edges of the triangulation.

There's also another thing: given $P$, the number of triangles and edges is the same for ==ANY== triangulation of $P$:
- If $P=\{p_1,p_2,\ldots,p_n\}$ is a set of $n$ points, we have $m$ triangles.
- Let's say we have $k$ points on the convex hull.
- We always know that $n-n_e+n_f=2$.
- We know that $n_f=m+1$.
- Each triangle has $3$ edges, the outside has $k$ edges, if we sum them all they're all double counted, so $n_e=\tfrac{3m+k}{2}$.
- Let's plug it into the Euler formula: $n-\tfrac{3m+k}{2}+m+1=2$, which means $m=2n-k-2$. And this is true for any value of $n$ and $k$.
- Plug it back into the other one and we get that $n_e=3n-k-3$.
	- Now plug that into the Euler formula, $n-3n+k+3+2n-k-2+1=2$, it simplifies to $0\ {\overset \times =}\ 0$.

How do we measure the regularity of a triangle? We could measure the edges, but we want alike triangles to be considered the same, so we just measure the angles. A regular triangle has all angles being the same.

#todo: capire se avere $T$ o $\mathcal T$, perché Scateni scrive una sorta di $\tau$ che chiama "ti"

$m$ triangles form $3m$ angles. And the sum of all $3m$ angles is $180m°$. I can sort the angles and put them in a vector, called the *angle vector* of the triangulation, $AV(T_i)$. We want to minimise the variance, and how do we know we're at a minimum? When we have the greatest possible value for the smallest element in the vector.

The core of the triangulation algorithm is the ==edge flip==:

#todo: immagini

I can change a triangulation by performing an edge flip. That only changes six angles, the ones involved in the quadrilateral, all other ones aren't changing. An edge flip is an improvement of the total angle vector if it improves the angle vector of the local quad. I only need to check the two triangles that are sharing the edge.

#todo: teorema di talete in un altro documento

#todo:
![[20261222]]