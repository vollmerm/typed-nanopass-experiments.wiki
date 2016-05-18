@rrnewton recommended I make a design document laying out what our approach will be and how it compares to other potential ways we could implement typed nanopass, and other generic programming frameworks for Haskell.

## Primary goals

### Big idea 

We want to design a framework that allows programmers to create nanopass compilers in a strongly typed way. Specifically, the programmer should be able to specify their languages and implement passes over those languages, then have GHC check the code of their passes to verify certain properties.

I think it might be a good idea to focus on the use case of writing nanopass compilers for embedded domain-specific languages, rather than stand-alone compilers.

### Want-to-haves

1. Accurate exhaustiveness checking in match clauses. If language `L1` has `N` forms, and language `L2` removes one, then matching against all `N-1` forms in `L2` should be exhaustive, and matching on the removed form should be a type error.

2. Allow direct/explicit recursion on the language representation, rather than relying on predefined recursion schemes.

3. Avoid boilerplate when possible. If going from language `L1` to `L2` only requires matching on one form, it should be possible to write a quick-and-dirty pass that just matches on that one form.

4. Share functions between languages. If languages `L1` and `L2` both share the same `Lambda` and `VarRef` forms, we should be able to write a `free-variables` function that works on terms in either `L1` or `L2`.

5. Operate on typed ASTs. If languages `L1` and `L2` are represented with GADTs and a type-level binding environment, we should be able to write a pass from `L1` to `L2`.

6. Shared structure between passes. If language `L1` and `L2` share all but one form, it would be nice if we didn't have to make a completely new value of type `L2` while only changing a few parts of the syntax tree. 

## Approaches

### Extensible variants

See [Garrett Morris's Haskell Symposium '15 paper](http://homepages.inf.ed.ac.uk/jmorri14/pubs/morris-haskell15-variants.pdf).

#### Example

```haskell
data Double e = Double e
data Plus   e = Plus e e
data Times  e = Times e e
data Const  e = Const Int
data Lamb   e = Lamb e
data Apply  e = Apply e e
data Var    e = Var Int
data Let    e = Let e e

data (f :+: g) e = Inl (f e) | Inr (g e)

(.+) :: Inj Plus e (Into Plus e) => Fix e -> Fix e -> Fix e
a .+ b = Fix $ inj $ Plus a b

cases :: (u (Fix u) -> (Fix u -> t) -> t) -> Fix u -> t
cases cs = f where f (Fix e) = cs e f

boiler :: Functor t => t a -> (a -> Fix t) -> Fix t
boiler e f = Fix $ f <$> e

desugarDouble
  :: (Functor (OutOf (Minus t Lang.Double)),
      Without t Lang.Double (Minus t Lang.Double),
      Inj Plus (OutOf (Minus t Lang.Double))
          (Into Plus (OutOf (Minus t Lang.Double)))) =>
     Fix t -> Fix (OutOf (Minus t Lang.Double))
-- desugarDouble :: _ => Fix t -> Fix (OutOf (Minus t Lang.Double))
desugarDouble = cases
  $ (\(Double e) r -> r e .+ r e)
  ? boiler

-- desugarLet
--   :: (Functor (OutOf (Minus t Let)), Without t Let (Minus t Let),
--       Inj Apply (OutOf (Minus t Let)) (Into Apply (OutOf (Minus t Let))),
--       Inj
--         Lamb (OutOf (Minus t Let)) (Into Lamb (OutOf (Minus t Let)))) =>
--      Fix t -> Fix (OutOf (Minus t Let))
desugarLet e =
  cases ((\(Let e1 e2) r ->
            Fix $ inj $ Apply (Fix $ inj $ Lamb (r e2)) (r e1))
         ? (const . Fix . fmap desugarLet)) e
```

The complete code is [here](https://github.com/vollmerm/typed-nanopass-experiments/blob/master/old/extensible/Lang.hs).

#### Evaluation

This is a really cool idea. The programmer can specify negative constraints on languages with `Without`, and many of the types can be inferred.

Unfortunately, I've tried to use it in practice for simple things and it gets cumbersome. You can't write natural code, or even use ordinary Haskell matching or `case` clauses. The presentation in the paper only seems to work well for the *desugaring* a particular form.

Also, I think it relies on `UndecidableInstances`, but I'd have to read the paper again to see for sure.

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

Exhaustiveness checking works in this approach, programmers can use explicit recursion or generic traversals, and it will work with typed ASTs. As it's written above it isn't easy to share functions across languages, but that could potentially be worked out with a slightly more complicated/clever encoding.

A big downside is that it *relies* on GADTs, so even a compiler for an untyped AST has to deal with them. It also requires all the forms of all the languages in the compiler to be collected in one place.

It would also rely on TH magic, which no one likes.

### Distinct ADT for each Language

#### Example

TODO: add code example

#### Evaluation

Doesn't need any fancy types, which is great. Unfortunately involves a lot of either boilerplate or meta-programming magic, probably both.

### Datatypes a la carte

TODO: explain

Look at CompData, which is like datatypes a la carte with a thousand pounds of template haskell concrete layered on top.

### Syntactic

TODO: explain

Basically like a nicer version than datatypes a la carte. Allows for more flexible explicit recursion over the language representation.

### Effect handler

TODO: explain