This is a page thinking about the HERMIT Shell commands

The HERMIT Shell language started as a quick way of running KURE commands, and has grown organically into a shell-scripting language but without control flow. We need to decide if this growth is to continue.

Scoping and ;
-------------

* ; can separate top-level commands
* {  ... } can scope lenses. An issue is what does {up} do, because of the escape of scope.

    { consider 'fib 
    ; stuff with fib
    }

It means that {} scopes the lenses.

An alternative is

 consider 'fib { stuff with fib }

Types of Commands
-----------------
 * [Query] Commands that give information (queries)
 * [Shell] Commands that change the shell state (move cursor, change pp, save or load state, quit)
 * Commands that perform (or attempt) transformations

Commands
--------

 * **help** listing commands, and giving some help
 * **status** list the HERMIT zipper structure; aka git status
 * **type** gives the type of HEAD, if possible

Navigation
 * **up**, **down**, **left**, **right** -- move the CURSOR
 * **snap** -- freeze where the viewing cursor is on the current cursor


Labels 
------

Lenses
 * **VIEWPORT** - what we can see
 * **CURSOR** - current focus point

Invariant: VIEWPORT <= POINT

ASTs
 * **HEAD** - the current ModGuts.
 * **SRC** - the original ModGuts.



