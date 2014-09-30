# Project Dependencies

Now, let's add some dependencies to the project

```groovy
project(group: "org.example", name: "my-project", version: "1.0", licenses: ["ApacheV2_0"]) {
  dependencies {
    group(name: "compile") {
      dependency(id: "org.apache.commons:commons-collections:3.1.0")
    }
  }
}
```

This defines a single compile-time dependency on the Commons Collections library version 3.1.0. This isn't enough information for Savant to download this dependency. You need to tell Savant where to download from. This is done using a workflow definition:

```groovy
project(group: "org.example", name: "my-project", version: "1.0", licenses: ["ApacheV2_0"]) {
  workflow {
    fetch {
      cache()
      url(url: "http://savant.inversoft.org")
    }
    publish {
      cache()
    }
  }

  dependencies {
    group(name: "compile") {
      dependency(id: "org.apache.commons:commons-collections:3.1.0")
    }
  }
}
```

This tells Savant to first check the local cache for dependencies. If they aren't found there, download them from http://savant.inversoft.org and cache them locally (that's what the publish section is for).

You can simplify this build file like this:

```groovy
project(group: "org.example", name: "my-project", version: "1.0", licenses: ["ApacheV2_0"]) {
  workflow {
    standard()
  }

  dependencies {
    group(name: "compile") {
      dependency(id: "org.apache.commons:commons-collections:3.1.0")
    }
  }
}
```

The local cache for Savant is stored at **~/.savant/cache**

We now have given Savant enough information to download the dependency and cache it locally.


## Dependency Groups

Dependency groups are completely free-form. You can name them whatever you want, but Savant and some of its plugins might use specific dependency groups by default. Here are the default groups:

* provided - Used during compilation but provided by the container or environment at runtime
* compile - Used to compile the project
* compile-optional - Used to compile the project but are not included at runtime because they are optional
* runtime - Used to execute the project
* test-compile - Used to compile the project's tests
* test-runtime - Used to run the project's tests

### Exporting

You can select which dependency groups are exported when a project is released. Non-exported dependency groups will not be know to other projects and are effectively hidden. This is a nice way to keep dependency graphs clean. You can define a dependency group as being non-exported like this:

```groovy
dependencies {
  group(name: "test-compile", export: false) {
    dependency(id: "org.testng:testng:4.8.7")
  }
}
```


## Artifact IDs

Savant uses a shorthand notation for declaring a project's dependencies (or plugins or any other artifact). The form of this notation is:

```
<group>:<project>:<version>
```

This format implies that the artifact is a JAR file that ends with **.jar**.

Since Savant does not restrict projects from publishing multiple artifacts or the type of the artifact, there are a couple of extended formats as well:

```
<group>:<project>:<artifact>:<version>
<group>:<project>:<artifact>:<version>:<type>
```

An example of two dependency declarations from the same project might be something like:

**com.mycompany:someproject:first-project-artifact:4.1.2:bin**
**com.mycompany:someproject:second-project-artifact:4.1.2:jar**

These definitions might map to these URLs in a Savant repository:

```
http://mySavantRepository.mycompany.com/com/mycompany/someproject/4.1.2/first-project-artifact-4.1.2.bin
http://mySavantRepository.mycompany.com/com/mycompany/someproject/4.1.2/second-project-artifact-4.1.2.jar
```


## Workflow Processes

There are 4 main workflow processes you can use from Savant. Each process has different parameters you can specify to control its behavior:

* cache - Fetches and stores dependencies in the local cache
  * directory - (Optional) If this is blank, Savant will use the default location of **~/.savant/cache**
* url - Fetches artifacts from an HTTP/HTTPS URL
  * url - (Required) The URL to fetch from
  * username - (Optional) The username to use when downloading from the URL. This is used with HTTP Basic Authentication
  * password - (Optional) The password to use when downloading from the URL. This is used with HTTP Basic Authentication
* scp - Fetches and publishes dependencies (or artifacts) to a server via SCP
  * server - (Required) The server to fetch from (i.e. foo.example.com)
  * location - (Required) The location on the server server to fetch from (i.e. /home/foobar/artifacts)
  * username - (Required) The username to use when connecting to the server via SCP.
  * password - (Optional) The password to use when connecting to the server via SCP. If this is not specified, then Savant will attempt to use public/private keys for authentication.
* svn - Fetches and publishes dependencies (or artifacts) from a SubVersion repository
  * repository - (Required) The SubVersion repository URL to fetch from (i.e. http://foo.example.com/svn)
  * username - (Optional) The username to use when connecting to the SubVersion repository.
  * password - (Optional) The password to use when connecting to the SubVersion repository.

[Next, we'll use some plugins in our build file](Plugins)