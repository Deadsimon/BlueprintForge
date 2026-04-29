# BlueprintForge

A Space Engineers blueprint toolkit:

- **Model → Blueprint** — convert STL, OBJ, PLY, or MWM 3D models into SE blueprints with configurable resolution, hollowing, armor type, skin, and color.
- **Blueprint Minifier** — reduce existing blueprint block counts via compound-armor tiling (Armor Ramp Compendium support optional). Lowers PCU and physics cost without changing the visible silhouette.

Both tools share a live before/after preview with a draggable cutaway slider so you can verify interior coverage before saving.

## Download

Grab the latest **`BlueprintForge.exe`** from the [Releases page](https://github.com/Deadsimon/BlueprintForge/releases).

It's a single self-contained Windows executable — no installer, no Python required. Double-click to run.

> First launch is slower while Windows verifies the unsigned binary; subsequent launches start in a few seconds.

## What's in this repo

This repo only ships release binaries — the source lives in a separate repository.

## Requirements

- Windows 10 / 11 (x64)
- A GPU with OpenGL 3.3 support (any GPU from the last decade)

## License

Releases are distributed for personal use with Space Engineers blueprints. Bundled third-party libraries retain their own licenses (numpy, scipy, imgui-bundle, glfw, PyOpenGL, Pillow, numba, llvmlite, DejaVu Sans).
