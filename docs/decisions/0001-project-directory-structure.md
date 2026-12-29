# Project Directory Structure

Status: Proposed

## Decision

Use a single Vite application at the repository root. Keep domain data,
editor state, Three.js rendering, user workflows, authored assets, source
floor plans, and verification separated by clear module interfaces.

Do not introduce a monorepo until a separate application or reusable package
has a concrete requirement.

The directories in this document are planned. Create each directory only when
its first real file is needed.

## Planned Structure

```text
tod-home-design/
├─ AGENTS.md
├─ .agents/skills/                 # Project-level skills only
├─ docs/
│  ├─ decisions/                   # Architecture and data-format decisions
│  ├─ floorplans/                  # Floor-plan analysis and dimension notes
│  ├─ references/                  # Mobbin and visual-reference notes
│  └─ product/                     # Product scope and user workflows
│
├─ inputs/
│  └─ floorplans/
│     ├─ raw/                      # Original images, video, and PDF files
│     ├─ calibrated/               # Scale-corrected floor-plan sources
│     └─ metadata/                 # Dimensions, labels, and property notes
│
├─ assets-src/                     # Editable source assets
│  ├─ blender/
│  │  ├─ scenes/                   # Complete apartment and room scenes
│  │  ├─ props/                    # Furniture, lights, doors, and windows
│  │  ├─ materials/                # Reusable material sources
│  │  └─ renders/                  # High-quality Blender renders
│  ├─ textures/                    # Original PBR texture sources
│  └─ models/                      # Unoptimized and unexported model sources
│
├─ public/                         # Runtime assets loaded by the browser
│  ├─ models/furniture/            # Optimized furniture GLB files
│  ├─ models/architecture/         # Doors, windows, stairs, and fixtures
│  ├─ materials/                   # Compressed runtime textures
│  ├─ environments/                # HDRI and environment assets
│  └─ thumbnails/                  # Furniture and material thumbnails
│
├─ scripts/
│  ├─ blender/                     # Headless import, export, and render jobs
│  ├─ assets/                      # GLB compression and thumbnail generation
│  └─ verify/                      # Data and asset integrity checks
│
├─ src/
│  ├─ app/                         # Bootstrap, routes, and global providers
│  ├─ domain/                      # Pure TypeScript; no React or Three.js
│  │  ├─ floorplan/                # Rooms, walls, openings, and dimensions
│  │  ├─ scene/                    # Persisted scene document
│  │  ├─ furniture/                # Furniture instances and specifications
│  │  ├─ materials/                # Material definitions and references
│  │  ├─ lighting/                 # Light definitions and presets
│  │  └─ units/                    # Millimetres, metres, scale, and coordinates
│  ├─ editor/                      # Editing state; never stores Three.js objects
│  │  ├─ state/
│  │  ├─ commands/                 # Add, move, delete, and material changes
│  │  ├─ history/                  # Undo, redo, and project snapshots
│  │  └─ selection/                # Selected rooms, furniture, and lights
│  ├─ scene/                       # Domain-to-Three.js adapter layer
│  │  ├─ runtime/                  # Canvas, render loop, and performance
│  │  ├─ architecture/             # Floors, walls, doors, and windows
│  │  ├─ furniture/
│  │  ├─ lighting/
│  │  ├─ materials/
│  │  └─ controls/                 # Orbit, tour, camera, and collision controls
│  ├─ features/
│  │  ├─ floorplan-import/
│  │  ├─ floorplan-editor/
│  │  ├─ layout-editor/
│  │  ├─ furniture-library/
│  │  ├─ material-library/
│  │  ├─ lighting-editor/
│  │  ├─ camera-tour/
│  │  ├─ project-persistence/
│  │  └─ export/
│  ├─ ui/                          # Reusable controls and design-system pieces
│  ├─ data/                        # Furniture, material, and light catalogs
│  ├─ workers/                     # Image parsing and geometry jobs
│  └─ main.tsx
│
└─ tests/
   ├─ e2e/                         # Playwright workflows
   ├─ fixtures/                    # Sample floor plans and scene data
   └─ visual/                      # Fixed-camera dream-loop captures
```

## Module Boundaries

- `src/domain` owns schemas, invariants, units, and scene rules. It must not
  import React, Three.js, or browser-only rendering code.
- `src/scene` translates domain data into Three.js objects. Three.js objects
  are not the source of truth.
- `src/editor` stores commands, selection, and history by stable object ID. It
  must not retain direct references to Three.js meshes.
- `src/features` coordinates user workflows across domain, editor, scene, and
  UI modules.
- Domain data uses integer millimetres. The rendering adapter converts to
  metres for Three.js.
- `inputs/` stores source floor plans, `assets-src/` stores editable assets,
  and `public/` contains only optimized runtime assets.
- Blender produces source models and final renders offline. Optimized GLB
  files and runtime textures are consumed by Three.js in the browser.

## Initial Scope

The first implementation should create only:

- Git and Vite/React/TypeScript project setup
- `src/domain`
- `src/scene`
- `src/editor`
- `src/features/floorplan-import`
- `inputs/floorplans`
- `tests`

Create the remaining directories when their corresponding feature begins.
