# Test town

Painterly 1700s fishing town. Authored in Blender 4.0, meters, Z up.

| Path | What it is |
|---|---|
| [`scene/test_town.blend`](scene/test_town.blend) | The whole town: geometry, materials, lights, fog, sky and nine cameras. One collection per kind |
| [`scene/characters.blend`](scene/characters.blend) | The 20 townspeople, rigged, with materials. One collection per person |
| [`models/`](models/) | One `.fbx` per unique mesh, by kind. UV map `uv`, vertex colors `tint` |
| [`models/characters/`](models/characters/) | One rigged `.fbx` per townsperson, in the rest pose. 66 bones, the same names on all, at most 4 weights per vertex |
| [`textures/`](textures/) | Shared tiling color maps. `<name>_n.png` is the normal map |

Placement, tint and texture mixing live in the scene. An `.fbx` holds the mesh, its UVs, vertex colors and material names, at its own origin.

The townspeople are not placed in `test_town.blend`. They have no animation clips.
