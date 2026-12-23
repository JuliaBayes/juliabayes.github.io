---
title: "Find My Coat"
author: "Jessica Cox"
date: 2026-12-22
description: "The further east my phone gets, the further west I walk."
categories: [Wren]
---

I've left my coat in the pub.

Unfortunately, I went to two pubs.

The Crown and the Anchor are 200 metres apart on a straight road.
I'd give them even odds.

My phone's in the pocket. I check its last two location fixes on my laptop.

The first puts it bang in the Crown.
The second puts it 100 metres past the Anchor.

Hang on. I've misread the scale.
That's **1.9 kilometres** past the Anchor.

Right. Back to the Crown, then.

In hundreds of metres east of the midpoint, the Crown is at $-1$ and the Anchor at $+1$.
I've corrected $+2$ to $+20$.

Let's assume independent standard Normal errors.
Two pubs, two calls to `logjoint`.

```{.julia .cell-code}
using Wren
using Wren.Dists: Bernoulli, Normal, Cauchy

@wren function coat(D)
    anchor ~ Bernoulli(0.5)
    location = 2 * anchor - 1
    first_fix ~ D(location, 1.0)
    second_fix ~ D(location, 1.0)
end

function pcrown(D, x)
    model = coat(D) | (; first_fix=-1.0, second_fix=x)
    crown = logjoint(model, VarNamedTuple(anchor=0))
    anchor = logjoint(model, VarNamedTuple(anchor=1))
    return 1 / (1 + exp(anchor - crown))
end

pcrown.(Normal, (2, 20))
```

The chance it's in the Crown falls from **11.9%** to about $3.1 \times 10^{-17}$.

I should probably have mentioned that the errors are standard Cauchy.

```{.julia .cell-code}
pcrown.(Cauchy, (2, 20))
```

**50%** to **80.4%**.

With Cauchy errors there's precious little between being out by 1.9 kilometres and 2.1 kilometres.

For a fix at $x$, the Bayes factor favouring the Anchor is

$$
B(x) = \frac{1+(x+1)^2}{1+(x-1)^2}.
$$

The first fix favours the Crown five to one.
At $+2$ the second cancels it out exactly.
At $+20$ it's just 1.22 to one in favour of the Anchor.

As $x$ grows, $B(x)$ tends to one.
I'm back to **83.3%** for the Crown, as if I'd ignored the second fix.

<details>
<summary>Where did those probabilities come from?</summary>

A fix at $x$ is out by $x-1$ at the Anchor and $x+1$ at the Crown.
If the errors have density $f$, the Bayes factor for the Anchor is

$$
B_f(x)=\frac{f(x-1)}{f(x+1)}.
$$

I started at evens. The fixes are independent given the pub, so the odds for the Anchor are

$$
O(x)=B_f(-1)\,B_f(x).
$$

That's `exp(anchor - crown)` in the code.
At $O(x)$ to one, the Crown gets $1/(1+O(x))$.

**Normal errors.** The normalising constants cancel, so the Bayes factor is

$$
\frac{e^{-(x-1)^2/2}}{e^{-(x+1)^2/2}}=e^{2x}.
$$

The first fix contributes $e^{-2}$, so $O(x)=e^{2(x-1)}$.
My correction takes the probability of the Crown from $1/(1+e^2)$ to $1/(1+e^{38})$.

**Cauchy errors.** Substituting $f(t)=1/[\pi(1+t^2)]$ gives the $B(x)$ above.
Since $B(-1)=1/5$, the odds for the Anchor are $B(x)$ to five.
The Crown gets $5/(5+B(x))$.

At $x=2$ the Bayes factor is five, so it's a dead heat.
At $x=20$ it's $442/362$, giving the Crown $905/1126$, or **80.4%**.

Both quadratics have leading term $x^2$, so $B(x)$ tends to one.
That leaves me with $5/6$ for the Crown.

</details>

**Which second fix makes the strongest case for the Anchor?**

$x=\sqrt{2}$, about **41 metres past its front door**.

Even then I'm only **53.8%** sure it's in the Anchor.

<details>
<summary>Why 41 metres?</summary>

The first fix is fixed, as it were.
We just need to maximise $B(x)$.

Call the denominator $d=1+(x-1)^2$.
The numerator is just $d+4x$, so $B(x)=1+4x/d$.
By the quotient rule,

$$
\begin{aligned}
B'(x)&=\frac{4d-4xd'}{d^2}\\
     &=\frac{4(2-x^2)}{d^2}.
\end{aligned}
$$

Anything west of the midpoint favours the Crown.
East of it, the derivative changes from positive to negative at $x=\sqrt{2}$.

That's $100\sqrt{2}$ metres from the midpoint.
The Anchor's already 100 metres along the road, so I've overshot it by $100(\sqrt{2}-1)$ metres.

At its best, the second fix gives the Anchor a Bayes factor of $B(\sqrt{2})=3+2\sqrt{2}$.
The first still favours the Crown five to one, so the Anchor gets

$$
\frac{3+2\sqrt{2}}{8+2\sqrt{2}}\approx 53.8\%.
$$

</details>

![](coat.svg){fig-alt="The probability of the Crown falls towards zero for Normal errors. For Cauchy errors it reaches a minimum of 46.2 per cent 41 metres past the Anchor, then rises towards 83.3 per cent."}

```{.julia .cell-code code-fold="true" code-summary="Plotting code"}
using CairoMakie

x = 0:0.025:20
navy, blue, red = "#1A1A2E", "#4063D8", "#BD3736"
fig = Figure(size=(680, 440), fontsize=20, figure_padding=22)
ax = Axis(fig[1, 1], title="Probability my coat is in the Crown",
    titlealign=:left, titlecolor=navy,
    xlabel="Second fix (metres east of the midpoint)",
    xticks=[0, 2, 5, 10, 15, 20], yticks=0:25:100,
    xtickformat=xs -> string.(round.(Int, 100 .* xs)),
    ytickformat=ys -> string.(Int.(ys), "%"), xgridvisible=false,
    limits=((-0.2, 20.4), (-4, 102)))

hlines!(ax, 100 * 5/6; color=navy, linestyle=:dash, linewidth=2)
text!(ax, 6, 86; text="First fix alone (5/6)", color=navy)
for (D, color, label_y) in [(Normal, blue, 5), (Cauchy, red, 64)]
    lines!(ax, x, 100 .* pcrown.(D, x); color, linewidth=4)
    scatter!(ax, [2, 20], 100 .* pcrown.(D, [2, 20]);
        color, markersize=13)
    text!(ax, 7, label_y; text=string(nameof(D)),
        color, font=:bold)
end
y = 100 * pcrown(Cauchy, sqrt(2))
scatter!(ax, sqrt(2), y; color=navy, marker=:diamond,
    markersize=17)
text!(ax, sqrt(2), y; text="41 m past the Anchor", color=navy,
    offset=(14, -5), align=(:left, :top))
hidespines!(ax, :t, :r)
save("coat.svg", fig)
fig
```

I would ring the pub and check - but my phone is in my coat.

The example runs with Julia 1.13.3. Download [Project.toml](Project.toml) and
[Manifest.toml](Manifest.toml) into the same folder. Run
`julia --project=. -e 'using Pkg; Pkg.instantiate()'` there to install the
recorded environment.
