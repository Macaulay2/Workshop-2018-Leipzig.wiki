This project is about maintaining and extending the `Polyhedra.m2` package. Polyhedra is a package for computations with combinatorial objects, such as cones, fans, polyhedra and polyhedral complexes. It was originally developed by [René Birkner](http://www.osa.fu-berlin.de/mathematik/perspektiven/it-referent/index.html), here is an [article about Polyhedra](https://msp.org/jsag/2009/1-1/p03.xhtml).

Polyhedra can be loaded and checked with
```
loadPackage "Polyhedra"
check "Polyhedra"
```
It still has many parts without tests. Some older todos can be found in the file `TODO_file_from_Polyhedra` in this folder.

Furthermore in a second part of this project we want to build an interface to the [polymake](https://polymake.org/doku.php) library. This is not the same as the existing polymake interface that writes and reads files.

# Setup
In order to work on Polyhedra, you need a recent version of M2 and a clone or fork of [my fork of M2](https://github.com/lkastner/M2).

If you want to participate in attaching polymake, you need an installed version of polymake as well. To circumvent issues with different operating systems, I have prepared a [Dockerfile](https://github.com/lkastner/dockerfiles/blob/master/build_env/M2_pm/Dockerfile) (see [Docker](https://www.docker.com/)). You should download it, add a user with the same uid and gid as yours inside the container, and build it with
```
docker build -t m2env .
```
Then you can mount your clone or fork inside with
```
docker run -it -v /path/to/M2/source/:/home/USER/M2 --name m2build m2env /bin/bash
```
Once inside you can build M2 according to the [instructions](http://www2.macaulay2.com/Macaulay2/Downloads/SourceCode/index.html).

# Open Tasks

## Add tests for PolyhedraComplex

## Intersection Cohomology
Can we implement combinatorial intersection cohomology for fans?
Sources: 
- Overview: [Braden](https://arxiv.org/abs/math/0511488)
- Basic constructions: [BBFK1](https://arxiv.org/abs/math/0002181), [BL](https://arxiv.org/abs/math/0002006)
- Proofs of Hard Lefschetz and Hodge–Riemann relations: [Karu](https://arxiv.org/abs/math/0112087), [BBFK2](https://arxiv.org/abs/math/0309352), [BL2](https://arxiv.org/abs/math/0302236)


## Normaliz interface
There is a Normaliz package, can we use it to compute Hilbert bases of cones? Especially cones with lineality.

## secondaryPolytope
This method is neither tested nor documented well. It needs to be removed or refactored.

## Add thanks to new contributors
- Marta Panizzut
- Andrew Staal
- Anna-Lena Winz

# Completed Tasks

## Triangulations
What should the datatype of a triangulation be? Refactor the method computing a triangulation.

Add method `regularTriangulation` for a polytope, interfacing TOPCOM. Add deprecation warning to `triangulate`. Replace internal usages of `triangulate` by `regularTriangulation`.

### Changes made
- renamed `triangulate` to `barycentricTriangulation`
- added tests for `volume`
- made a new method called `regularTriangulation` that calls Topcom.m2
- `triangulate` added for backwards compatibility, but has a warning

## cellDecompose
What should the input of this method be? Right now it depends on the order of lattice points of the polytope, but instead of the lattice points it takes the polytope as input.
#### Changes made
- Rename `cellDecompose` to `regularSubdivision`
- `cellDecompose` calls `regularSubdivision`, but gives a deprecation warning
- Add method `regularSubdivision(Matrix, Matrix)`. This can be called directly, but is also used by `regularSubdivision(Polyhedron, Matrix)`.
- Add tests for all methods.
- Augment and migrate documentation.

## ~~Change hypercube to hyperCube~~

## Add additional constructor for `hypercube`
Now one can also give a lower and upper bound for the hypercube.
## Add simplex constructor
The command `simplex d` constructs a `d`-dimensional simplex in `d`-dimensional space, the convex hull of the origin and the unit vectors. The old constructor `stdSimplex` stays in, but it constructed the simplex in `(d+1)`-dimensional space as the convex hull of the unit vectors.


## Eliminate deprecation warnings in documentation.
Should deprecation warnings just be printed for a certain `debugLevel`?

No: Otherwise nobody adapts to the new usage.

### Changes made
- Deprecated methods moved to separate file.
- Eliminated deprecated usage of methods from documentation and tests.
- Add documentation for deprecated methods pointing to new method.