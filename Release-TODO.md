Fix Core Lint error with bash (instead of simplify) in RenumberInt benchmark.

alphaCaseBinder is broken.  It applies substR to an Alt, but substR only works on Expr and Program.