# Savant Build Files

Savant build files must be placed at the root of the project and they should be named **build.savant**. Build files will define the project information, dependencies, workflow, and targets.

Let's start out by looking at a simple Savant build file that defines a project. Edit the file build.savant in your IDE or favorite text editor. Put this in your build file.

```
project(group: "org.example", name: "my-project", version: "1.0", license: "Apachev2") {
}
```

You define your project details using the project method. This method takes a block, that allows you to define additional details about your project like dependencies. The key here is that the project requires these attributes:

* group - The group identifier for your organization (usually a reverse domain name)
* name - The name of the project
* version - A semantic version http://semver.org
* license - The license of your project

One of the most important details is that Savant requires that everything uses Semantic Versions. This is vitally important when Savant calculates dependencies of your project. You should read the Semantic Version specification by visiting http://semver.org.

You also need to specify a license for your project. All projects must specify  a license. This helps Savant determine if your project is in compliance with organizational requirements about software licensing.

[Next, we'll add some targets to our build file]([Targets])