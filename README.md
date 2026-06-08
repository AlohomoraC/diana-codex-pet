# Diana Codex Pet

Diana is a custom companion pet for the Codex desktop app: a little girl in blue clothes with idle daydreaming and dance animations.

![Diana spritesheet](spritesheet.png)

## Files

- `pet.json`: Codex pet manifest.
- `spritesheet.png`: Source spritesheet, `1536x1872`, arranged as `8 columns x 9 rows`.
- `spritesheet.webp`: Optimized copy of the spritesheet.

## Install

Copy this folder into your Codex pets directory:

```bash
mkdir -p ~/.codex/pets
cp -R diana-codex-pet ~/.codex/pets/diana
```

Then restart Codex and select Diana from the avatar or pet settings.

## State Map

The spritesheet uses the standard Codex pet atlas layout. Each frame is `192x208`.

| Row | State | Notes |
| --- | --- | --- |
| 0 | `idle` | Default calm animation. |
| 1 | `running-right` | Dragging or moving right. |
| 2 | `running-left` | Dragging or moving left. |
| 3 | `waving` | Greeting-style animation. |
| 4 | `jumping` | Diana's dance animation. |
| 5 | `failed` | Failure or blocked state. |
| 6 | `waiting` | Waiting for user input or approval. |
| 7 | `running` | Codex is working. |
| 8 | `review` | Ready or review state. |

Note: Codex currently triggers the dance through the built-in `jumping` state, commonly on hover.

## Compatibility Notes

This repository preserves Diana as currently used locally:

- The `waving` row is intentionally empty in this version.
- The `jumping` row contains an 8-frame dance strip, but current Codex desktop builds play only the first 5 frames for the built-in `jumping` state.
- `pet.json` points to `spritesheet.png`; `spritesheet.webp` is included as an optimized companion asset.

## License

Licensed under CC BY 4.0. See [LICENSE](LICENSE).
