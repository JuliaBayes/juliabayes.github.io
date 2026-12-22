---
title: "One coin or n?"
author: "Jessica Cox"
date: 2026-12-19
description: "Would you rather toss one coin six times or six coins once each? Let's ask Wren."
categories: [Wren, FlexiChains]
---

Fancy a game?
You pay me €1 for $n$ tosses.
If they all land heads, I'll pay you €10.

Unfortunately, I've got a rather dubious collection of coins.
Each coin has its own probability of landing heads, drawn independently from `Uniform(0, 1)`.

You can toss the same coin $n$ times, toss $n$ different coins once each, or indeed any combination thereof.
Does it matter?

We haven't tossed a single coin yet, but we can already ask how likely we are to win.
In each game, Wren draws a bias for each coin and then uses that same bias every time we toss it.
The number of heads in each game is a draw from our *prior predictive distribution*.

Let's play 10,000 games with each strategy!
Each integer identifies a coin.
So `[1, 1, 1, 2, 2, 3]` means we toss the first coin three times, the second twice and the third once.

```{.julia .cell-code}
using Random: Xoshiro
using Statistics: mean
using Wren, Wren.Dists, FlexiChains

@wren function tosses(coins)
    @iid p ~ Uniform(0, 1) size=maximum(coins)
    heads = zeros(Bool, length(coins))
    for i in eachindex(coins)
        heads[i] ~ Bernoulli(p[coins[i]])
    end
    @track n_heads = sum(heads)
end

function predict_heads(rng, coins)
    chain = prior(rng, tosses(coins), 10_000; progress=false)
    heads = chain[@vn(n_heads)]
    return [mean(heads .== k) for k in 0:length(coins)]
end

rng = Xoshiro(42)
n = 6
keep = predict_heads(rng, fill(1, n))
swap = predict_heads(rng, 1:n)
mix = predict_heads(rng, [1, 1, 1, 2, 2, 3])
```

![](heads.svg){fig-alt="One coin gives a nearly flat distribution. With more coins, the peak is at three heads. Six heads occurred in 14.1 per cent of games with one coin, 3.85 per cent with three and 1.58 per cent with six."}

```{.julia .cell-code code-fold="true" code-summary="Plotting code"}
using CairoMakie

fig = Figure(size=(600, 632), fontsize=20, figure_padding=22)
strategies = [("One coin (6 tosses)", keep),
              ("Three coins (3 + 2 + 1 tosses)", mix),
              ("Six coins (1 toss each)", swap)]

for (i, (name, p)) in enumerate(strategies)
    ax = Axis(fig[i, 1]; title=name, titlealign=:left, titlecolor="#1A1A2E",
        xticks=0:n, xlabel="Number of heads", yticksize=0,
        yticks=([0, 0.15, 0.3], ["0%", "15%", "30%"]),
        xgridvisible=false, limits=((-0.55, n + 0.69), (0, 0.34)))
    hidespines!(ax, :t, :r, :l)
    i < 3 && hidexdecorations!(ax)
    barplot!(ax, 0:n, p; color=[fill("#4063D8", n); "#CB3C33"], width=0.76)
    text!(ax, n, p[end]; text=string(round(100 * p[end]; digits=2), "%"),
        align=(:center, :bottom), offset=(0, 4), font=:bold, color="#A52924")
end
rowgap!(fig.layout, 20)
save("heads.svg", fig)
fig
```

Hang on. With a single coin, *every number of heads is equally likely*!

Suppose we split our $n$ tosses between $k$ coins, tossing coin $i$ a total of $n_i$ times.
Each coin contributes anywhere from $0$ to $n_i$ heads, all equally likely.
Adding these independent counts gives us the total number of heads $H$ we plotted above.

To win, we need *every* coin to give us nothing but heads.
For coin $i$, the probability of that happening is

$$
\int_0^1 p_i^{n_i}\,dp_i = \frac{1}{n_i+1}.
$$

Since the coins have independent biases, we can just multiply these probabilities.

$$
P(H=n) = \prod_{i=1}^{k} \frac{1}{n_i+1}.
$$

So we get $1/(n+1)$ with one coin and $1/2^n$ with $n$ different coins.
And our $3+2+1$ split?
The exact probability is $\tfrac{1}{4} \times \tfrac{1}{3} \times \tfrac{1}{2} = \tfrac{1}{24}$, or about 4.17%.

The tosses are independent *conditional on the bias*.
Seeing heads tells us something about the coin we're holding, but absolutely nothing about the next one in the bag.

So, was it worth the euro?
Your expected profit in euros is $10\,P(H=n) - 1$.
With six different coins you lose about 84 cents on average, and with our $3+2+1$ split you lose about 58 cents.
Toss the same coin six times and suddenly *I'm* losing about 43 cents a game!

I really should have specified different coins.

The example runs with Julia 1.13.3. Download [Project.toml](Project.toml) and
[Manifest.toml](Manifest.toml) into the same folder. Run
`julia --project=. -e 'using Pkg; Pkg.instantiate()'` there to install the
recorded environment.
