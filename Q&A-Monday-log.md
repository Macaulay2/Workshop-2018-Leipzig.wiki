```
Macaulay2, version 1.11.1
with packages: ConwayPolynomials, Elimination, IntegralClosure, InverseSystems, LLLBases,
               PrimaryDecomposition, ReesAlgebra, TangentCone

i1 : f = () -> ( R := QQ[x] ; x+1 == x+2 ; "hi there" )

o1 = f

o1 : FunctionClosure

i2 : R

o2 = R

o2 : Symbol

i3 : dictionary R

o3 = User#"private dictionary"

o3 : GlobalDictionary

i4 : f ()

o4 = hi there

i5 : R

o5 = R

o5 : Symbol

i6 : x

o6 = x

o6 : QQ[x]

i7 : restart
Macaulay2, version 1.11.1
with packages: ConwayPolynomials, Elimination, IntegralClosure, InverseSystems, LLLBases,
               PrimaryDecomposition, ReesAlgebra, TangentCone

i1 : f = () -> ( local x; R := QQ[x] ; x+1 == x+2 ; "hi there" )

o1 = f

o1 : FunctionClosure

i2 : f()
stdio:1:27:(3):[1]: error: encountered object not usable as variable at position 0 in list:
        null (of class Nothing)

i3 : g = () -> ( local x; x )

o3 = g

o3 : FunctionClosure

i4 : g()

i6 : toExternalString (g())

o6 = null

i7 : null

i8 : class null

o8 = Nothing

o8 : Type

i9 : (a,,,,c)

o9 = (a, , , , c)

o9 : Sequence

i10 : restart
Macaulay2, version 1.11.1
with packages: ConwayPolynomials, Elimination, IntegralClosure, InverseSystems, LLLBases,
               PrimaryDecomposition, ReesAlgebra, TangentCone

i1 : f = () -> ( local x; x = symbol x; R := QQ[x] ; x+1 == x+2 ; "hi there" )

o1 = f

o1 : FunctionClosure

i2 : f()

o2 = hi there

i3 : R

o3 = R

o3 : Symbol

i4 : x

o4 = x

o4 : Symbol

i5 : f = () -> ( x := symbol x; R := QQ[x] ; x+1 == x+2 ; "hi there" )

o5 = f

o5 : FunctionClosure

i6 : f()

o6 = hi there

i7 : x

o7 = x

o7 : Symbol

i8 : R

o8 = R

o8 : Symbol

i9 : f = () -> ( x := symbol "x"; R := QQ[x] ; x+1 == x+2 ; "hi there" )
stdio:9:25:(3): error: syntax error: "x"

i9 : symbol "x"
stdio:9:35:(3): error: syntax error: "x"

i9 : help getSymbol

o9 = getSymbol -- make a global user symbol from a string
     ****************************************************

     Synopsis
     ========

       * Usage: getSymbol s
       * Inputs:
           * s, a string
       * Outputs:
           * a symbol, a global symbol whose name is provided by the string s in the private
             dictionary for the package "User".

     Description
     ===========

     +-----------------------------------+
     |i1 : x = "aaaa"                    |
     |                                   |
     |o1 = aaaa                          |
     +-----------------------------------+
     |i2 : s = getSymbol x               |
     |                                   |
     |o2 = aaaa                          |
     |                                   |
     |o2 : Symbol                        |
     +-----------------------------------+
     |i3 : dictionary s                  |
     |                                   |
     |o3 = User#"private dictionary"     |
     |                                   |
     |o3 : GlobalDictionary              |
     +-----------------------------------+
     |i4 : s === getSymbol x             |
     |                                   |
     |o4 = true                          |
     +-----------------------------------+
     |i5 : keys User#"private dictionary"|
     |                                   |
     |o5 = {aaaa, x, s}                  |
     |                                   |
     |o5 : List                          |
     +-----------------------------------+

     Caveat
     ======

     The old behavior, up to version 1.3.1, was to provide a previously existing global
     symbol, if one exists and is visible in one of the dictionaries in "dictionaryPath",
     or, if not, to create a new global symbol in the first mutable dictionary listed in
     "dictionaryPath".

     See also
     ========

       * "getGlobalSymbol" -- create a global symbol in a global dictionary

o9 : DIV

i10 : f = () -> ( x := symbol x; R := QQ[x_1 .. x_100] ; print (x_10 + x_20) ; "hi there" )

o10 = f

o10 : FunctionClosure

i11 : f()
x   + x
 10    20

o11 = hi there

i12 : x

o12 = x

o12 : Symbol

i13 : R

o13 = R

o13 : Symbol

i14 : x_5

o14 = x
       5

o14 : IndexedVariable

i15 : x

o15 = x

o15 : Symbol

i16 : 

Process M2 finished

+ /Users/dan/src/M2/M2-Macaulay2/M2/BUILD/dan/builds.tmp/einsteinium-release-1.11.1/M2 --no-readline --print-width 260
Macaulay2, version 1.11.1
with packages: ConwayPolynomials, Elimination, IntegralClosure, InverseSystems, LLLBases, PrimaryDecomposition, ReesAlgebra, TangentCone

i1 : needsPackage("ReactionNetworks")
N=oneSiteModificationA()
R=createRing N
k=N.ReactionRates
--loading configuration for package "Graphs" from file /Users/dan/Library/Application Support/Macaulay2/init-Graphs.m2

o1 = ReactionNetworks

o1 : Package

i2 : 
o2 = S_0+E-->X
     X-->S_0+E
     X-->E+S_1
     S_1+F-->Y
     Y-->S_1+F
     Y-->S_0+F

o2 : ReactionNetwork

i3 : 
o3 = R

o3 : PolynomialRing

i4 : 
o4 = {kk      , kk      , kk      , kk      , kk      , kk      }
        {0, 1}    {1, 0}    {1, 2}    {3, 4}    {4, 3}    {4, 5}

o4 : List

i5 : oo#0

o5 = kk
       {0, 1}

o5 : IndexedVariable

i6 : f = () -> ( x := symbol x; R := QQ[x_{0,0} .. x_{3,3}] ; print (x_{1,1} + x_{2,0}) ; "hi there" )

o6 = f

o6 : FunctionClosure

i7 : f()
x       + x
 {1, 1}    {2, 0}

o7 = hi there

i8 : f = () -> ( x := symbol x; answer := x_{0,0} .. x_{3,3}; 
                R := QQ[x_{0,0} .. x_{3,3}] ; print (x_{1,1} + x_{2,0}) ; answer )

o8 = f

o8 : FunctionClosure

i9 : f()
x       + x
 {1, 1}    {2, 0}

o9 = (x      , x      , x      , x      , x      , x      , x      , x      , x      , x      , x      , x      , x      , x      , x      , x      )
       {0, 0}   {0, 1}   {0, 2}   {0, 3}   {1, 0}   {1, 1}   {1, 2}   {1, 3}   {2, 0}   {2, 1}   {2, 2}   {2, 3}   {3, 0}   {3, 1}   {3, 2}   {3, 3}

o9 : Sequence

i10 : oo#0

o10 = x
       {0, 0}

o10 : IndexedVariable

i11 : value oo

o11 = x
       {0, 0}

o11 : QQ[x      , x      , x      , x      , x      , x      , x      , x      , x      , x      , x      , x      , x      , x      , x      , x      ]
          {0, 0}   {0, 1}   {0, 2}   {0, 3}   {1, 0}   {1, 1}   {1, 2}   {1, 3}   {2, 0}   {2, 1}   {2, 2}   {2, 3}   {3, 0}   {3, 1}   {3, 2}   {3, 3}

i12 : S = QQ[a_3]

o12 = S

o12 : PolynomialRing

i13 : a

o13 = a

o13 : IndexedVariableTable

i14 : a_3

o14 = a
       3

o14 : S

i15 : symbol a_3

o15 = a
       3

o15 : IndexedVariable

i16 : value oo

o16 = a
       3

o16 : S

i19 : S_(symbol a_3)

o19 = a
       3

o19 : S

i20 : (symbol a_3)_S

o20 = a
       3

o20 : S

i21 : baseName o20

o21 = a
       3

o21 : IndexedVariable

i22 : peek oo

o22 = IndexedVariable{a, 3}

i23 : o21#1

o23 = 3

i24 : methods o20

o24 = {}

o24 : VerticalList

i25 : methods class o20

o25 = {(?, S, S)                                                                                              }
      {(_, S, monoid[a , Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1])}
      {               3                                                {GRevLex => {1}    }                   }
      {                                                                {Position => Up    }                   }
      {(expression, S)                                                                                        }
      {(factor, S)                                                                                            }
      {(isPrime, S)                                                                                           }
      {(lift, List, S, QQ)                                                                                    }
      {(lift, List, S, S)                                                                                     }
      {(lift, List, S, ZZ)                                                                                    }
      {(lift, Matrix, S, QQ)                                                                                  }
      {(lift, Matrix, S, S)                                                                                   }
      {(lift, Matrix, S, ZZ)                                                                                  }
      {(lift, Module, S, QQ)                                                                                  }
      {(lift, Module, S, S)                                                                                   }
      {(lift, Module, S, ZZ)                                                                                  }
      {(lift, MutableMatrix, S, QQ)                                                                           }
      {(lift, MutableMatrix, S, S)                                                                            }
      {(lift, MutableMatrix, S, ZZ)                                                                           }
      {(lift, S, QQ)                                                                                          }
      {(lift, S, S)                                                                                           }
      {(lift, S, ZZ)                                                                                          }
      {(promote, List, QQ, S)                                                                                 }
      {(promote, List, S, S)                                                                                  }
      {(promote, List, ZZ, S)                                                                                 }
      {(promote, Matrix, QQ, S)                                                                               }
      {(promote, Matrix, S, S)                                                                                }
      {(promote, Matrix, ZZ, S)                                                                               }
      {(promote, Module, QQ, S)                                                                               }
      {(promote, Module, S, S)                                                                                }
      {(promote, Module, ZZ, S)                                                                               }
      {(promote, MutableMatrix, QQ, S)                                                                        }
      {(promote, MutableMatrix, S, S)                                                                         }
      {(promote, MutableMatrix, ZZ, S)                                                                        }
      {(promote, QQ, S)                                                                                       }
      {(promote, S, S)                                                                                        }
      {(promote, ZZ, S)                                                                                       }

o25 : VerticalList

i26 : methods parent class o20

o26 = {(%, InexactNumber, RingElement)                                 }
      {(%, List, RingElement)                                          }
      {(%, Matrix, RingElement)                                        }
      {(%, Number, RingElement)                                        }
      {(%, RingElement, GroebnerBasis)                                 }
      {(%, RingElement, Ideal)                                         }
      {(%, RingElement, InexactNumber)                                 }
      {(%, RingElement, Matrix)                                        }
      {(%, RingElement, MonomialIdeal)                                 }
      {(%, RingElement, Number)                                        }
      {(%, RingElement, RingElement)                                   }
      {(**, Matrix, RingElement)                                       }
      {(**, Number, RingElement)                                       }
      {(**, RingElement, Matrix)                                       }
      {(**, RingElement, Number)                                       }
      {(**, RingElement, RingElement)                                  }
      {(*, Constant, RingElement)                                      }
      {(*, Ideal, RingElement)                                         }
      {(*, InexactNumber, RingElement)                                 }
      {(*, Matrix, RingElement)                                        }
      {(*, Module, RingElement)                                        }
      {(*, MutableMatrix, RingElement)                                 }
      {(*, Number, RingElement)                                        }
      {(*, Ring, RingElement)                                          }
      {(*, RingElement, ChainComplexMap)                               }
      {(*, RingElement, Constant)                                      }
      {(*, RingElement, GradedModuleMap)                               }
      {(*, RingElement, Ideal)                                         }
      {(*, RingElement, InexactNumber)                                 }
      {(*, RingElement, Matrix)                                        }
      {(*, RingElement, Module)                                        }
      {(*, RingElement, MonomialIdeal)                                 }
      {(*, RingElement, MutableMatrix)                                 }
      {(*, RingElement, Number)                                        }
      {(*, RingElement, RingElement)                                   }
      {(*, RingElement, Vector)                                        }
      {(++, Matrix, RingElement)                                       }
      {(++, RingElement, Matrix)                                       }
      {(++, RingElement, RingElement)                                  }
      {(++, RingElement, ZZ)                                           }
      {(++, ZZ, RingElement)                                           }
      {(+, ChainComplexMap, RingElement)                               }
      {(+, Constant, RingElement)                                      }
      {(+, GradedModuleMap, RingElement)                               }
      {(+, Ideal, RingElement)                                         }
      {(+, InexactNumber, RingElement)                                 }
      {(+, Matrix, RingElement)                                        }
      {(+, Number, RingElement)                                        }
      {(+, RingElement)                                                }
      {(+, RingElement, ChainComplexMap)                               }
      {(+, RingElement, Constant)                                      }
      {(+, RingElement, GradedModuleMap)                               }
      {(+, RingElement, Ideal)                                         }
      {(+, RingElement, InexactNumber)                                 }
      {(+, RingElement, Matrix)                                        }
      {(+, RingElement, Number)                                        }
      {(+, RingElement, RingElement)                                   }
      {(-*Function*-, Ring, RingElement)                               }
      {(-, ChainComplexMap, RingElement)                               }
      {(-, Constant, RingElement)                                      }
      {(-, GradedModuleMap, RingElement)                               }
      {(-, InexactNumber, RingElement)                                 }
      {(-, Matrix, RingElement)                                        }
      {(-, Number, RingElement)                                        }
      {(-, RingElement)                                                }
      {(-, RingElement, ChainComplexMap)                               }
      {(-, RingElement, Constant)                                      }
      {(-, RingElement, GradedModuleMap)                               }
      {(-, RingElement, InexactNumber)                                 }
      {(-, RingElement, Matrix)                                        }
      {(-, RingElement, Number)                                        }
      {(-, RingElement, RingElement)                                   }
      {(.., RingElement, RingElement)                                  }
      {(.., RingElement, Thing)                                        }
      {(.., Thing, RingElement)                                        }
      {(..<, RingElement, RingElement)                                 }
      {(..<, RingElement, Thing)                                       }
      {(..<, Thing, RingElement)                                       }
      {(/, Constant, RingElement)                                      }
      {(/, InexactNumber, RingElement)                                 }
      {(/, Module, RingElement)                                        }
      {(/, Number, RingElement)                                        }
      {(/, Ring, RingElement)                                          }
      {(/, RingElement, Constant)                                      }
      {(/, RingElement, InexactNumber)                                 }
      {(/, RingElement, Number)                                        }
      {(/, RingElement, RingElement)                                   }
      {(//, InexactNumber, RingElement)                                }
      {(//, List, RingElement)                                         }
      {(//, Matrix, RingElement)                                       }
      {(//, Number, RingElement)                                       }
      {(//, RingElement, GroebnerBasis)                                }
      {(//, RingElement, InexactNumber)                                }
      {(//, RingElement, Matrix)                                       }
      {(//, RingElement, MonomialIdeal)                                }
      {(//, RingElement, Number)                                       }
      {(//, RingElement, RingElement)                                  }
      {(:, Ideal, RingElement)                                         }
      {(:, Module, RingElement)                                        }
      {(:, MonomialIdeal, RingElement)                                 }
      {(==, ChainComplexMap, RingElement)                              }
      {(==, Constant, RingElement)                                     }
      {(==, GradedModuleMap, RingElement)                              }
      {(==, InexactNumber, RingElement)                                }
      {(==, Matrix, RingElement)                                       }
      {(==, Number, RingElement)                                       }
      {(==, RingElement, ChainComplexMap)                              }
      {(==, RingElement, Constant)                                     }
      {(==, RingElement, GradedModuleMap)                              }
      {(==, RingElement, InexactNumber)                                }
      {(==, RingElement, Matrix)                                       }
      {(==, RingElement, Number)                                       }
      {(==, RingElement, RingElement)                                  }
      {(==, RingElement, ZZ)                                           }
      {(==, ZZ, RingElement)                                           }
      {(?, RingElement, ZZ)                                            }
      {(?, ZZ, RingElement)                                            }
      {(\\, Matrix, RingElement)                                       }
      {(\\, RingElement, Matrix)                                       }
      {(^, RingElement, Ring)                                          }
      {(^, RingElement, RingFamily)                                    }
      {(^, RingElement, ZZ)                                            }
      {(_, RingElement, MonoidElement)                                 }
      {(_, RingElement, Ring)                                          }
      {(_, RingElement, RingElement)                                   }
      {(|, Matrix, RingElement)                                        }
      {(|, RingElement, Matrix)                                        }
      {(|, RingElement, RingElement)                                   }
      {(||, Matrix, RingElement)                                       }
      {(||, RingElement, Matrix)                                       }
      {(||, RingElement, RingElement)                                  }
      {(analyticSpread, Ideal, RingElement)                            }
      {(analyticSpread, Module, RingElement)                           }
      {(annihilator, RingElement)                                      }
      {(antipode, RingElement)                                         }
      {(baseName, RingElement)                                         }
      {(binomial, RingElement, ZZ)                                     }
      {(clean, RR, RingElement)                                        }
      {(coefficient, MonoidElement, RingElement)                       }
      {(coefficient, RingElement, RingElement)                         }
      {(coefficients, RingElement)                                     }
      {(cokernel, RingElement)                                         }
      {(columnAdd, MutableMatrix, ZZ, RingElement, ZZ)                 }
      {(columnMult, MutableMatrix, ZZ, RingElement)                    }
      {(content, RingElement)                                          }
      {(contract, Matrix, RingElement)                                 }
      {(contract, Number, RingElement)                                 }
      {(contract, RingElement, Matrix)                                 }
      {(contract, RingElement, Number)                                 }
      {(contract, RingElement, RingElement)                            }
      {(contract, RingElement, Vector)                                 }
      {(contract, Vector, RingElement)                                 }
      {(degree, RingElement)                                           }
      {(degree, RingElement, RingElement)                              }
      {(diff, Matrix, RingElement)                                     }
      {(diff, RingElement, Matrix)                                     }
      {(diff, RingElement, RingElement)                                }
      {(diff, RingElement, Vector)                                     }
      {(diff, Vector, RingElement)                                     }
      {(discriminant, RingElement, RingElement)                        }
      {(divideByVariable, Matrix, RingElement)                         }
      {(divideByVariable, Matrix, RingElement, ZZ)                     }
      {(dual, MonomialIdeal, RingElement)                              }
      {(eliminate, Ideal, RingElement)                                 }
      {(eliminate, RingElement, Ideal)                                 }
      {(endomorphisms, Ideal, RingElement)                             }
      {(exp, RingElement)                                              }
      {(exponents, RingElement)                                        }
      {(face, RingElement)                                             }
      {(factor, RingElement)                                           }
      {(fraction, RingElement, RingElement)                            }
      {(fromDividedPowers, RingElement)                                }
      {(fromDual, RingElement)                                         }
      {(gcd, RingElement, RingElement)                                 }
      {(gcd, RingElement, ZZ)                                          }
      {(gcd, ZZ, RingElement)                                          }
      {(gcdCoefficients, RingElement, RingElement)                     }
      {(genericMatrix, Ring, RingElement, ZZ, ZZ)                      }
      {(genericSkewMatrix, Ring, RingElement, ZZ)                      }
      {(genericSymmetricMatrix, Ring, RingElement, ZZ)                 }
      {(getMinimalPoly, Ideal, RingElement, RingElement)               }
      {(getSeparablePart, RingElement, RingElement, RingElement)       }
      {(greedySat, Ideal, RingElement)                                 }
      {(homogenize, Ideal, RingElement)                                }
      {(homogenize, Matrix, RingElement)                               }
      {(homogenize, Matrix, RingElement, List)                         }
      {(homogenize, Module, RingElement)                               }
      {(homogenize, Module, RingElement, List)                         }
      {(homogenize, RingElement, RingElement)                          }
      {(homogenize, RingElement, RingElement, List)                    }
      {(homogenize, Vector, RingElement)                               }
      {(homogenize, Vector, RingElement, List)                         }
      {(icPIdeal, RingElement, RingElement, ZZ)                        }
      {(ideal, RingElement)                                            }
      {(idealizer, Ideal, RingElement)                                 }
      {(idealPrepare, RingElement)                                     }
      {(image, RingElement)                                            }
      {(index, RingElement)                                            }
      {(indices, RingElement)                                          }
      {(installHilbertFunction, Ideal, RingElement)                    }
      {(installHilbertFunction, Matrix, RingElement)                   }
      {(installHilbertFunction, Module, RingElement)                   }
      {(inverseSystem, RingElement)                                    }
      {(isConstant, RingElement)                                       }
      {(isHomogeneous, RingElement)                                    }
      {(isLinearType, Ideal, RingElement)                              }
      {(isLinearType, Module, RingElement)                             }
      {(isReduction, Ideal, Ideal, RingElement)                        }
      {(isReduction, Module, Module, RingElement)                      }
      {(isUnit, RingElement)                                           }
      {(kernel, RingElement)                                           }
      {(lcm, RingElement, RingElement)                                 }
      {(lcm, RingElement, ZZ)                                          }
      {(lcm, ZZ, RingElement)                                          }
      {(leadCoefficient, RingElement)                                  }
      {(leadMonomial, RingElement)                                     }
      {(leadTerm, RingElement)                                         }
      {(leadTerm, ZZ, RingElement)                                     }
      {(lift, Ideal, RingElement)                                      }
      {(lift, Matrix, RingElement)                                     }
      {(lift, Module, RingElement)                                     }
      {(lift, MutableMatrix, RingElement)                              }
      {(liftable, Number, RingElement)                                 }
      {(liftable, RingElement, Number)                                 }
      {(liftable, RingElement, RingElement)                            }
      {(listForm, RingElement)                                         }
      {(map, Module, Module, RingElement)                              }
      {(matrix, RingElement)                                           }
      {(monomialIdeal, RingElement)                                    }
      {(monomials, RingElement)                                        }
      {(multiplicity, Ideal, RingElement)                              }
      {(net, RingElement)                                              }
      {(norm, InfiniteNumber, RingElement)                             }
      {(norm, RingElement)                                             }
      {(norm, RR, RingElement)                                         }
      {(normalCone, Ideal, RingElement)                                }
      {(part, InfiniteNumber, InfiniteNumber, RingElement)             }
      {(part, InfiniteNumber, InfiniteNumber, VisibleList, RingElement)}
      {(part, InfiniteNumber, ZZ, RingElement)                         }
      {(part, InfiniteNumber, ZZ, VisibleList, RingElement)            }
      {(part, List, RingElement)                                       }
      {(part, Nothing, Nothing, RingElement)                           }
      {(part, Nothing, Nothing, VisibleList, RingElement)              }
      {(part, Nothing, ZZ, RingElement)                                }
      {(part, Nothing, ZZ, VisibleList, RingElement)                   }
      {(part, ZZ, InfiniteNumber, RingElement)                         }
      {(part, ZZ, InfiniteNumber, VisibleList, RingElement)            }
      {(part, ZZ, Nothing, RingElement)                                }
      {(part, ZZ, Nothing, VisibleList, RingElement)                   }
      {(part, ZZ, RingElement)                                         }
      {(part, ZZ, VisibleList, RingElement)                            }
      {(part, ZZ, ZZ, RingElement)                                     }
      {(part, ZZ, ZZ, VisibleList, RingElement)                        }
      {(parts, RingElement)                                            }
      {(precision, RingElement)                                        }
      {(promote, Ideal, RingElement)                                   }
      {(promote, Matrix, RingElement)                                  }
      {(promote, Module, RingElement)                                  }
      {(promote, MonoidElement, RingElement)                           }
      {(promote, MutableMatrix, RingElement)                           }
      {(promote, QQ, RingElement)                                      }
      {(promote, ZZ, RingElement)                                      }
      {(pseudoRemainder, RingElement, RingElement)                     }
      {(quotient, Ideal, RingElement)                                  }
      {(quotient, Module, RingElement)                                 }
      {(quotient, MonomialIdeal, RingElement)                          }
      {(quotientRemainder, InexactNumber, RingElement)                 }
      {(quotientRemainder, Number, RingElement)                        }
      {(quotientRemainder, RingElement, InexactNumber)                 }
      {(quotientRemainder, RingElement, Number)                        }
      {(quotientRemainder, RingElement, RingElement)                   }
      {(radical00, Ideal, RingElement)                                 }
      {(raw, RingElement)                                              }
      {(rawLeadMonomialR, RingElement)                                 }
      {(reesAlgebra, Ideal, RingElement)                               }
      {(reesAlgebra, Module, RingElement)                              }
      {(reesIdeal, Ideal, RingElement)                                 }
      {(reesIdeal, Module, RingElement)                                }
      {(resultant, RingElement, RingElement, RingElement)              }
      {(ring, RingElement)                                             }
      {(ringFromFractions, Matrix, RingElement)                        }
      {(roots, RingElement)                                            }
      {(rowAdd, MutableMatrix, ZZ, RingElement, ZZ)                    }
      {(rowMult, MutableMatrix, ZZ, RingElement)                       }
      {(saturate, Ideal, RingElement)                                  }
      {(saturate, Module, RingElement)                                 }
      {(saturate, MonomialIdeal, RingElement)                          }
      {(saturate, Vector, RingElement)                                 }
      {(saturation, Ideal, RingElement)                                }
      {(size, RingElement)                                             }
      {(someTerms, RingElement, ZZ, ZZ)                                }
      {(SPACE, RingElement, Array)                                     }
      {(SPACE, RingMap, RingElement)                                   }
      {(specialFiber, Ideal, RingElement)                              }
      {(specialFiber, Module, RingElement)                             }
      {(specialFiberIdeal, Ideal, RingElement)                         }
      {(specialFiberIdeal, Module, RingElement)                        }
      {(standardForm, RingElement)                                     }
      {(substitute, RingElement, List)                                 }
      {(substitute, RingElement, Matrix)                               }
      {(substitute, RingElement, Option)                               }
      {(substitute, RingElement, Ring)                                 }
      {(substitute, RingElement, RingFamily)                           }
      {(support, RingElement)                                          }
      {(sylvesterMatrix, RingElement, RingElement, RingElement)        }
      {(terms, Ring, RingElement)                                      }
      {(terms, RingElement)                                            }
      {(toDividedPowers, RingElement)                                  }
      {(toExternalString, RingElement)                                 }
      {(topCoefficients, RingElement)                                  }
      {(toString, RingElement)                                         }
      {(value, RingElement)                                            }
      {(vasconcelos, Ideal, RingElement)                               }
      {(weightRange, List, RingElement)                                }
      {(weightRange, RingElement)                                      }

o26 : VerticalList

i27 : methods parent parent class o20

o27 = {(#, BasicList)                              }
      {(#, BasicList, ZZ)                          }
      {(#?, BasicList, ZZ)                         }
      {(-*Function*-, BasicList)                   }
      {(all, BasicList, BasicList, Function)       }
      {(all, BasicList, Function)                  }
      {(any, BasicList, BasicList, Function)       }
      {(any, BasicList, Function)                  }
      {(append, BasicList, Thing)                  }
      {(apply, BasicList, BasicList, Function)     }
      {(apply, BasicList, Function)                }
      {(concatenate, BasicList)                    }
      {(deepSplice, BasicList)                     }
      {(drop, BasicList, List)                     }
      {(drop, BasicList, ZZ)                       }
      {(horizontalJoin, BasicList)                 }
      {(maxPosition, BasicList)                    }
      {(mergePairs, BasicList, BasicList, Function)}
      {(mingle, BasicList)                         }
      {(minPosition, BasicList)                    }
      {(net, BasicList)                            }
      {(pack, BasicList, ZZ)                       }
      {(pack, ZZ, BasicList)                       }
      {(pairs, BasicList)                          }
      {(peek', ZZ, BasicList)                      }
      {(prepend, Thing, BasicList)                 }
      {(reverse, BasicList)                        }
      {(scan, BasicList, Function)                 }
      {(select, BasicList, Function)               }
      {(select, ZZ, BasicList, Function)           }
      {(splice, BasicList)                         }
      {(stack, BasicList)                          }
      {(take, BasicList, List)                     }
      {(take, BasicList, ZZ)                       }
      {(toExternalString, BasicList)               }
      {(toList, BasicList)                         }
      {(toSequence, BasicList)                     }
      {(toString, BasicList)                       }
      {(validate, Type, Set, BasicList)            }

o27 : VerticalList

i28 : methods baseName

o28 = {(baseName, Holder)              }
      {(baseName, IndexedVariable)     }
      {(baseName, IndexedVariableTable)}
      {(baseName, RingElement)         }
      {(baseName, Subscript)           }
      {(baseName, Symbol)              }
      {(baseName, Thing)               }

o28 : VerticalList

i29 : class o20

o29 = S

o29 : PolynomialRing

i30 : parent class o20

o30 = RingElement

o30 : Type

i31 : methods oo

o31 = {(%, InexactNumber, RingElement)                                 }
      {(%, List, RingElement)                                          }
      {(%, Matrix, RingElement)                                        }
      {(%, Number, RingElement)                                        }
      {(%, RingElement, GroebnerBasis)                                 }
      {(%, RingElement, Ideal)                                         }
      {(%, RingElement, InexactNumber)                                 }
      {(%, RingElement, Matrix)                                        }
      {(%, RingElement, MonomialIdeal)                                 }
      {(%, RingElement, Number)                                        }
      {(%, RingElement, RingElement)                                   }
      {(**, Matrix, RingElement)                                       }
      {(**, Number, RingElement)                                       }
      {(**, RingElement, Matrix)                                       }
      {(**, RingElement, Number)                                       }
      {(**, RingElement, RingElement)                                  }
      {(*, Constant, RingElement)                                      }
      {(*, Ideal, RingElement)                                         }
      {(*, InexactNumber, RingElement)                                 }
      {(*, Matrix, RingElement)                                        }
      {(*, Module, RingElement)                                        }
      {(*, MutableMatrix, RingElement)                                 }
      {(*, Number, RingElement)                                        }
      {(*, Ring, RingElement)                                          }
      {(*, RingElement, ChainComplexMap)                               }
      {(*, RingElement, Constant)                                      }
      {(*, RingElement, GradedModuleMap)                               }
      {(*, RingElement, Ideal)                                         }
      {(*, RingElement, InexactNumber)                                 }
      {(*, RingElement, Matrix)                                        }
      {(*, RingElement, Module)                                        }
      {(*, RingElement, MonomialIdeal)                                 }
      {(*, RingElement, MutableMatrix)                                 }
      {(*, RingElement, Number)                                        }
      {(*, RingElement, RingElement)                                   }
      {(*, RingElement, Vector)                                        }
      {(++, Matrix, RingElement)                                       }
      {(++, RingElement, Matrix)                                       }
      {(++, RingElement, RingElement)                                  }
      {(++, RingElement, ZZ)                                           }
      {(++, ZZ, RingElement)                                           }
      {(+, ChainComplexMap, RingElement)                               }
      {(+, Constant, RingElement)                                      }
      {(+, GradedModuleMap, RingElement)                               }
      {(+, Ideal, RingElement)                                         }
      {(+, InexactNumber, RingElement)                                 }
      {(+, Matrix, RingElement)                                        }
      {(+, Number, RingElement)                                        }
      {(+, RingElement)                                                }
      {(+, RingElement, ChainComplexMap)                               }
      {(+, RingElement, Constant)                                      }
      {(+, RingElement, GradedModuleMap)                               }
      {(+, RingElement, Ideal)                                         }
      {(+, RingElement, InexactNumber)                                 }
      {(+, RingElement, Matrix)                                        }
      {(+, RingElement, Number)                                        }
      {(+, RingElement, RingElement)                                   }
      {(-*Function*-, Ring, RingElement)                               }
      {(-, ChainComplexMap, RingElement)                               }
      {(-, Constant, RingElement)                                      }
      {(-, GradedModuleMap, RingElement)                               }
      {(-, InexactNumber, RingElement)                                 }
      {(-, Matrix, RingElement)                                        }
      {(-, Number, RingElement)                                        }
      {(-, RingElement)                                                }
      {(-, RingElement, ChainComplexMap)                               }
      {(-, RingElement, Constant)                                      }
      {(-, RingElement, GradedModuleMap)                               }
      {(-, RingElement, InexactNumber)                                 }
      {(-, RingElement, Matrix)                                        }
      {(-, RingElement, Number)                                        }
      {(-, RingElement, RingElement)                                   }
      {(.., RingElement, RingElement)                                  }
      {(.., RingElement, Thing)                                        }
      {(.., Thing, RingElement)                                        }
      {(..<, RingElement, RingElement)                                 }
      {(..<, RingElement, Thing)                                       }
      {(..<, Thing, RingElement)                                       }
      {(/, Constant, RingElement)                                      }
      {(/, InexactNumber, RingElement)                                 }
      {(/, Module, RingElement)                                        }
      {(/, Number, RingElement)                                        }
      {(/, Ring, RingElement)                                          }
      {(/, RingElement, Constant)                                      }
      {(/, RingElement, InexactNumber)                                 }
      {(/, RingElement, Number)                                        }
      {(/, RingElement, RingElement)                                   }
      {(//, InexactNumber, RingElement)                                }
      {(//, List, RingElement)                                         }
      {(//, Matrix, RingElement)                                       }
      {(//, Number, RingElement)                                       }
      {(//, RingElement, GroebnerBasis)                                }
      {(//, RingElement, InexactNumber)                                }
      {(//, RingElement, Matrix)                                       }
      {(//, RingElement, MonomialIdeal)                                }
      {(//, RingElement, Number)                                       }
      {(//, RingElement, RingElement)                                  }
      {(:, Ideal, RingElement)                                         }
      {(:, Module, RingElement)                                        }
      {(:, MonomialIdeal, RingElement)                                 }
      {(==, ChainComplexMap, RingElement)                              }
      {(==, Constant, RingElement)                                     }
      {(==, GradedModuleMap, RingElement)                              }
      {(==, InexactNumber, RingElement)                                }
      {(==, Matrix, RingElement)                                       }
      {(==, Number, RingElement)                                       }
      {(==, RingElement, ChainComplexMap)                              }
      {(==, RingElement, Constant)                                     }
      {(==, RingElement, GradedModuleMap)                              }
      {(==, RingElement, InexactNumber)                                }
      {(==, RingElement, Matrix)                                       }
      {(==, RingElement, Number)                                       }
      {(==, RingElement, RingElement)                                  }
      {(==, RingElement, ZZ)                                           }
      {(==, ZZ, RingElement)                                           }
      {(?, RingElement, ZZ)                                            }
      {(?, ZZ, RingElement)                                            }
      {(\\, Matrix, RingElement)                                       }
      {(\\, RingElement, Matrix)                                       }
      {(^, RingElement, Ring)                                          }
      {(^, RingElement, RingFamily)                                    }
      {(^, RingElement, ZZ)                                            }
      {(_, RingElement, MonoidElement)                                 }
      {(_, RingElement, Ring)                                          }
      {(_, RingElement, RingElement)                                   }
      {(|, Matrix, RingElement)                                        }
      {(|, RingElement, Matrix)                                        }
      {(|, RingElement, RingElement)                                   }
      {(||, Matrix, RingElement)                                       }
      {(||, RingElement, Matrix)                                       }
      {(||, RingElement, RingElement)                                  }
      {(analyticSpread, Ideal, RingElement)                            }
      {(analyticSpread, Module, RingElement)                           }
      {(annihilator, RingElement)                                      }
      {(antipode, RingElement)                                         }
      {(baseName, RingElement)                                         }
      {(binomial, RingElement, ZZ)                                     }
      {(clean, RR, RingElement)                                        }
      {(coefficient, MonoidElement, RingElement)                       }
      {(coefficient, RingElement, RingElement)                         }
      {(coefficients, RingElement)                                     }
      {(cokernel, RingElement)                                         }
      {(columnAdd, MutableMatrix, ZZ, RingElement, ZZ)                 }
      {(columnMult, MutableMatrix, ZZ, RingElement)                    }
      {(content, RingElement)                                          }
      {(contract, Matrix, RingElement)                                 }
      {(contract, Number, RingElement)                                 }
      {(contract, RingElement, Matrix)                                 }
      {(contract, RingElement, Number)                                 }
      {(contract, RingElement, RingElement)                            }
      {(contract, RingElement, Vector)                                 }
      {(contract, Vector, RingElement)                                 }
      {(degree, RingElement)                                           }
      {(degree, RingElement, RingElement)                              }
      {(diff, Matrix, RingElement)                                     }
      {(diff, RingElement, Matrix)                                     }
      {(diff, RingElement, RingElement)                                }
      {(diff, RingElement, Vector)                                     }
      {(diff, Vector, RingElement)                                     }
      {(discriminant, RingElement, RingElement)                        }
      {(divideByVariable, Matrix, RingElement)                         }
      {(divideByVariable, Matrix, RingElement, ZZ)                     }
      {(dual, MonomialIdeal, RingElement)                              }
      {(eliminate, Ideal, RingElement)                                 }
      {(eliminate, RingElement, Ideal)                                 }
      {(endomorphisms, Ideal, RingElement)                             }
      {(exp, RingElement)                                              }
      {(exponents, RingElement)                                        }
      {(face, RingElement)                                             }
      {(factor, RingElement)                                           }
      {(fraction, RingElement, RingElement)                            }
      {(fromDividedPowers, RingElement)                                }
      {(fromDual, RingElement)                                         }
      {(gcd, RingElement, RingElement)                                 }
      {(gcd, RingElement, ZZ)                                          }
      {(gcd, ZZ, RingElement)                                          }
      {(gcdCoefficients, RingElement, RingElement)                     }
      {(genericMatrix, Ring, RingElement, ZZ, ZZ)                      }
      {(genericSkewMatrix, Ring, RingElement, ZZ)                      }
      {(genericSymmetricMatrix, Ring, RingElement, ZZ)                 }
      {(getMinimalPoly, Ideal, RingElement, RingElement)               }
      {(getSeparablePart, RingElement, RingElement, RingElement)       }
      {(greedySat, Ideal, RingElement)                                 }
      {(homogenize, Ideal, RingElement)                                }
      {(homogenize, Matrix, RingElement)                               }
      {(homogenize, Matrix, RingElement, List)                         }
      {(homogenize, Module, RingElement)                               }
      {(homogenize, Module, RingElement, List)                         }
      {(homogenize, RingElement, RingElement)                          }
      {(homogenize, RingElement, RingElement, List)                    }
      {(homogenize, Vector, RingElement)                               }
      {(homogenize, Vector, RingElement, List)                         }
      {(icPIdeal, RingElement, RingElement, ZZ)                        }
      {(ideal, RingElement)                                            }
      {(idealizer, Ideal, RingElement)                                 }
      {(idealPrepare, RingElement)                                     }
      {(image, RingElement)                                            }
      {(index, RingElement)                                            }
      {(indices, RingElement)                                          }
      {(installHilbertFunction, Ideal, RingElement)                    }
      {(installHilbertFunction, Matrix, RingElement)                   }
      {(installHilbertFunction, Module, RingElement)                   }
      {(inverseSystem, RingElement)                                    }
      {(isConstant, RingElement)                                       }
      {(isHomogeneous, RingElement)                                    }
      {(isLinearType, Ideal, RingElement)                              }
      {(isLinearType, Module, RingElement)                             }
      {(isReduction, Ideal, Ideal, RingElement)                        }
      {(isReduction, Module, Module, RingElement)                      }
      {(isUnit, RingElement)                                           }
      {(kernel, RingElement)                                           }
      {(lcm, RingElement, RingElement)                                 }
      {(lcm, RingElement, ZZ)                                          }
      {(lcm, ZZ, RingElement)                                          }
      {(leadCoefficient, RingElement)                                  }
      {(leadMonomial, RingElement)                                     }
      {(leadTerm, RingElement)                                         }
      {(leadTerm, ZZ, RingElement)                                     }
      {(lift, Ideal, RingElement)                                      }
      {(lift, Matrix, RingElement)                                     }
      {(lift, Module, RingElement)                                     }
      {(lift, MutableMatrix, RingElement)                              }
      {(liftable, Number, RingElement)                                 }
      {(liftable, RingElement, Number)                                 }
      {(liftable, RingElement, RingElement)                            }
      {(listForm, RingElement)                                         }
      {(map, Module, Module, RingElement)                              }
      {(matrix, RingElement)                                           }
      {(monomialIdeal, RingElement)                                    }
      {(monomials, RingElement)                                        }
      {(multiplicity, Ideal, RingElement)                              }
      {(net, RingElement)                                              }
      {(norm, InfiniteNumber, RingElement)                             }
      {(norm, RingElement)                                             }
      {(norm, RR, RingElement)                                         }
      {(normalCone, Ideal, RingElement)                                }
      {(part, InfiniteNumber, InfiniteNumber, RingElement)             }
      {(part, InfiniteNumber, InfiniteNumber, VisibleList, RingElement)}
      {(part, InfiniteNumber, ZZ, RingElement)                         }
      {(part, InfiniteNumber, ZZ, VisibleList, RingElement)            }
      {(part, List, RingElement)                                       }
      {(part, Nothing, Nothing, RingElement)                           }
      {(part, Nothing, Nothing, VisibleList, RingElement)              }
      {(part, Nothing, ZZ, RingElement)                                }
      {(part, Nothing, ZZ, VisibleList, RingElement)                   }
      {(part, ZZ, InfiniteNumber, RingElement)                         }
      {(part, ZZ, InfiniteNumber, VisibleList, RingElement)            }
      {(part, ZZ, Nothing, RingElement)                                }
      {(part, ZZ, Nothing, VisibleList, RingElement)                   }
      {(part, ZZ, RingElement)                                         }
      {(part, ZZ, VisibleList, RingElement)                            }
      {(part, ZZ, ZZ, RingElement)                                     }
      {(part, ZZ, ZZ, VisibleList, RingElement)                        }
      {(parts, RingElement)                                            }
      {(precision, RingElement)                                        }
      {(promote, Ideal, RingElement)                                   }
      {(promote, Matrix, RingElement)                                  }
      {(promote, Module, RingElement)                                  }
      {(promote, MonoidElement, RingElement)                           }
      {(promote, MutableMatrix, RingElement)                           }
      {(promote, QQ, RingElement)                                      }
      {(promote, ZZ, RingElement)                                      }
      {(pseudoRemainder, RingElement, RingElement)                     }
      {(quotient, Ideal, RingElement)                                  }
      {(quotient, Module, RingElement)                                 }
      {(quotient, MonomialIdeal, RingElement)                          }
      {(quotientRemainder, InexactNumber, RingElement)                 }
      {(quotientRemainder, Number, RingElement)                        }
      {(quotientRemainder, RingElement, InexactNumber)                 }
      {(quotientRemainder, RingElement, Number)                        }
      {(quotientRemainder, RingElement, RingElement)                   }
      {(radical00, Ideal, RingElement)                                 }
      {(raw, RingElement)                                              }
      {(rawLeadMonomialR, RingElement)                                 }
      {(reesAlgebra, Ideal, RingElement)                               }
      {(reesAlgebra, Module, RingElement)                              }
      {(reesIdeal, Ideal, RingElement)                                 }
      {(reesIdeal, Module, RingElement)                                }
      {(resultant, RingElement, RingElement, RingElement)              }
      {(ring, RingElement)                                             }
      {(ringFromFractions, Matrix, RingElement)                        }
      {(roots, RingElement)                                            }
      {(rowAdd, MutableMatrix, ZZ, RingElement, ZZ)                    }
      {(rowMult, MutableMatrix, ZZ, RingElement)                       }
      {(saturate, Ideal, RingElement)                                  }
      {(saturate, Module, RingElement)                                 }
      {(saturate, MonomialIdeal, RingElement)                          }
      {(saturate, Vector, RingElement)                                 }
      {(saturation, Ideal, RingElement)                                }
      {(size, RingElement)                                             }
      {(someTerms, RingElement, ZZ, ZZ)                                }
      {(SPACE, RingElement, Array)                                     }
      {(SPACE, RingMap, RingElement)                                   }
      {(specialFiber, Ideal, RingElement)                              }
      {(specialFiber, Module, RingElement)                             }
      {(specialFiberIdeal, Ideal, RingElement)                         }
      {(specialFiberIdeal, Module, RingElement)                        }
      {(standardForm, RingElement)                                     }
      {(substitute, RingElement, List)                                 }
      {(substitute, RingElement, Matrix)                               }
      {(substitute, RingElement, Option)                               }
      {(substitute, RingElement, Ring)                                 }
      {(substitute, RingElement, RingFamily)                           }
      {(support, RingElement)                                          }
      {(sylvesterMatrix, RingElement, RingElement, RingElement)        }
      {(terms, Ring, RingElement)                                      }
      {(terms, RingElement)                                            }
      {(toDividedPowers, RingElement)                                  }
      {(toExternalString, RingElement)                                 }
      {(topCoefficients, RingElement)                                  }
      {(toString, RingElement)                                         }
      {(value, RingElement)                                            }
      {(vasconcelos, Ideal, RingElement)                               }
      {(weightRange, List, RingElement)                                }
      {(weightRange, RingElement)                                      }

o31 : VerticalList

i32 : ancestors class o20

o32 = {S, RingElement, BasicList, Thing}

o32 : List

i33 : methods \ ancestors class o20

o33 = {{(?, S, S)                                                                                              }, {(%, InexactNumber, RingElement)                                 }, {(#, BasicList)                              },
       {(_, S, monoid[a , Degrees => {1}, Heft => {1}, MonomialOrder => {MonomialSize => 32}, DegreeRank => 1])}  {(%, List, RingElement)                                          }  {(#, BasicList, ZZ)                          } 
       {               3                                                {GRevLex => {1}    }                   }  {(%, Matrix, RingElement)                                        }  {(#?, BasicList, ZZ)                         } 
       {                                                                {Position => Up    }                   }  {(%, Number, RingElement)                                        }  {(-*Function*-, BasicList)                   } 
       {(expression, S)                                                                                        }  {(%, RingElement, GroebnerBasis)                                 }  {(all, BasicList, BasicList, Function)       } 
       {(factor, S)                                                                                            }  {(%, RingElement, Ideal)                                         }  {(all, BasicList, Function)                  } 
       {(isPrime, S)                                                                                           }  {(%, RingElement, InexactNumber)                                 }  {(any, BasicList, BasicList, Function)       } 
       {(lift, List, S, QQ)                                                                                    }  {(%, RingElement, Matrix)                                        }  {(any, BasicList, Function)                  } 
       {(lift, List, S, S)                                                                                     }  {(%, RingElement, MonomialIdeal)                                 }  {(append, BasicList, Thing)                  } 
       {(lift, List, S, ZZ)                                                                                    }  {(%, RingElement, Number)                                        }  {(apply, BasicList, BasicList, Function)     } 
       {(lift, Matrix, S, QQ)                                                                                  }  {(%, RingElement, RingElement)                                   }  {(apply, BasicList, Function)                } 
       {(lift, Matrix, S, S)                                                                                   }  {(**, Matrix, RingElement)                                       }  {(concatenate, BasicList)                    } 
       {(lift, Matrix, S, ZZ)                                                                                  }  {(**, Number, RingElement)                                       }  {(deepSplice, BasicList)                     } 
       {(lift, Module, S, QQ)                                                                                  }  {(**, RingElement, Matrix)                                       }  {(drop, BasicList, List)                     } 
       {(lift, Module, S, S)                                                                                   }  {(**, RingElement, Number)                                       }  {(drop, BasicList, ZZ)                       } 
       {(lift, Module, S, ZZ)                                                                                  }  {(**, RingElement, RingElement)                                  }  {(horizontalJoin, BasicList)                 } 
       {(lift, MutableMatrix, S, QQ)                                                                           }  {(*, Constant, RingElement)                                      }  {(maxPosition, BasicList)                    } 
       {(lift, MutableMatrix, S, S)                                                                            }  {(*, Ideal, RingElement)                                         }  {(mergePairs, BasicList, BasicList, Function)} 
       {(lift, MutableMatrix, S, ZZ)                                                                           }  {(*, InexactNumber, RingElement)                                 }  {(mingle, BasicList)                         } 
       {(lift, S, QQ)                                                                                          }  {(*, Matrix, RingElement)                                        }  {(minPosition, BasicList)                    } 
       {(lift, S, S)                                                                                           }  {(*, Module, RingElement)                                        }  {(net, BasicList)                            } 
       {(lift, S, ZZ)                                                                                          }  {(*, MutableMatrix, RingElement)                                 }  {(pack, BasicList, ZZ)                       } 
       {(promote, List, QQ, S)                                                                                 }  {(*, Number, RingElement)                                        }  {(pack, ZZ, BasicList)                       } 
       {(promote, List, S, S)                                                                                  }  {(*, Ring, RingElement)                                          }  {(pairs, BasicList)                          } 
       {(promote, List, ZZ, S)                                                                                 }  {(*, RingElement, ChainComplexMap)                               }  {(peek', ZZ, BasicList)                      } 
       {(promote, Matrix, QQ, S)                                                                               }  {(*, RingElement, Constant)                                      }  {(prepend, Thing, BasicList)                 } 
       {(promote, Matrix, S, S)                                                                                }  {(*, RingElement, GradedModuleMap)                               }  {(reverse, BasicList)                        } 
       {(promote, Matrix, ZZ, S)                                                                               }  {(*, RingElement, Ideal)                                         }  {(scan, BasicList, Function)                 } 
       {(promote, Module, QQ, S)                                                                               }  {(*, RingElement, InexactNumber)                                 }  {(select, BasicList, Function)               } 
       {(promote, Module, S, S)                                                                                }  {(*, RingElement, Matrix)                                        }  {(select, ZZ, BasicList, Function)           } 
       {(promote, Module, ZZ, S)                                                                               }  {(*, RingElement, Module)                                        }  {(splice, BasicList)                         } 
       {(promote, MutableMatrix, QQ, S)                                                                        }  {(*, RingElement, MonomialIdeal)                                 }  {(stack, BasicList)                          } 
       {(promote, MutableMatrix, S, S)                                                                         }  {(*, RingElement, MutableMatrix)                                 }  {(take, BasicList, List)                     } 
       {(promote, MutableMatrix, ZZ, S)                                                                        }  {(*, RingElement, Number)                                        }  {(take, BasicList, ZZ)                       } 
       {(promote, QQ, S)                                                                                       }  {(*, RingElement, RingElement)                                   }  {(toExternalString, BasicList)               } 
       {(promote, S, S)                                                                                        }  {(*, RingElement, Vector)                                        }  {(toList, BasicList)                         } 
       {(promote, ZZ, S)                                                                                       }  {(++, Matrix, RingElement)                                       }  {(toSequence, BasicList)                     } 
                                                                                                                  {(++, RingElement, Matrix)                                       }  {(toString, BasicList)                       } 
                                                                                                                  {(++, RingElement, RingElement)                                  }  {(validate, Type, Set, BasicList)            } 
                                                                                                                  {(++, RingElement, ZZ)                                           }                                                 
                                                                                                                  {(++, ZZ, RingElement)                                           }                                                 
                                                                                                                  {(+, ChainComplexMap, RingElement)                               }                                                 
                                                                                                                  {(+, Constant, RingElement)                                      }                                                 
                                                                                                                  {(+, GradedModuleMap, RingElement)                               }                                                 
                                                                                                                  {(+, Ideal, RingElement)                                         }                                                 
                                                                                                                  {(+, InexactNumber, RingElement)                                 }                                                 
                                                                                                                  {(+, Matrix, RingElement)                                        }                                                 
                                                                                                                  {(+, Number, RingElement)                                        }                                                 
                                                                                                                  {(+, RingElement)                                                }                                                 
                                                                                                                  {(+, RingElement, ChainComplexMap)                               }                                                 
                                                                                                                  {(+, RingElement, Constant)                                      }                                                 
                                                                                                                  {(+, RingElement, GradedModuleMap)                               }                                                 
                                                                                                                  {(+, RingElement, Ideal)                                         }                                                 
                                                                                                                  {(+, RingElement, InexactNumber)                                 }                                                 
                                                                                                                  {(+, RingElement, Matrix)                                        }                                                 
                                                                                                                  {(+, RingElement, Number)                                        }                                                 
                                                                                                                  {(+, RingElement, RingElement)                                   }                                                 
                                                                                                                  {(-*Function*-, Ring, RingElement)                               }                                                 
                                                                                                                  {(-, ChainComplexMap, RingElement)                               }                                                 
                                                                                                                  {(-, Constant, RingElement)                                      }                                                 
                                                                                                                  {(-, GradedModuleMap, RingElement)                               }                                                 
                                                                                                                  {(-, InexactNumber, RingElement)                                 }                                                 
                                                                                                                  {(-, Matrix, RingElement)                                        }                                                 
                                                                                                                  {(-, Number, RingElement)                                        }                                                 
                                                                                                                  {(-, RingElement)                                                }                                                 
                                                                                                                  {(-, RingElement, ChainComplexMap)                               }                                                 
                                                                                                                  {(-, RingElement, Constant)                                      }                                                 
                                                                                                                  {(-, RingElement, GradedModuleMap)                               }                                                 
                                                                                                                  {(-, RingElement, InexactNumber)                                 }                                                 
                                                                                                                  {(-, RingElement, Matrix)                                        }                                                 
                                                                                                                  {(-, RingElement, Number)                                        }                                                 
                                                                                                                  {(-, RingElement, RingElement)                                   }                                                 
                                                                                                                  {(.., RingElement, RingElement)                                  }                                                 
                                                                                                                  {(.., RingElement, Thing)                                        }                                                 
                                                                                                                  {(.., Thing, RingElement)                                        }                                                 
                                                                                                                  {(..<, RingElement, RingElement)                                 }                                                 
                                                                                                                  {(..<, RingElement, Thing)                                       }                                                 
                                                                                                                  {(..<, Thing, RingElement)                                       }                                                 
                                                                                                                  {(/, Constant, RingElement)                                      }                                                 
                                                                                                                  {(/, InexactNumber, RingElement)                                 }                                                 
                                                                                                                  {(/, Module, RingElement)                                        }                                                 
                                                                                                                  {(/, Number, RingElement)                                        }                                                 
                                                                                                                  {(/, Ring, RingElement)                                          }                                                 
                                                                                                                  {(/, RingElement, Constant)                                      }                                                 
                                                                                                                  {(/, RingElement, InexactNumber)                                 }                                                 
                                                                                                                  {(/, RingElement, Number)                                        }                                                 
                                                                                                                  {(/, RingElement, RingElement)                                   }                                                 
                                                                                                                  {(//, InexactNumber, RingElement)                                }                                                 
                                                                                                                  {(//, List, RingElement)                                         }                                                 
                                                                                                                  {(//, Matrix, RingElement)                                       }                                                 
                                                                                                                  {(//, Number, RingElement)                                       }                                                 
                                                                                                                  {(//, RingElement, GroebnerBasis)                                }                                                 
                                                                                                                  {(//, RingElement, InexactNumber)                                }                                                 
                                                                                                                  {(//, RingElement, Matrix)                                       }                                                 
                                                                                                                  {(//, RingElement, MonomialIdeal)                                }                                                 
                                                                                                                  {(//, RingElement, Number)                                       }                                                 
                                                                                                                  {(//, RingElement, RingElement)                                  }                                                 
                                                                                                                  {(:, Ideal, RingElement)                                         }                                                 
                                                                                                                  {(:, Module, RingElement)                                        }                                                 
                                                                                                                  {(:, MonomialIdeal, RingElement)                                 }                                                 
                                                                                                                  {(==, ChainComplexMap, RingElement)                              }                                                 
                                                                                                                  {(==, Constant, RingElement)                                     }                                                 
                                                                                                                  {(==, GradedModuleMap, RingElement)                              }                                                 
                                                                                                                  {(==, InexactNumber, RingElement)                                }                                                 
                                                                                                                  {(==, Matrix, RingElement)                                       }                                                 
                                                                                                                  {(==, Number, RingElement)                                       }                                                 
                                                                                                                  {(==, RingElement, ChainComplexMap)                              }                                                 
                                                                                                                  {(==, RingElement, Constant)                                     }                                                 
                                                                                                                  {(==, RingElement, GradedModuleMap)                              }                                                 
                                                                                                                  {(==, RingElement, InexactNumber)                                }                                                 
                                                                                                                  {(==, RingElement, Matrix)                                       }                                                 
                                                                                                                  {(==, RingElement, Number)                                       }                                                 
                                                                                                                  {(==, RingElement, RingElement)                                  }                                                 
                                                                                                                  {(==, RingElement, ZZ)                                           }                                                 
                                                                                                                  {(==, ZZ, RingElement)                                           }                                                 
                                                                                                                  {(?, RingElement, ZZ)                                            }                                                 
                                                                                                                  {(?, ZZ, RingElement)                                            }                                                 
                                                                                                                  {(\\, Matrix, RingElement)                                       }                                                 
                                                                                                                  {(\\, RingElement, Matrix)                                       }                                                 
                                                                                                                  {(^, RingElement, Ring)                                          }                                                 
                                                                                                                  {(^, RingElement, RingFamily)                                    }                                                 
                                                                                                                  {(^, RingElement, ZZ)                                            }                                                 
                                                                                                                  {(_, RingElement, MonoidElement)                                 }                                                 
                                                                                                                  {(_, RingElement, Ring)                                          }                                                 
                                                                                                                  {(_, RingElement, RingElement)                                   }                                                 
                                                                                                                  {(|, Matrix, RingElement)                                        }                                                 
                                                                                                                  {(|, RingElement, Matrix)                                        }                                                 
                                                                                                                  {(|, RingElement, RingElement)                                   }                                                 
                                                                                                                  {(||, Matrix, RingElement)                                       }                                                 
                                                                                                                  {(||, RingElement, Matrix)                                       }                                                 
                                                                                                                  {(||, RingElement, RingElement)                                  }                                                 
                                                                                                                  {(analyticSpread, Ideal, RingElement)                            }                                                 
                                                                                                                  {(analyticSpread, Module, RingElement)                           }                                                 
                                                                                                                  {(annihilator, RingElement)                                      }                                                 
                                                                                                                  {(antipode, RingElement)                                         }                                                 
                                                                                                                  {(baseName, RingElement)                                         }                                                 
                                                                                                                  {(binomial, RingElement, ZZ)                                     }                                                 
                                                                                                                  {(clean, RR, RingElement)                                        }                                                 
                                                                                                                  {(coefficient, MonoidElement, RingElement)                       }                                                 
                                                                                                                  {(coefficient, RingElement, RingElement)                         }                                                 
                                                                                                                  {(coefficients, RingElement)                                     }                                                 
                                                                                                                  {(cokernel, RingElement)                                         }                                                 
                                                                                                                  {(columnAdd, MutableMatrix, ZZ, RingElement, ZZ)                 }                                                 
                                                                                                                  {(columnMult, MutableMatrix, ZZ, RingElement)                    }                                                 
                                                                                                                  {(content, RingElement)                                          }                                                 
                                                                                                                  {(contract, Matrix, RingElement)                                 }                                                 
                                                                                                                  {(contract, Number, RingElement)                                 }                                                 
                                                                                                                  {(contract, RingElement, Matrix)                                 }                                                 
                                                                                                                  {(contract, RingElement, Number)                                 }                                                 
                                                                                                                  {(contract, RingElement, RingElement)                            }                                                 
                                                                                                                  {(contract, RingElement, Vector)                                 }                                                 
                                                                                                                  {(contract, Vector, RingElement)                                 }                                                 
                                                                                                                  {(degree, RingElement)                                           }                                                 
                                                                                                                  {(degree, RingElement, RingElement)                              }                                                 
                                                                                                                  {(diff, Matrix, RingElement)                                     }                                                 
                                                                                                                  {(diff, RingElement, Matrix)                                     }                                                 
                                                                                                                  {(diff, RingElement, RingElement)                                }                                                 
                                                                                                                  {(diff, RingElement, Vector)                                     }                                                 
                                                                                                                  {(diff, Vector, RingElement)                                     }                                                 
                                                                                                                  {(discriminant, RingElement, RingElement)                        }                                                 
                                                                                                                  {(divideByVariable, Matrix, RingElement)                         }                                                 
                                                                                                                  {(divideByVariable, Matrix, RingElement, ZZ)                     }                                                 
                                                                                                                  {(dual, MonomialIdeal, RingElement)                              }                                                 
                                                                                                                  {(eliminate, Ideal, RingElement)                                 }                                                 
                                                                                                                  {(eliminate, RingElement, Ideal)                                 }                                                 
                                                                                                                  {(endomorphisms, Ideal, RingElement)                             }                                                 
                                                                                                                  {(exp, RingElement)                                              }                                                 
                                                                                                                  {(exponents, RingElement)                                        }                                                 
                                                                                                                  {(face, RingElement)                                             }                                                 
                                                                                                                  {(factor, RingElement)                                           }                                                 
                                                                                                                  {(fraction, RingElement, RingElement)                            }                                                 
                                                                                                                  {(fromDividedPowers, RingElement)                                }                                                 
                                                                                                                  {(fromDual, RingElement)                                         }                                                 
                                                                                                                  {(gcd, RingElement, RingElement)                                 }                                                 
                                                                                                                  {(gcd, RingElement, ZZ)                                          }                                                 
                                                                                                                  {(gcd, ZZ, RingElement)                                          }                                                 
                                                                                                                  {(gcdCoefficients, RingElement, RingElement)                     }                                                 
                                                                                                                  {(genericMatrix, Ring, RingElement, ZZ, ZZ)                      }                                                 
                                                                                                                  {(genericSkewMatrix, Ring, RingElement, ZZ)                      }                                                 
                                                                                                                  {(genericSymmetricMatrix, Ring, RingElement, ZZ)                 }                                                 
                                                                                                                  {(getMinimalPoly, Ideal, RingElement, RingElement)               }                                                 
                                                                                                                  {(getSeparablePart, RingElement, RingElement, RingElement)       }                                                 
                                                                                                                  {(greedySat, Ideal, RingElement)                                 }                                                 
                                                                                                                  {(homogenize, Ideal, RingElement)                                }                                                 
                                                                                                                  {(homogenize, Matrix, RingElement)                               }                                                 
                                                                                                                  {(homogenize, Matrix, RingElement, List)                         }                                                 
                                                                                                                  {(homogenize, Module, RingElement)                               }                                                 
                                                                                                                  {(homogenize, Module, RingElement, List)                         }                                                 
                                                                                                                  {(homogenize, RingElement, RingElement)                          }                                                 
                                                                                                                  {(homogenize, RingElement, RingElement, List)                    }                                                 
                                                                                                                  {(homogenize, Vector, RingElement)                               }                                                 
                                                                                                                  {(homogenize, Vector, RingElement, List)                         }                                                 
                                                                                                                  {(icPIdeal, RingElement, RingElement, ZZ)                        }                                                 
                                                                                                                  {(ideal, RingElement)                                            }                                                 
                                                                                                                  {(idealizer, Ideal, RingElement)                                 }                                                 
                                                                                                                  {(idealPrepare, RingElement)                                     }                                                 
                                                                                                                  {(image, RingElement)                                            }                                                 
                                                                                                                  {(index, RingElement)                                            }                                                 
                                                                                                                  {(indices, RingElement)                                          }                                                 
                                                                                                                  {(installHilbertFunction, Ideal, RingElement)                    }                                                 
                                                                                                                  {(installHilbertFunction, Matrix, RingElement)                   }                                                 
                                                                                                                  {(installHilbertFunction, Module, RingElement)                   }                                                 
                                                                                                                  {(inverseSystem, RingElement)                                    }                                                 
                                                                                                                  {(isConstant, RingElement)                                       }                                                 
                                                                                                                  {(isHomogeneous, RingElement)                                    }                                                 
                                                                                                                  {(isLinearType, Ideal, RingElement)                              }                                                 
                                                                                                                  {(isLinearType, Module, RingElement)                             }                                                 
                                                                                                                  {(isReduction, Ideal, Ideal, RingElement)                        }                                                 
                                                                                                                  {(isReduction, Module, Module, RingElement)                      }                                                 
                                                                                                                  {(isUnit, RingElement)                                           }                                                 
                                                                                                                  {(kernel, RingElement)                                           }                                                 
                                                                                                                  {(lcm, RingElement, RingElement)                                 }                                                 
                                                                                                                  {(lcm, RingElement, ZZ)                                          }                                                 
                                                                                                                  {(lcm, ZZ, RingElement)                                          }                                                 
                                                                                                                  {(leadCoefficient, RingElement)                                  }                                                 
                                                                                                                  {(leadMonomial, RingElement)                                     }                                                 
                                                                                                                  {(leadTerm, RingElement)                                         }                                                 
                                                                                                                  {(leadTerm, ZZ, RingElement)                                     }                                                 
                                                                                                                  {(lift, Ideal, RingElement)                                      }                                                 
                                                                                                                  {(lift, Matrix, RingElement)                                     }                                                 
                                                                                                                  {(lift, Module, RingElement)                                     }                                                 
                                                                                                                  {(lift, MutableMatrix, RingElement)                              }                                                 
                                                                                                                  {(liftable, Number, RingElement)                                 }                                                 
                                                                                                                  {(liftable, RingElement, Number)                                 }                                                 
                                                                                                                  {(liftable, RingElement, RingElement)                            }                                                 
                                                                                                                  {(listForm, RingElement)                                         }                                                 
                                                                                                                  {(map, Module, Module, RingElement)                              }                                                 
                                                                                                                  {(matrix, RingElement)                                           }                                                 
                                                                                                                  {(monomialIdeal, RingElement)                                    }                                                 
                                                                                                                  {(monomials, RingElement)                                        }                                                 
                                                                                                                  {(multiplicity, Ideal, RingElement)                              }                                                 
                                                                                                                  {(net, RingElement)                                              }                                                 
                                                                                                                  {(norm, InfiniteNumber, RingElement)                             }                                                 
                                                                                                                  {(norm, RingElement)                                             }                                                 
                                                                                                                  {(norm, RR, RingElement)                                         }                                                 
                                                                                                                  {(normalCone, Ideal, RingElement)                                }                                                 
                                                                                                                  {(part, InfiniteNumber, InfiniteNumber, RingElement)             }                                                 
                                                                                                                  {(part, InfiniteNumber, InfiniteNumber, VisibleList, RingElement)}                                                 
                                                                                                                  {(part, InfiniteNumber, ZZ, RingElement)                         }                                                 
                                                                                                                  {(part, InfiniteNumber, ZZ, VisibleList, RingElement)            }                                                 
                                                                                                                  {(part, List, RingElement)                                       }                                                 
                                                                                                                  {(part, Nothing, Nothing, RingElement)                           }                                                 
                                                                                                                  {(part, Nothing, Nothing, VisibleList, RingElement)              }                                                 
                                                                                                                  {(part, Nothing, ZZ, RingElement)                                }                                                 
                                                                                                                  {(part, Nothing, ZZ, VisibleList, RingElement)                   }                                                 
                                                                                                                  {(part, ZZ, InfiniteNumber, RingElement)                         }                                                 
                                                                                                                  {(part, ZZ, InfiniteNumber, VisibleList, RingElement)            }                                                 
                                                                                                                  {(part, ZZ, Nothing, RingElement)                                }                                                 
                                                                                                                  {(part, ZZ, Nothing, VisibleList, RingElement)                   }                                                 
                                                                                                                  {(part, ZZ, RingElement)                                         }                                                 
                                                                                                                  {(part, ZZ, VisibleList, RingElement)                            }                                                 
                                                                                                                  {(part, ZZ, ZZ, RingElement)                                     }                                                 
                                                                                                                  {(part, ZZ, ZZ, VisibleList, RingElement)                        }                                                 
                                                                                                                  {(parts, RingElement)                                            }                                                 
                                                                                                                  {(precision, RingElement)                                        }                                                 
                                                                                                                  {(promote, Ideal, RingElement)                                   }                                                 
                                                                                                                  {(promote, Matrix, RingElement)                                  }                                                 
                                                                                                                  {(promote, Module, RingElement)                                  }                                                 
                                                                                                                  {(promote, MonoidElement, RingElement)                           }                                                 
                                                                                                                  {(promote, MutableMatrix, RingElement)                           }                                                 
                                                                                                                  {(promote, QQ, RingElement)                                      }                                                 
                                                                                                                  {(promote, ZZ, RingElement)                                      }                                                 
                                                                                                                  {(pseudoRemainder, RingElement, RingElement)                     }                                                 
                                                                                                                  {(quotient, Ideal, RingElement)                                  }                                                 
                                                                                                                  {(quotient, Module, RingElement)                                 }                                                 
                                                                                                                  {(quotient, MonomialIdeal, RingElement)                          }                                                 
                                                                                                                  {(quotientRemainder, InexactNumber, RingElement)                 }                                                 
                                                                                                                  {(quotientRemainder, Number, RingElement)                        }                                                 
                                                                                                                  {(quotientRemainder, RingElement, InexactNumber)                 }                                                 
                                                                                                                  {(quotientRemainder, RingElement, Number)                        }                                                 
                                                                                                                  {(quotientRemainder, RingElement, RingElement)                   }                                                 
                                                                                                                  {(radical00, Ideal, RingElement)                                 }                                                 
                                                                                                                  {(raw, RingElement)                                              }                                                 
                                                                                                                  {(rawLeadMonomialR, RingElement)                                 }                                                 
                                                                                                                  {(reesAlgebra, Ideal, RingElement)                               }                                                 
                                                                                                                  {(reesAlgebra, Module, RingElement)                              }                                                 
                                                                                                                  {(reesIdeal, Ideal, RingElement)                                 }                                                 
                                                                                                                  {(reesIdeal, Module, RingElement)                                }                                                 
                                                                                                                  {(resultant, RingElement, RingElement, RingElement)              }                                                 
                                                                                                                  {(ring, RingElement)                                             }
                                                                                                                  {(ringFromFractions, Matrix, RingElement)                        }
                                                                                                                  {(roots, RingElement)                                            }
                                                                                                                  {(rowAdd, MutableMatrix, ZZ, RingElement, ZZ)                    }
                                                                                                                  {(rowMult, MutableMatrix, ZZ, RingElement)                       }
                                                                                                                  {(saturate, Ideal, RingElement)                                  }
                                                                                                                  {(saturate, Module, RingElement)                                 }
                                                                                                                  {(saturate, MonomialIdeal, RingElement)                          }
                                                                                                                  {(saturate, Vector, RingElement)                                 }
                                                                                                                  {(saturation, Ideal, RingElement)                                }
                                                                                                                  {(size, RingElement)                                             }
                                                                                                                  {(someTerms, RingElement, ZZ, ZZ)                                }
                                                                                                                  {(SPACE, RingElement, Array)                                     }
                                                                                                                  {(SPACE, RingMap, RingElement)                                   }
                                                                                                                  {(specialFiber, Ideal, RingElement)                              }
                                                                                                                  {(specialFiber, Module, RingElement)                             }
                                                                                                                  {(specialFiberIdeal, Ideal, RingElement)                         }
                                                                                                                  {(specialFiberIdeal, Module, RingElement)                        }
                                                                                                                  {(standardForm, RingElement)                                     }
                                                                                                                  {(substitute, RingElement, List)                                 }
                                                                                                                  {(substitute, RingElement, Matrix)                               }
                                                                                                                  {(substitute, RingElement, Option)                               }
                                                                                                                  {(substitute, RingElement, Ring)                                 }
                                                                                                                  {(substitute, RingElement, RingFamily)                           }
                                                                                                                  {(support, RingElement)                                          }
                                                                                                                  {(sylvesterMatrix, RingElement, RingElement, RingElement)        }
                                                                                                                  {(terms, Ring, RingElement)                                      }
                                                                                                                  {(terms, RingElement)                                            }
                                                                                                                  {(toDividedPowers, RingElement)                                  }
                                                                                                                  {(toExternalString, RingElement)                                 }
                                                                                                                  {(topCoefficients, RingElement)                                  }
                                                                                                                  {(toString, RingElement)                                         }
                                                                                                                  {(value, RingElement)                                            }
                                                                                                                  {(vasconcelos, Ideal, RingElement)                               }
                                                                                                                  {(weightRange, List, RingElement)                                }
                                                                                                                  {(weightRange, RingElement)                                      }
      --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
      {(!, Thing)                                     }}
      {(#, HashTable, Thing)                          }
      {(#?, HashTable, Thing)                         }
      {(#?, Set, Thing)                               }
      {(%, Thing, Thing)                              }
      {(&, Thing, Thing)                              }
      {((%, =), Thing, Thing)                         }
      {((&, =), Thing, Thing)                         }
      {((*), Thing)                                   }
      {((**, =), Thing, Thing)                        }
      {((*, =), Thing, Thing)                         }
      {((++, =), Thing, Thing)                        }
      {((+, =), Thing, Thing)                         }
      {((-, =), Thing, Thing)                         }
      {((.., =), Thing, Thing)                        }
      {((..<, =), Thing, Thing)                       }
      {((/, =), Thing, Thing)                         }
      {((//, =), Thing, Thing)                        }
      {((:, =), Thing, Thing)                         }
      {((<<, =), Thing, Thing)                        }
      {((<==, =), Thing, Thing)                       }
      {((<===, =), Thing, Thing)                      }
      {((<==>, =), Thing, Thing)                      }
      {((==, =), Thing, Thing)                        }
      {((===>, =), Thing, Thing)                      }
      {((==>, =), Thing, Thing)                       }
      {((>>, =), Thing, Thing)                        }
      {((?, =), Thing, Thing)                         }
      {((@, =), Thing, Thing)                         }
      {((@@, =), Thing, Thing)                        }
      {((\, =), Thing, Thing)                         }
      {((\\, =), Thing, Thing)                        }
      {((^**, =), Thing, Thing)                       }
      {((^, =), Thing, Thing)                         }
      {((^^, =), Thing, Thing)                        }
      {((_, =), IndexedVariableTable, Thing)          }
      {((_, =), Symbol, Thing)                        }
      {((_, =), Thing, Thing)                         }
      {((|, =), Thing, Thing)                         }
      {((|-, =), Thing, Thing)                        }
      {((||, =), Thing, Thing)                        }
      {((and, =), Thing, Thing)                       }
      {((or, =), Thing, Thing)                        }
      {((SPACE, =), Function, Thing)                  }
      {((SPACE, =), Thing, Thing)                     }
      {(**, Expression, Thing)                        }
      {(**, Thing, Expression)                        }
      {(**, Thing, InexactFieldFamily)                }
      {(**, Thing, Thing)                             }
      {(*, Expression, Thing)                         }
      {(*, Thing)                                     }
      {(*, Thing, Expression)                         }
      {(*, Thing, List)                               }
      {(*, Thing, Thing)                              }
      {(++, Thing, Thing)                             }
      {(+, Expression, Thing)                         }
      {(+, Thing)                                     }
      {(+, Thing, Expression)                         }
      {(+, Thing, Thing)                              }
      {(-*Function*-, Ring, Thing)                    }
      {(-*Function*-, Symbol, Thing)                  }
      {(-*Function*-, Thing)                          }
      {(-*Function*-, Thing)                          }
      {(-*Function*-, Thing)                          }
      {(-*Function*-, Thing)                          }
      {(-*Function*-, Thing)                          }
      {(-*Function*-, Thing)                          }
      {(-*Function*-, Thing)                          }
      {(-*Function*-, Thing)                          }
      {(-*Function*-, Thing)                          }
      {(-*Function*-, Thing)                          }
      {(-*Function*-, Thing)                          }
      {(-*Function*-, Thing)                          }
      {(-*Function*-, Thing)                          }
      {(-*Function*-, Thing)                          }
      {(-*Function*-, Thing)                          }
      {(-*Function*-, Thing, Function)                }
      {(-*Function*-, Thing, Function)                }
      {(-*Function*-, Thing, Function)                }
      {(-*Function*-, Thing, Sequence)                }
      {(-*Function*-, Thing, Thing)                   }
      {(-*Function*-, Thing, Thing, Sequence)         }
      {(-*Function*-, Thing, Thing, Thing)            }
      {(-, Expression, Thing)                         }
      {(-, Thing)                                     }
      {(-, Thing, Expression)                         }
      {(-, Thing, Thing)                              }
      {(.., Expression, Thing)                        }
      {(.., IndexedVariableTable, Thing)              }
      {(.., MonoidElement, Thing)                     }
      {(.., RingElement, Thing)                       }
      {(.., Subscript, Thing)                         }
      {(.., Thing, Expression)                        }
      {(.., Thing, IndexedVariableTable)              }
      {(.., Thing, MonoidElement)                     }
      {(.., Thing, RingElement)                       }
      {(.., Thing, Subscript)                         }
      {(.., Thing, Thing)                             }
      {(..<, Expression, Thing)                       }
      {(..<, IndexedVariableTable, Thing)             }
      {(..<, MonoidElement, Thing)                    }
      {(..<, RingElement, Thing)                      }
      {(..<, Subscript, Thing)                        }
      {(..<, Thing, Expression)                       }
      {(..<, Thing, IndexedVariableTable)             }
      {(..<, Thing, MonoidElement)                    }
      {(..<, Thing, RingElement)                      }
      {(..<, Thing, Subscript)                        }
      {(..<, Thing, Thing)                            }
      {(/, Expression, Thing)                         }
      {(/, List, Thing)                               }
      {(/, Thing, Expression)                         }
      {(/, Thing, Thing)                              }
      {(//, Thing, Command)                           }
      {(//, Thing, Function)                          }
      {(//, Thing, SelfInitializingType)              }
      {(//, Thing, Thing)                             }
      {(:, Expression, Thing)                         }
      {(:, Thing, Expression)                         }
      {(:, Thing, Thing)                              }
      {(:, ZZ, Thing)                                 }
      {(<, Thing)                                     }
      {(<, Thing, Thing)                              }
      {(<<, File, Thing)                              }
      {(<<, List, Thing)                              }
      {(<<, Nothing, Thing)                           }
      {(<<, String, Thing)                            }
      {(<<, Thing)                                    }
      {(<<, Thing, Thing)                             }
      {(<=, Thing)                                    }
      {(<=, Thing, Thing)                             }
      {(<==, Thing)                                   }
      {(<==, Thing, Thing)                            }
      {(<===, Thing)                                  }
      {(<===, Thing, Thing)                           }
      {(<==>, Thing, Thing)                           }
      {(=!=, Thing, Thing)                            }
      {(==, Expression, Thing)                        }
      {(==, Thing, Expression)                        }
      {(==, Thing, Thing)                             }
      {(===, Thing, Thing)                            }
      {(===>, Thing, Thing)                           }
      {(==>, Thing, Thing)                            }
      {(=>, Thing, Thing)                             }
      {(>, Thing)                                     }
      {(>, Thing, Thing)                              }
      {(>=, Thing)                                    }
      {(>=, Thing, Thing)                             }
      {(>>, Thing, Thing)                             }
      {(?, InfiniteNumber, Thing)                     }
      {(?, Thing)                                     }
      {(?, Thing, InfiniteNumber)                     }
      {(?, Thing, Thing)                              }
      {(@, Thing, Thing)                              }
      {(@@, Thing, Thing)                             }
      {(\, Thing, Thing)                              }
      {(\\, Command, Thing)                           }
      {(\\, Function, Thing)                          }
      {(\\, SelfInitializingType, Thing)              }
      {(\\, Thing, Thing)                             }
      {(^**, Thing, Thing)                            }
      {(^*, Thing)                                    }
      {(^, Expression, Thing)                         }
      {(^, ScriptedFunctor, Thing)                    }
      {(^, Thing, Expression)                         }
      {(^, Thing, Thing)                              }
      {(^^, Thing, Thing)                             }
      {(_*, Thing)                                    }
      {(_, Expression, Thing)                         }
      {(_, Function, Thing)                           }
      {(_, IndexedVariableTable, Thing)               }
      {(_, ScriptedFunctor, Thing)                    }
      {(_, Symbol, Thing)                             }
      {(_, Thing, Expression)                         }
      {(_, Thing, Thing)                              }
      {(_, VirtualTally, Thing)                       }
      {(|, Thing, Thing)                              }
      {(|-, Thing)                                    }
      {(|-, Thing, Thing)                             }
      {(||, Thing, Thing)                             }
      {(~, Thing)                                     }
      {(accumulate, Function, Thing, VisibleList)     }
      {(accumulate, VisibleList, Thing, Function)     }
      {(addHook, HashTable, Thing, Function)          }
      {(addHook, MutableHashTable, Thing, Function)   }
      {(and, Thing, Thing)                            }
      {(append, BasicList, Thing)                     }
      {(baseName, Thing)                              }
      {(between, Thing, VisibleList)                  }
      {(briefDocumentation, Thing)                    }
      {(coerce, Thing, Nothing)                       }
      {(coerce, Thing, Thing)                         }
      {(createTask, Function, Thing)                  }
      {(describe, Thing)                              }
      {(dictionary, Thing)                            }
      {(examples, Thing)                              }
      {(expression, Thing)                            }
      {(fetchRawDocumentationNoLoad, Nothing, Thing)  }
      {(fold, Function, Thing, VisibleList)           }
      {(fold, VisibleList, Thing, Function)           }
      {(formatDocumentTag, Thing)                     }
      {(headline, Thing)                              }
      {(help, Thing)                                  }
      {(hold, Thing)                                  }
      {(html, Thing)                                  }
      {(htmlFilename, Thing)                          }
      {(idealPrepare, Thing)                          }
      {(insert, ZZ, Thing, VisibleList)               }
      {(instance, Thing, Type)                        }
      {(isDocumentableMethod, Thing)                  }
      {(isDocumentableThing, Thing)                   }
      {(isFreeModule, Thing)                          }
      {(isIdeal, Thing)                               }
      {(isModule, Thing)                              }
      {(isMonomialIdeal, Thing)                       }
      {(isNumber, Thing)                              }
      {(isPolynomialRing, Thing)                      }
      {(isQuotientModule, Thing)                      }
      {(isRing, Thing)                                }
      {(isSubmodule, Thing)                           }
      {(makeDocBody, Thing)                           }
      {(makeDocumentTag, Thing)                       }
      {(makeExampleItem, Thing)                       }
      {(map, RingFamily, Thing, Thing)                }
      {(map, Thing, RingFamily, Thing)                }
      {(mathML, Thing)                                }
      {(member, Thing, Set)                           }
      {(member, Thing, VisibleList)                   }
      {(methods, Thing)                               }
      {(mutable, Thing)                               }
      {(net, Thing)                                   }
      {(normalizeDocumentKey, Thing)                  }
      {(not, Thing)                                   }
      {(or, Thing, Thing)                             }
      {(package, Thing)                               }
      {(packageKey, Thing, String)                    }
      {(packageKey0, Thing)                           }
      {(peek', ZZ, Thing)                             }
      {(precedence, Thing)                            }
      {(prepend, Thing, BasicList)                    }
      {(pretty, Thing)                                }
      {(pretty2, Thing)                               }
      {(remove, HashTable, Thing)                     }
      {(removeHook, HashTable, Thing, Function)       }
      {(removeHook, MutableHashTable, Thing, Function)}
      {(replace, ZZ, Thing, VisibleList)              }
      {(rightPrecedence, Thing)                       }
      {(rle, Thing)                                   }
      {(runHooks, HashTable, Thing, Thing)            }
      {(runHooks, MutableHashTable, Thing, Thing)     }
      {(runHooks, Symbol, Thing)                      }
      {(schedule, Function, Thing)                    }
      {(showTex, Thing)                               }
      {(SPACE, Command, Thing)                        }
      {(SPACE, Expression, Thing)                     }
      {(SPACE, Function, Thing)                       }
      {(SPACE, ScriptedFunctor, Thing)                }
      {(SPACE, SelfInitializingType, Thing)           }
      {(SPACE, Thing, Expression)                     }
      {(SPACE, Thing, Thing)                          }
      {(SPACE, WrapperType, Thing)                    }
      {(startsWithSymbol, Thing)                      }
      {(substitute, Divide, Thing)                    }
      {(substitute, Power, Thing)                     }
      {(substitute, Product, Thing)                   }
      {(substitute, Sum, Thing)                       }
      {(succ, Thing, Thing)                           }
      {(SYNOPSIS, Thing)                              }
      {(tex, Thing)                                   }
      {(texMath, Thing)                               }
      {(toExternalFormat, Thing)                      }
      {(toExternalString, Thing)                      }
      {(toString', Function, Thing)                   }
      {(toString, Thing)                              }
      {(ultimate, Function, Thing)                    }
      {(undocumented, Thing)                          }
      {(use, Thing)                                   }
      {(value', Thing)                                }
      {(verifyKey, Thing)                             }

o33 : List
```