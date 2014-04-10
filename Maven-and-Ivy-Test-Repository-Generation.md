### Caveats
* there is no validation on the validity of the specified dependency graph
* all dependencies between library are in the runtime scope/configuration
* not parallel test safe, to run tests in parallel you'll want to create libraries that do not conflict with each other or set up one global test repo for use by all of your tests

The Dependency Graph
--------------------

To import the class `import nebula.test.dependencies.DependencyGraph`

The `DependencyGraph` constructor takes a `List<String>` or a var args of `String...`

Describe one library with no dependencies. Library strings emulate the gradle dependency string, using a `:` separator between group, artifact, and version. The version used here should be a valid version string for a published library. 

    def graph = new DependencyGraph('g0:a0:1.0.0')
    // or
    def graph = new DependencyGraph(['g0:a0:1.0.0'])

Describe one library with one dependency. We use `->` to separate the library from what it depends on. The version strings for dependencies can be specific versions or dynamic ranges. [Maven version ranges](http://docs.codehaus.org/display/MAVEN/Dependency+Mediation+and+Conflict+Resolution#DependencyMediationandConflictResolution-DependencyVersionRanges) and [Ivy version ranges](http://ant.apache.org/ivy/history/2.3.0/ivyfile/dependency.html) 

    def graph = new DependencyGraph('g0:a0:1.0.0 -> g1:a1:1.+')

Describe one library with multiple dependencies. We use `|` to separate dependencies from each other.

    def graph = new DependencyGraph('test.example:foo:3.1 -> g0:a0:1.0.0|g1:a1:[1.0.0,2.0.0)|g2:a2:3.+')

Describe multiple libraries.

    def graph = new DependencyGraph(['g0:a0:1.1.1', 'g1:a1:0.9 -> g0:a0:1.+'])
    // or
    def graph = new DependencyGraph('g0:a0:1.1.1', 'g1:a1:0.9 -> g0:a0:1.+')

Generating Repositories
-----------------------

To import the class: `import nebula.test.dependencies.GradleDependencyGenerator`

`GradleDependencyGenerator` takes two arguments a `DependencyGraph` and an optional `String` to list the path to create any repositories. If the `String` is omitted repositories will be written to `<projectdir>/build/testrepogen/mavenrepo` or `<projectdir>/build/testrepogen/ivyrepo`

```groovy
def graph = new DependencyGraph('foo.bar:baz:1.0.0', 'foo.bar:baz:1.1.0', 'g:a:2.1 -> foo.bar:baz:1.+')
def generator = new GradleDependencyGenerator(graph)
generator.generateTestMavenRepo()
generator.generateTestIvyRepo()
```

will generate out

    <projectdir>
    |_build
    | |_testrepogen
    |   |_mavenrepo
    |   | |_foo
    |   | | \_bar
    |   | |   \_baz
    |   | |     |_1.0.0
    |   | |     | |_baz-1.0.0.jar
    |   | |     | |_baz-1.0.0.jar.md5 
    |   | |     | |_baz-1.0.0.jar.sha1
    |   | |     | |_baz-1.0.0.pom
    |   | |     | |_baz-1.0.0.pom.md5
    |   | |     | \_baz-1.0.0.pom.sha1
    |   | |     |_1.1.0
    |   | |     | |_baz-1.1.0.jar
    |   | |     | |_baz-1.1.0.jar.md5 
    |   | |     | |_baz-1.1.0.jar.sha1
    |   | |     | |_baz-1.1.0.pom
    |   | |     | |_baz-1.1.0.pom.md5
    |   | |     | \_baz-1.1.0.pom.sha1
    |   | |     |_maven.metadata.xml
    |   | |     |_maven.metadata.xml.md5
    |   | |     \_maven.metadata.xml.sha1 # Omitting md5 and sha1 from here on out
    |   | \_g
    |   |   \_a
    |   |     |_2.1
    |   |     | |_a-2.1.jar
    |   |     | \_a-2.1.pom
    |   |     \_maven.metadata.xml
    |   |_ivyrepo
    |   | |_foo
    |   | | \_bar
    |   | |   \_baz
    |   | |     |_1.0.0
    |   | |     | |_baz-1.0.0-ivy.xml
    |   | |     | |_baz-1.0.0-ivy.xml.sha1
    |   | |     | |_baz-1.0.0.jar
    |   | |     | \_baz-1.0.0.jar.sha1 # Omitting sha1 from here on
    |   | |     \_1.1.0
    |   | |       |_baz-1.1.0-ivy.xml
    |   | |       \_baz-1.1.0.jar
    |   | \_g
    |   |   \_a
    |   |     \_2.1
    |   |       |_a-2.1-ivy.xml
    |   |       \_a-2.1.jar
    |   |_foo.bar.baz_1_0_0 # this is a directory for generating the foo.bar:baz:1.0.0 library
    |   | \_build.gradle # each project has a simple build.gradle, omitted from here on
    |   |_foo.bar.baz_1_1_0
    |   |_g.a_2_1
    |   |_build.gradle # describes the repo format
    |   \_settings.gradle # lists the subprojects so they all generate jars
    |_src
    |_ ... #any other files in your build
          