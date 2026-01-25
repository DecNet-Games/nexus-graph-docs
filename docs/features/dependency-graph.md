---
layout: default
title: Dependency Graph
parent: Features
---

# Dependency Graph

The Dependency Graph is the visual heart of Nexus Graph. It provides a node-based view of how your project's assets relate to one another.

## What is tracked?
The scanner analyzes:
1. **Assemblies**: `.asmdef` files and their references.
2. **Scripts**: C# `MonoBehaviour`, `ScriptableObject`, and plain classes.
3. **Assets**: Scenes, Prefabs, Materials, Shaders, and Textures.
4. **Addressables**: If installed, Addressable assets are specially marked.

## The Visualization
The graph helps you spot specific patterns:
- **Spaghetti Code**: A messy web of connections indicating high coupling.
- **Orphans**: Isolated nodes with no connections (potentially unused).
- **Hubs**: Nodes with many incoming connections (High "Fan-In"), which are critical to the system.

### Interaction
- **Isolate Chain**: Right-click any node and select "Isolate Dependency Chain" to hide everything except the selected node and its direct dependencies/users. This is useful for focusing on a specific subsystem.
- **Reset**: Context menu -> "Reset Isolation" to view the full graph.

## Heatmap Mode
Toggle the **Heatmap** from the toolbar to visualize "Asset Weight".
- **Thick Borders**: Indicate high usage (Many other assets depend on this).
- **Yellow Color**: Indicates "Hot" assets (referenced by >10 other assets).
These assets are risky to change because breaking them affects many parts of your project.

## Finding Unused Assets
Nexus Graph can help identify junk in your project.
1. The tool calculates which assets have **0 references** (Fan-In = 0).
2. It filters out "Roots" (like Scenes, Addressables, and Resources which are implicitly used).
3. Any remaining unreferenced assets are likely unused.

*The tool provides an option to move these assets to a `_Unused_Junk` folder for safe verification before deletion.*
