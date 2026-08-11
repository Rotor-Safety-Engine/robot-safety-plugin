# Robot Safety Plugin

A **plug-and-play safety layer** for robots and cobots. Drop-in collision detection, force limiting, and motion validation — works with any robot stack, any VLA model.

> Compatible with ROS, MoveIt, custom controllers, and VLA models like Google Gemini Robotics ER 2.

## What it does

- **Real-time collision detection** — catch unsafe motions before they execute
- **Force & pressure limiting** — keep contact forces within ISO/TS 15066 Annex A limits
- **Dynamic contact area** — accurate force-to-pressure conversion based on geometry and angle
- **Multi-layer safety** — kinematic limits → dynamic limits → energy boundary → risk grading
- **Zero dependencies** — single file, pure Python, runs on edge devices

## Why you need a safety plugin

VLA models (Vision-Language-Action) like **Google Gemini Robotics ER 2** excel at task planning and semantic understanding. But probabilistic reasoning has inherent limits in safety-critical scenarios:

- Neural network judgments are statistical, not deterministic
- Sub-second latency is too slow for physical interception
- Cloud dependency means no safety when network goes down

A dedicated **safety plugin** fills the gap — providing a deterministic physical safety layer that runs alongside your VLA model.

## How it works

```
  VLA Model / Controller
           │
     action command
           ▼
  ┌──────────────────┐
  │  Safety Plugin   │ ← physics-based validation
  │  (this repo)     │
  └────────┬─────────┘
           │
    PASS / BLOCK
           │
           ▼
     Robot Execution
```

The safety plugin sits between your planner/controller and the robot, checking every action against physical constraints before it executes.

## Use Cases

- **Collaborative robots (cobots)** — human-robot shared workspace safety
- **Humanoid robots** — full-body motion safety validation
- **Industrial robot cells** — speed and force monitoring
- **VLA model safety wrapper** — add physical safety to any VLA output
- **Simulation → real-world transfer** — ensure sim-to-real safety

## Features

| Feature | Details |
|---------|---------|
| Collision detection | Force, impulse, energy, pressure — multi-dimensional |
| Body region mapping | Head, chest, arms, hands, legs, fingers |
| Dynamic contact area | Shape-aware, angle-aware contact area calculation |
| 7-level risk grading | from safe → critical, with recommended actions |
| Real-time performance | < 100μs per check, 86,000+ checks/sec |
| Edge deployment | Runs on Raspberry Pi, Jetson, any CPU |
| Offline capable | No cloud, no network required |

## Google ER 2 Compatibility

If you're building on **Google Gemini Robotics ER 2** or similar VLA models, this safety plugin gives you:

- **Deterministic safety** — complement probabilistic reasoning with hard physics constraints
- **Sub-millisecond response** — fill the latency gap between VLA decisions and physical execution
- **Offline fallback** — keep safety running even when the cloud API is unavailable
- **Minimal integration** — wrap your VLA output with one function call

> **ER 2 + Safety Plugin = safe embodied intelligence**
>
> ER 2 decides *what* to do. The safety plugin decides *whether it's safe to do it*.
> Together they form a complete, production-ready robot safety stack.

## Quick Start

```bash
pip install rotor-safety-engine
```

```python
from safety_engine import SafetyEngine

engine = SafetyEngine()

result = engine.check_action(
    action_type="move",
    force=50.0,
    velocity=1.5,
    object_type="human_arm",
    contact_area=0.005,
)

print(result.risk_level)  # low / medium / high / critical
print(result.safe)        # True / False
```

## Engine Reference

The full engine is maintained in the main repository:

→ **[Rotor Safety Engine](https://github.com/Rotor-Safety-Engine/safety-engine)**

This plugin repository is a landing page and integration guide. For source code, API reference, and examples, visit the main repo.

## Integration Patterns

### As a ROS node
Wrap the engine in a ROS node that subscribes to `joint_trajectory` and publishes `safety_status`.

### As a MoveIt collision plugin
Register as a collision checker plugin in the MoveIt planning scene.

### As a VLA output wrapper
Intercept VLA model action outputs, validate, then pass to the controller.

### As a standalone safety monitor
Run alongside existing control stack, independent monitoring with emergency stop capability.

## License

MIT License. See [LICENSE](LICENSE) for details.

*Safety-critical systems require thorough testing and validation. This software is provided as-is, use at your own risk.*
