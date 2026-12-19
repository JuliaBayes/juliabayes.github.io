---
title: "I've only won one match"
author: "Jessica Cox"
date: 2026-12-19
description: "What's one win against a champion worth?"
categories: [Wren]
---

I've just beaten ten people at squash.

"I've only won one match," you tell me.

**We play each other next. Who's the favourite?**

Well, I played ten people picked at random.
You played the winner of a 16-player knockout tournament.

You might have mentioned that.

Let's draw all 28 of us independently from the same population.
For now, the better player always wins.

I'm the best of 11. You're the best of 17.
Whoever's the best of the lot wins our match, so your chances are **17/28**, or about **60.71%**.

Now let's give the weaker player a **2%** chance of winning *each* match, including the ones we've already played.
Upsets happen independently.

Presumably that makes things a wee bit more even?

Let's give everyone a skill $x$ between zero and one.
It's the fraction of the population they're better than, so our prior is uniform.
If there's a probability $q$ that my opponent is weaker than me, I win with probability

$$
(1-\varepsilon)q+\varepsilon(1-q),
$$

where $\varepsilon$ is the chance of an upset.
For my opponents $q=x$. Yours took four rounds to select.

```{.julia .cell-code}
using Wren
using Wren.Dists: Uniform, Binomial

function weaker_than(x, rounds, ε)
    q = x
    for _ in 1:rounds
        q = q^2 + 2ε * q * (1 - q)
    end
    return q
end

@wren function matches(n, rounds, ε)
    skill ~ Uniform(0, 1)
    q = weaker_than(skill, rounds, ε)
    wins ~ Binomial(n, (1 - ε) * q + ε * (1 - q))
end
```

<details>
<summary class="text-body">How good is the winner of a tournament?</summary>

Let $q_k$ be the probability that the winner of a $2^k$-player tournament is weaker than a player of skill $x$.

With one entrant, $q_0=x$.

The two finalists won independent halves of the draw.
If both are weaker than $x$, so is the winner.
If only one is weaker, we need an upset in the final.

$$
q_{k+1}=q_k^2+2\varepsilon q_k(1-q_k).
$$

With no upsets, we just square $q$ at each round.
Your chance of beating the winner is then $x^{16}$.
My chance of winning ten from ten is $x^{10}$.

In general, suppose I win $n$ matches and you beat the winner of a $2^k$-player tournament.
With no upsets, your chance of beating me is

$$
\frac{2^k+1}{n+2^k+2}.
$$

</details>

We can use the same Wren model for both of us.
I'll condition on ten wins against random opponents and you can condition on one win against a tournament winner.

Let's evaluate `logjoint` at the midpoints of 2,000 equally spaced skill intervals and normalise the weights.
For each of your possible skills, `cumsum` tells us how much of my posterior lies at or below it.
We'll split the mass in the same interval evenly.

```{.julia .cell-code}
function skills(n, rounds, ε, m)
    posterior = matches(n, rounds, ε) | (; wins=n)
    xs = ((1:m) .- 0.5) ./ m
    logw = [logjoint(posterior, VarNamedTuple(skill=x)) for x in xs]
    w = exp.(logw .- maximum(logw))
    return w ./ sum(w)
end

function your_chances(ε; n=10, rounds=4, m=2_000)
    me = skills(n, 0, ε, m)
    you = skills(1, rounds, ε, m)
    stronger = sum(you .* (cumsum(me) .- me ./ 2))
    return (1 - ε) * stronger + ε * (1 - stronger)
end

your_chances(0.0), your_chances(0.02)
```

Your chances have gone from **60.71%** to **46.38%**.

Hang on. *I'm* the favourite?

In fact, we only need an upset rate of about **1.34%** to be evenly matched.

![](tournament.svg){fig-alt="Your chance of beating me falls from 60.71 per cent with no upsets to 46.38 per cent with a two per cent upset rate. We are evenly matched at about 1.34 per cent."}

```{.julia .cell-code code-fold="true" code-summary="Plotting code"}
using CairoMakie

rates = 0:0.0001:0.05
chances = your_chances.(rates)
i = argmin(abs.(chances .- 0.5))
cutoff = 100 * rates[i]

navy, blue, red = "#1A1A2E", "#4063D8", "#BD3736"
fig = Figure(size=(640, 380), fontsize=20, figure_padding=22)
percent(xs) = string.(round.(Int, xs), "%")
ax = Axis(fig[1, 1]; title="Your chance of beating me",
    titlealign=:left, titlecolor=navy, xlabel="Upset probability per match",
    xticks=0:5, xtickformat=percent, yticks=35:5:60, ytickformat=percent,
    xgridvisible=false)
hlines!(ax, 50; color=navy, linestyle=:dash, linewidth=2)
lines!(ax, 100 .* rates, 100 .* chances; color=blue, linewidth=3.5)
scatter!(ax, cutoff, 50; color=red, markersize=18, marker=:diamond)
text!(ax, cutoff, 50; text=string(cutoff, "%"), color=red,
    offset=(12, 6), align=(:left, :bottom), font=:bold)
for ε in (0.0, 0.02)
    y = 100 * your_chances(ε)
    scatter!(ax, 100ε, y; color=blue, markersize=13)
    text!(ax, 100ε, y; text=string(round(y; digits=2), "%"),
        offset=(13, 7), align=(:left, :center))
end
limits!(ax, -0.10, 5, 35, 63)
hidespines!(ax, :t, :r)
save("tournament.svg", fig)
fig
```

Suppose we're both bang average and we change the upset rate from zero to 2%.
My chance of winning ten on the trot is one in 1,024 either way.
Your chance of beating the tournament winner jumps from one in 65,536 to a shade over one in 50.

You only had to get lucky once.

The example runs with Julia 1.13.3. Download [Project.toml](Project.toml) and
[Manifest.toml](Manifest.toml) into the same folder. Run
`julia --project=. -e 'using Pkg; Pkg.instantiate()'` there to install the
recorded environment.
