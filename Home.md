Welcome to the Caesar.jl wiki!

The wiki may be useful for summarizing and reviewing longer implicit discussions.  Each review discussion could exist as a page in the wiki.

# How To build Docs Locally

```bash
julia --project=docs/ docs/make.jl --local -O3
```

# Debugging Functions

```julia
approxConv(fg,factor,var)
sandboxCliqResolveStep(tree,var,step)
spyCliqMat(cliq)
```