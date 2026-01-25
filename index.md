---
layout: default
title: Getting Started
nav_order: 1
---

# Getting Started

Nexus Graph is an **Architecture Guard** for your Unity project. Unlike standard reference finders, it focuses on the *structure* of your project, helping you enforce clean architecture and prevent "spaghetti code".

## Core Concepts

### 1. The Graph
Everything in your project is a **Node**.
- **Scripts**: C# logic.
- **Assets**: Scenes, Prefabs, Data.
- **Edges**: The dependencies between them (A uses B).

### 2. The Rules
You define what is "Legal".
- *Good*: UI depends on GameLogic.
- *Bad*: GameLogic depends on UI.

### 3. The Guard
The tool actively protects your project:
- **Visualizer**: Shows you the mess.
- **SaveGuard**: Stops you from making it worse.
- **CI/CD Runner**: Stops the team from breaking the build.

## Workflow Overview

1. **Visualize**: Launch the graph to see your current architecture.
2. **Analyze**: Use "Heatmaps" and "Cycle Detection" to find hot spots.
3. **Protect**: Enable "SaveGuard" to prevent future violations.
4. **Automate**: Set up the **Headless Runner** on your build machine (Jenkins/GitHub Actions).

## Next Steps
- [Installation](./docs/installation.html)
- [Quick Start Guide](./docs/quick-start.html)
- [Architecture Guard Features](./docs/features/architecture-guard.html)
