# CyberStreet 3D — Engine Import Guide (Godot 4 · Unity · Unreal 5 · Blender · Three.js)

- **All 30 models** are normalized to real-world meter scale (`max_extent = 1.5m`), centered on X/Z with base aligned to `Y = 0`.
- **Godot 4**: Drop any `.glb` directly into `res://models/`. Embedded PBR textures import automatically.
- **Unity**: Use glTFast (Package Manager) for `.glb` or import `obj/<category>/<slug>/` directly.
- **Unreal Engine 5**: Drag `.glb` into Content Browser (`Import glTF` enabled by default in UE5).
- **Blender / Three.js**: `File -> Import -> glTF 2.0 (.glb)` or load via `GLTFLoader` / `<model-viewer>`.
