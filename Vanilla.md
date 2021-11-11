# VanillaVersion

In this tutorial, you will learn how to set up and use a vanilla version on [`FlowUpdater`](https://github.com/FlowArg/FlowUpdater/tree/master/src/main/java/fr/flowarg/flowupdater/FlowUpdater.java).

# Introduction

You need to setup a Fabric, Forge or MCP version? So you need to build a [`VanillaVersion`](https://github.com/FlowArg/FlowUpdater/blob/master/src/main/java/fr/flowarg/flowupdater/versions/VanillaVersion.java).

`VanillaVersion` is a [buildable class only](https://github.com/FlowArg/FlowUpdater/wiki/BuilderAPI). Its builder is a static-class in `VanillaVersion`.

Refer you to the [JavaDoc](https://flowarg.github.io/FlowUpdater/fr/flowarg/flowupdater/versions/VanillaVersion.html) to see the utility of each parameter.

# Example Usage
Build an `VanillaVersion` object as a classic builder. Then, just add an instance of your freshly built `VanillaVersion` object as a FlowUpdater's argument:

```java
import fr.flowarg.flowupdater.FlowUpdater;
import fr.flowarg.flowupdater.versions.VanillaVersion;
import fr.flowarg.flowupdater.versions.VersionType;

import java.nio.file.Paths;

public class Main
{
    public static void update() throws Exception
    {
        VanillaVersion vanillaVersion = new VanillaVersion.VanillaVersionBuilder()
                .withVersionType(VersionType.VANILLA)
                .withName("1.17.1")
                .build();
        FlowUpdater flowUpdater = new FlowUpdater.FlowUpdaterBuilder()
                .withVanillaVersion(vanillaVersion)
                .build();
        flowUpdater.update(Paths.get("test"));
    }
}
```
In this case, `FlowUpdater` will download/update Minecraft 1.17.1 vanilla version.

Note: If you replace `"1.17.1"` by `"latest"`, `FlowUpdater` will download the latest release of the game. If you add `.withSnapshot(true)` in the `VanillaVersionBuilder` instance with `"latest"` as the version, `FlowUpdater` will download the latest snapshot of the game.

If you want a Forge/Fabric/MCP version, just replace the `VersionType` by the correct one.