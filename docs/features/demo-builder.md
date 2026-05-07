---
layout: default
title: Automated Demo Builder
parent: Features
nav_order: 3
---

# Automated Demo Builder

The **Demo Scene Architect** is a utility designed to help you stress-test the analyzer and your project's performance limits.

## Available Scenarios

### 1. The Polygon Nightmare
Generates a scene with hundreds of high-poly spheres. Use this to verify that your **Vertex Limit** thresholds are working correctly and to see the Heatmap in action.

### 2. Lighting Hell
Creates a scene with 150+ point lights. This will trigger a "Critical" risk level and help you test your project's lighting performance on target hardware.

### 3. Texture Bloat
Generates a scene referencing multiple 4K textures. Ideal for testing the **Build Size Forecaster** and identifying memory leaks.

### 4. Ultimate Mess
A combination of all stress tests. Not recommended for mobile hardware!

## Why use this?
Before setting your project's hard limits in `AnalysisSettings`, use the Demo Builder to find the "breaking point" of your target device. This data allows you to set realistic, enforceable thresholds for your art team.
