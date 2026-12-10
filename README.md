# Robonix Outdoor Mapping Service

**English** | [简体中文](README.zh-CN.md)

Record outdoor routes while manually driving the robot, turn the survey into a road network, and plan a reference route for Navigation. Scene provides the recording, merge and map selection interface. The service can also record and export gait annotations for a legged robot.

## Build and deploy

Use ROS 2 Humble, colcon and a Robonix runtime with the central `map`, `map_outdoor` and GNSS contracts. The build uses `uv` when available. Otherwise, prepare the ROS-compatible system Python with the required dependencies. `OUTDOOR_MAP_PYTHON` selects the interpreter.

~~~bash
source /opt/ros/humble/setup.bash
bash scripts/build.sh
~~~

The build generates gRPC/MCP bindings and builds the `map` and `gnss` ROS 2 packages. Merge the [deployment example](config/deployment.example.yaml) into the robot's manifest, use a persistent `data_dir`, and point `gnss_provider_id` at the GNSS primitive already running on the robot. See [deployment](docs/deployment.md) for Scene configuration and [new-site setup](docs/new-site.md) for bringing the stack to another site.

## Configure the survey

| Setting | Deployment choice |
| --- | --- |
| `locomotion_mode` | Set `wheeled` for Ranger. Wheel surveys use GNSS inputs and omit gait annotations. For `legged`, provide real gait feedback and its verified `gait.code_map`. A gait annotation describes measured feedback. The chassis and Navigation own their command mapping. |
| `reference_point` | For new Ranger maps, use `base_link` with `localization_provider_id` and an explicit `origin_wgs84` shared with Localization. Mapping waits for localization capture readiness and records the compensated robot pose. |
| Legacy `gnss_antenna` reference | Maps and recordings without a reference field use the antenna convention. Keep follow-up surveys and merges in the same reference frame. Precise conversion requires synchronized historical attitude and the measured lever arm. |
| `seed_example_map` | Set to `false` for field capture. The bundled campus map is intended for demonstration in an empty compatible deployment. |

Wheeled surveys export route quality intervals and an empty gait-interval list. For legged surveys, recover or extend a recording with its saved chassis mode and gait map. If an old recording lacks this metadata, supply a verified `legacy_locomotion_mode` and, when needed, `legacy_gait_code_map` in the capture recovery request.

## Record, save and use a map

1. In Scene, wait for fresh inputs and capture readiness. Start a new recording or extend a compatible loaded map, then drive the route manually.
2. Finish the recording to build the draft. Processing filters isolated jumps and fits a centerline while preserving boundaries from pauses, invalid fixes and genuine measurement gaps.
3. Review and confirm each proposed road connection or overlap. A nearby or crossing pair of roads is only a candidate until confirmed.
4. Save the result under a new map ID and explicitly load it. Loading lets Scene bind the map identity, version and origin to Localization. For a `base_link` map the origin comes from deployment; for a new antenna-reference map it comes from the first usable GNSS fix. Extensions keep the loaded map origin.
5. In Scene, preview a route along the recorded network. Select a goal within 2 m of a measured road. An off-road start requires a suitable road annotated as flat. When Navigation is ready, send the route to the separate execution service.

Raw events and session metadata are under `recordings/<session>/events.jsonl` and `session.json`. Processed tracks are in `processed.json`, and saved maps in `maps/<map_id>/map.json`. To resume an interrupted recording, send `{"action":"recover","session_id":"<id>"}` to `capture`; recovery keeps complete events and ignores a truncated final line. Merge work is capped at two million segment comparisons. If the limit is reached, the raw recordings remain available and the survey can be split into smaller maps.

## Interfaces and local checks

- `robonix/service/map` provides save, load, list, delete and mode over gRPC/MCP, with lifecycle over ROS 2.
- `robonix/service/map_outdoor` provides `get_map`, `capture`, `status`, `preview_merge`, `apply_merge` and `plan_route` over gRPC/MCP. Outdoor requests use `request_json` and return `ok`, `detail` and `result_json`. See the [navigation handoff](docs/navigation-handoff.md) for route fields and version checks.

Run `PYTHONPATH=. python3 -m pytest -q tests` in the package environment. For a synthetic Scene example, source Humble and the built ROS 2 IDL overlay, and run the integration script from that environment with CycloneDDS and Scene dependencies installed:

~~~bash
export PYTHONPATH="$(rbnx path robonix-api):${PYTHONPATH:-}"
python3 scripts/integration.py --robonix /absolute/path/to/robonix --serve --port 50109
~~~

Open [the synthetic outdoor demo](http://127.0.0.1:50109/outdoor). The demo uses a separate ROS domain and synthetic inputs. See the [validation notes](docs/validation.md) for the scope of the checks.
