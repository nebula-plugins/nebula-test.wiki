Classes specific to testing a Gradle project, leveraging Spock.

Depending on nebula-test
------------------------

    repositories {
        jcenter()
    }
    
    dependencies {
        testImplementation 'com.netflix.nebula:nebula-test:latest.release'
    }

If you are using Gradle 7.+ (Since nebula-test 8.+)

    repositories {
        jcenter()
    }
    
    dependencies {
        testImplementation('com.netflix.nebula:nebula-test:latest.release') {
            attributes {
                attribute(Attribute.of("nebula.plugins.gradle.groovy-version", Integer.class), 3)
            }
        }
    }

    tasks.withType(Test) {
        //nebula test for groovy 3 compatibility brings spock 2.x which is using JUnit Platform
        useJUnitPlatform()
    }