## Loading a world once
Load world from /plugins/polarpaper/epicworld.polar
```
PolarSource source = Polar.getDefaultFolderSource("epicworld");
Polar.createWorld(source, "epicworld");
```

Load world from custom path
```
PolarSource source = new FilePolarSource(Path.of("/super/cool/path"));
Polar.createWorld(source, "epicworld");
```

Load world from byte array
```
PolarSource source = new BytesPolarSource(bytes);
Polar.createWorld(source, "epicworld");
```

## Loading a world multiple times
If you are loading a particular world once, use the above methods. (It skips holding data temporarily, meaning a smaller GC hit)

However, if you are loading the same world many times (e.g. resetting for minigames) it is likely more efficient to read the PolarWorld object first, then create the world from that.

This means less reads from disk, and means it doesn't spend CPU and memory to interpret the same file multiple times

Load the same world multiple times efficiently
```
PolarSource source = ...;
PolarWorld polarWorld;
try {
    polarWorld = new PolarReader().read(source);
} catch (IOException e) {
    throw new RuntimeException(e);
}
Polar.createWorld(polarWorld, "epicworld1");
Polar.createWorld(polarWorld, "epicworld2");
// world is only read from disk once, but loaded into two worlds!
```

Load the same world multiple times efficiently async
```
PolarSource source = ...;
CompletableFuture.supplyAsync(() -> {
    try {
        return new PolarReader().read(source);
    } catch (IOException e) {
        throw new RuntimeException(e);
    }
})
        .thenAccept(polarWorld -> {
            Polar.createWorld(polarWorld, "epicworld1");
            Polar.createWorld(polarWorld, "epicworld2");
        })
        .exceptionally(e -> {
            e.printStackTrace();
            // handle the exception
            return null;
        });
```