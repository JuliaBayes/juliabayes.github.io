---
title: "How many raffle tickets did I sell?"
author: "Jessica Cox"
date: 2026-12-19
description: "We already knew I'd sold ticket 4. Why does drawing it change the posterior so much?"
categories: [Wren]
---

I'm running a raffle.
I've sold $N$ tickets, numbered consecutively from 1 to $N$.
I'm drawing three tickets uniformly at random, without replacement.

Ticket **37** wins a bottle of whisky.
Ticket **101** wins a rather nice hamper.

Before I draw the third ticket, **how many tickets do you reckon I sold?**

Let's give every number from 3 to $B$ the same prior probability.
I'm feeling rather optimistic about the appeal of this hamper, so let's start with $B=1{,}000{,}000$.

If I sold fewer than 101 tickets, I have some explaining to do.
Otherwise, the probability of drawing 37 followed by 101 is

$$
\frac{1}{N}\times\frac{1}{N-1}.
$$

We can give Wren the log of each factor with `@addloglikelihood`.
Then we evaluate `logjoint` at each possible ticket count and normalise the weights to get the posterior.

```{.julia .cell-code}
using Wren
using Wren.Dists: Categorical

@wren function raffle(prior_N, winners)
    N ~ prior_N
    if N < maximum(winners)
        @addloglikelihood -Inf
    else
        for i in eachindex(winners)
            @addloglikelihood -log(N - i + 1)
        end
    end
end

function posterior(winners, B)
    prior_N = Categorical([0.0; 0.0; fill(1 / (B - 2), B - 2)])
    model = raffle(prior_N, winners)
    logw = [logjoint(model, VarNamedTuple(N=n)) for n in 1:B]
    w = exp.(logw .- maximum(logw))
    return w ./ sum(w)
end

function estimates(p)
    return (; mean=sum(n * p[n] for n in eachindex(p)),
              median=searchsortedfirst(cumsum(p), 0.5))
end

two = posterior([37, 101], 1_000_000)
estimates(two)
```

The posterior median is **200** tickets.
The posterior mean is **921.63**.

Anyway, third prize is a tin of shortbread and it goes to ticket **4**.

```{.julia .cell-code}
three = posterior([37, 101, 4], 1_000_000)
estimates(three)
```

The median is now **142** and the mean is **199.98**.

Hang on. We already knew I'd sold ticket 4!

We did. But if I'd sold 101 tickets, the chance of drawing 4 next was $1/99$.
If I'd sold a million, it was $1/999{,}998$.
That extra factor of $1/(N-2)$ makes quite a dent in the right tail of our posterior.

And how much of this was down to my rather generous choice of $B$?
To try a smaller upper bound, we can just discard the mass above it and normalise again.

![](raffle.svg){fig-alt="As the prior upper bound grows, the posterior mean after two draws keeps climbing while the median settles at 200 tickets. After the third draw the mean tends to 200 and the median settles at 142."}

```{.julia .cell-code code-fold="true" code-summary="Plotting code"}
using CairoMakie

bounds = [101; round.(Int, 10 .^ (2.1:0.1:6))]
function truncate_at(p, B)
    q = p[1:B]
    return estimates(q ./ sum(q))
end
before = [truncate_at(two, B) for B in bounds]
after = [truncate_at(three, B) for B in bounds]

fig = Figure(size=(640, 550), fontsize=20, figure_padding=22)
ticks = ([101, 1000, 10_000, 100_000, 1_000_000],
         ["101", "1,000", "10,000", "100,000", "1 million"])
style = (; titlealign=:left, titlecolor="#1A1A2E",
         xscale=log10, xticks=ticks, xgridvisible=false,
         xautolimitmargin=(0.045, 0.075))
a = Axis(fig[1, 1]; style..., title="Posterior mean (tickets)", yticks=200:200:1000)
b = Axis(fig[2, 1]; style..., title="Posterior median (tickets)",
    yticks=100:25:200, xlabel="Prior upper bound B")

for (ax, stat) in ((a, :mean), (b, :median))
    lines!(ax, bounds, getproperty.(before, stat); color="#4063D8",
        linewidth=3.5, label="Two winners")
    lines!(ax, bounds, getproperty.(after, stat); color="#BD3736",
        linewidth=3.5, linestyle=:dash, label="Three winners")
    hidespines!(ax, :t, :r)
end
hidexdecorations!(a)
axislegend(a; position=:lt, framevisible=false, patchsize=(42, 18))
rowgap!(fig.layout, 26)
save("raffle.svg", fig)
fig
```

As $B$ tends to infinity, the first two draws give us a perfectly proper posterior with an **infinite mean**.
The third draw gives us a posterior mean of exactly **200**.

<details>
<summary class="text-body">How many prizes do we need?</summary>

This is the [German tank problem](https://www.mjandrews.org/notes/germantank/), with considerably better prizes.

Suppose we've drawn $k$ tickets and the largest number we've seen is $m$.
For $n\geq m$, the likelihood of our particular sequence is

$$
L_k(n)=\prod_{i=0}^{k-1}\frac{1}{n-i}.
$$

With a flat prior, our posterior weights are proportional to $L_k(n)$.
As $B$ tends to infinity, we need to know whether we can still normalise them.
For large $n$, $L_k(n)$ behaves like $n^{-k}$.
So two draws give us a proper posterior, three give us a finite mean and four give us a finite variance.

To get the actual values, notice that

$$
\begin{aligned}
(k-1)L_k(n)&=L_{k-1}(n-1)\\
&\quad{}-L_{k-1}(n).
\end{aligned}
$$

Sum over $n$ and almost everything cancels.
For $k\geq 2$ the normalising constant is

$$
\begin{aligned}
Z_k(m)&=\sum_{n=m}^\infty L_k(n)\\
&=\frac{L_{k-1}(m-1)}{k-1}.
\end{aligned}
$$

For our raffle, $m=101$ both times.
The limiting posterior probabilities after two and three draws are

$$
\begin{aligned}
p_2(n)&=\frac{100}{n(n-1)},\\[4pt]
p_3(n)&=\frac{19\,800}{n(n-1)(n-2)}.
\end{aligned}
$$

Summing $p_2(n)$ from 101 to 200 gives exactly $1/2$.
Multiply by $n$ first, though, and we're trying to sum $100/(n-1)$ to infinity. Good luck with that.

For $k\geq 3$, we can use $nL_k(n)=L_{k-1}(n-1)$ to get the mean.

$$
\begin{aligned}
\mathbb E[N\mid m,k]
&=\frac{Z_{k-1}(m-1)}{Z_k(m)}\\
&=\frac{k-1}{k-2}(m-1).
\end{aligned}
$$

With three draws, that's $2(101-1)=200$.

</details>

I wasn't going to bother with a fourth prize, but I'd quite like a finite variance.

The example runs with Julia 1.13.3. Download [Project.toml](Project.toml) and
[Manifest.toml](Manifest.toml) into the same folder. Run
`julia --project=. -e 'using Pkg; Pkg.instantiate()'` there to install the
recorded environment.
