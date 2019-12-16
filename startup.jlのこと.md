Welcome to the parsetools wiki!

.julia.jlはstartup.jlにかわった
https://discourse.julialang.org/t/juliarc-jl-and-load-path-in-windows-os/15660/3

mzaffalon
Sep '18
There is no .juliarc.jl in 0.7 and 1.0. This has been replaced by the file .julia/config/startup.jl, see https://docs.julialang.org/en/v1/manual/getting-started/ 55 and look for startup.jl.

As for the path under Windows: a single forward slash / works.
