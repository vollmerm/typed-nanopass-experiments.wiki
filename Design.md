@rrnewton recommended I make a design document laying out what our approach will be and how it compares to other potential ways we could implement typed nanopass, and other generic programming frameworks for Haskell.

## Primary goals

### Big idea 

We want to design a framework that allows programmers to create nanopass compilers in a strongly typed way. Specifically, the programmer should be able to specify their languages and implement passes over those languages, then have GHC check the code of their passes to verify certain properties.

I think it might be a good idea to focus on the use case of writing nanopass compilers for embedded domain-specific languages, rather than stand-alone compilers.

### Want-to-haves

1. Accurate exhaustiveness checking in match clauses. If language `L1` has `N` forms, and language `L2` removes one, then matching against all `N-1` forms in `L2` should be exhaustive, and matching on the removed form should be a type error.

2. Avoid boilerplate when possible. If going from language `L1` to `L2` only requires matching on one form, it should be possible to write a quick-and-dirty pass that just matches on that one form.

3. Share functions between languages. If languages `L1` and `L2` both share the same `Lambda` and `Apply` forms, we should be able to write a `free-variables` function that works on terms in either `L1` or `L2`.

4. Operate on typed ASTs. If languages `L1` and `L2` are represented with GADTs and a type-level binding environment, we should be able to write a pass from `L1` to `L2`.

5. Shared structure between passes. If language `L1` and `L2` share all but one form, it would be nice if we didn't have to make a completely new value of type `L2` while only changing a few parts of the syntax tree. 

## Approaches

### Extensible variants

TODO: explain

See Garrett Morris's Haskell Symposium '15 paper.

### Indexed GADTs

The idea here is to collect all the different language forms from all languages in the compiler into one big GADT, then index those forms by which languages they live in.

A lot of Template Haskell would be involved if we used this approach (for example, exposing a `define-languages` form that automatically generated our super-GADT and language types).

#### Example

For example, given a type family `IsIn` that returns a constraint that its first argument is an element
of its second argument, we could define a simple language like this:

```haskell
type family IsIn (l :: LangProj) (ls :: [LangProj]) :: Constraint where
    IsIn l (l ': ls) = ()
    IsIn l (z ': ls) = IsIn l ls

-- Languages in our toy compiler: L1, L2, and L3
data LangProj = L1 | L2 | L3

data Expr l a where
    Lit :: (IsIn l '[L1, L2, L3]) => a        -> Expr l a
    Let :: (IsIn l '[L1])         => Expr l a -> Var      -> Expr l a -> Expr l a
    Lam :: (IsIn l '[L1, L2, L3]) => Var      -> Expr l a -> Expr l a
    App :: (IsIn l '[L1, L2, L3]) => Expr l a -> Expr l a -> Expr l a
    Add :: (IsIn l '[L1, L2, L3]) => Expr l a -> Expr l a -> Expr l a
    Dub :: (IsIn l '[L1, L2])     => Expr l a -> Expr l a
    Ref :: (IsIn l '[L1, L2, L3]) => Var      -> Expr l a
```

Here `Lam` is lambda, `Let` is let, etc. The `Let` form is desugared into left-left-lambda in the first pass, and the second pass turns `Dub` (double a number) into addition. I have a full example of this in the repo under the `GADTs/` folder.

#### Evaluation

Exhaustiveness checking works in this approach, and it will work with typed ASTs. It also shares structure. As it's written above it isn't easy to share functions across languages, and a solution would have to be worked out to avoid boilerplate.

A big downside is that it *relies* on GADTs, so even a compiler for an untyped AST has to deal with them.

It would also rely on TH magic, which no one likes.

### Distinct ADT for each Language

TODO: explain

### Datatypes a la carte

TODO: explain

### Effect handler

TODO: explain