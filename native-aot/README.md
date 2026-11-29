# LLVM-native engine foundation

This subproject uses the native OW compiler and OW Graphics GLFW/OpenGL
backend. It is an independent procedural ECS path, not a port of the
class-based engine API. No JVM is required to run the compiled application.

- 128 lifetime entity IDs, 16 named scenes, active-scene isolation.
- Integer milliworld transforms, velocity, cube rendering components.
- Deterministic 16 ms ticks, capped catch-up and fractional motion remainders.
- Native scene rendering, window events and monotonic frame timing.

Build from this directory after checking out the exact pinned compiler
and Graphics commits in the native ECS workflow:

```sh
ow deps install
bash ../../ow-graphics/native-aot/build.sh ../../ow-lang/target/OwIDE.jar examples/main.ow target/engine-demo
./target/engine-demo
```

This initial subset has fixed-capacity arrays, no entity slot reuse, hierarchy,
rotation, custom component registration, physics, audio, save files, or
general mesh/material rendering. Use bounded game-world coordinates and
velocities; overflow protection and wider numeric types are future work.
