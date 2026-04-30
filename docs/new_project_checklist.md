# New Project Checklist

Use this when cloning the template into a real game project.

## Rename Project

- Change `config/name` in `project.godot`.
- Change `project/assembly_name` in `project.godot`.
- Rename `Game.csproj` and `Game.sln` only if you want project-specific filenames.
- If the `.csproj` filename changes, update the `.sln` entry through an IDE or `dotnet sln`.

## Confirm Tooling

- Install Godot 4.6.x .NET.
- Install a .NET SDK that can build `net10.0`.
- Run `git lfs install`.
- Run `dotnet build Game.csproj`.

## Create First Content

- Create the first playable root under `scenes/levels/`.
- Create reusable gameplay objects under `prefabs/entities/`.
- Create UI screens under `prefabs/ui/screens/`.
- Keep the runtime entry point at `res://scenes/main/main.tscn`.
- Mount level instances under `WorldRoot/LevelRoot`.
- Mount entities under `WorldRoot/EntityRoot`.
- Mount UI screens under `UIRoot/ScreenLayer`.

## Import Assets

- Put runtime art, audio, fonts, and shared external assets under `assets/`.
- Put raw working files that Godot should ignore under `art_source/`.
- Commit generated `.import` files.
- Commit generated `.uid` files.
- Keep `.godot/` ignored.

## Before First Commit

- Search for removed legacy scene folders and make sure no old template paths remain.
- Run `dotnet build Game.csproj`.
- Review `project.godot` carefully; it is a common merge-conflict file.
- Check that large binary files are tracked by Git LFS.
