---
title: "I wouldn't bet on it"
author: "Jessica Cox"
date: 2026-12-19
description: "The last card is twice as likely to be black as red. How much do you bet?"
categories: [Wren]
---

I shuffle a standard deck of cards and give you €100.
Before I turn over each card you can bet as much or as little of your balance as you like on its colour.
Get it right and I match your stake. Get it wrong and I keep it.
Let's allow fractions of a cent.

**How much can you guarantee you'll finish with?**

Well, you could sit on your hands for 51 cards and bet the lot on the last one.
That's €200.

You can actually guarantee **€908.13**.

Right. I'm putting two cards face down in my pocket.
Same game, same €100. We play the remaining 50 cards.

You've seen 25 reds and 24 blacks.
There are three cards you haven't seen, two of which are black.

**How much do you bet on black?**

Absolutely sod all.

<details>
<summary class="text-body">Where does the €908.13 come from?</summary>

Suppose you've got €100 and bet €30 on red.
Your two possible balances are €130 and €70.
Whatever you stake, they sum to €200.

Now imagine a tree with one branch for each colour.
Include even the impossible sequences, like 52 reds.
Each level doubles the sum of the balances, so after $m$ cards we've got a total of $100\times 2^m$ euros to distribute.

If $S$ sequences are possible, the smallest payout can't exceed

$$
\frac{100\times 2^m}{S}.
$$

