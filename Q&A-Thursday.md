Q1: What is the state of Macaulay2 interfacing with other mathematical software (e.g. Sage)? Are there plans for extending it? (Markus)

Q2: What do blank lines in the source code do when passed to the interpreter?  Example: Run this code with F11:
```
f = () -> (
   print "Hi!"

   )
```
Now run this code with F11:
```
f = () -> (
   print "Hi!"
 
   )
```
Both are fine if stored in a file and then loaded.

Q3: If I let M2 run a shell command, it seems to ignore settings in my .profile. Is it possible to change this behaviour?

Q4: The Vector class doesn't include an innerProduct method, so I defined Vector * Vector to do. This function doesn't warrant a package, so what is the best way for me to share my function with the world?