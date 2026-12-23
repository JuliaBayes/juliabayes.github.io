---
title: "Have you got all day?"
author: "Jessica Cox"
date: 2026-12-19
description: "I'll take HTHH. You can have any other four tosses you like."
categories: [Wren, FlexiChains]
---

Ever played [Penney's game](https://theory.stanford.edu/~blynn/pr/penney.html)?

I've got a coin of rather dubious provenance.
I toss it four times and get two heads and two tails.

Right, practice over. We start afresh with the same coin.

I pick `HTHH`. You pick a different sequence of four tosses.
We toss the coin until one of our sequences appears on four consecutive tosses.
First to see their sequence wins.

**What do you pick?**

Let's give the probability of heads $p$ a uniform prior.
Given $p$, the tosses are independent, practice tosses and all.

For any given $p$ we can calculate your chance of winning and the expected length of the game for all 15 replies.

After each toss we only need to remember the longest suffix that starts either sequence.
For instance, if you pick `HHTH` and we toss `HHH`, we're back at `HH`.

That gives us a small Markov chain for each reply.
For win probabilities we average over the two possible next states.
For the expected wait we also count the toss we just made.

```{.julia .cell-code code-fold="true" code-summary="Define race and solve_race"}
function race(a, b)
    states = unique([s[1:i] for s in (a, b) for i in 0:(length(s) - 1)])
    function next(s)
        s == a && return -1
        s == b && return 0
        return argmax([endswith(s, t) ? length(t) : -1 for t in states])
    end
    return [next(s * c) for s in states, c in "HT"]
end

function solve_race(race, p, quantity)
    n = size(race, 1)
    A = zeros(n, n)
    rhs = fill(quantity == :time ? 1.0 : 0.0, n)
    for i in 1:n
        A[i, i] = 1
        for (j, prob) in enumerate((p, 1 - p))
            dest = race[i, j]
            if dest > 0
                A[i, dest] -= prob
            elseif dest == 0 && quantity == :win
                rhs[i] += prob
            end
        end
    end
    return (A \ rhs)[1]
end
```

That's 15 little systems of linear equations per quantity.
Let's make both [tracked quantities](https://juliabayes.org/Wren.jl/stable/howtos/tracked-quantities/) in Wren.

```{.julia .cell-code}
using Wren, Wren.Dists, FlexiChains
using Random: Xoshiro
using Statistics: mean
using DynamicHMC: default_warmup_stages
import ForwardDiff

@wren function game(n, races)
    p ~ Beta(1, 1)
    heads ~ Binomial(n, p)
    @track wins = solve_race.(races, p, :win)
    @track times = solve_race.(races, p, :time)
end
```

Fortunately Wren skips both calculations when it evaluates the gradient.
Passing `track=false` to `nuts` skips them for the saved draws too.
Once we've got our draws, let's ask for just the win probabilities.

```{.julia .cell-code}
mine = "HTHH"
patterns = Iterators.product(fill("HT", length(mine))...)
replies = filter(!=(mine), vec(join.(patterns)))
races = race.(mine, replies)

model = game(4, races) | (; heads=2)
draws = nuts(Xoshiro(42), model, 1000, 4;
    adtype=AutoForwardDiff(), track=false, progress=false,
    warmup_stages=default_warmup_stages(; terminating_steps=150))

wins = tracked_quantities(model, draws; track=:wins)
probs = mean(wins[@vn(wins)])
best = sortperm(probs; rev=true)[1:2]
replies[best], probs[best]
```

I got **62.49%** for `HHTH` and **61.81%** for `THTH`.

That's a bit close for comfort.
We've only got one unknown, so let's check by integrating over $p$ on a fine grid.

```{.julia .cell-code code-fold="true" code-summary="Checking the win probabilities"}
function integrate(model, m, quantity)
    xs = [VarNamedTuple(p=(i - 0.5) / m) for i in 1:m]
    weights = [exp(logjoint(model, x)) for x in xs]
    values = [tracked_quantities(model, x; track=quantity)[quantity]
              for x in xs]
    return sum(weights .* values) ./ sum(weights)
end

grid_probs = integrate(model, 1_000, :wins)
leaders = sortperm(grid_probs; rev=true)[1:2]
replies[leaders], grid_probs[leaders]
```

Still `HHTH`, by **62.389%** to **62.205%**.

Before you commit, how long have you got?

We can ask for the expected game lengths on the very same draws.
This time Wren skips the win probabilities.

```{.julia .cell-code}
times = tracked_quantities(model, draws; track=:times)
waits = vec(times[@vn(times)])
mean(waits)[best]
```

About **49 tosses** for `HHTH` and **20** for `THTH`.

Let's check those on the grid too.

![](penney.svg){fig-alt="The running averages after 4,000 draws suggest 49 tosses for HHTH and 20 for THTH. On finer grids the estimate for HHTH keeps climbing while THTH settles near 21."}

```{.julia .cell-code code-fold="true" code-summary="Plotting code"}
using CairoMakie

sizes = round.(Int, 10 .^ (1:0.25:4))
grid_times = [integrate(model, m, :times) for m in sizes]

navy, blue, red = "#1A1A2E", "#4063D8", "#BD3736"
fig = Figure(size=(640, 570), fontsize=20, figure_padding=22)
style = (; titlealign=:left, titlecolor=navy, xgridvisible=false)
a = Axis(fig[1, 1]; style..., title="Running mean (tosses)",
    xlabel="Posterior draws", xticks=0:1000:4000, yticks=0:20:80)
b = Axis(fig[2, 1]; style..., title="Mean on a finer grid (tosses)",
    xlabel="Grid points", xscale=log10, yticks=0:40:160,
    xticks=([10, 100, 1000, 10000], ["10", "100", "1,000", "10,000"]))

for (i, colour, line) in zip(leaders, (red, blue), (:solid, :dash))
    running = cumsum(getindex.(waits, i)) ./ eachindex(waits)
    lines!(a, running; color=colour, linestyle=line, linewidth=2.5,
        label=replies[i])
    scatterlines!(b, sizes, getindex.(grid_times, i); color=colour,
        linewidth=3, linestyle=line, markersize=10)
end
axislegend(a; position=:rt, orientation=:horizontal, framevisible=false,
    patchsize=(42, 18))
limits!(a, 0, length(waits), 0, 88)
limits!(b, 8, 12_500, 0, 175)
hidespines!(a, :t, :r)
hidespines!(b, :t, :r)
rowgap!(fig.layout, 26)
save("penney.svg", fig)
fig
```

Ah.

With `THTH`, the expected length is about **20.90 tosses**.
With `HHTH`, it's **infinite**.

<details>
<summary class="text-body">How can a game that ends almost surely take infinitely long on average?</summary>

For any $0<p<1$, even disjoint blocks of four tosses give us independent chances to finish.
Eventually we do, almost surely.

The practice tosses give us a `Beta(3, 3)` posterior with density

$$
f(p)=30p^2(1-p)^2.
$$

Both `HTHH` and `HHTH` need three heads.
The probability that either appears in any particular window of four tosses is $2p^3(1-p)$.

In the first $m$ tosses there are at most $m$ such windows.
By the union bound, the chance we've finished by then is at most $2mp^3$.

Take $m=\lfloor 1/(4p^3)\rfloor$.
At least half the time we're still playing after $m$ tosses, so the expected wait is at least $m/2$.

Near zero that lower bound grows like $1/p^3$.
Multiply by the posterior density and we're integrating a multiple of $1/p$ all the way down to zero.

Now pick `THTH`.
Even if we only check disjoint blocks of four tosses, each block wins for you with probability $p^2(1-p)^2$.
The real game can finish earlier, so

$$
\mathbb E[T\mid p]\leq\frac{4}{p^2(1-p)^2}.
$$

The posterior density cancels that denominator rather nicely.

</details>

I'd forgo the 0.184 percentage points if I were you.
I've got things to do.

The example runs with Julia 1.13.3. Download [Project.toml](Project.toml) and
[Manifest.toml](Manifest.toml) into the same folder. Run
`julia --project=. -e 'using Pkg; Pkg.instantiate()'` there to install the
recorded environment.
