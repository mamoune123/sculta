# Procedural tree

A deciduous tree built entirely in Sculta-Pipe: a revolved trunk, tapered limbs and buttress roots swept along bezier curves, and a canopy of instanced leaf clumps. Coordinates are metres, Z-up. `rand()` is a pure hash, so the script rebuilds the same tree every time.

The scene is a group of watertight solids (`tree/wood`, `tree/leaves`, `tree/ground`), not one booleaned mesh. Limbs are socketed into the trunk and leaves sit on the limbs, so craftsmanship lint reports those overlaps. `--strict` still passes: every solid is closed (`WT=ok`, `NM=0`, `B=0`).

## Rebuild

From a native `sculta` binary (`cargo build -p sculta-cli`):

```sh
sculta eval --strict --scene \
  --out examples/tree/tree.glb \
  --render examples/tree/preview-iso.png --view iso --size 1024 \
  examples/tree/tree.sculta

sculta render --scene --view front --size 1024 \
  --out examples/tree/preview-front.png examples/tree/tree.sculta

sculta render --scene --view quad --size 1024 \
  --out examples/tree/preview-quad.png examples/tree/tree.sculta

sculta eval --strict --scene --out examples/tree/tree.obj examples/tree/tree.sculta
```

`--scene` is required. Without it, only the last part is exported.

## Files

| File | What it is |
| --- | --- |
| `tree.sculta` | Source. Trunk, limb, root, and leaf prototypes, placed with `inst()`. |
| `tree.glb` | glTF 2.0, Y-up. Nine shared meshes under a `tree` group: trunk, 13 limbs, 5 roots, 73 leaf clumps, soil, and ground. |
| `tree.obj` | Same scene as named `o` objects, in model metres. |
| `preview-front.png` | Front studio preview. |
| `preview-iso.png` | Three-quarter studio preview. |
| `preview-quad.png` | Front, right, top, and isometric. |

![Three-quarter view](preview-iso.png)
