# Voxtype Feature Summary

## What was done

Switched voxtype from **Whisper `small.en` on CPU** to **Parakeet-TDT on NVIDIA GPU (T1000)** to offload transcription from CPU to GPU.

## Changes to system config (`~/.config/voxtype/config.toml`)

1. Switched backend to ONNX (via `sudo voxtype setup onnx --enable`)
2. Added `engine = "parakeet"` at top of config
3. Added `[parakeet]` section with `model = "parakeet-tdt-0.6b-v3-int8"`
4. Whisper model kept as `model = "small.en"` (fallback / unchanged)
5. Downloaded Parakeet model: `parakeet-tdt-0.6b-v3-int8` (~670MB quantized)
6. Restarted daemon — now active, ~1GB VRAM used on T1000

## Hotkey (unchanged)

- `Super + Ctrl + X` → `voxtype record toggle` (Hyprland binds.lua)
- Daemon internal hotkey: `F9` (push-to-talk)

## New toggle script (`~/.local/bin/voxtype-toggle`)

Stops voxtype to free ~1GB VRAM before gaming, starts it again after.

```
voxtype-toggle   # running → stops it
voxtype-toggle   # stopped → starts it
```

Sends desktop notification on each state change.

## Backup / reference setup synced to

`~/Desktop/space/walker-omarch-setup/`
- `config/voxtype/config.toml`
- `local/bin/voxtype-toggle`

## To revert to Whisper

Remove `engine = "parakeet"` and `[parakeet]` section, ensure `model = "small.en"`, switch backend back via `voxtype setup onnx`, then restart.
