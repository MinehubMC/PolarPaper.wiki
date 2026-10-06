Save a polar world in the same place it was loaded from
```
World world = ...
Polar.saveWorld(world);
```

Save a polar world somewhere else
```
World world = ...
PolarSource newSource = ... // could be a file source, a byte source or anything
Polar.saveWorld(world, );
```