kernel

Rewrites
--------

Take **case-float-let**, this means find **case**, and **float** it out, from inside a **let**; or just **case-float** from **let**.
 
    let v = case ec of alt1 -> e1 in e ==> case ec of alt1 -> let v = e1 in e

Namings
-------

 * **let** - a binding
