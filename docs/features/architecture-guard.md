---
layout: default
title: Architecture Guard
parent: Features
---

# Architecture Guard

The **Architecture Guard** is the enforcement system of Nexus Graph. It ensures your Unity project adheres to defined architectural rules, preventing "spaghetti code" and violations of separation of concerns (e.g., Core logic referencing UI).

## How It Works

The Guard operates in two modes:
1. **Passive Validation**: Checks existing code on demand.
2. **Active Protection (SaveGuard)**: Prevents violations from being committed/saved.

## Validation (Passive)

You can run a validation check at any time via the Nexus Graph Window:

1. Open **Nexus Graph** (`Tools > Nexus Graph > Open Architect Guard`).
2. Click the **Check Rules** button in the toolbar.
3. The results panel will display:
   - **✅ Architecture Clean**: No violations found.
   - **⚠️ Violations Found**: A list of broken rules (e.g., `PlayerController -> MainMenuUI : Core cannot depend on UI`).

## SaveGuard (Active)

**SaveGuard** hooks into Unity's `OnWillSaveAssets` pipeline to catch architectural violations *before* they are written to disk.

### Validating on Save
When you attempt to save an asset (Script, Prefab, Scene):
1. SaveGuard quickly scans the dependencies of the asset being saved.
2. It checks these dependencies against the active Rule Set.
3. If a violation is found:
   - **Strict Mode**: The save is **BLOCKED**. An error dialog appears explaining the violation.
   - **Warning Mode**: The save proceeds, but a warning is logged to the Console.

### Configuring SaveGuard
You can toggle features via the menu:
- `Tools > Nexus Graph > Guard > Toggle Save Guard`: Enable/Disable the hook entirely.
- `Tools > Nexus Graph > Guard > Toggle Strict Mode`: Switch between Blocking (Strict) and Warning modes.

> **Note:** SaveGuard is optimized for performance and performs a local check on the saved assets rather than a full project scan.
