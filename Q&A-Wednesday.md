Q1. When I am working on documentation, my workflow is:

    ```
    uninstallPackage "Package"
    restart
    installPackage "Package"
    ```

  * If I don't do `restart`, the documentation doesn't get remade.  Is it really necessary?
  * Do I really have to uninstall/reinstall if I *only* want to remake the documentation?

Q2. Could not "=" just default to ":=" when defining a function?

Q3. Is there a way to get a summary of failed tests when running `check "PACKAGE"`? A list at the end telling me where they are. Alternatively, can I make `check` stop at the first error?

Q4. What does `make check` do?

Q5. Let f1, ..., fm be m reduced polynomials in n variables and suppose that we know the factors of f1, ..., fm. If we want to compute (f1\*...\*fm)\_reduced, it seems unnecessary to first multiply the m polynomials, factor them and then keep only the irreducible factors (because we might first want to check whether f1, ..., fm have common factors). We might avoid this "extra multiplication/factorization step" by making each distinct factor of f1, ..., fm a variable in the ring QQ[x_1..x_{# Factors f1\*...\*fm}]. ¿Is there a better way of automatizing this -maybe some option in some function-? (Let's say that this multiplication/factorization is a routine in some package MultiplyingThingsForSomeReason). (Question asked by Alex Iosif).