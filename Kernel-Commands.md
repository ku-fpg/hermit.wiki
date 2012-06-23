# Kernel Rewrites

Words in names are separated by hyphens.

Most primitive rewrites are named to reflect the names given by Andre Dos Santos in his PhD dissertation.

Floating
--------

The floating transformations are of the form **x-float-y** which means _x floats from y_.

As an example, take **case-float-let**, this means find **case**, and **float** it out, from the right-hand side of a **let** binding; or just **case-float** from **let**.
 
    let v = case ec of alt1 -> e1 in e ==> case ec of alt1 -> let v = e1 in e

Likewise, **case-float-app** floats a case statement from the left-hand side of an application.

    (case e of alt1 -> f1) v ==> case e of alt1 -> f1 v

To float a case from the right-hand side of an application, use **case-float-arg**.

    f (case e of alt1 -> v1) ==> case e of alt1 -> f v1

**TODO: we could just combine these into a single _case-float_ rewrite that tries both.**

Namings
-------

 * **let** - a binding
 * **case** - a case statement
 * **app** - application node - when used with **float** means float from the left-hand side of an application
 * **arg** - application node, but dealing with the right-hand side