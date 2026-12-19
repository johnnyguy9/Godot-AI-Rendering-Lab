# Technical Review Guide

Notes for reading, checking, and extending the simulation.

## Review Checklist

- The project opens directly from `project.godot`.
- The scene builds itself from script-driven components.
- Agents are visible, colored by state, and accompanied by FOV volumes.
- The HUD reports state counts, vector samples, asset scores, and review events.
- Reset and camera-cycle controls work without restarting the editor.
- The console logs FSM transitions and steering vectors.

## Runtime Loop

The simulation follows this order:

1. `Main` configures environment, lights, camera, director, and HUD.
2. `DigitalTwinEnvironment` builds procedural assets and exposes navigability services.
3. `SimulationDirector` spawns agents and aggregates telemetry.
4. Each `AutonomousAgent` advances FSM state in `_physics_process`.
5. The HUD consumes metrics snapshots from the director.

## Asset Evaluation

Assets are evaluated against a rubric:

- Silhouette readability.
- Material language.
- Navigation affordance.
- Telemetry value.
- Render budget awareness.

Assets are meant to be inspectable, navigable, and useful to simulation behavior, not only visible.

## Engineering Extension Points

- Replace the FSM with a behavior tree while keeping the same perception and steering functions.
- Replace procedural boxes with imported GLB assets while preserving obstacle metadata.
- Emit telemetry snapshots to JSON for offline review.
- Add deterministic scenario seeds for regression testing.
- Add camera bookmarks for before/after asset refinement comparisons.
