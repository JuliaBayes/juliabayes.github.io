---
title: "Writing your own sampler for Wren"
author: "Jessica Cox"
date: 2026-12-19
description: "How do you use your own random walk Metropolis–Hastings sampler with Wren and FlexiChains?"
categories: [Wren, FlexiChains]
---

Let's say you've just invented a *brand new* MCMC algorithm and you'd quite like to try it on a Wren model.
(Any resemblance to random walk Metropolis–Hastings is, of course, entirely coincidental.)

Our Geiger counter clicked three times in the last minute.
What's the probability that it'll keep quiet for the next one?

```{.julia .cell-code}
using Random: Xoshiro
using Wren, Wren.Dists, FlexiChains

@wren function detector(n)
    rate ~ Exponential(1.0)
    @observe n ~ Poisson(rate)
    @track p_zero = exp(-rate)
end

function rwmh(rng, logdensity, x, n; step=1.0)
    logp = logdensity(x)
    draws = Vector{typeof(x)}(undef, n)

    for i in eachindex(draws)
        proposal = x .+ step .* randn(rng, length(x))
        proposed_logp = logdensity(proposal)
        if log(rand(rng)) < proposed_logp - logp
            x, logp = proposal, proposed_logp
        end
        draws[i] = x  # A rejection repeats the current draw.
    end
    return draws
end

vm = VecModel(detector(3), nothing)  # We don't need gradients.
results = stack(1:4) do seed
    rng = Xoshiro(seed)
    x0 = vector_parameters(vm, rng)
    draws = rwmh(rng, x -> lp(vm, x), x0, 2000)
    [simulate(vm, x) for x in draws[1001:end]]
end

chain = WrenCore.to_flexichain(results)
summarystats(chain)
```

You might have noticed that `rwmh` itself doesn't know the first thing about Wren!
With [`VecModel`](https://juliabayes.org/Wren.jl/stable/howtos/vecmodel/) we can give it a starting vector and a log-density.
When we call `simulate` on our draws, we even get `p_zero` in our `FlexiChain`, courtesy of `@track`.

And the Geiger counter?
The mean of `p_zero` gives us about a 20% chance of peace and quiet.

The example runs with Julia 1.13.3. Download [Project.toml](Project.toml) and
[Manifest.toml](Manifest.toml) into the same folder. Run
`julia --project=. -e 'using Pkg; Pkg.instantiate()'` there to install the
recorded environment.
