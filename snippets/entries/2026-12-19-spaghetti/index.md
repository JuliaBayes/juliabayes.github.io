---
title: "How long is a piece of spaghetti?"
author: "Jessica Cox"
date: 2026-12-19
description: "Break a stick into n pieces. How long is the longest piece, and can you make a polygon?"
categories: [Wren, FlexiChains]
---

I've asked this question a fair few times.

Take a stick of spaghetti. Call its length one.
Choose $n-1$ break points independently and uniformly along the whole stick.
Now snap it at each of those points.

**How long is the longest piece, on average?**

And since we've gone to the trouble of breaking it, **what's the probability we can make a polygon?**
Use all $n$ pieces, one per side.

Let's ask Wren.
`sort` gives us the order statistics of our break points.
Include both ends of the stick and `diff` gives us the piece lengths.

For $n \geq 3$, we can make a polygon exactly when the longest piece is shorter than the rest put together.
So we use `@track` twice, once for the length and once to check if it's less than half.

```{.julia .cell-code}
using Random: Xoshiro
using Statistics: mean
using Wren, Wren.Dists, FlexiChains

@wren function spaghetti(n)
    @iid cuts ~ Uniform(0, 1) size=(n - 1)
    pieces = diff([0; sort(cuts); 1])
    @track longest = maximum(pieces)
    @track polygon = longest < 0.5
end

function estimate(rng, n)
    draws = prior(rng, spaghetti(n), 100_000; progress=false)
    return (; longest=mean(draws[@vn(longest)]),
              polygon=mean(draws[@vn(polygon)]))
end

rng = Xoshiro(42)
ns = 3:12
estimates = [estimate(rng, n) for n in ns]
first(estimates)
```

That's 100,000 sticks for each $n$.
For three pieces, we get a mean length of 0.6114 for the longest piece and a 24.96% chance of a triangle.
The exact answers are $11/18$ and $1/4$.

In general, if $M_n$ is the length of the longest piece,

$$
\mathbb E[M_n] = \frac{1}{n}\sum_{k=1}^n \frac{1}{k}
$$

and

$$
P(M_n < 1/2) = 1 - \frac{n}{2^{n-1}}.
$$

![](spaghetti.svg){fig-alt="From three to twelve pieces, the mean length of the longest piece drops from 61 to 26 per cent of the stick. The chance of making a polygon rises from 25 to over 99 per cent. The Wren estimates agree with both curves."}

```{.julia .cell-code code-fold="true" code-summary="Plotting code"}
using CairoMakie

expected_longest(n) = sum(1 / i for i in 1:n) / n
p_polygon(n) = 1 - n / 2.0^(n - 1)

fig = Figure(size=(620, 550), fontsize=20, figure_padding=22)
style = (; titlealign=:left, titlecolor="#1A1A2E", xgridvisible=false,
         xticks=ns, ytickformat=ys -> string.(round.(Int, 100 .* ys), "%"))

a = Axis(fig[1, 1]; style..., title="Mean length of the longest piece",
    yticks=0.2:0.1:0.6)
b = Axis(fig[2, 1]; style..., title="Chance of forming a polygon",
    yticks=0:0.25:1, xlabel="Number of pieces")

for (ax, f, key) in ((a, expected_longest, :longest), (b, p_polygon, :polygon))
    lines!(ax, ns, f.(ns); color="#1A1A2E", linewidth=2.5, label="Exact")
    scatter!(ax, ns, getproperty.(estimates, key); color="#4063D8",
        markersize=13, strokewidth=1.5, strokecolor=:white, label="Wren")
    hidespines!(ax, :t, :r)
end
ylims!(a, 0.18, 0.65)
ylims!(b, -0.02, 1.06)
axislegend(a; position=:rt, framevisible=false)
rowgap!(fig.layout, 26)
save("spaghetti.svg", fig)
fig
```

<details>
<summary class="text-body">Where did the harmonic numbers come from?</summary>

The $n-1$ sorted break points have constant density $(n-1)!$ over all possible ordered positions.
The map from these positions to the first $n-1$ lengths has a triangular Jacobian with ones on the diagonal.
The last length is whatever's left.
So the lengths are uniform on the simplex of $n$ non-negative numbers that sum to one.

That deals with the polygon question almost immediately.
For the leftmost piece to take up at least half the stick, all $n-1$ break points must lie in the right half.
That happens with probability $2^{-(n-1)}$.
By symmetry, the same goes for any piece.
Two pieces longer than half a stick would be quite the bargain.
Exact ties have probability zero, so we multiply by $n$ and take the complement.

For the longest piece, let's borrow [a trick from Lars Holst](https://imprs-lectures.aei.mpg.de/wp-content/uploads/2023/12/Holst_StickBreakingDistributions.pdf#page=4).
Start $n$ independent exponential clocks of rate one.
Call their ringing times $X_1,\ldots,X_n$ and let $T$ be their sum.

The joint density of the ringing times is $e^{-t}$, where $t$ is their sum.
Changing variables to $T$ and the first $n-1$ proportions $X_i/T$ gives us a Jacobian factor of $t^{n-1}$.
The new density $e^{-t}t^{n-1}$ doesn't depend on the proportions!

So the proportions are uniform on the very same simplex and independent of $T$.
The last clock rings at $T$ times the largest proportion.
Since $\mathbb E[T]=n$, we have

$$
\mathbb E[\max_i X_i] = n\,\mathbb E[M_n].
$$

How long do we wait for that last clock?
The probability that all $n$ clocks stay silent until time $t$ is $(e^{-t})^n=e^{-nt}$.
So the first wait has mean $1/n$.
By memorylessness, the remaining $n-1$ clocks might as well have just started.
So we wait another $1/(n-1)$ on average, and so on, down to one last clock with mean waiting time one.

There's our harmonic number.

</details>

On average, a triangle costs four sticks of spaghetti.
A quadrilateral costs two.

The example runs with Julia 1.13.3. Download [Project.toml](Project.toml) and
[Manifest.toml](Manifest.toml) into the same folder. Run
`julia --project=. -e 'using Pkg; Pkg.instantiate()'` there to install the
recorded environment.
