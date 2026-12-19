---
title: "Just simulate a few more games"
author: "Jessica Cox"
date: 2026-12-19
description: "How do you condition on a score you never see in a simulation? Let's play darts with Wren."
categories: [Wren, FlexiChains]
---

I've just scored 1,500 points at darts.
Before you're too impressed, I did throw 1,000 darts.

The rules at my local are a little unusual.
For the first 500 throws, a hit scores one point. For the next 500, it scores three.
Let's call these singles and trebles.
I have a 50% chance of hitting the target on each throw, independently of all the others.

**What's the most likely number of trebles I hit?**

Let's simulate a few thousand games with Wren and keep only those in which I scored 1,500.

```{.julia .cell-code}
using Random: Xoshiro
using Wren, Wren.Dists

@wren function darts()
    singles ~ Binomial(500, 0.5)
    trebles ~ Binomial(500, 0.5)
    @track score = singles + 3trebles
end

model = darts()
games = prior(Xoshiro(42), model, 10_000; progress=false)
scores = games[@vn(score)]
count(==(1500), scores)  # 0
maximum(scores)         # 1120.0
```

Ah. My best effort was 1,120.

Well, if I hit $k$ trebles, I must have hit $1500-3k$ singles.
I only had 500 goes at each, so that leaves us just 167 possibilities.

We can use Wren's `logjoint` to evaluate the very same model at each pair of counts.
Their probabilities sum to the probability of scoring 1,500.
Dividing by that gives us the distribution of trebles *given* the score.

```{.julia .cell-code}
k = 334:500
joint = map(k) do t
    hits = VarNamedTuple(singles=1500 - 3t, trebles=t)
    exp(logjoint(model, hits))
end

p_score = sum(joint)    # 9.58e-49
p = joint ./ p_score
k[argmax(p)]            # 398
```

So I most likely hit **398 trebles and 306 singles**.
Even then, the chance I hit exactly 398 trebles given that score is only 11.8%.

![](darts.svg){fig-alt="None of 10,000 simulated games reached 1,500 points. The highest score was 1,120. Given 1,500 points, the conditional distribution peaks at 398 trebles with probability 11.8 per cent."}

```{.julia .cell-code code-fold="true" code-summary="Plotting code"}
using CairoMakie

blue, red = "#4063D8", "#CB3C33"
fig = Figure(size=(620, 560), fontsize=20, figure_padding=22)
style = (; titlealign=:left, titlecolor="#1A1A2E", xgridvisible=false)

a = Axis(fig[1, 1]; style..., title="10,000 simulated games",
    xlabel="Score", xticks=800:100:1500, yticks=0:500:1000)
hist!(a, vec(scores); bins=800:10:1540, color=blue)
vlines!(a, [1500]; color=red, linewidth=3)
text!(a, 1480, 900; text="My score", align=(:right, :center), color=red)
limits!(a, 780, 1550, 0, 1250)

b = Axis(fig[2, 1]; style..., title="Given a score of 1,500",
    xlabel="Number of trebles", xticks=386:4:410,
    yticks=([0, 0.06, 0.12], ["0%", "6%", "12%"]))
best = k[argmax(p)]
barplot!(b, k, p; color=ifelse.(k .== best, red, blue))
text!(b, best, maximum(p); text=string(best), align=(:center, :bottom),
    offset=(0, 4), font=:bold, color=red)
limits!(b, 385.5, 410.5, 0, 0.15)

hidespines!(a, :t, :r)
hidespines!(b, :t, :r)
rowgap!(fig.layout, 26)
save("darts.svg", fig)
fig
```

<details>
<summary class="text-body">Can we do this on the back of a beer mat?</summary>

Let $S$ and $T$ count the singles and trebles.
My score is $X=S+3T$.
Both counts follow the same binomial distribution, with probability mass

$$
b_j = \binom{500}{j}2^{-500}.
$$

If $T=k$, we need $s=1500-3k$ singles.
We can hit at most 500 of each, so $334 \leq k \leq 500$.
Since the two rounds are independent, the probability of this particular pair of counts is

$$
w_k = P(T=k,S=s) = b_k\,b_s.
$$

These events are mutually exclusive and cover every way to score 1,500.
Adding their probabilities gives us

$$
Z = \sum_{j=334}^{500} w_j \approx 9.58 \times 10^{-49}.
$$

Dividing by $Z$ gives us the conditional distribution.

$$
P(T=k \mid X=1500) = \frac{w_k}{Z}.
$$

Fortunately for the beer mat, we can find the most likely value without calculating $Z$.
For either round, the ratio of successive probabilities is

$$
r_j = \frac{b_{j+1}}{b_j} = \frac{500-j}{j+1}.
$$

One extra treble costs us three singles if we want to keep the same score.
For $334 \leq k < 500$ we therefore have

$$
\frac{w_{k+1}}{w_k} = \frac{r_k}{r_{s-1}\,r_{s-2}\,r_{s-3}}.
$$

As $k$ increases, $r_k$ decreases.
Meanwhile $s$ decreases, so all three factors in the denominator increase.
The ratio can therefore cross 1 only once.

$$
\begin{aligned}
\frac{w_{398}}{w_{397}} &\approx 1.052,\\
\frac{w_{399}}{w_{398}} &\approx 0.963.
\end{aligned}
$$

So 398 is the unique mode.

The number of independent games until the first score of 1,500 follows a geometric distribution with mean $1/Z$.

</details>

And how many more games would we have to simulate to see that score just once?
About $10^{48}$, on average.

I'd probably check the scorecard first.

The example runs with Julia 1.13.3. Download [Project.toml](Project.toml) and
[Manifest.toml](Manifest.toml) into the same folder. Run
`julia --project=. -e 'using Pkg; Pkg.instantiate()'` there to install the
recorded environment.
