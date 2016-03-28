# Getting Started

To get started using Savant, you need to first follow these steps:

* Download the Savant bundle from Inversoft
  * [savant-1.0.0.tar.gz](http://savant.inversoft.org/org/savantbuild/savant-core/1.0.0/savant-1.0.0.tar.gz)
* Extract this bundle somewhere on disk
* Put the **bin** directory from the bundle in the your PATH
* Download and install JDK 8 (Savant requires JDK 8 to run but you can compile your project with any version of the JDK.
  * JDK 1.0, 1.1, 1.2, 1.3, 1.4, 5, 6, 7 or 8)
* Make sure the JDK 8 java executable is also in your PATH

Now you should be able to invoke Savant like this:

```bash
$ sb
```

If you aren't in a project directory that contains a **build.savant** build file, you will get an error like this:

```bash
$ sb
Build file [build.savant] is missing or not readable.
```

## Quick Start Guides
The following are brief guides to Savant concepts. For full documentation see links in the side bar.
  * [Build Files](https://github.com/inversoft/savant-core/wiki/QuickStart-Build-Files)

You can learn more about creating your project build files on the [[Project Information]] wiki page.