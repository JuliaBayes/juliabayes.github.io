---
title: "I was rather more convinced when there were only three of you"
author: "Jessica Cox"
date: 2026-12-19
description: "Ten friends agree it's going to rain. I'd quite like a second opinion."
categories: [Wren]
---

Suppose I'm going to an outdoor wedding on Saturday.
I ask three friends if they reckon it'll rain.

All three say yes.

I ask another seven. They all say yes too.

I'm now **less** convinced it'll rain.

Well, there's a reasonable chance they're all looking at the same bloody weather app.

Let's give it even odds of raining.
Each forecast gets it right 75% of the time, rain or shine.
Whatever the weather, there's a 50% chance my friends all consult the same app.
Otherwise they make independent forecasts given the weather.

The first of my $n$ friends says it'll rain.
If everyone's using the same app, I know exactly what the other $n-1$ will say.
Otherwise I can use a binomial distribution for the number who agree with her.

```{.julia .cell-code}
using Wren
using Wren.Dists: Bernoulli, Binomial

@wren function forecasts(n, accuracy)
    rain ~ Bernoulli(0.5)
    shared ~ Bernoulli(0.5)
    p = rain == 1 ? accuracy : 1 - accuracy
    friend ~ Bernoulli(p)
    others ~ Binomial(n - 1, shared == 1 ? friend : p)
end

function umbrella(n; dry=0, accuracy=0.75)
    model = forecasts(n, accuracy) | (; friend=1, others=n - 1 - dry)
    logw = [logjoint(model, VarNamedTuple(; rain, shared))
            for rain in (false, true), shared in (false, true)]
    w = exp.(logw .- maximum(logw))
    w ./= sum(w)
    return (; rain=sum(w[2, :]), shared=sum(w[:, 2]))
end

umbrella(3), umbrella(10)
```

Once we condition on the replies, Wren has two unknowns left.
The rows of `w` correspond to dry and wet Saturdays.
The columns tell us whether my friends made independent forecasts or all consulted the same app.
We can just sum over whichever one we don't care about.

Three friends give me an **81.52%** chance of rain.
Ten give me **76.33%**.

Mind you, by that point I'm **94.67%** sure they've all consulted the same app.

![](rain.svg){fig-alt="The chance of rain peaks at 81.52 per cent with three unanimous friends and falls towards 75 per cent. The chance of a shared forecast rises steadily towards certainty."}

```{.julia .cell-code code-fold="true" code-summary="Plotting code"}
using CairoMakie

n = 1:20
post = umbrella.(n)
navy, blue, red = "#1A1A2E", "#4063D8", "#BD3736"
fig = Figure(size=(640, 530), fontsize=20, figure_padding=22)
style = (; titlealign=:left, titlecolor=navy, xgridvisible=false,
    xticks=[1, 3, 5, 10, 15, 20], ytickformat=ys -> string.(Int.(ys), "%"))
a = Axis(fig[1, 1]; style..., title="Chance of rain", yticks=75:2:81)
b = Axis(fig[2, 1]; style..., title="Chance they all used the same app",
    xlabel="Friends forecasting rain", yticks=50:10:100)

for (ax, field, colour) in [(a, :rain, blue), (b, :shared, navy)]
    y = 100 .* getproperty.(post, field)
    scatterlines!(ax, n, y; color=colour, linewidth=3, markersize=10)
    hidespines!(ax, :t, :r)
    xlims!(ax, 0.6, 20.4)
end
for (ax, i, y) in [(a, 3, post[3].rain), (a, 10, post[10].rain),
                   (b, 10, post[10].shared)]
    scatter!(ax, i, 100y; color=red, marker=:diamond, markersize=20)
    text!(ax, i, 100y; text=string(round(100y; digits=2), "%"),
        offset=(12, ax == a ? 5 : -8), color=red, font=:bold,
        align=(:left, ax == a ? :bottom : :top))
end
ylims!(a, 74.4, 83.3)
ylims!(b, 46, 104)
hidexdecorations!(a)
rowgap!(fig.layout, 26)
save("rain.svg", fig)
fig
```

<details>
<summary class="text-body">What about any number of friends?</summary>

Write $a$ for the accuracy of a forecast, with $0<a<1$, and let $b=1-a$.
Let $A$ be the event that all $n$ say it'll rain.

If it rains, the probability of $A$ is $a$ with a shared forecast and $a^n$ with independent forecasts.
If it stays dry, replace $a$ with $b$.

The four combinations have equal prior probability, so

$$
P(\text{rain}\mid A)
=\frac{a+a^n}{1+a^n+b^n}.
$$

Summing the two shared cases instead gives

$$
P(\text{shared}\mid A)
=\frac{1}{1+a^n+b^n}.
$$

As $n$ grows, the first probability tends to $a$ and the second tends to one.
Eventually I've got one forecast and a very active group chat.

</details>

Suppose the tenth friend says it'll be dry instead.

```{.julia .cell-code}
umbrella(10; dry=1)
```

**99.98%** chance of rain.

One dissenting voice rules out the shared app.
I've now got nine independent forecasts for rain and one against.
That's odds of $3^8$ to one in favour of rain.

I was rather hoping she'd say yes.

The example runs with Julia 1.13.3. Download [Project.toml](Project.toml) and
[Manifest.toml](Manifest.toml) into the same folder. Run
`julia --project=. -e 'using Pkg; Pkg.instantiate()'` there to install the
recorded environment.
