kernel

Rewrites
--------

Take **case-float-let**, this means find **case**, inside **let**, and **float** it out, 
 
    let v = case ec of alt1 -> e1 in e ==> case ec of alt1 -> let v = e1 in e


