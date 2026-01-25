---
layout: default
title: Home
nav_order: 1
has_children: false
--

# Nexus Graph Documentation

**Nexus Graph** is the Architecture Guard for your Unity project. It helps you visualize dependencies, detect circular references, and strictly enforce architectural rules (e.g., "Core cannot depend on UI").

<div class="code-example" markdown="1">
**Quick Links**
*   [**Installation**](./docs/installation.html): Get the tool running in 2 minutes.
*   [**Getting Started**](./docs/getting-started.html): Learn the core concepts.
*   [**Features**](./docs/features/index.html): Deep dive into the Dependency Graph and SaveGuard.
</div>

---

## 🚀 Key Features

### [Dependency Visualization](./docs/features/dependency-graph.html)
See your project's spaghetti code before it becomes unmanageable.
- Visual Node Graph
- Heatmaps for "High Impact" assets
- Assembly boundaries

### [Architecture Guard](./docs/features/architecture-guard.html)
Stop bad code from being saved.
- **SaveGuard**: Hooks into `OnWillSaveAssets` to block violations.
- **Strict Mode**: Enforce "Clean Architecture" rules (e.g. Domain -> Infrastructure).

### [Circular Detection](./docs/features/circular-detection.html)
Find and fix `A -> B -> A` loops that cause serialization issues and memory bloat.

---

## 📚 Guides & Workflows

*   [**Mobile Optimization**](./docs/workflows/mobile-projects.html): How to keep your build size low.
*   [**Large Scale Projects**](./docs/workflows/large-projects.html): Setting up CI/CD and Headless Validation.
*   [**FAQ**](./docs/faq.html): Common questions.

---

## Support
Found a bug? [Open an Issue](https://github.com/AnshSinghRajput099/Nexus-Graph---Unity-Architecture-Guard/issues).
