So following what is done in typecheck/TcGenGenerics.lhs, I think the following will possibly allow us to piece together a `Typeable` dictionary from a `Type`.

Assuming we can make a `Name` for the class, we can look up the `Class` with:

```haskell
-- typecheck/TcEnv.lhs
tcLookupClass :: Name -> TcM Class
```

In the case of `Typeable`, which is what Conal wants, we can use `Typeable`'s built-in `Name`:

```haskell
-- prelude/PrelNames.lhs
typeableClassName :: Name
```

Then we can make a name for the DFun, supplying the appropriate type arguments. In the case of `Typeable`, wouldn't this always be a singleton list? That seems to be what TcGenGenerics.lhs does for `Data`. The `SrcSpan` can be `noSrcSpan`.

```haskell
-- Make a name for the dict fun for an instance decl.
-- It's an *external* name, like other top-level names.
-- typecheck/TcEnv.lhs
newDFunName :: Class -> [Type] -> SrcSpan -> TcM Name
```

I think once we have this name, we can look up the appropriate `Id`. If the lookup fails, then we need to construct the `Id` ourselves, using the `Name` as the first argument to:

```haskell
-- basicTypes/MkId.lhs
mkDictFunId :: Name      -- Name to use for the dict fun;
            -> [TyVar]
            -> ThetaType
            -> Class 
            -> [Type]
            -> Id
```

Following a few functions, the `[TyVar]` become the forall-quantified type variables in the type of the `Id`, I believe. Not clear what the `ThetaType` is... superclass constraint?

I'm also not clear (yet) if the resulting `Id` magically has the correct DFun unfolding, or if we need to construct that separately.