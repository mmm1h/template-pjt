# Godot 4.x .NET Project Template Guide

This template targets Godot 4.6.x .NET and keeps gameplay code out of the initial scaffold.

## Directory Rules

- `assets/` stores imported art, audio, fonts, and shared external assets.
- `scenes/` stores Godot scene files and reusable scene prefabs.
- `scripts/` is reserved for C# code owned by the programming team.
- `data/` stores designer-owned tables, localization files, and data resources.
- `docs/` and `art_source/` include `.gdignore` so Godot does not import them.
- Avoid putting scripts in `assets/`, raw art in `scenes/`, or logic data in scene nodes.

## Main Scene Contract

`res://scenes/main/main.tscn` is the single runtime entry point.

- `Runtime/Services` is an empty slot for future CTO-owned services.
- `WorldRoot` owns level, entity, VFX, and debug runtime nodes.
- `UIRoot` is a `CanvasLayer` with stable UI layering.
- `AudioRoot` and `CameraRoot` are mounting zones, not architecture decisions.

## Naming Rules

| Target | Rule | Example |
|---|---|---|
| Folders | `snake_case` | `scenes/main/` |
| Scene files | `snake_case` | `main_menu.tscn` |
| Resource files | `snake_case` | `player_config.tres` |
| Art/audio files | `snake_case` | `ui_button_click.wav` |
| Godot nodes | `PascalCase` | `WorldRoot` |
| C# files | `PascalCase` | `PlayerController.cs` |
| C# types/methods/properties | `PascalCase` | `PlayerController` |
| C# locals/parameters | `camelCase` | `moveSpeed` |
| C# private fields | `_camelCase` | `_moveSpeed` |

## Git Rules

- Commit `project.godot`, `.sln`, `.csproj`, `.gitattributes`, scenes, resources, and source assets.
- Ignore `.godot/`, `*.translation`, `bin/`, `obj/`, and IDE state.
- Use Git LFS for heavy binary assets from the first commit.
- Treat `project.godot` as a high-conflict file and review setting changes carefully.
