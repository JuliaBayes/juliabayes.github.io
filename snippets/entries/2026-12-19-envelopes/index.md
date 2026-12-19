---
title: "Winning is rather expensive"
author: "Jessica Cox"
date: 2026-12-19
description: "Would you rather win more often or take home more money?"
categories: [Wren, FlexiChains]
---

I've got two envelopes. One contains twice as much money as the other.
You pick one at random, open it and find **€200**.

**Fancy swapping?**

Well, the other one contains either €100 or €400.
Half the time you lose €100 and half the time you gain €200.
You'd be daft not to.

Hang on. Who said anything about half the time?

I'd best tell you how I filled the envelopes.
I drew the smaller amount $X$ from an exponential distribution with mean $\mu>0$.
I put $X$ in one envelope and $rX$ in the other, with $r>1$.
Let's ignore the minor inconvenience of having to round to the nearest cent.

For now, $\mu$ is €100 and $r=2$.

Multiplying an exponential random variable by $r$ gives us another exponential random variable, this time with mean $r\mu$.

Let's condition on the €200 in Wren.
There are precisely two possibilities left, so we can just ask `logjoint` about both.

```{.julia .cell-code}
using Wren, Wren.Dists

@wren function envelopes(μ, r)
    smaller ~ Bernoulli(0.5)
    amount ~ Exponential(smaller == 1 ? μ : r * μ)
    @track other = smaller == 1 ? r * amount : amount / r
end

function p_smaller(model, y)
    posterior = model | (; amount=y)
    logp(s) = logjoint(posterior, VarNamedTuple(smaller=s))
    return 1 / (1 + exp(logp(false) - logp(true)))
end

μ, r = 100.0, 2.0
model = envelopes(μ, r)
y = 200.0
p = p_smaller(model, y)
p, p * (r * y) + (1 - p) * (y / r)
```

There's a **42.39%** chance you've got the smaller amount.
You'll probably lose money if you swap.

I'd swap.

I stand to gain twice as much as I stand to lose.
I only need to be right a third of the time to break even.
The other envelope is worth **€227.16** to me on average.

What if I'd put ten times as much in the second envelope?

For any $r>1$, if you want the larger amount as often as possible, swap when you see less than

$$
t_{\rm win}=\frac{r\mu\log r}{r-1}.
$$

If you want to maximise your expected payout, swap below

$$
t_{\rm cash}=2t_{\rm win}.
$$

Yes, *twice*. Even for $r=10$, when the cutoffs are €255.84 and €511.69.

<details>
<summary class="text-body">Why twice?</summary>

Let $p$ be the posterior probability that you've picked the smaller amount, given that you see $y$.
You picked an envelope at random, so the posterior odds are just the ratio of the two densities.
If $X$ has density $f(y)$, then $rX$ has density $f(y/r)/r$.

$$
\begin{aligned}
\frac{p}{1-p}
&=\frac{r f(y)}{f(y/r)}\\
&=r e^{-(r-1)y/(r\mu)}.
\end{aligned}
$$

To win more often, swap if these odds exceed 1.

To make money on average, weigh the gain of $(r-1)y$ against the loss of $(r-1)y/r$.
The gain is $r$ times the loss, so the odds need only exceed $1/r$.

In the first case the exponential term has to exceed $1/r$.
In the second it has to exceed $1/r^2$.
Taking logs gives us the factor of two.

</details>

Let's play 100,000 games with $\mu=100$ and $r=2$.
We'll use the same pairs of envelopes for both strategies.

```{.julia .cell-code}
using Random: Xoshiro
using Statistics: mean
using FlexiChains

function play(draws, t)
    seen = draws[@vn(amount)]
    other = draws[@vn(other)]
    kept = ifelse.(seen .< t, other, seen)
    return (; win=mean(kept .== max.(seen, other)), payout=mean(kept))
end

t_win = μ * r * log(r) / (r - 1)
t_cash = 2t_win
draws = prior(Xoshiro(42), model, 100_000; progress=false)
play(draws, t_win), play(draws, t_cash)
```

I got €163.25 a game playing to win and €168.80 playing for the money.
Here are the exact figures for comparison.

| Swap below | Win rate | Mean payout |
|-----------:|---------:|------------:|
| Never | 50% | €150.00 |
| €138.63 | **62.5%** | €162.50 |
| €277.26 | 59.375% | **€168.04** |

There's a neat way to get the curves below for any cutoff $t$.
If $X<t\leq rX$, you get the larger amount whichever envelope you pick.
Otherwise you always swap or always keep yours, so you're back to a coin toss.

![](envelopes.svg){fig-alt="The chance of keeping the larger amount peaks at a threshold of €138.63. Mean payout peaks at €277.26. The simulated points follow both curves."}

```{.julia .cell-code code-fold="true" code-summary="Plotting code"}
using CairoMakie

function exact(t, μ, r)
    a, b = t / r, t
    sa, sb = exp(-a / μ), exp(-b / μ)
    win = (1 + sa - sb) / 2
    extra = (μ + a) * sa - (μ + b) * sb
    payout = ((1 + r) * μ + (r - 1) * extra) / 2
    return (; win, payout)
end

ts = range(0, 4.5t_win; length=401)
curve = exact.(ts, μ, r)
grid = ts[1:16:end]
games = [play(draws, t) for t in grid]

navy, blue, red = "#1A1A2E", "#4063D8", "#BD3736"
fig = Figure(size=(640, 550), fontsize=20, figure_padding=22)
style = (; titlealign=:left, titlecolor=navy, xgridvisible=false,
    xautolimitmargin=(0.012, 0.012), yautolimitmargin=(0.08, 0.30))
a = Axis(fig[1, 1]; style..., title="Chance of keeping the larger amount",
    ytickformat=ys -> string.(round.(Int, 100 .* ys), "%"))
b = Axis(fig[2, 1]; style..., title="Mean payout (€)",
    xlabel="Swap below this amount (€)")

for (ax, field, t) in [(a, :win, t_win), (b, :payout, t_cash)]
    peak = getproperty(exact(t, μ, r), field)
    vlines!(ax, t; color=red, linestyle=:dash, linewidth=1.5)
    lines!(ax, ts, getproperty.(curve, field); color=navy,
        linewidth=3, label="Exact")
    scatter!(ax, grid, getproperty.(games, field); color=blue,
        markersize=11, strokecolor=:white, strokewidth=1.5, label="Wren")
    scatter!(ax, t, peak; color=red, marker=:diamond, markersize=22)
    text!(ax, t, peak; text=string("€", round(t; digits=2)), color=red,
        align=(:left, :bottom), offset=(10, 12), font=:bold)
    hidespines!(ax, :t, :r)
end
hidexdecorations!(a)
axislegend(a; position=:rt, framevisible=false)
rowgap!(fig.layout, 26)
save("envelopes.svg", fig)
fig
```

You can be right more often if you like.
It'll cost you **€5.54 a game**.

The example runs with Julia 1.13.3. Download [Project.toml](Project.toml) and
[Manifest.toml](Manifest.toml) into the same folder. Run
`julia --project=. -e 'using Pkg; Pkg.instantiate()'` there to install the
recorded environment.
