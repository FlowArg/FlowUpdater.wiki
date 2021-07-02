# Setup
In this page, there are all the instructions to setup your project to use **FlowUpdater**.

## Introduction
I highly recommand to use a Build Tools like [Gradle](https://docs.gradle.org/current/userguide/userguide.html) or [Maven](https://maven.apache.org).
It helps in the management of dependencies and the build compilation of your project. Fast, easy and useful. Here is the latest version of **FlowUpdater**:

[version]: https://img.shields.io/maven-central/v/fr.flowarg/flowupdater.svg?label=Download
[download]: https://search.maven.org/search?q=g:%22fr.flowarg%22%20AND%20a:%22flowupdater%22
[ ![version][] ][download]

## Installation

These are the instructions for the different build tools.
### Gradle
```gradle
repositories {
    mavenCentral() // Necessary
    maven {
        url "https://jitpack.io" // Only if you are using curseforgeplugin
    }
}

dependencies {
    implementation 'fr.flowarg:flowupdater:VERSION' // needed
    implementation 'fr.flowarg:flowupdater-curseforgeplugin:2.0.0' // needed if you want to access to curseforge features
    implementation 'fr.flowarg:flowupdater-optifineplugin:2.0.0' // needed if you want to download optifine from the official webiste
}
```

### Maven
```xml
<!-- MavenCentral is added by default in Maven. You don't need to add it manually. -->
<repositories>
    <!-- Only if you are using curseforgeplugin -->
    <repository>
      <id>jitpack</id>
      <url>https://jitpack.io</url>
    </repository>
</repositories>
<dependencies>
    <!-- needed -->
    <dependency>
      <groupId>fr.flowarg</groupId>
      <artifactId>flowupdater</artifactId>
      <version>VERSION</version>
    </dependency>
    <!-- needed if you want to access to curseforge features -->
    <dependency>
      <groupId>fr.flowarg</groupId>
      <artifactId>flowupdater-curseforgeplugin</artifactId>
      <version>2.0.0</version>
    </dependency>
    <!-- needed if you want to download optifine from the official webiste -->
    <dependency>
      <groupId>fr.flowarg</groupId>
      <artifactId>flowupdater-optifineplugin</artifactId>
      <version>2.0.0</version>
    </dependency>
</dependencies>
```

### Without a build tools
Anyway, if you want to setup a project with **FlowUpdater** without a build tools, check that:

Get **FlowUpdater** from **GitHub** or **MavenCentral**:

:arrow_forward:  https://github.com/FlowArg/FlowUpdater/releases/

:arrow_forward:  https://repo1.maven.org/maven2/fr/flowarg/flowupdater/


There are the required libraries to use **FlowUpdater**:

:arrow_forward:  https://repo1.maven.org/maven2/com/google/code/gson/gson/2.8.7/gson-2.8.7.jar

:arrow_forward:  https://repo1.maven.org/maven2/fr/flowarg/flowmultitools/1.3.3/flowmultitools-1.3.3.jar

:arrow_forward:  https://repo1.maven.org/maven2/org/apache/commons/commons-compress/1.20/commons-compress-1.20.jar


If you want to use my custom **OpenLauncherLib** (support forge 1.13.+ and had some fixes):

:arrow_forward:  https://repo1.maven.org/maven2/fr/flowarg/openlauncherlib/3.1.7/openlauncherlib-3.1.7.jar


If you want to add plugins to **FlowUpdater** :

**I highly recommand the use of a build tools, there are a lot of dependencies.**

:arrow_forward:  https://github.com/FlowArg/FlowUpdater/releases/download/v1.4.3/flowupdater-curseforgeplugin-2.0.0.jar

:arrow_forward:  https://github.com/FlowArg/FlowUpdater/releases/download/v1.4.3/flowupdater-optifineplugin-2.0.0.jar