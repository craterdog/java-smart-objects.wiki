### Release 3.16 (June 2021)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-smart-objects~3.16)
 * [Java Docs](https://craterdog.github.io/java-smart-objects/3.16/index.html)

#### Summary of Changes
The following summarizes the changes in this release:
 * Updated all dependencies to the latest stable versions.
 * No changes to the API or functionality of the package.

### Release 3.14 (August 2016)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-smart-objects~3.14)
 * [Java Docs](https://craterdog.github.io/java-smart-objects/3.14/index.html)

#### Summary of Changes
The following changes are part of this release:
 * Updated the dependencies to version 3.9 of the _java-primitive-types_ project.
 * Changed the signature of the `copy()` method to reflect the refactored interface changes.

### Release 3.13 (December 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-smart-objects~3.13)
 * [Java Docs](https://craterdog.github.io/java-smart-objects/3.13/index.html)

#### Summary of Changes
The following changes are part of this release:
 * Added the following static functions to the `SmartObject` class to allow more control over the underlying `SmartObjectMapper` features:
   * `String toString(Object object, String indentation)`
   * `ObjectMapper createMapper(Module... modules)`

### Release 3.12 (November 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-smart-objects~3.12)
 * [Java Docs](https://craterdog.github.io/java-smart-objects/3.12/index.html)

#### Summary of Changes
The following changes are part of this release:
 * Updated parent pom dependencies to version 3.17.
 * Added a `addSerializableClass()` method that takes a _serializable_ class and a _mixin_ class.
 * Removed a debug statement containing sensitive information from the `Censor` class.
 * Added the following static functions to the SmartObject class to make it easier to serialize and
deserialize any class as JSON:
   * `<T extends Object> T fromString(Class<T> classType, String json) throws IOException`
   * `<T extends Object> T fromString(TypeReference<T> classType, String json) throws IOException`
   * `String toString(Object object)`
 * Changed the `CensorshipSerializer` and `SmartObjectMapper` classes to be _package protected_ since they are helper classes and should not be used directly.
 * Turned on `detectJavaApiLink` setting in the POM build configuration.

### Release 3.9 (September 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-smart-objects~3.9)
 * [Java Docs](https://craterdog.github.io/java-smart-objects/3.9/index.html)

#### Summary of Changes
The following changes are part of this release:
 * Updated the dependencies on the java-primitive-types project to version 3.7.
 * Fixed return type bug in UseToIntegerAsValueMixIn interface.

### Release 3.7 (August 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-smart-objects~3.7)
 * [Java Docs](https://craterdog.github.io/java-smart-objects/3.7/index.html)

#### Summary of Changes
The following changes are part of this release:
 * Updated the dependency on the java-primitive-types project to version 3.6.

### Release 3.6 (June 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-smart-objects~3.6)
 * [Java Docs](https://craterdog.github.io/java-smart-objects/3.6/index.html)
 * [Issue Tracking](https://github.com/craterdog/java-smart-objects/issues?q=milestone%3A%22June+2015%22)

#### Summary of Changes
The following changes are part of this release:
 * Updated the dependency on the java-primitive-types project to the latest (3.5) version.
 * Added a UseToIntegerAsValueMixin and UseDoubleAsValueMixIn classes to allow JSON mapping of those type attributes in custom classes.

### Release 3.5 (March 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-smart-objects~3.5)
 * [Java Docs](https://craterdog.github.io/java-smart-objects/3.5/index.html)
 * [Issue Tracking](https://github.com/craterdog/java-smart-objects/issues?q=milestone%3A%22March+2015%22)

#### Summary of Changes
The following changes are part of this release:
 * Addressed the bug in the SmartObject.copy() signature that restricted the result to be the direct subclass of SmartObject.

### Release 3.3 (February 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-smart-objects~3.3)
 * [Java Docs](https://craterdog.github.io/java-smart-objects/3.3/index.html)
 * [Issue Tracking](https://github.com/craterdog/java-smart-objects/issues?q=milestone%3A%22February+2015%22)

#### Summary of Changes
The following changes are part of this release:
 * Added support by the `SmartObject` class of the `craterdog.core.Composite` interface so that smart objects can formatted as strings with a specified indentation on each line.
 * Addressed a JSON formatting inconsistency where the indentations and new lines for lists were handled differently than for maps. Now both are handled the same way for a more consistent output from the `toString` methods.

### Release 3.2 (January 2015)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-smart-objects~3.2)
 * [Java Docs](https://craterdog.github.io/java-smart-objects/3.2/index.html)
 * [Issue Tracking](https://github.com/craterdog/java-smart-objects/issues?q=milestone%3A%22January+2015%22)

#### Summary of Changes
This release was primarily done to have the `pom.xml` reference the latest version (3.9) of the parent POMs which update the dependencies on all modules to the latest or nearly latest versions. This includes the latest version of Jackson and JSON formatting support.

### Release 3.1 (December 2014)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-smart-objects~3.1)
 * [Java Docs](https://craterdog.github.io/java-smart-objects/3.1/index.html)
 * [Issue Tracking](https://github.com/craterdog/java-smart-objects/issues?q=milestone%3A%22December+2014%22)

#### Summary of Changes
The `SmartObject` class was extended to better support the canonical object methods:
 * The class declaration was expanded to `SmartObject<S extends SmartObject<S>> implements Comparable<S>`.
 * The new signature of the copy method is `S copy()`.
 * An additional method `int compareTo(S object)` was added.

### Release 3.0 (November 2014)

#### Quick Links
 * [Artifacts](https://oss.sonatype.org/#nexus-search;gav~com.craterdog~java-smart-objects~3.0)
 * [Java Docs](https://craterdog.github.io/java-smart-objects/3.0/index.html)

#### Summary of Changes
This is the first stable release of the `java-smart-objects` project.
