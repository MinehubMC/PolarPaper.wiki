## Paste a schematic
Paste a polar world into a world (like a WorldEdit schematic)
```java
PolarSource source = new FilePolarSource(Path.of("./epic/world.polar"));
PolarWorld polarWorld;
try {
    polarWorld = new PolarReader().read(source);
} catch (IOException e) {
    throw new RuntimeException(e);
}
Vector3i offset = new Vector3i(x, y, z);
Setter setter = new Setter.World(player.getWorld());
Schematic.paste(polarWorld, setter, offset, Rotation.CLOCKWISE_90, Schematic.IgnoreAir.ALL);
```

