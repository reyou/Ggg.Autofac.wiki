### Application Execution
* https://autofac.readthedocs.io/en/latest/getting-started/index.html#structuring-the-application  

During application execution, you’ll need to make use of the components you registered. **You do this by resolving them from a lifetime scope.**

The container itself is a lifetime scope, and you can technically just resolve things right from the container. **It is not recommended to resolve from the container directly, however**.

