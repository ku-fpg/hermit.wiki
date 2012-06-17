We have several different "deep" combinators that can dig into ASTs.

Issues
------

With unfold, there is no clear winner.
 * unfold matches as many arguments as possible, then tries to normalize them.
 * This mirrors what a human does with unfold (aka fold/unfold methodology)

