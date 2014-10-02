# Full Example

Here is an example build file for a typical Java project (this is based on the savant-core project) that is managed in a Git repository:

```groovy
savantVersion = "0.1.0"

project(group: "org.savantbuild", name: "savant-core", version: "0.1.0", licenses: ["ApacheV2_0"]) {
  workflow {
    standard()
    fetch {
      url(url: "http://example.com/internal/", username: "repo-username", password: "repo-password")
    }
  }

  dependencies {
    group(name: "compile") {
      dependency(id: "org.codehaus.groovy:groovy:groovy-all:2.2.1:jar")
      dependency(id: "org.savantbuild:savant-dependency-management:${savantVersion}")
      dependency(id: "org.savantbuild:savant-utils:${savantVersion}")
    }
    group(name: "test-compile", export: false) {
      dependency(id: "org.easymock:easymock:3.2")
      dependency(id: "org.testng:testng:6.8.7")
    }
  }

  publications {
    standard()
    main {
      publication(name: "savant-core", type: "tar.gz", file: "build/distributions/${project.name}-${project.version}.tar.gz")
    }
  }
}

// Plugins
dependency = loadPlugin(id: "org.savantbuild.plugin:dependency:${savantVersion}")
file = loadPlugin(id: "org.savantbuild.plugin:file:${savantVersion}")
java = loadPlugin(id: "org.savantbuild.plugin:java:${savantVersion}")
javaTestNG = loadPlugin(id: "org.savantbuild.plugin:java-testng:${savantVersion}")
idea = loadPlugin(id: "org.savantbuild.plugin:idea:${savantVersion}")
release = loadPlugin(id: "org.savantbuild.plugin:release-git:${savantVersion}")

// Plugin settings
java.settings.javaVersion = "1.8"
javaTestNG.settings.javaVersion = "1.8"
idea.settings.moduleMap = [
    "org.savantbuild:savant-dependency-management:${savantVersion}":"savant-dependency-management",
    "org.savantbuild:savant-utils:${savantVersion}":"savant-utils"
]

target(name: "clean", description: "Cleans the project") {
  java.clean()
}

target(name: "compile", description: "Compiles the project") {
  java.compile()
}

target(name: "jar", description: "JARs the project", dependsOn: ["compile"]) {
  java.jar()
}

target(name: "test", description: "Runs the project's tests", dependsOn: ["jar"]) {
  javaTestNG.test()
}

target(name: "int", description: "Releases a local integration build of the project", dependsOn: ["test"]) {
  dependency.integrate()
}

target(name: "bundle", description: "Generates the Tarball bundle", dependsOn: ["jar"]) {
  file.copy(to: "build/distributions/exploded/bin") {
    fileSet(dir: "src/main/scripts")
  }

  file.copy(to: "build/distributions/exploded/lib") {
    fileSet(dir: "build/jars", includePatterns: ["savant-core-${project.version}.jar"])
  }

  dependency.copy(to: "build/distributions/exploded/lib") {
    dependencies(group: "compile", transitive: true, transitiveGroups: ["provided", "compile", "runtime"])
    dependencies(group: "runtime", transitive: true, transitiveGroups: ["provided", "compile", "runtime"])
  }

  file.tar(file: "build/distributions/${project.name}-${project.version}.tar.gz", compress: true) {
    tarFileSet(prefix: "savant-${project.version}", dir: "build/distributions/exploded")
  }
}

target(name: "release", description: "Releases a full version of the project", dependsOn: ["test", "bundle"]) {
  release.release()
}

target(name: "idea", description: "Updates the IntelliJ IDEA module file") {
  idea.iml()
}
```