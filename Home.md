Welcome to the Caesar.jl wiki!

The wiki may be useful for summarizing and reviewing longer implicit discussions.  Each review discussion could exist as a page in the wiki.

# How To build Docs Locally

```bash
julia -O3 --color=yes --project=docs/ docs/make.jl --local
```

# Debugging Functions

```julia
approxConv(fg,factor,var)
sandboxCliqResolveStep(tree,var,step)
spyCliqMat(cliq)
```

# Plotting functions
```julia
drawGraph(fg; show, engine, filepath) - default show=true, engine=neato, filepath=/tmp/caesar/fg.pdf, viewer=evince
drawTree(tree; show, filepath) - default show=false, filepath = /tmp/caesar/bt.pdf
```
