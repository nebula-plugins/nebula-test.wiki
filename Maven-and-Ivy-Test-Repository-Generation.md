### Caveats
* there is no validation on the validity of the specified dependency graph
* all dependencies between library are in the runtime scope/configuration

The Dependency Graph
--------------------

To import the class `import nebula.test.dependencies.DependencyGraph`

Describe one library with no dependencies.

    def graph = new DependencyGraph('g0:a0:1.0.0')

Describe one library with one dependency.

    def graph = new DependencyGraph('g0:a0:1.0.0 -> g1:a1:1.+')


