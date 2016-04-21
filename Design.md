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

### Indexed GADTs

### Distinct ADT for each Language

### Datatypes a la carte

### Effect handler