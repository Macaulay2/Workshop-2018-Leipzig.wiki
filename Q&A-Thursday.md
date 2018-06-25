Q1: What is the state of Macaulay2 interfacing with other mathematical software (e.g. Sage)? Are there plans for extending it? (Markus)

<a xmlns="http://www.w3.org/1999/xhtml" id="handbook"></a>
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

The audience seems to prefer to allow blank lines.  In emacs, a Control-C interrupt character will
successfully interrupt the entry of an unfinished multiline expression, but not in a terminal window.
I've made that into an issue here: https://github.com/Macaulay2/M2/issues/813 .

Q3: If I let M2 run a shell command, it seems to ignore settings in my .profile. Is it possible to change this behaviour?

Q4: The Vector class doesn't include an innerProduct method, so I defined Vector * Vector to do. This function doesn't warrant a package, so what is the best way for me to share my function with the world?

Q5: Is there a comprehensive guide for documentation, for either the old documentation style, or SimpleDoc? E.g. creating (external) hyperlinks, numbered lists, etc. (Justin)

Q6: - I have a method that multiplies a ToricDivisor and a cone in Chow.m2, with method signature ```ToricDivisor * List := (D, C) ->```. I have written documentation for this method. Typing ```help (symbol *, ToricDivisor, List)``` into the shell shows the correct documentation for this method. However, on the documentation page ```viewHelp "Chow" ```, this particular method is not on the documentation page. Why does this happen? (Sameera)