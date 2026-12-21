+++
title = "What the inverse transpose does"
date = 2026-12-21
slug = "inverse-transpose"
[taxonomies]
tags = ["math", "graphics"]
[extra]
og_type = "article"
use_katex = true
show_toc = true
+++

If you've ever done graphics programming, you'll have [encountered][learnogl] the idea
that normals, in order to stay perpendicular to the surfaces they represent,
should transform with the inverse transpose of the model matrix.
You might also have seen an algebraic argument showing why,
but it's probably still a little mysterious what the inverse transpose's geometric meaning is.
This thought happened to cross my mind the other day,
and I thought my interpretation was worth sharing, so here you go.

<!-- more -->

I'll expect the reader to know enough linear algebra to know what vectors and matrices are,
but let's define some relevant terms.

The 3D models we use in computer graphics (most of the time)
are triangulated surfaces consisting of points with coordinates in some reference frame.
The points also come with _normal vectors_,
which tell us the direction perpendicular to the surface at that point.
To make a model move, rotate and stretch, we transform the model's points
by multiplying them with a matrix which we call the _model matrix_.
(Technically this is a 4x4 matrix operating on so-called homogeneous coordinates;
the fourth column is what lets us move the model away from the origin.
But normals are direction vectors that aren't affected by translation,
so let's forget that part here.)
The question I'm looking to answer is:
how do we transform the normal vectors so that they stay perpendicular to surfaces?

Let's start by considering some simple special cases.
What if the model matrix is a pure rotation?
In that case, all angles within the model remain unchanged,
including the angles of the <span style="color: #ee8f2a">normals</span>
to the <span style="color: #4bcdc9">surface</span>,
so the model matrix actually transforms the normals correctly!
(Why we seemingly don't need the inverse transpose here is left as an exercise to the reader.)

![A triangle with normal vectors as arrows pointing out of its edges,
seen in two different orientations.](rotation.svg)

On the other hand, what if the model matrix is a scaling?
If it scales _uniformly_, angles are once again preserved
and the normal vector only changes its length,
which we don't care about here.
The problem only becomes apparent when we scale by different amounts along different axes.
Fortunately, this being _linear_ algebra,
we can think one axis at a time instead of drawing a complicated 3D picture
where everything happens at the same time.
So consider the model matrix
$$
M = \begin{bmatrix}
  2 & & \\
  & 1 & \\
  & & 1 \\
\end{bmatrix},
$$
which stretches only in the X direction, and the pictured triangle:

![A right triangle with a normal vector illustrated on the hypotenuse.
Then same triangle but wider, with the normal vector also stretched
so that it's not perpendicular to the hypotenuse anymore.](scaling_wrong.svg)

If we transform the <span style="color: #ee8f2a">normal</span> with $M$, it stretches the same way,
even though the stretching actually turns the edge in the opposite direction!
What I'm about to tell you is easy to show with algebra,
but I want to explain this entirely with geometry, so here's another triangle,
this time with the <span style="color: #ee8f2a">normal</span>
seen as bisecting it instead of sticking out of it.

![A right triangle where the normal vector is the perpendicular bisector
from the right corner to the hypotenuse.
Edge lengths are labelled as a and b, and coordinates of the normal
(which are also perpendicular bisectors of the two smaller right triangles)
as n_x and n_y.](trig_moment.svg)

There are similar triangles here
(which I've attempted to clarify with angle markers),
and trigonometry tells us that the ratio between side lengths
$a$ and $b$ is the same as the ratio between the normal's coordinates $n_x$ and $n_y$,
$$
\frac{n_x}{n_y} = \frac{b}{a}.
$$
If we hit this triangle with $M$, it doubles $a$, so for the new normal $(n_x', n_y')$ we have
$$
\frac{n_x'}{n_y'} = \frac{b}{2a}.
$$
Keeping $n_y$ constant, that implies
$$
n_x' = \frac{1}{2}n_x.
$$
We can replace the factor of 2 with any number $x$,
and we get the general fact that for any scaling in the x-axis direction,
the normal's x-coordinate scales by its reciprocal.
Repeat for all axes and you find that when $M$ is a scaling,
normals transform with $M^{-1}$!

{% sidenote() %}
This whole time I'm completely ignoring the magnitude of the normal,
which is supposed to be a unit vector,
but even in actual applications we do exactly what I'm doing right now
and just remember to normalize the vector before using it.
{% end %}

Now comes the interesting part: what about the general case,
where $M$ is just any matrix?
The two cases just discussed actually tell us everything we need!
We only need one very cool fact about matrices,
which is that they always admit a [singular value decomposition][svd] (SVD).
This says that any matrix can be expressed as
$$
M = U \Sigma V,
$$
where $U$ and $V$ are orthogonal matrices (pure rotations!)
and $\Sigma$ is a diagonal matrix (a pure scaling!).
{% sidenote() %}
I've changed the notation slightly, leaving out the transpose of $V$
in the usual SVD formula, to make the following steps easier to read.
{% end %}
In other words, _any_ linear transformation
is a rotation, followed by a scaling, followed by another rotation.

The SVD gives a nice geometric interpretation of the transpose:
$$
M^T = (U \Sigma V)^T = V^T \Sigma^T U^T = V^{-1} \Sigma U^{-1}
$$
where the last step follows from the facts that a rotation's transpose is the inverse rotation
and a scaling doesn't change when transposed, or in other words $U^T = U^{-1}$, $\Sigma^T = \Sigma$.
What this says is that the transpose of a matrix does the opposite rotations
compared to the original matrix, but with the same scaling in between.
(Contrast this with the inverse, which is simply the whole process backwards,
$M^{-1} = V^{-1} \Sigma^{-1} U^{-1}$.)

{% sidenote() %}
I originally learned about this interpretation somewhere on the math StackExchange,
probably from [this answer](https://math.stackexchange.com/questions/37398/what-is-the-geometric-interpretation-of-the-transpose).
{% end %}

Now combine this with the special cases we've seen
for normals transforming under rotations and scalings:
normals should follow along with rotations and do the opposite of scalings.
Or in SVD terms, we're looking for the matrix
$$
U \Sigma^{-1} V.
$$
This is precisely the inverse transpose!
See:
$$
(M^{-1})^T = ((U \Sigma V)^{-1})^T = (V^{-1} \Sigma^{-1} U^{-1})^T = U \Sigma^{-1} V.
$$
And that's why this is how normals transform,
understood geometrically, hopefully no longer mysterious at all!
(Or at least kicking the mystery down the road to why the SVD always exists.)


[learnogl]: https://learnopengl.com/Lighting/Basic-Lighting
[svd]: https://en.wikipedia.org/wiki/Singular_value_decomposition
