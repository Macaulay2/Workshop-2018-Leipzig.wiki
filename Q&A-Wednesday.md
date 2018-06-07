Q1. When I am working on documentation, my workflow is:


    uninstallPackage "Package"
    restart
    installPackage "Package"


  * If I don't do `restart`, the documentation doesn't get remade.  Is it really necessary?
  * Do I really have to uninstall/reinstall if I *only* want to remake the documentation?

_[Dan]: Thanks for mentioning this, this is a bug, so I fixed it in [this commit](https://github.com/Macaulay2/M2/commit/1a2d2f6894f39b8aa0a7d20ed85fe4eb7c7b15fe).  So after the next release (1.11.1), you can just run `installPackage "Foo"` or even `loadPackage ("Foo", Reload=>true)` repeatedly._

_By the way, bug reports, if you're convinced you have encountered a bug, can fruitfully be reported at [M2 issues](https://github.com/Macaulay2/M2/issues) by making a new issue, after searching to see whether it already has been reported._

***


Q2. Could not "=" just default to ":=" when defining a function? (thomas)

_[Dan]: This gives an error, so you get informed soon enough:_

```
   f = () -> (
       ...
       x = 555;
       ...)
```
_[diego] Save us more work!  We don't want to type all those colons!_

_[Dan]: One suggestion during discussion was that `x` above should be local by default if there is
no global symbol of the same name already defined.  But that will lead to programming errors, because
it will be difficult to determine, by looking at the code above, whether such an x has been defined --
it might even be defined in other files that are loaded above, or in the file that loads the current
file.  Also, the code above could change later on._

_I don't see how to achieve this desire -- both functionalities are needed.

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

_[Dan]: See line `o28` below for an answer to a more precise version of the original question._

***

Q6. How do you use the debugger? (diego)

_[Dan]: There is some documentation [here](https://faculty.math.illinois.edu/Macaulay2/doc/Macaulay2-1.11/share/doc/Macaulay2/Macaulay2Doc/html/_the_spdebugger.html)._

***

Q7: How do we test a method that returns a ring? (Polyhedra Team) 

_[Dan]: There's no easy way to make sure it's the "right" ring, but you could do some naive tests, such as checking the number of generators, their degrees, and the monomial ordering.  See line `i36` below for a way to do this systematically._

***

Q8: Can emacs M2-mode indent M2 code like c++-mode indents C++ code?

_[Dan]: During discussion we found that the main complaint is that TAB indents only when the point is to the left of all the text in the line, otherwise it inserts itself.  The code should be easy to change._

***

Q9: Why are some rings that print the same not equal?

```
R = QQ[x,y]
I = sub (ideal (x), QQ[x,y])
f = map(QQ[s,t], QQ[x,y],{s,t})
source f
ring I
source f == ring I
source f === ring I
f I
```

How to best compare ("==") two rings? (Orlando)

_[Dan]: Currently `R==R'` is undefined.  If the two rings are both quotient rings of polynomial rings
over coefficient rings that are equal to each other, then you could check that the lists of names of generators are the same and the ideals are equal to each other._


***

Here is the log of our live session:

```

i12 : installPackage "Foo"
--warning: symbol "resultant" in Elimination.Dictionary is shadowed by a symbol in Foo.Dictionary
--  use the synonym Elimination$resultant
--warning: symbol "ringFromFractions" in IntegralClosure.Dictionary is shadowed by a symbol in Foo.Dictionary
--  use the synonym IntegralClosure$ringFromFractions
--warning: symbol "sin" in Core.Dictionary is shadowed by a symbol in Foo.Dictionary
--  use the synonym Core$sin
--installing package Foo in ../../../Library/Application Support/Macaulay2/local/
--using package sources found in /Users/dan/src/M2/M2-Macaulay2/
--storing raw documentation in ../../../Library/Application Support/Macaulay2/local/lib/Macaulay2/x86_64-Darwin-MacOS-10.13.4/Foo/cache/rawdocumentation-dcba-8.db
--running tests that are functions
--making example result files in ../../../Library/Application Support/Macaulay2/local/share/doc/Macaulay2/Foo/example-output/
--processing documentation nodes...
--assembling table of contents
--making info file in ../../../Library/Application Support/Macaulay2/local/share/info/Foo.info.tmp
--completed info file moved to ../../../Library/Application Support/Macaulay2/local/share/info/Foo.info
--making empty html pages in ../../../Library/Application Support/Macaulay2/local/share/doc/Macaulay2/Foo/html/
--making html pages in ../../../Library/Application Support/Macaulay2/local/share/doc/Macaulay2/Foo/html/
--making 'Foo : Index' in ../../../Library/Application Support/Macaulay2/local/share/doc/Macaulay2/Foo/html/master.html
--making  Foo : Table of Contents' in ../../../Library/Application Support/Macaulay2/local/share/doc/Macaulay2/Foo/html/toc.html
--file created: ../../../Library/Application Support/Macaulay2/local/lib/Macaulay2/x86_64-Darwin-MacOS-10.13.4/Foo/.installed
--installed package Foo in ../../../Library/Application Support/Macaulay2/local/

i13 : check "Foo"
--running test 0 of package Foo on line 36 in file ./Foo.m2
--    rerun with: check_0 "Foo"
--making test results in file /var/folders/46/9b86vqxj4hjcngvy7kd7sb140000gn/T/M2-12837-0/1.out
ulimit -t 700; ulimit -m 850000; ulimit -v 850000; ulimit -s 8192; ulimit -n 512; cd /var/folders/46/9b86vqxj4hjcngvy7kd7sb140000gn/T/M2-12837-0/2-rundir/; /Users/dan/src/M2/M2-Macaulay2/M2/BUILD/dan/builds.tmp/einsteinium-release-1.11.1/usr-dist/x86_64-Darwin-MacOS-10.13.4/bin/M2-binary --silent --print-width 77 --stop --int --no-readline --no-randomize -e 'needsPackage("Foo", FileName => "/Users/dan/src/M2/M2-Macaulay2/Foo.m2")' <"/var/folders/46/9b86vqxj4hjcngvy7kd7sb140000gn/T/M2-12837-0/1.m2" >>"/var/folders/46/9b86vqxj4hjcngvy7kd7sb140000gn/T/M2-12837-0/1.tmp" 2>&1

i14 : check "Foo"
--running test 0 of package Foo on line 36 in file ./Foo.m2
--    rerun with: check_0 "Foo"
--making test results in file /var/folders/46/9b86vqxj4hjcngvy7kd7sb140000gn/T/M2-12837-0/3.out
ulimit -t 700; ulimit -m 850000; ulimit -v 850000; ulimit -s 8192; ulimit -n 512; cd /var/folders/46/9b86vqxj4hjcngvy7kd7sb140000gn/T/M2-12837-0/4-rundir/; /Users/dan/src/M2/M2-Macaulay2/M2/BUILD/dan/builds.tmp/einsteinium-release-1.11.1/usr-dist/x86_64-Darwin-MacOS-10.13.4/bin/M2-binary --silent --print-width 77 --stop --int --no-readline --no-randomize -e 'needsPackage("Foo", FileName => "/Users/dan/src/M2/M2-Macaulay2/Foo.m2")' <"/var/folders/46/9b86vqxj4hjcngvy7kd7sb140000gn/T/M2-12837-0/3.m2" >>"/var/folders/46/9b86vqxj4hjcngvy7kd7sb140000gn/T/M2-12837-0/3.tmp" 2>&1

i15 : loadPackage ("Foo", Reload=>true)
--warning: symbol "resultant" in Elimination.Dictionary is shadowed by a symbol in Foo.Dictionary
--  use the synonym Elimination$resultant
--warning: symbol "ringFromFractions" in IntegralClosure.Dictionary is shadowed by a symbol in Foo.Dictionary
--  use the synonym IntegralClosure$ringFromFractions
--warning: symbol "sin" in Core.Dictionary is shadowed by a symbol in Foo.Dictionary
--  use the synonym Core$sin

o15 = Foo

o15 : Package

i16 : check "Foo"
--running test 0 of package Foo on line 36 in file ./Foo.m2
--    rerun with: check_0 "Foo"
--making test results in file /var/folders/46/9b86vqxj4hjcngvy7kd7sb140000gn/T/M2-12837-0/5.out
ulimit -t 700; ulimit -m 850000; ulimit -v 850000; ulimit -s 8192; ulimit -n 512; cd /var/folders/46/9b86vqxj4hjcngvy7kd7sb140000gn/T/M2-12837-0/6-rundir/; /Users/dan/src/M2/M2-Macaulay2/M2/BUILD/dan/builds.tmp/einsteinium-release-1.11.1/usr-dist/x86_64-Darwin-MacOS-10.13.4/bin/M2-binary --silent --print-width 77 --stop --int --no-readline --no-randomize -e 'needsPackage("Foo", FileName => "/Users/dan/src/M2/M2-Macaulay2/Foo.m2")' <"/var/folders/46/9b86vqxj4hjcngvy7kd7sb140000gn/T/M2-12837-0/5.m2" >>"/var/folders/46/9b86vqxj4hjcngvy7kd7sb140000gn/T/M2-12837-0/5.tmp" 2>&1
/var/folders/46/9b86vqxj4hjcngvy7kd7sb140000gn/T/M2-12837-0/5.tmp:0:1: (output file) error: Macaulay2 exited with status code 1
/var/folders/46/9b86vqxj4hjcngvy7kd7sb140000gn/T/M2-12837-0/5.m2:0:1: (input file)
M2: *** Error 1
stdio:21:1:(3): error: 1 error(s) occurred running tests for package Foo

i17 : R=QQ[x]

o17 = R

o17 : PolynomialRing

i18 : lcm(x+1,(x+1)*x,(x+1)*(x+2))

       3     2
o18 = x  + 3x  + 2x

o18 : R

i19 : lcm(factor (x+1),factor((x+1)*x),factor((x+1)*(x+2)))
stdio:24:1:(3): error: no method found for applying lcm to:
     argument 1 :  (x + 1) (of class Product)
     argument 2 :  (x)(x + 1) (of class Product)

i20 : (factor (x+1),factor((x+1)*x),factor((x+1)*(x+2)))

o20 = ((x + 1), (x)(x + 1), (x + 1)(x + 2))

o20 : Sequence

i21 : toList oo

o21 = {(x + 1), (x)(x + 1), (x + 1)(x + 2)}

o21 : List

i22 : set \ oo
stdio:27:5:(3): error: expected a visible list

i23 : toList \ oo

o23 = {{x + 1}, {x, x + 1}, {x + 1, x + 2}}

o23 : List

i24 : set \ oo

o24 = {set {x + 1}, set {x, x + 1}, set {x + 1, x + 2}}

o24 : List

i25 : join oo

o25 = {set {x + 1}, set {x, x + 1}, set {x + 1, x + 2}}

o25 : List

i26 : methods (join,Set)

o26 = {}

o26 : VerticalList

i27 : (a,b,c) = toSequence o25

o27 = (set {x + 1}, set {x, x + 1}, set {x + 1, x + 2})

o27 : Sequence

i28 : a+b+c

o28 = set {x, x + 1, x + 2}

o28 : Set

i29 : R=QQ[x]

o29 = R

o29 : PolynomialRing

i30 : peek R

o30 = PolynomialRing of RingElement{(?, R, R) => -*Function[M2/Macaulay2/m2/enginering.m2:170:21-170:36]*-                                                                                                     }
                                    (_, R, monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1]) => -*Function[M2/Macaulay2/m2/orderedmonoidrings.m2:240:27-240:78]*-
                                                                                                   {GRevLex => {1}    }
                                                                                                   {Position => Up    }
                                    (lift, List, R, QQ) => -*Function[M2/Macaulay2/m2/enginering.m2:195:44-195:65]*-
                                    (lift, List, R, R) => -*Function[M2/Macaulay2/m2/enginering.m2:159:29-159:43]*-
                                    (lift, List, R, ZZ) => -*Function[M2/Macaulay2/m2/enginering.m2:216:50-216:75]*-
                                    (lift, Matrix, R, QQ) => -*Function[M2/Macaulay2/m2/enginering.m2:191:46-191:87]*-
                                    (lift, Matrix, R, R) => -*Function[M2/Macaulay2/m2/enginering.m2:160:31-160:45]*-
                                    (lift, Matrix, R, ZZ) => -*Function[M2/Macaulay2/m2/enginering.m2:212:49-212:91]*-
                                    (lift, Module, R, QQ) => -*Function[M2/Macaulay2/m2/enginering.m2:189:46-189:80]*-
                                    (lift, Module, R, R) => -*Function[M2/Macaulay2/m2/enginering.m2:162:31-162:45]*-
                                    (lift, Module, R, ZZ) => -*Function[M2/Macaulay2/m2/enginering.m2:210:49-210:84]*-
                                    (lift, MutableMatrix, R, QQ) => -*Function[M2/Macaulay2/m2/enginering.m2:193:53-193:99]*-
                                    (lift, MutableMatrix, R, R) => -*Function[M2/Macaulay2/m2/enginering.m2:163:38-163:52]*-
                                    (lift, MutableMatrix, R, ZZ) => -*Function[M2/Macaulay2/m2/enginering.m2:214:56-214:105]*-
                                    (lift, R, QQ) => -*Function[M2/Macaulay2/m2/enginering.m2:187:39-187:75]*-
                                    (lift, R, R) => -*Function[M2/Macaulay2/m2/enginering.m2:155:24-155:36]*-
                                    (lift, R, ZZ) => -*Function[M2/Macaulay2/m2/enginering.m2:208:39-208:74]*-
                                    (promote, List, QQ, R) => -*Function[M2/Macaulay2/m2/enginering.m2:194:50-194:62]*-
                                    (promote, List, R, R) => -*Function[M2/Macaulay2/m2/enginering.m2:157:35-157:38]*-
                                    (promote, List, ZZ, R) => -*Function[M2/Macaulay2/m2/enginering.m2:215:50-215:78]*-
                                    (promote, Matrix, QQ, R) => -*Function[M2/Macaulay2/m2/enginering.m2:190:52-190:78]*-
                                    (promote, Matrix, R, R) => -*Function[M2/Macaulay2/m2/enginering.m2:158:37-158:40]*-
                                    (promote, Matrix, ZZ, R) => -*Function[M2/Macaulay2/m2/enginering.m2:211:52-211:79]*-
                                    (promote, Module, QQ, R) => -*Function[M2/Macaulay2/m2/enginering.m2:188:52-188:78]*-
                                    (promote, Module, R, R) => -*Function[M2/Macaulay2/m2/enginering.m2:161:37-161:40]*-
                                    (promote, Module, ZZ, R) => -*Function[M2/Macaulay2/m2/enginering.m2:209:52-209:79]*-
                                    (promote, MutableMatrix, QQ, R) => -*Function[M2/Macaulay2/m2/enginering.m2:192:59-192:90]*-
                                    (promote, MutableMatrix, R, R) => -*Function[M2/Macaulay2/m2/enginering.m2:164:44-164:47]*-
                                    (promote, MutableMatrix, ZZ, R) => -*Function[M2/Macaulay2/m2/enginering.m2:213:59-213:93]*-
                                    (promote, QQ, R) => -*Function[M2/Macaulay2/m2/enginering.m2:185:37-185:71]*-
                                    (promote, R, R) => -*Function[M2/Macaulay2/m2/enginering.m2:156:28-156:31]*-
                                    (promote, ZZ, R) => -*Function[M2/Macaulay2/m2/enginering.m2:206:37-206:71]*-
                                    0 => 0
                                    1 => 1
                                    basering => QQ
                                    baseRings => {ZZ, QQ}
                                    char => 0
                                    degreesMonoid => monoid[T, Degrees => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1, Inverses => true, Global => false]
                                                                                                {Weights => {-1}   }
                                                                                                {GroupLex => 1     }
                                                                                                {Position => Up    }
                                    degreesRing => ZZ[T]
                                    Engine => true
                                    expression => -*Function[M2/Macaulay2/m2/orderedmonoidrings.m2:246:35-253:43]*-
                                    factor => -*Function[M2/Macaulay2/m2/orderedmonoidrings.m2:267:29-297:76]*-
                                    FlatMonoid => monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1]
                                                                                                          {GRevLex => {1}    }
                                                                                                          {Position => Up    }
                                    generatorExpressions => {x}
                                    generators => {x}
                                    generatorSymbols => {x}
                                    indexStrings => HashTable{x => x}
                                    indexSymbols => HashTable{x => x}
                                    isCommutative => true
                                    isPrime => -*Function[M2/Macaulay2/m2/orderedmonoidrings.m2:298:27-302:22]*-
                                    liftDegree => -*Function[M2/Macaulay2/m2/enginering.m2:59:20-61:38]*-
                                    monoid => monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1]
                                                                                                      {GRevLex => {1}    }
                                                                                                      {Position => Up    }
                                    numallvars => 1
                                    promoteDegree => -*Function[M2/Macaulay2/m2/enginering.m2:59:20-61:38]*-
                                    raw creation log => -*a bagged function application expression*-
                                    RawRing => QQGMP[x,
                                                 DegreeLength => 1,
                                                 Degrees => {1},
                                                 Heft => {1},
                                                 MonomialOrder => {
                                                   GRevLex => {1},
                                                   Position => Up
                                                   }
                                                 ]

i31 : R.monoid

o31 = monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1]
                                                              {GRevLex => {1}    }
                                                              {Position => Up    }

o31 : GeneralOrderedMonoid

i32 : peek oo

o32 = GeneralOrderedMonoid of MonoidElement{(*, monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1], monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1]) => -*Function[M2/Macaulay2/m2/ofcm.m2:339:21-339:53]*-}
                                                                                                        {GRevLex => {1}    }                                                                            {GRevLex => {1}    }
                                                                                                        {Position => Up    }                                                                            {Position => Up    }
                                            (*, monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1], ZZ) => -*Function[M2/Macaulay2/m2/ofcm.m2:329:22-332:16]*-
                                                                                                        {GRevLex => {1}    }
                                                                                                        {Position => Up    }
                                            (*, ZZ, monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1]) => -*Function[M2/Macaulay2/m2/ofcm.m2:334:22-337:16]*-
                                                                                                            {GRevLex => {1}    }
                                                                                                            {Position => Up    }
                                            (/, monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1], monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1]) => -*Function[M2/Macaulay2/m2/ofcm.m2:346:21-346:35]*-
                                                                                                        {GRevLex => {1}    }                                                                            {GRevLex => {1}    }
                                                                                                        {Position => Up    }                                                                            {Position => Up    }
                                            (:, monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1], monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1]) => -*Function[M2/Macaulay2/m2/ofcm.m2:347:21-347:53]*-
                                                                                                        {GRevLex => {1}    }                                                                            {GRevLex => {1}    }
                                                                                                        {Position => Up    }                                                                            {Position => Up    }
                                            (==, monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1], ZZ) => -*Function[M2/Macaulay2/m2/ofcm.m2:323:23-326:16]*-
                                                                                                         {GRevLex => {1}    }
                                                                                                         {Position => Up    }
                                            (==, ZZ, monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1]) => -*Function[M2/Macaulay2/m2/ofcm.m2:328:23-328:31]*-
                                                                                                             {GRevLex => {1}    }
                                                                                                             {Position => Up    }
                                            (?, monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1], monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1]) => -*Function[M2/Macaulay2/m2/ofcm.m2:315:21-315:61]*-
                                                                                                        {GRevLex => {1}    }                                                                            {GRevLex => {1}    }
                                                                                                        {Position => Up    }                                                                            {Position => Up    }
                                            (^, monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1], ZZ) => -*Function[M2/Macaulay2/m2/ofcm.m2:348:22-348:52]*-
                                                                                                        {GRevLex => {1}    }
                                                                                                        {Position => Up    }
                                            (SPACE, monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1], Array) => -*Function[M2/Macaulay2/m2/ofcm.m2:316:23-321:62]*-
                                                                                                            {GRevLex => {1}    }
                                                                                                            {Position => Up    }
                                            1 => 1
                                            baseName => -*Function[M2/Macaulay2/m2/ofcm.m2:342:22-344:74]*-
                                            degree => -*Function[M2/Macaulay2/m2/ofcm.m2:341:20-341:23]*-
                                            degreeLength => 1
                                            degrees => {{1}}
                                            degreesMonoid => monoid[T, Degrees => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1, Inverses => true, Global => false]
                                                                                                        {Weights => {-1}   }
                                                                                                        {GroupLex => 1     }
                                                                                                        {Position => Up    }
                                            degreesRing => ZZ[T]
                                            Engine => true
                                            expression => -*Function[M2/Macaulay2/m2/ofcm.m2:264:24-265:51]*-
                                            generatorExpressions => {x}
                                            generators => {x}
                                            generatorSymbols => {x}
                                            index => MutableHashTable{...1...}
                                            indexSymbols => HashTable{x => x}
                                            net => -*Function[M2/Macaulay2/m2/ofcm.m2:314:17-314:35]*-
                                            options => {GRevLex => {1}, Position => Up}
                                            Options => OptionTable{Constants => false                   }
                                                                   DegreeLift => null
                                                                   DegreeMap => null
                                                                   DegreeRank => 1
                                                                   Degrees => {{1}}
                                                                   Global => true
                                                                   Heft => {1}
                                                                   Inverses => false
                                                                   Join => null
                                                                   Local => false
                                                                   MonomialOrder => {MonomialSize => 32}
                                                                                    {GRevLex => {1}    }
                                                                                    {Position => Up    }
                                                                   SkewCommutative => {}
                                                                   Variables => {x}
                                                                   WeylAlgebra => {}
                                            original options => OptionTable{Constants => false                        }
                                                                            DegreeLift => null
                                                                            DegreeMap => null
                                                                            DegreeRank => 1
                                                                            Degrees => {{1}}
                                                                            Global => true
                                                                            Heft => {1}
                                                                            Inverses => false
                                                                            Join => null
                                                                            Local => false
                                                                            MonomialOrder => {GRevLex, Position => Up}
                                                                            MonomialSize => 32
                                                                            SkewCommutative => {}
                                                                            VariableBaseName => p
                                                                            Variables => {x}
                                                                            Weights => {}
                                                                            WeylAlgebra => {}
                                            raw => -*Function[M2/Macaulay2/m2/ofcm.m2:313:17-313:22]*-
                                            raw creation log => -*a bagged function application expression*-
                                            RawMonoid => [x,
                                                           DegreeLength => 1,
                                                           Degrees => {1},
                                                           Heft => {1},
                                                           MonomialOrder => {
                                                             GRevLex => {1},
                                                             Position => Up
                                                             }
                                                           ]
                                            RawMonomialOrdering => MonomialOrder => {
                                                                       GRevLex => {1},
                                                                       Position => Up
                                                                       }
                                            standardForm => somethingElse
                                            toExternalString => -*Function[M2/Macaulay2/m2/ofcm.m2:294:44-294:67]*-
                                            toString => -*Function[M2/Macaulay2/m2/ofcm.m2:294:44-294:67]*-
                                            use => -*Function[M2/Macaulay2/m2/ofcm.m2:349:16-349:70]*-
                                            vars => {x}

i33 : options R

o33 = OptionTable{Constants => false                   }
                  DegreeLift => null
                  DegreeMap => null
                  DegreeRank => 1
                  Degrees => {{1}}
                  Global => true
                  Heft => {1}
                  Inverses => false
                  Join => null
                  Local => false
                  MonomialOrder => {MonomialSize => 32}
                                   {GRevLex => {1}    }
                                   {Position => Up    }
                  SkewCommutative => {}
                  Variables => {x}
                  WeylAlgebra => {}

o33 : OptionTable

i34 : toExternalString options R

o34 = 

i35 : R' = QQ[x]

o35 = R'

o35 : PolynomialRing

i36 : assert ( options R' === new OptionTable from {DegreeLift => null, Variables => {symbol x}, DegreeRank => 1,
      Global => true, Inverses => false, MonomialOrder => new VerticalList from
      {MonomialSize => 32,GRevLex => {1},Position => Up}, Degrees => {{1}}, WeylAlgebra =>
      {}, Join => null, Local => false, Heft => {1}, Constants => false, DegreeMap => null,
      SkewCommutative => {}})
                        
i37 : toExternalString R

o37 = QQ(monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => VerticalList{MonomialSize => 32, GRevLex => {1}, Position => Up}, DegreeRank => 1])

i38 : QQ[x] === QQ[x]

o38 = false

i39 : print toExternalString R
QQ(monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => VerticalList{MonomialSize => 32, GRevLex => {1}, Position => Up}, DegreeRank => 1])

i40 : format toExternalString R

o40 = "QQ(monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => VerticalList{MonomialSize
      => 32, GRevLex => {1}, Position => Up}, DegreeRank => 1])"

i41 : print format toExternalString R


i42 : assert (toExternalString R' === "QQ(monoid[x, Degrees => {1}, Heft => {1}, MonomialOrder => VerticalList{MonomialSize => 32, GRevLex => {1}, Position => Up}, DegreeRank => 1])")

i43 : ZZ/101 === ZZ/101

o43 = true

i44 : R = QQ[x]

o44 = R

o44 : PolynomialRing

i45 : R/x === R/x

o45 = false

i46 : QQ/0 === QQ

o46 = true

i47 : QQ/1
stdio:56:3:(3): error: can't form quotient of this ring

i48 : QQ[]/1

      QQ[]
o48 = ----
        1

o48 : QuotientRing

i49 : res

o49 = resolution

o49 : MethodFunctionWithOptions

i50 : methods res

o50 = {(resolution, Ideal)        }
      {(resolution, Matrix)       }
      {(resolution, Module)       }
      {(resolution, MonomialIdeal)}

o50 : VerticalList

i51 : code (resolution, MonomialIdeal)

o51 = -- code for method: resolution(MonomialIdeal)
      M2/Macaulay2/m2/monideal.m2:237:53-237:78: --source code:
      resolution MonomialIdeal := ChainComplex => options -> I -> resolution ideal I

i52 : lookup (resolution, MonomialIdeal)

o52 = -*Function[M2/Macaulay2/m2/monideal.m2:237:53-237:78]*-

o52 : FunctionClosure

i53 : sin

o53 = sin

o53 : Symbol

i54 : cos

o54 = cos

o54 : CompiledFunction

i55 : version

o55 = HashTable{architecture => x86_64                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     }
                atomic_ops version => 7.6.4
                build => x86_64-apple-darwin17.5.0
                compile node name => einsteinium
                compile time => Jun  5 2018, 17:20:36
                compiler => clang 9.1.0 (clang-902.0.39.1)
                configure arguments =>  '--enable-encap' '--enable-download' '--enable-tarfile' '--enable-dmg' '--enable-build-libraries=' 'CC=' 'CXX=' 'FC=' 'CPPFLAGS=-I/usr/local/opt/readline/include' 'LDFLAGS=-L/usr/local/opt/readline/lib' '--prefix=/usr' '--build=x86_64-apple-darwin17.5.0' 'build_alias=x86_64-apple-darwin17.5.0'
                dumpdata => false
                endianness => dcba
                executable extension => 
                factory version => 4.1.0
                fflas_ffpack version => 2.3.0
                flint version => 2.5.2
                frobby version => 0.9.0
                gc version => 7.6.2
                git description => version-1.11-84-g1fd7e09f2b55241d38eecfbd4bb300f06a5b0d95
                givaro version => 4.0.2
                gmp version => not present
                host => x86_64-apple-darwin17.5.0
                issue => MacOS-10.13.4
                linbox version => not present
                M2 name => M2
                M2 suffix => 
                machine => x86_64-Darwin-MacOS-10.13.4
                mathic version => 1.0
                mathicgb version => 1.0
                memtailor version => 1.0
                mpfr version => 3.1.6
                mpir version => 3.0.0
                mysql version => not present
                ntl version => 10.5.0
                operating system => Darwin
                operating system release => 17.5.0
                packages => Style Macaulay2Doc FirstPackage Parsing Classic Browse Benchmark Text SimpleDoc PackageTemplate PrimaryDecomposition FourierMotzkin Dmodules Depth Elimination GenericInitialIdeal IntegralClosure HyperplaneArrangements LexIdeals Markov NoetherNormalization Points ReesAlgebra Regularity SchurRings SymmetricPolynomials SchurFunctors SimplicialComplexes LLLBases TangentCone ChainComplexExtras Schubert2 PushForward LocalRings PruneComplex BoijSoederberg BGG Bruns InvolutiveBases ConwayPolynomials EdgeIdeals FourTiTwo StatePolytope Polyhedra Polymake gfanInterface PieriMaps Normaliz Posets XML OpenMath SCSCP RationalPoints MapleInterface ConvexInterface SRdeformations NumericalAlgebraicGeometry BeginningMacaulay2 FormalGroupLaws Graphics WeylGroups HodgeIntegrals Cyclotomic Binomials Kronecker Nauty ToricVectorBundles ModuleDeformations PHCpack SimplicialDecomposability BooleanGB AdjointIdeal Parametrization Serialization NAGtypes NormalToricVarieties DGAlgebras Graphs GraphicalModels BIBasis KustinMiller Units NautyGraphs VersalDeformations CharacteristicClasses RandomIdeals RandomObjects RandomPlaneCurves RandomSpaceCurves RandomGenus14Curves RandomCanonicalCurves RandomCurves TensorComplexes MonomialAlgebras QthPower EliminationMatrices EllipticIntegrals Triplets CompleteIntersectionResolutions MCMApproximations MultiplierIdeals InvariantRing QuillenSuslin EnumerationCurves Book3264Examples Divisor EllipticCurves HighestWeights NumericalHilbert MinimalPrimes Bertini TorAlgebra Permanents BinomialEdgeIdeals TateOnProducts LatticePolytopes FiniteFittingIdeals HigherCIOperators LieTypes ConformalBlocks M0nbar AnalyzeSheafOnP1 MultiplierIdealsDim2 RunExternalM2 NumericalSchubertCalculus ToricTopology Cremona Resultants VectorFields SLPexpressions Miura ResidualIntersections Visualize EquivariantGB ExampleSystems RationalMaps SpectralSequences SectionRing OldPolyhedra OldToricVectorBundles K3Carpets ChainComplexOperations NumericalCertification PhylogeneticTrees MonodromySolver ReactionNetworks PackageCitations NumericSolutions GradedLieAlgebras InverseSystems Pullback EngineTests SVDComplexes RandomComplexes CohomCalg Topcom ReflexivePolytopesDB AbstractToricVarieties Licenses TestIdeals Seminormalization AlgebraicSplines TriangularSets Chordal Tropical SymbolicPowers Complexes GroebnerWalk RandomMonomialIdeals Matroids NumericalImplicitization NonminimalComplexes
                pari version => 2.9.3
                pointer size => 8
                python version => not present
                readline version => 7.0
                scscp version => not present
                VERSION => 1.11.1

o55 : HashTable

i56 : version#"VERSION"

o56 = 1.11.1

i57 : version#"VERSION" >= "1.9"

o57 = true

i58 : peek'_2 version

o58 = HashTable{"architecture" => "x86_64"                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     }
                "atomic_ops version" => "7.6.4"
                "build" => "x86_64-apple-darwin17.5.0"
                "compile node name" => "einsteinium"
                "compile time" => "Jun  5 2018, 17:20:36"
                "compiler" => "clang 9.1.0 (clang-902.0.39.1)"
                "configure arguments" => " '--enable-encap' '--enable-download' '--enable-tarfile' '--enable-dmg' '--enable-build-libraries=' 'CC=' 'CXX=' 'FC=' 'CPPFLAGS=-I/usr/local/opt/readline/include' 'LDFLAGS=-L/usr/local/opt/readline/lib' '--prefix=/usr' '--build=x86_64-apple-darwin17.5.0' 'build_alias=x86_64-apple-darwin17.5.0'"
                "dumpdata" => false
                "endianness" => "dcba"
                "executable extension" => ""
                "factory version" => "4.1.0"
                "fflas_ffpack version" => "2.3.0"
                "flint version" => "2.5.2"
                "frobby version" => "0.9.0"
                "gc version" => "7.6.2"
                "git description" => "version-1.11-84-g1fd7e09f2b55241d38eecfbd4bb300f06a5b0d95"
                "givaro version" => "4.0.2"
                "gmp version" => "not present"
                "host" => "x86_64-apple-darwin17.5.0"
                "issue" => "MacOS-10.13.4"
                "linbox version" => "not present"
                "M2 name" => "M2"
                "M2 suffix" => ""
                "machine" => "x86_64-Darwin-MacOS-10.13.4"
                "mathic version" => "1.0"
                "mathicgb version" => "1.0"
                "memtailor version" => "1.0"
                "mpfr version" => "3.1.6"
                "mpir version" => "3.0.0"
                "mysql version" => "not present"
                "ntl version" => "10.5.0"
                "operating system release" => "17.5.0"
                "operating system" => "Darwin"
                "packages" => "Style Macaulay2Doc FirstPackage Parsing Classic Browse Benchmark Text SimpleDoc PackageTemplate PrimaryDecomposition FourierMotzkin Dmodules Depth Elimination GenericInitialIdeal IntegralClosure HyperplaneArrangements LexIdeals Markov NoetherNormalization Points ReesAlgebra Regularity SchurRings SymmetricPolynomials SchurFunctors SimplicialComplexes LLLBases TangentCone ChainComplexExtras Schubert2 PushForward LocalRings PruneComplex BoijSoederberg BGG Bruns InvolutiveBases ConwayPolynomials EdgeIdeals FourTiTwo StatePolytope Polyhedra Polymake gfanInterface PieriMaps Normaliz Posets XML OpenMath SCSCP RationalPoints MapleInterface ConvexInterface SRdeformations NumericalAlgebraicGeometry BeginningMacaulay2 FormalGroupLaws Graphics WeylGroups HodgeIntegrals Cyclotomic Binomials Kronecker Nauty ToricVectorBundles ModuleDeformations PHCpack SimplicialDecomposability BooleanGB AdjointIdeal Parametrization Serialization NAGtypes NormalToricVarieties DGAlgebras Graphs GraphicalModels BIBasis KustinMiller Units NautyGraphs VersalDeformations CharacteristicClasses RandomIdeals RandomObjects RandomPlaneCurves RandomSpaceCurves RandomGenus14Curves RandomCanonicalCurves RandomCurves TensorComplexes MonomialAlgebras QthPower EliminationMatrices EllipticIntegrals Triplets CompleteIntersectionResolutions MCMApproximations MultiplierIdeals InvariantRing QuillenSuslin EnumerationCurves Book3264Examples Divisor EllipticCurves HighestWeights NumericalHilbert MinimalPrimes Bertini TorAlgebra Permanents BinomialEdgeIdeals TateOnProducts LatticePolytopes FiniteFittingIdeals HigherCIOperators LieTypes ConformalBlocks M0nbar AnalyzeSheafOnP1 MultiplierIdealsDim2 RunExternalM2 NumericalSchubertCalculus ToricTopology Cremona Resultants VectorFields SLPexpressions Miura ResidualIntersections Visualize EquivariantGB ExampleSystems RationalMaps SpectralSequences SectionRing OldPolyhedra OldToricVectorBundles K3Carpets ChainComplexOperations NumericalCertification PhylogeneticTrees MonodromySolver ReactionNetworks PackageCitations NumericSolutions GradedLieAlgebras InverseSystems Pullback EngineTests SVDComplexes RandomComplexes CohomCalg Topcom ReflexivePolytopesDB AbstractToricVarieties Licenses TestIdeals Seminormalization AlgebraicSplines TriangularSets Chordal Tropical SymbolicPowers Complexes GroebnerWalk RandomMonomialIdeals Matroids NumericalImplicitization NonminimalComplexes"
                "pari version" => "2.9.3"
                "pointer size" => 8
                "python version" => "not present"
                "readline version" => "7.0"
                "scscp version" => "not present"
                "VERSION" => "1.11.1"
```