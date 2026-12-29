# Project Agent Instructions

## Scope

- This repository is a browser-based 3D home-design app. The editable source of truth should be structured room, wall, opening, furniture, material, and light data. Blender is an offline asset-authoring and rendering tool, not the runtime editor.
- Keep all reusable skills inside this repository at `.agents/skills/`.
- Do not install or update project skills in global or user-level locations such as `~/.agents/skills`, `~/.codex/skills`, or `C:\Users\Luke\.agents\skills`.
- Read the narrowest matching project skill before implementing a 3D, Blender, or visual-review task.

## Installed 3D Interaction Skills

- `3d-virtual-tour`: primary reference for room navigation, floor-plan navigation, authored camera paths, orbit inspection, and camera-control handoffs.
- `3d-floorplan-intro`: optional architectural reveal that turns a floor plan into a live 3D scene.
- `3d-orbit-inspect-demo`: use for inspecting one furniture piece, joinery item, or object, not for walking through a whole home.
- `light-a-threejs-workspace`: use for real-scale interior lighting, window light, shadows, material readability, and lighting presets.
- `3d-realism-with-dream-loop`: use as the visual self-check workflow for 3D and WebGL work.

## Blender Skills

Use the Blender skills for offline scene preparation, asset production, validation, and final rendering. Start with `blender-core`.

- Scene and modeling: `blender-scene-setup`, `blender-hardsurface-modeling`, `blender-geometry-nodes`
- Materials and baking: `blender-pbr-materials`, `blender-texture-baking`
- Presentation: `blender-camera-framing`, `blender-lighting-lookdev`, `blender-rendering`
- Delivery: `blender-game-optimization`, `blender-export-pipelines`, `blender-asset-qa`
- Captured-space input: `blender-gaussian-splats`

Before using the headless Blender runner, verify that Blender 5.2 LTS or 5.3 is installed and that `BLENDER_EXE` points to the intended executable when multiple versions exist.

## Visual Self-Check

- Use `3d-realism-with-dream-loop` whenever a task changes a 3D view, material, lighting, floor-plan presentation, or interactive spatial UI.
- Keep Dream Loop working data under `.dream-loop/`. This directory must remain untracked.
- Fix the capture camera and viewport size between rounds. Compare before and after at the same camera, state, and pixel ratio.
- Score the relevant house views with L/G/M/F/C: lighting, grounding and shadows, materials, form, and composition.
- Use a fresh judge that did not implement the change. Do not let the builder score its own work.
- Stop when the agreed score is met or when repeated rounds plateau. Report the remaining faults instead of claiming realism that the screenshots do not support.

## Aesthetic Reference Library

- Use [Mobbin](https://mobbin.com/) as the product and interface pattern reference library for layout, navigation, controls, onboarding, and interaction conventions.
- Treat Mobbin as a reference source, not a source of assets to copy. Do not reproduce protected screens, branding, illustrations, or proprietary flows.
- Record the specific reference pattern and why it applies in the implementation notes or review. Do not copy an entire design without a project-specific reason.

## Runtime Direction

- Prefer Three.js and React Three Fiber for the browser editor unless an existing architecture decision says otherwise.
- Use glTF/GLB for portable furniture and scene assets.
- Keep editable scene metadata separate from meshes so walls, openings, room boundaries, furniture transforms, materials, and lights remain programmable.
- Treat photogrammetry, Gaussian splats, and ordinary room video as visual capture inputs. Do not present them as dimensionally accurate editable walls without calibration and user confirmation.
