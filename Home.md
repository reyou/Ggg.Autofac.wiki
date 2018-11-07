### Application Execution
* https://autofac.readthedocs.io/en/latest/getting-started/index.html#structuring-the-application  

During application execution, you’ll need to make use of the components you registered. **You do this by resolving them from a lifetime scope.**

The container itself is a lifetime scope, and you can technically just resolve things right from the container. **It is not recommended to resolve from the container directly, however**.

However, **the container lives for the lifetime of your application**. If you resolve a lot of stuff directly from the container, you may end up with a lot of things hanging around waiting to be disposed. That’s not good (and you may see a “memory leak” doing that).

Instead, **create a child lifetime scope from the container and resolve from that**. When you’re done resolving components, dispose of the child scope and everything gets cleaned up for you.

(When you’re working with the Autofac integration libraries, this child scope creation is largely done for you so you don’t have to think about it.)