Can we actually do that? [Yes!](https://win-vector.com/2024/12/19/kelly-cant-fail/)

Split your €100 equally between the $S$ possible sequences.
Each little pot bets everything on its own sequence, one card at a time.
Exactly one survives and doubles $m$ times.
You only need to place a single bet each time, since opposing stakes cancel.

With the full deck, $S=\binom{52}{26}$.

</details>

The trick is to give every possible *visible sequence of colours* the same share of your €100.

With two cards in my pocket, you might see 24, 25 or 26 reds.
A sequence with 25 reds can hide either red-black or black-red in my pocket.
One with 24 reds can only hide red-red.

So some sequences are twice as likely as others.
You'd quite like to be paid the same either way.

Let's use Wren to get the probability $q$ of black on the next card under two different priors.
We'll start with $n$ cards of each colour and hide $k$.

- `actual` is the distribution of the number of reds in my pocket after a fair shuffle.
- `equal` weights each possible pocket count by the number of visible sequences it allows.

Given the number of hidden reds, we know how many cards of each colour are in play.
That gives us the same hypergeometric likelihood either way.
We'll condition on the number of reds we've seen and average over the possible contents of my pocket.

```{.julia .cell-code}
using Wren
using Distributions: Hypergeometric, DiscreteNonParametric

function deck(n, k)
    m = 2n - k
    h = collect(max(0, k - n):min(k, n))
    ways = binomial.(big(m), n .- h)
    actual = Hypergeometric(n, n, k)
    equal = DiscreteNonParametric(h, Float64.(ways .// sum(ways)))
    return (; n, k, m, h, ways, actual, equal)
end

@wren function deal(n, k, t, prior)
    hidden ~ prior
    seen ~ Hypergeometric(n - hidden, n - k + hidden, t)
end

function black(d, r, b, prior)
    model = deal(d.n, d.k, r + b, prior) | (; seen=r)
    logw = [logjoint(model, VarNamedTuple(hidden=j)) for j in d.h]
    w = exp.(logw .- maximum(logw))
    left = d.n - d.k .+ d.h .- b
    return sum(w .* left) / (sum(w) * (d.m - r - b))
end

d = deck(26, 2)
black(d, 25, 24, d.actual), black(d, 25, 24, d.equal)
```

The actual probability of black is **two-thirds**.
Our decidedly dodgy prior gives us **a half**.

Why do we care?
Under the second prior, $q$ is the fraction of surviving sequences that have black next.
If a fraction $q$ of the money backs black and the rest backs red, our net stake on black is $2q-1$ times our balance.
A negative stake means we bet on red.

So the first strategy bets a third of the money on black.
The second bets nothing.

Here's what happens if I deal alternating reds and blacks, starting with red, up to card 49.

![](deck.svg){fig-alt="After card 49 the actual prior risks a third of €340.55, leaving €454.07 on black or €227.03 on red. The equal payout strategy keeps €304.70 either way."}

```{.julia .cell-code code-fold="true" code-summary="Plotting code"}
using CairoMakie
using Printf: @sprintf

function play(d, prior, cards)
    r = b = 0
    cash = [100.0]
    for card in cards
        q = black(d, r, b, prior)
        push!(cash, last(cash) * 2 * (card == 'B' ? q : 1 - q))
        if card == 'B'
            b += 1
        else
            r += 1
        end
    end
    return cash
end

navy, blue = "#1A1A2E", "#4063D8"
fig = Figure(size=(660, 385), fontsize=20, figure_padding=22)
ax = Axis(fig[1, 1]; title="One card left. Do you bet?",
    titlealign=:left, titlecolor=navy, xlabel="Cards dealt", ylabel="Balance (€)",
    xticks=42:50, yticks=200:50:450, xgridvisible=false)

prefix = "RB"^24 * "R"
for (prior, colour, line, label, ends) in [
    (d.actual, navy, :solid, "Actual prior", [('B', "Black"), ('R', "Red")]),
    (d.equal, blue, :dash, "Equal payouts", [('B', "Either")]),
]
    cash = play(d, prior, prefix)
    scatterlines!(ax, 42:49, cash[43:50]; color=colour, linestyle=line,
        linewidth=3, markersize=10, label)
    for (card, result) in ends
        final = last(play(d, prior, prefix * card))
        lines!(ax, 49:50, [last(cash), final]; color=colour,
            linestyle=line, linewidth=3)
        scatter!(ax, 50, final; color=colour, markersize=13)
        text!(ax, 50, final; text=@sprintf("%s  €%.2f", result, final),
            color=colour, offset=(12, 0), align=(:left, :center), font=:bold)
    end
end
limits!(ax, 41.8, 53.8, 185, 480)
hidespines!(ax, :t, :r)
axislegend(ax; position=:lt, framevisible=false, patchsize=(42, 18))
save("deck.svg", fig)
fig
```

In fact, the second strategy leaves you with **€304.70** whatever order I deal the cards in.

```{.julia .cell-code}
guarantee(d) = Float64(100 * big(2)^d.m // sum(d.ways))
guarantee(deck(26, 0)), guarantee(d)
```

One last question.

I'll need my €100 back whatever happens.
**What's the best chance you have of finishing with at least €400 before you repay me?**

<details>
<summary class="text-body">Oh, go on then.</summary>

We're dealing $m=50$ cards. Let $S$ be the number of possible visible sequences.
Give each sequence €100 of the final payout first.
That costs us $100S$ of our $100\times2^m$ budget.

Each sequence we promote to €400 costs another €300.
We can afford to promote

$$
\left\lfloor\frac{100(2^m-S)}{300}\right\rfloor
$$

sequences. We'd best pick the most likely ones.

A visible sequence leaving $h$ reds in my pocket has $\binom{k}{h}$ possible hidden colour orders.
Every complete colour order is equally likely.

So we promote all sequences with 25 reds first.
Then we promote as many of the others as we can afford, breaking ties however we like.

```{.julia .cell-code}
function chance(d, target::Integer)
    target <= 100 && return 1.0
    budget = 100 * (big(2)^d.m - sum(d.ways))
    slots = budget ÷ (target - 100)
    copies = binomial.(big(d.k), d.h)
    wins = big(0)
    for i in sortperm(copies; rev=true)
        take = min(slots, d.ways[i])
        wins += take * copies[i]
        slots -= take
    end
    return Float64(wins // binomial(big(2 * d.n), d.n))
end

chance(d, 400)
```

To place the bets, give each sequence its promised payout divided by $2^m$ at the start.
Keep any spare change and play the little pots exactly as before.

That gives you a **76.331341%** chance of finishing with at least €400.

</details>

I'd quite like my deck back as well.

The example runs with Julia 1.13.3. Download [Project.toml](Project.toml) and
[Manifest.toml](Manifest.toml) into the same folder. Run
`julia --project=. -e 'using Pkg; Pkg.instantiate()'` there to install the
recorded environment.
