# Updater Options
In this tutorial, you will learn how to customize some **FlowUpdater**'s settings with `UpdaterOptions`.

# Introduction
[`UpdaterOptions`](https://github.com/FlowArg/FlowUpdater/tree/master/src/main/java/fr/flowarg/flowupdater/utils/UpdaterOptions.java) is a [buildable class only](https://github.com/FlowArg/FlowUpdater/wiki/BuilderAPI). Its builder is a static-class in `UpdaterOptions`.

Please, refer to the [JavaDoc](https://flowarg.github.io/FlowUpdater/fr/flowarg/flowupdater/utils/UpdaterOptions.html) to see the utility of each parameter.

# Example Usage

Build an `UpdaterOptions` object as a classic builder.
Then, just add an instance of your freshly builded `UpdaterOptions` object as a FlowUpdater's argument:

```java
import fr.flowarg.flowupdater.FlowUpdater;
import fr.flowarg.flowupdater.utils.UpdaterOptions;

class Test {
    public static void update() {
        UpdaterOptions options = new UpdaterOptions.UpdaterOptionsBuilder()
                .withEnableOptifineDownloaderPlugin(true) // optifine plugin must be loaded
                .withEnableCurseForgePlugin(true) // curse forge plugin must be loaded
                .build();
        FlowUpdater flowUpdater = new FlowUpdater.FlowUpdaterBuilder()
                .withUpdaterOptions(options)
                // add all arguments you need
                .build();
    }
}
```
That's all! Enjoy using **FlowUpdater**!