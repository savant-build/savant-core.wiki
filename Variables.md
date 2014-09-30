# Variables

Savant provides a couple of variables you can access from the build script. These are:

* SYS - System properties (e.g. -Dfoo=bar)
* ENV - Environment variables (e.g. export FOO=BAR)
* switches - An instance of the **org.savantbuild.runtime.Switches** class that provides access to command-line switches (e.g. --foo=bar)
* runtimeConfiguration - The main instance of the **org.savantbuild.runtime.RuntimeConfiguration** for the current Savant runtime
* project - The main instance of the **org.savantbuild.domain.Project** class that represents the project
* output - The main instance of the **org.savantbuild.output.Output** class that allows you to print messages

Here is an example of using these variables:

```groovy
output.info("The project version is ${project.version}")
output.error("System property foo ${SYS['foo']}")
output.warning("Environment variable foo ${ENV['foo']}")
output.debug("Has switch foo ${switches.has('foo')}")
output.info("Switch values ${switches.values('foo')}")
```