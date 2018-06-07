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