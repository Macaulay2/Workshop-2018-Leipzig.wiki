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