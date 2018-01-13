This guide assumes you are familiar with [JavaBeans Convention](https://docstore.mik.ua/orelly/java-ent/jnut/ch06_02.htm) as well as [Java Annotations](https://docs.oracle.com/javase/tutorial/java/annotations/index.html).

To learn more about Lombok, refer to: https://projectlombok.org/

# What is Lombok?
Lombok is a library that provides convenience annotations that eliminate the need to write out tedious boilerplate code (such as standard JavaBean getters/setters). There is a lot to Lombok, so I am only going over the elements used in Happium, as well as some useful setup tips.

# Installing Lombok
I typically use Maven and Gradle (Gradle more frequently as of late) - you can also install it using Ant and Kobalt, but this is beyond the scope of this guide.

## Install with Maven
Locate the desired version of Lombok you wish to install from the [Lombok Maven Artifact Page](https://mvnrepository.com/artifact/org.projectlombok/lombok) and select it. On the artifact page, there is an XML code block that looks similar to the following:

```xml
<!-- https://mvnrepository.com/artifact/org.projectlombok/lombok -->
<dependency>
    <groupId>org.projectlombok</groupId>
    <artifactId>lombok</artifactId>
    <version>1.16.20</version>
    <scope>provided</scope>
</dependency>
```

## Install with Gradle
Gradle can be configured to use different repositories as sources for dependencies. For Lombok, the required repository is `mavenCentral()`. Since Lombok is used throughout Happium, I have placed the repository declaration in the root directory's `gradle.build` script so that all sub-modules have access to it without needing to explicitly declare the repository block in their module-specific `gradle.build` file:

```gradle
repositories {
    mavenCentral()
}
```

Once you have the proper repository in place, the simplest way to add Lombok to a Gradle project is by adding the following `compile()` statement to the appropriate `dependencies` block:

```gradle
dependencies {
    compile('org.projectlombok:lombok:1.16.16')
}
```

### Gradle Brain Candy!
Notice anything about that `compile()` statement? The information there looks suspiciously like the Maven dependency shown above. Well, as I mentioned, Gradle can be configured to use a number of dependency source repositories. `mavenCentral()` tells Gradle to use the central Maven repository, which enables Gradle to import any of the dependencies that live there via the statements provided in the `dependencies` block.

Gradle dependency declaration syntax typically requires three pieces of information; `groupId`, `artifactId`, and `version` (though version can be left off in many cases). If you refer up to the Maven installation example, you'll see that all three pieces of information are made available by Maven. In fact, you can import any dependency from Maven by knowing the Maven import XML alone. Just follow this general convention:

```bash
Gradle Dependency Declaration Convention groupId:artifactId:version
```

Say you have the following dummy Maven dependency:

```xml
<dependency>
    <groupId>com.fake-group</groupId>
    <artifactId>fake-artifact</artifactId>
    <version>1.9-CakeIsDelicious</version>
</dependency>
```

To convert this dependency to a Gradle one (without considering the source repositories for this example), you would put the following in your `dependencies` block:

```gradle
compile('com.fake-group:fake-artifact:1.9-CakeIsDelicious' )
```

You may have noticed I put some nonsense in the version string - this was done to illustrate that the version value does not need to be a numerical value - it's entirely arbitrary and dependent upon how the dependency developers prefer to name their versions. Specifically, in the Spring framework, you'll often see non-numerical versions such as `Brixton.RELEASE`. Though this is not typical versioning convention, it is perfectly valid to both Maven and Gradle.

## Intellij Configuration
Intellij requires three things be done before Lombok will work:
   1. Import the version of Lombok to install from the [Lombok Project in Maven](https://mvnrepository.com/artifact/org.projectlombok/lombok-maven)
       - Maven users need only copy the XML block for the corresponding version into their `pom.xml` file
       - Gradle users take note of the `groupId`, `artifactId` and `version`
   2. Add the [Intellij Lombok Plugin](https://plugins.jetbrains.com/plugin/6317-lombok-plugin) to your Intellij installation
   3. Enable `Annotation Processing`

If Lombok is still not working for you, revisit the steps above and confirm your setup is correct. It's possible your project structure may be incorrect if you continue to have problems, but this type of issue is beyond the scope of this guide.

### Lombok Plugin
Intellij needs the Lombok plugin to work. Follow the steps here to learn how to do this: [Lombok Installation - Intellij](https://projectlombok.org/setup/intellij)

### Enable Annotation Processing in Intellij
Fortunately, enabling Annotation Processing is easy to do. The following steps outline how to enable this on WINDOWS:
   1. Open `File` then select `Settings`
   2. Expand `Build, Execution, Deployment`
   3. Then, expand `Compiler`
   4. Select `Annotation Processors`
   5. In the right-most column of the Settings window, check the "Enable annotation processing" box
   6. Click `Apply` then `OK`