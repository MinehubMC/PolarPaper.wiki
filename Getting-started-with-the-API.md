## Add the dependency
Add to your plugin's `build.gradle.kts`
```kts
repositories {
    maven("https://repo.minehub.live/releases")
}
dependencies {
    compileOnly("live.minehub:polarpaper:<latest version>")
}
```

Or Maven...
```
<dependency>
    <groupId>live.minehub</groupId>
    <artifactId>polarpaper</artifactId>
    <version>LATEST VERSION</version>
</dependency>
```

## Add plugin dependency
Remember to make your plugin depend on `polarpaper`
in plugin.yml
```yml
depend:
  - polarpaper
```

or in paper-plugin.yml
```
dependencies:
  server:
    polarpaper:
      load: BEFORE
      required: true
```

or using [resource-factory](https://github.com/jpenilla/resource-factory) Gradle plugin
```
dependencies {
    server("polarpaper", load = Load.BEFORE, required = true)
}
```

## Using without the plugin (shaded)
If you'd prefer to build Polar into your plugin, there is no need to add as a dependency in Gradle or plugin.yml.

Simply run `PolarPaper.registerEvents();` in your plugin's `onEnable`