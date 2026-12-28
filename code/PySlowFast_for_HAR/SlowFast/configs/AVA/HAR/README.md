# Configuration Files

Some files cover several models. Change these values to get the model you need:

| Model | File | `MODEL.ARCH` | `NONLOCAL.LOCATION` | `DATA.NUM_FRAMES` | `DATA.SAMPLING_RATE` |
|---|---|---|---|---:|---:|
| Slow 8×8 | `SLOW.yaml` | `slow` | off | 8 | 8 |
| Slow 4×16 | `SLOW.yaml` | `slow` | off | 4 | 16 |
| C2D 8×8 | `SLOW.yaml` | `c2d` | off | 8 | 8 |
| C2D NLN 8×8 | `SLOW.yaml` | `c2d` | NLN | 8 | 8 |
| I3D 8×8 | `SLOW.yaml` | `i3d` | off | 8 | 8 |
| I3D NLN 8×8 | `I3D_NLN_8x8_R50.yaml` | `i3d` | NLN | 8 | 8 |
| SlowFast 8×8 | `SLOWFAST.yaml` | `slowfast` | off | 8 | 8 |
| SlowFast 4×16 | `SLOWFAST.yaml` | `slowfast` | off | 4 | 16 |

The MViT and X3D models have their own files, with no changes needed to these values.

For `SLOW.yaml`, the values of `NONLOCAL.LOCATION` are:

```yaml
LOCATION: [[[]], [[]], [[]], [[]]]              # off
LOCATION: [[[]], [[1, 3]], [[1, 3, 5]], [[]]]   # NLN
```

In all files, also change the paths (`CHECKPOINT_FILE_PATH`, `OUTPUT_DIR`, and the `AVA` folders) and `NUM_GPUS` to your own.
