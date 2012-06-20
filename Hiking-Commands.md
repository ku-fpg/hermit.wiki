"We go for a hike in the woods"

Classification
--------------
Four types of interaction in HERMIT
 * Move focus
 * Rewrite (Sub)Tree
 * Query
 * Change Presentation State

Commands
--------
 * undo/redo
 * diff <n> <m>
 * load <filename>
 * safe <filename>
 * safetree?

 * rebase
 * history

The Hiking layer is

Map AST_Id AST_Info

AST_Info = < AST, (start) Path, [ Branch ] >

Branch = < (relative) Path, Command, AST_Id >

Notes
-----
AJG: This will not work. Andrew is correct; we want to record things like consider 'fib.

This is because we want our scripts to be as agile as possible, and absolute paths are not relative.



