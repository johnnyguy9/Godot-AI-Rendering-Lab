# Godot AI Rendering Lab

Godot 4 simulation of autonomous inspection agents in a procedurally built scene. Three agents patrol, detect sensor beacons inside a field-of-view cone, steer around assets and each other, and report every decision through signals to a live HUD. The whole scene, including geometry, materials, and lighting, is constructed in GDScript at startup.

**Stack:** Godot 4.6 (Forward+), GDScript, no plugins, no imported assets.

```bash
godot --path .                      # run
godot --headless --path . --quit    # boot check without a window
```

Controls: `F3` toggles the HUD, `C` cycles three review cameras, `R` resets the simulation.

## Architecture

```mermaid
flowchart TD
    main[Main: environment, lighting, camera, lifecycle] --> env[SimulationEnvironment]
    main --> dir[SimulationDirector]
    main --> hud[DebugHud]
    dir -->|spawns and seeds| agent[AutonomousAgent x 3]
    agent -->|query_beacon_in_fov, obstacles, bounds| env
    agent -. transitioned .-> dir
    agent -. perception_locked .-> dir
    agent -. vector_evaluated .-> dir
    dir -. metrics_changed .-> hud
    dir -. event_logged .-> hud
```

Dashed edges are signals. Agents never reference the director or the HUD. They emit `transitioned`, `perception_locked`, and `vector_evaluated`, the director aggregates those into a metrics snapshot, and the HUD renders the snapshot. Any consumer, for example a JSON recorder, can subscribe to the same signals without changes to agent code.

| Script | Role |
| --- | --- |
| `scripts/main.gd` | World environment, key and fill lights, camera modes, reset |
| `scripts/simulation_environment.gd` | Procedural floor, grid, assets, and beacons. Navigability queries, bounds clamping, FOV query, rubric loading |
| `scripts/autonomous_agent.gd` | State machine, perception scan, steering, per-agent visuals (body, FOV mesh, state ring) |
| `scripts/simulation_director.gd` | Agent spawning with fixed seeds, signal aggregation, metrics |
| `scripts/debug_hud.gd` | Runtime overlay built in code |

## Behavior

### State machine

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Patrol: route seeded at spawn, then idle duration elapsed
    Patrol --> Seek: beacon locked in FOV
    Patrol --> Idle: waypoint reached or boundary correction
    Seek --> Idle: beacon reached, seek timeout, or boundary correction
```

Every transition carries a reason string and is emitted as a signal, so the HUD event log and the console show why an agent changed state, not just that it did.

### Perception

Every 0.55 seconds a patrolling agent scans a 78 degree cone out to 11.5 meters. A beacon qualifies when it is off cooldown, inside the radius, and within half the cone angle of the agent's forward vector on the ground plane. Candidates are ranked by

```
score = priority + (1 - distance / scan_radius) + small random term
```

and the winner goes on a 5.5 second cooldown, which stops several agents from locking the same beacon at once.

### Steering

Movement is a normalized blend of four vectors:

| Term | Weight | Source |
| --- | --- | --- |
| Desired direction | 1.00 | Unit vector to the current target |
| Obstacle avoidance | 1.25 | Repulsion from each asset inside its radius plus clearance, stronger when closer |
| Peer separation | 0.86 | Repulsion from agents within about 2 meters |
| Boundary bias | 0.78 | Inward push inside a 2.2 meter band at the arena edge |

The step is capped at the remaining distance to avoid overshoot, and the result is clamped to the navigable bounds as a last guard. Each evaluation returns the component vectors, the proposed and corrected positions, and a boundary flag. That payload feeds the HUD's latest-steering line.

## Scene and assets

- Assets are built from mesh primitives with a small material vocabulary (roughness, metallic, emission) and registered as obstacles with a radius, so what the agents avoid is exactly what is drawn.
- Beacons are emissive markers with a priority that feeds perception.
- `data/asset_review_rubric.json` defines five weighted review criteria: silhouette readability, material language, navigation affordance, telemetry value, and render budget. Each asset carries a review score, and the HUD shows the mean beside the rubric name, asset count, and beacon count.

## HUD

Three lines update from the director's snapshot: runtime, agent count, transition count, FOV locks, and vector samples. State counts with average distance to target and the latest steering sample. Asset review summary. Below them, a rolling event log.

## Determinism

Each agent owns a `RandomNumberGenerator` seeded with a fixed value at spawn, and agents step in `_physics_process` at the fixed physics tick. Beacon cooldowns tick in `_process` with frame time, so runs are closely repeatable but not guaranteed identical.

## Next steps

- Headless scenario runner that records the signal stream to JSON for regression comparison
- Navigation mesh for denser layouts
- Behavior tree alongside the state machine, reusing the perception and steering functions
- Imported GLB assets with collision metadata driving the obstacle registry

More detail in [docs/TECHNICAL_REVIEW.md](docs/TECHNICAL_REVIEW.md).

## License

MIT. See [LICENSE](LICENSE).
