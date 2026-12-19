---
title: "I could have walked home by now"
author: "Jessica Cox"
date: 2026-12-19
description: "What can I learn from ten minutes of absolutely nothing?"
categories: [Wren, FlexiChains]
---

It takes me 20 minutes to walk home, or five on the bus.
I expect to wait 20 minutes for the bus.

So, naturally, I'm going to wait for the bus.

**How long should I give it before I start walking?**

Let's say the buses arrive according to a Poisson process.
The rate $\lambda$, in buses per minute, varies from day to day but stays fixed while I wait.
I'll give it a Gamma prior with shape 2 and scale $1/20$.

Ten minutes later, I've seen precisely zero buses.

That's an observation! Let's condition on it and sample from the posterior with Wren.
Given a rate $\lambda$, the expected wait for the next bus is $1/\lambda$ minutes.
We can average that over our posterior draws.

```{.julia .cell-code}
using Random: Xoshiro
using Statistics: mean
using Wren, FlexiChains
using Wren.Dists: Gamma, Poisson
using DynamicHMC: default_warmup_stages
import ForwardDiff

@wren function bus_stop(t)
    λ ~ Gamma(2, 1 / 20)
    buses ~ Poisson(λ * t)
end

posterior = bus_stop(10) | (; buses=0)
chain = nuts(Xoshiro(42), posterior, 1000, 4;
    adtype=AutoForwardDiff(), progress=false,
    warmup_stages=default_warmup_stages(; terminating_steps=150))

rates = chain[@vn(λ)]
mean(inv, rates)
```

Another **30.4 minutes**, apparently.

If you got 14.9 minutes, check the order of operations.
`inv(mean(rates))` tells me how long I'd expect to wait if I knew the rate was exactly the posterior mean.

Hang on. Aren't exponential waiting times memoryless?

They are, *given* $\lambda$.
The last ten minutes have given me good reason to suspect that there aren't terribly many buses running today.

In fact, after $t$ minutes without a bus, the exact expected wait for the next one is $20+t$ minutes.

So why wait at all?

Well, catching the bus saves me 15 minutes, or 900 seconds.
When I arrive, the chance of a bus in the next second is about one in 600.
I'd happily spend a second on that.
Ten minutes later, though, that chance is down to about one in 900.

Suppose I give it up to $t$ minutes.
I pay for the time I actually spend waiting, then either five minutes on the bus or 20 on foot.
Once I start walking, I'm committed.

```{.julia .cell-code}
function journey(t)
    p_walk = (20 / (20 + t))^2
    waiting = 20t / (20 + t)
    return waiting + 5 * (1 - p_walk) + 20 * p_walk
end

t = argmin(journey, 0:60)
t, journey(t)
```

I should **wait ten minutes**, then walk if the bus hasn't arrived.
That gets me home in **18 minutes and 20 seconds** on average.
Walking straight away takes 20 minutes and waiting indefinitely for the bus takes 25 on average.

![](bus.svg){fig-alt="After ten minutes without a bus the posterior shifts towards lower arrival rates. The expected journey time falls from 20 minutes to a minimum of 18 minutes 20 seconds at a ten-minute cutoff, then rises."}

```{.julia .cell-code code-fold="true" code-summary="Plotting code"}
using CairoMakie

navy, blue, red = "#1A1A2E", "#4063D8", "#BD3736"
fig = Figure(size=(640, 590), fontsize=20, figure_padding=22)
style = (; titlealign=:left, titlecolor=navy, xgridvisible=false)

a = Axis(fig[1, 1]; style..., title="How often do the buses run?",
    xlabel="Buses per hour", ylabel="Density", xticks=0:4:20)
hist!(a, vec(60 .* rates); bins=0:0.6:60, normalization=:pdf,
    color="#CED9FA", label="Wren draws")
x = 0:0.05:20
for (minutes, label, colour, line) in [(0, "Prior", navy, :dash),
                                      (10, "After 10 min", blue, :solid)]
    d = Gamma(2, 60 / (20 + minutes))
    lines!(a, x, exp.(logdensityof.(Ref(d), x)); color=colour,
        linewidth=3, linestyle=line, label)
end
limits!(a, 0, 20, 0, 0.20)
axislegend(a; position=:rt, framevisible=false, patchsize=(42, 18))

b = Axis(fig[2, 1]; style..., title="Expected journey time (minutes)",
    xlabel="Minutes before I give up and walk", xticks=0:10:60, yticks=18:21)
lines!(b, 0:0.1:60, journey; linewidth=3.5, color=blue)
hlines!(b, 20; color=navy, linestyle=:dash, linewidth=2)
text!(b, 4, 20; text="Walk immediately", align=(:left, :bottom), offset=(0, 5))
scatter!(b, t, journey(t); color=red, markersize=16,
    strokecolor=:white, strokewidth=1.5)
text!(b, t, journey(t); text="18 min 20 s", color=red, align=(:left, :top),
    offset=(12, 0), font=:bold)
limits!(b, 0, 60, 17.65, 21.3)
hidespines!(a, :t, :r)
hidespines!(b, :t, :r)
rowgap!(fig.layout, 26)
save("bus.svg", fig)
fig
```

<details>
<summary class="text-body">Where did the ten minutes come from?</summary>

Let the walk take $w$ minutes and the ride take $r$.
Write the prior as `Gamma(α, 1 / β)`, using Julia's shape and scale convention.

The likelihood of seeing no buses in $t$ minutes is $e^{-\lambda t}$.
Multiplying by the prior gives the usual [Gamma–Poisson update](https://aleph0.clarku.edu/~djoyce/ma218/bayes3.pdf#page=2).
Our posterior is `Gamma(α, 1 / (β + t))`.

For $\alpha>1$, averaging $1/\lambda$ over this posterior gives an expected remaining wait of $(\beta+t)/(\alpha-1)$ minutes.

Let $T$ be the time until the first bus arrives.
Averaging the probability of seeing no buses over the *prior* gives

$$
S(t)=P(T>t)=\left(\frac{\beta}{\beta+t}\right)^\alpha.
$$

This is also the probability I end up walking.
I spend $\min(T,t)$ minutes at the stop, so my expected time there is

$$
\mathbb E[\min(T,t)]=\int_0^t S(u)\,du.
$$

With $\alpha=2$ and $\beta=20$ that integral is $20t/(20+t)$, which is `waiting` in the code above.

Adding the trip home gives the expected journey time

$$
\begin{aligned}
J(t)&=\int_0^t S(u)\,du\\
&\quad{}+r+(w-r)S(t).
\end{aligned}
$$

Let $h(t)=\alpha/(\beta+t)$ be the posterior mean arrival rate after $t$ minutes without a bus.
Differentiating gives

$$
J'(t)=S(t)\big[1-(w-r)h(t)\big].
$$

It's worth waiting while $(w-r)h(t)>1$.
So the optimal cutoff is

$$
t^*=\max\{0,\alpha(w-r)-\beta\}.
$$

In my case that's $2(20-5)-20=10$ minutes.

</details>

Mind you, $4/9$ of the time I end up walking anyway.
I then get to spend the last ten minutes of the walk pointing out that I could have been home by now.

The example runs with Julia 1.13.3. Download [Project.toml](Project.toml) and
[Manifest.toml](Manifest.toml) into the same folder. Run
`julia --project=. -e 'using Pkg; Pkg.instantiate()'` there to install the
recorded environment.
