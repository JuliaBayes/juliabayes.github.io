---
title: "Three chances to my one"
author: "Jessica Cox"
date: 2026-12-19
description: "You win on a one, two or three. I win on a six. Who gets to choose when we stop?"
categories: [Wren, FlexiChains]
---

I have a perfectly fair six-sided die.
Actually, bring your own.

We'll roll it until the running total **exceeds** $n$.
Only the last roll counts.

- On a one, two or three, I pay you €1.
- On a six, you pay me €1.
- On a four or five, we call it a draw.

You get three numbers. I get one.

I'm going to suggest $n=5$.

Suppose we roll a six followed by a two.
At $n=5$, I win on the first roll.
Had you insisted on six, you'd have won on the second.

Let's use the same sequence of rolls for every threshold from 1 to 20.
Even if we roll nothing but ones, 21 rolls will do.
In Wren, we can use `@track` to keep the last roll for each threshold.

```{.julia .cell-code}
using Random: Xoshiro
using Statistics: mean
using Wren, Wren.Dists, FlexiChains

profit(k) = (k == 6) - (k <= 3)

@wren function game(m)
    @iid rolls ~ Categorical(fill(1 / 6, 6)) size=(m + 1)
    totals = cumsum(rolls)
    @track last_roll = [rolls[findfirst(>(n), totals)] for n in 1:m]
end

ns = 1:20
draws = prior(Xoshiro(42), game(last(ns)), 100_000; progress=false)
estimates = [mean(profit, draws[@vn(last_roll[n])]) for n in ns]
estimates[5:6]
```

Across 100,000 games at each threshold, I made 7.60 cents a game at $n=5$ and lost 7.59 cents at $n=6$.

We can work this out exactly too.
If the first roll $k$ exceeds $n$, I get `profit(k)`.
Otherwise, we're playing precisely the same game with threshold $n-k$.

For $n=0$, there's only one roll and my expected profit is $-1/3$ of a euro.
From there we just average over the six possible first rolls.
Julia starts counting at one, so `v[n + 1]` holds my expected profit at $n$.

```{.julia .cell-code}
function expected_profits(m)
    v = zeros(Rational{BigInt}, m + 1)
    for n in 0:m, k in 1:6
        outcome = k > n ? profit(k) : v[n - k + 1]
        v[n + 1] += outcome // 6
    end
    return v[2:end]
end

exact = expected_profits(80)
Float64.(exact[[5, 6, 80]])
```

So I stand to make **7.98 cents** a game at $n=5$.
Increase $n$ by one and suddenly I'm paying you **7.35 cents** a game.

![](last-roll.svg){fig-alt="The exact expected profit changes sign several times as the threshold increases. It peaks at 7.98 cents at five, falls to minus 7.35 cents at six and tends to zero. Wren estimates follow the same pattern."}

```{.julia .cell-code code-fold="true" code-summary="Plotting code"}
using CairoMakie

fig = Figure(size=(650, 400), fontsize=20, figure_padding=22)
ax = Axis(fig[1, 1]; title="My expected profit (cents per game)",
    titlealign=:left, titlecolor="#1A1A2E", xlabel="Threshold n",
    xticks=ns, xticklabelsize=17, yticks=-20:4:8, xgridvisible=false)

cents = 100 .* Float64.(exact[ns])
barplot!(ax, ns, cents; color="#4063D8", width=0.76, label="Exact")
hlines!(ax, 0; color="#1A1A2E", linewidth=1)
scatter!(ax, ns, 100 .* estimates; color="#1A1A2E", markersize=12,
    strokecolor=:white, strokewidth=1.5, label="Wren")
hidespines!(ax, :t, :r)
limits!(ax, 0.3, 20.7, -24, 13)
for (n, valign, offset) in ((5, :bottom, 8), (6, :top, -8))
    text!(ax, n, cents[n]; text=string(round(cents[n]; digits=2), "¢"),
        align=(:center, valign), offset=(0, offset), color="#243BA4", font=:bold)
end
axislegend(ax; position=:rb, framevisible=false)
save("last-roll.svg", fig)
fig
```

Why does this end up looking suspiciously like a fair game?

Suppose a six takes our total from 9 to 15.
That's the last roll for *six* different thresholds, 9 through 14.
A one only ever gets to be the last roll for *one* threshold.

This is [size bias](https://maths.dur.ac.uk/users/nicholas.georgiou/ASP24/asp-slides/asp.html#123).
As $n$ grows, the probability that the last roll is $k$ tends to $k/21$.

I get $6/21$. You get $(1+2+3)/21$.

Ah.

<details>
<summary class="text-body">Where did the 21 come from?</summary>

Let $u_j$ be the probability that our running total ever equals $j$, starting from zero.
For the last roll $K_n$ to be $k$, we need to reach one of the totals $n-k+1,\ldots,n$ and then roll $k$.

For $n\geq 6$ this gives

$$
P(K_n=k)=\frac{1}{6}\sum_{i=0}^{k-1}u_{n-i}.
$$

Now $u_j$ is the average of the previous six values for $j\geq 6$, by conditioning on the first roll.
Why do these averages converge?

Take any block of six consecutive values.
All six values in the next block lie between the smallest and largest in this one.
What's more, each gives at least a sixth of its weight to the last value in this block.
So the next block's range is at most $5/6$ of the current one.

Call the limit $u$.
Then $P(K_n=k)$ tends to $ku/6$.
The six probabilities must sum to one, so

$$
\frac{u}{6}(1+2+3+4+5+6)=1.
$$

Hence $u/6=1/21$.

</details>

Incidentally, at $n=80$ I still come out ahead by about $4.53\times 10^{-12}$ euros a game.
At one game a second, my expected profit after 7,000 years is about €1.

Five it is.

The example runs with Julia 1.13.3. Download [Project.toml](Project.toml) and
[Manifest.toml](Manifest.toml) into the same folder. Run
`julia --project=. -e 'using Pkg; Pkg.instantiate()'` there to install the
recorded environment.
