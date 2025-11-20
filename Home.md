Classes specific to testing a Gradle project, leveraging Spock.

Depending on nebula-test
------------------------

    repositories {
        mavenCentral()
    }

    test {
        useJUnitPlatform()
    }
    
    dependencies {
        testImplementation 'com.netflix.nebula:nebula-test:latest.release'
    }

## Spock Tests
This library provides spock base classes which can be extended to run certain types of tests without boilerplate. See the "Types of Tests" section in the sidebar for more information on these.

## TestKit DSL Tests
This library also provides a fluent builder (aka DSL) for TestKit project-based tests. See [TestKit DSL](TestKit-DSL) for more information.

## ArchRules
This project integrates with [ArchRules](https://github.com/nebula-plugins/nebula-archrules-plugin) by providing rules. In order to see the evaluation of these rules in your project, apply the [ArchRule Runner](https://github.com/nebula-plugins/nebula-archrules-plugin?tab=readme-ov-file#running-rules) plugin.