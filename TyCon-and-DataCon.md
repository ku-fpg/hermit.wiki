## Overview of Relevant GHC API

  * http://hackage.haskell.org/trac/ghc/wiki/Commentary/Compiler/DataTypes
  * basic data types `types/TyCon.lhs` and `basicTypes/DataCon.lhs`
  * restrictions for `TyCon` names http://hackage.haskell.org/trac/ghc/wiki/Commentary/Compiler/NameType
  * The `mg_tcs` field holds data declarations; grepping give shits in typecheck (cf `tcg_tcs`), vectorise, and tidyPgm
  * things to possibly mimic:
    * `typecheck/TcTyClsDecls.lhs` builds `TyCon`s from `HsSyn`
    * `vectorise/Vectorise/Type/TyConDecl.lhs` builds `TyCon`s from other `TyCon`s

## Long-Term

With respect to adding a data type, I see two options for the basic interface between HERMIT and the GHC API.

  1. directly build the DataCon and TyCon data structures ourself (mimic `vectorise`)
  2. build (something like) an HsSyn representation of the data type, set up a mini-typechecker environment, and have the typechecker build the internal data structures

We agreed on 18 June 2013 to start with the most basic stuff. On the other hand, I think option two is a more likely long-term target, since it would handle kind- and type-inference for us. Added bonus: it would provide actual kind- and type-checking.