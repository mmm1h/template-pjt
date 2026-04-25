# Source-Backed Decisions

This file records why the template includes certain defaults and why some popular template features are intentionally not included.

## Included Defaults

- `scenes/main/main.tscn` remains the single entry point because Godot's scene organization guidance recommends a clear main node that owns the high-level program structure.
- `WorldRoot`, `UIRoot`, `AudioRoot`, and `CameraRoot` follow Godot's recommended pattern of a main scene containing world and GUI roots.
- `scenes/` and `prefabs/` are separated by intent because Godot uses `.tscn` for both runnable scenes and reusable scene instances.
- `1920x1080`, `canvas_items`, and `expand` remain the default display profile because Godot recommends this combination for non-pixel-art desktop games that need multiple aspect ratios.
- `.gdignore` is used for `docs/` and `art_source/` because ignored folders are hidden from Godot import and the FileSystem dock.
- `.import` files are tracked because Godot stores per-asset import configuration in them.
- `.uid` files are tracked because Godot 4.4+ uses them to keep script and shader references stable across moves.
- Git LFS rules cover common binary assets so large art, audio, font, and 3D files do not bloat Git history.
- `.editorconfig` follows Godot C# naming guidance: PascalCase for types and members, camelCase for locals and parameters, and `_camelCase` for private fields.

## Community Template Notes

- Chickensoft GodotGame validates the value of editor config, build checks, SDK version awareness, and optional test tooling for C# projects.
- Maaack's Godot Game Template validates that menus, options, pause, credits, and scene loaders can be useful in a fuller template.
- This template deliberately stays lighter than those projects so it remains a reusable project skeleton rather than a framework.

## Deliberate Non-Additions

- No `global.json`: the local machine currently has .NET 10 SDK only, and pinning a missing SDK would make the template fail before development starts.
- No autoloads: Godot recommends autoloads for isolated globally accessible state, but this template has no real game system that needs one yet.
- No `SceneLoader`, `ServiceLocator`, `EventBus`, or `StateMachine`: these are project-specific architecture decisions.
- No menu or pause system: useful for many games, but too opinionated for a base skeleton.
- No third-party test package: `tests/` exists as a future home, but the template currently validates with `dotnet build`.
- No GitHub Actions: the template remains local-first until a real repository wants CI.

## References

- Godot project organization: https://docs.godotengine.org/en/stable/tutorials/best_practices/project_organization.html
- Godot scene organization: https://docs.godotengine.org/en/stable/tutorials/best_practices/scene_organization.html
- Godot multiple resolutions: https://docs.godotengine.org/en/4.5/tutorials/rendering/multiple_resolutions.html
- Godot version control: https://docs.godotengine.org/en/stable/tutorials/best_practices/version_control_systems.html
- Godot import process: https://docs.godotengine.org/en/stable/tutorials/assets_pipeline/import_process.html
- Godot UID workflow: https://godotengine.org/article/uid-changes-coming-to-godot-4-4/
- Godot C# docs: https://docs.godotengine.org/en/stable/tutorials/scripting/c_sharp/index.html
- Chickensoft GodotGame: https://github.com/chickensoft-games/GodotGame
- Maaack Godot Game Template: https://github.com/Maaack/Godot-Game-Template
