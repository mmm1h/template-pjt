# Godot 4.x .NET Template

Clean Godot 4.6.x .NET project scaffold for team collaboration and fast new-project setup.

Start from `res://scenes/main/main.tscn`. The template intentionally contains no gameplay C# code or runtime framework.

This template separates Godot `.tscn` files by intent:

- `scenes/` stores runnable composition roots such as the main entry scene, levels, and test scenes.
- `prefabs/` stores reusable `PackedScene` assets that are instanced by other scenes.

## Requirements

- Godot 4.6.x .NET editor.
- .NET SDK that can build `net10.0`.
- Git LFS for binary art, audio, font, and 3D assets.

This template does not include `global.json`; it avoids pinning a local .NET SDK version so new machines do not trip over missing SDKs. The Godot SDK version remains declared in `Game.csproj`.

## First Run

1. Open the project folder with the Godot .NET editor.
2. Confirm the main scene is `res://scenes/main/main.tscn`.
3. Run `dotnet build Game.csproj`.
4. If the Godot executable is available in `PATH`, optionally run `godot --headless --path . --quit`.

## Template Docs

- `docs/project_template_guide.md`: directory, naming, scene/prefab, input, and Git rules.
- `docs/new_project_checklist.md`: checklist for turning this template into a real project.
- `docs/source_backed_decisions.md`: source-backed notes for the included engineering defaults.
