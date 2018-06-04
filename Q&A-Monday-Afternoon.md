This space is to post questions about M2 programming that have come up during the project sessions.

Q1. What is the best way to use a temporary ring inside a function and then return back to the ring you were using before you called the function? (by Orlando)

Q2. The ReactionNetworks Package uses indexed variables.  How do they work?  Consider the following code:

```
needsPackage("ReactionNetworks")
N=oneSiteModificationA()
R=createRing N
k=N.ReactionRates
```

  At this point, `k_0` should be recognized as a variable in the ring
  `R`.  It has the same name after all.  How do I get the variable in
  `R`?  How do I get the index `{0,1}` of the variable `k_{0,1}`?

Q3. Can one work with formal power series in M2?

```
code here
```