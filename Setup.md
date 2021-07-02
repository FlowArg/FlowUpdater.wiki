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