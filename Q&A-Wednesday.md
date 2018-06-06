Q1. When I am working on documentation, my workflow is:


    uninstallPackage "Package"
    restart
    installPackage "Package"


  * If I don't do `restart`, the documentation doesn't get remade.  Is it really necessary?
  * Do I really have to uninstall/reinstall if I *only* want to remake the documentation?

_[Dan]: Thanks for mentioning this, this is a bug, so I fixed it in [this commit](https://github.com/Macaulay2/M2/commit/1a2d2f6894f39b8aa0a7d20ed85fe4eb7c7b15fe).  So after the next release (1.11.1), you can just run `installPackage "Foo"` or even `loadPackage ("Foo", Reload=>true)` repeatedly._

_By the way, bug reports, if you're convinced you have encountered a bug, can fruitfully be reported at [M2 issues](https://github.com/Macaulay2/M2/issues) by making a new issue, after searching to see whether it already has been reported._

***


Q2. Could not "=" just default to ":=" when defining a function?

_[Dan]: But what if you want it to do what "=" does?  For example, as in this code:_

```
   f = () -> (
       a := foo;
       ...
       a = bar;
       ...)
```
_[diego] The question is why variables inside a function are not declared as local by default?

***

Q3. Is there a way to get a summary of failed tests when running `check "PACKAGE"`? A list at the end telling me where they are. Alternatively, can I make `check` stop at the first error?

_[Dan]: There is currently no optional argument to `check` to make it do that, but what I usually do is just search for the string ` *** ` (including the spaces).  We've uniformly implemented our error messages to print that string, since it's commonly used._

***

Q4. What does `make check` do?

_[Dan]: It runs all the tests for all the source code, all the packages, and all the third party libraries and programs._

***

Q5. Let f1, ..., fm be m reduced polynomials in n variables and suppose that we know the factors of f1, ..., fm. If we want to compute (f1\*...\*fm)\_reduced, it seems unnecessary to first multiply the m polynomials, factor them and then keep only the irreducible factors (because we might first want to check whether f1, ..., fm have common factors). We might avoid this "extra multiplication/factorization step" by making each distinct factor of f1, ..., fm a variable in the ring QQ[x_1..x_{# Factors f1\*...\*fm}]. ¿Is there a better way of automatizing this -maybe some option in some function-? (Let's say that this multiplication/factorization is a routine in some package MultiplyingThingsForSomeReason). (Question asked by Alex Iosif).

_[Dan]: I will assume that *reduced* means *square free*.  I think you can just apply `lcm`, which is much faster than factoring:_
```

i17 : lcm(x+1,(x+1)*x,(x+1)*(x+2))

       3     2
o17 = x  + 3x  + 2x

o17 : QQ[x]

i18 : factor oo

o18 = (x)(x + 1)(x + 2)

o18 : Expression of class Product
```

***

Q6. How do you use the debugger? (diego)

_[Dan]: There is some documentation [here](https://faculty.math.illinois.edu/Macaulay2/doc/Macaulay2-1.11/share/doc/Macaulay2/Macaulay2Doc/html/_the_spdebugger.html)._

***

Q7: How do we test a method that returns a ring? (Polyhedra Team) 

_[Dan]: There's no easy way to ensure a computed ring `R` is the "right" ring, because it's a mutable object, but you could do some naive tests, such as checking the number of generators, their degrees, and the monomial ordering.  You can check all of those features simultaneously by verifying that `options R` is equal (`===`) to what you expect.  Use `toExternalString to get a version of the options suitable for entering in a test file.  Here is an example:_

```
i1 : R=QQ[x]

o1 = R

o1 : PolynomialRing

i2 : toExternalString options R

o2 = new OptionTable from {DegreeLift => null, Variables => {symbol x}, DegreeRank => 1,
     Global => true, Inverses => false, MonomialOrder => new VerticalList from {MonomialSize
     => 32,GRevLex => {1},Position => Up}, Degrees => {{1}}, WeylAlgebra => {}, Join =>
     null, Local => false, Heft => {1}, Constants => false, DegreeMap => null,
     SkewCommutative => {}}

i3 : R' = QQ[x]

o3 = R'

o3 : PolynomialRing

i4 : assert ( options R' === new OptionTable from {DegreeLift => null, Variables => {symbol x}, DegreeRank => 1,
	 Global => true, Inverses => false, MonomialOrder => new VerticalList from {MonomialSize
	 => 32,GRevLex => {1},Position => Up}, Degrees => {{1}}, WeylAlgebra => {}, Join =>
	 null, Local => false, Heft => {1}, Constants => false, DegreeMap => null,
	 SkewCommutative => {}})
                    
i5 : 
```


***