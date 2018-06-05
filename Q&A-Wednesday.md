Q1. When I am working on documentation, my workflow is:

    ```
    uninstallPackage "Package"
    restart
    installPackage "Package"
    ```

  * If I don't do `restart`, the documentation doesn't get remade.  Is it really necessary?
  * Do I really have to uninstall/reinstall if I *only* want to remake the documentation?

Q2. Could not "=" just default to ":=" when defining a function?