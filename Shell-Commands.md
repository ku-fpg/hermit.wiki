This is a page thinking about the HERMIT Shell commands

The HERMIT Shell language started as a quick way of running KURE commands, and has grown organically into a shell-scripting language but without control flow. We need to decide if this growth is to continue.

Ideas

* ; can separate top-level commands
* {  ... } can scope lenses. An issue is what does {up} do, because of the escape of scope.

    { consider 'fib 
    ; stuff 
    }