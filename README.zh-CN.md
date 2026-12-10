# Robonix 室外建图服务

[English](README.md) | **简体中文**

人工遥控机器人录制室外路线，将采集轨迹整理为路网，并为 Navigation 规划参考路线。Scene 提供录制、合并和选图界面。足式机器人还可以录制和导出步态标注。

## 构建与部署

使用 ROS 2 Humble、colcon，以及包含中央 `map`、`map_outdoor` 和 GNSS 契约的 Robonix。构建优先用 `uv`，也支持已安装所需依赖的 ROS 系统 Python。可用 `OUTDOOR_MAP_PYTHON` 指定解释器。

~~~bash
source /opt/ros/humble/setup.bash
bash scripts/build.sh
~~~

构建生成 gRPC/MCP bindings，并构建 `map`、`gnss` 两个 ROS 2 消息包。将[部署示例](config/deployment.example.yaml)合入整机清单，设置持久化的 `data_dir`，并让 `gnss_provider_id` 指向整机现有的 GNSS 原语。Scene 配置见[部署说明](docs/deployment.md)，换场地见[场地配置](docs/new-site.md)。

## 配置采集

| 配置 | 部署选择 |
| --- | --- |
| `locomotion_mode` | Ranger 设置为 `wheeled`。轮式采集使用 GNSS 输入，不生成步态标注。足式使用 `legged`，配置真实步态反馈和核对过的 `gait.code_map`。步态标注记录反馈含义，指令映射由底盘和 Navigation 负责。 |
| `reference_point` | Ranger 新图使用 `base_link`，配置 `localization_provider_id`，并提供与 Localization 一致的显式 `origin_wgs84`。Mapping 等定位采集就绪，记录已补偿的车体位姿。 |
| 旧版 `gnss_antenna` 参考点 | 缺少参考点字段的旧图和录制按天线坐标解释。补采与合并应沿用相同参考点。准确迁移需要历史同步姿态和实测天线杆臂。 |
| `seed_example_map` | 现场采集设为 `false`。随包示例地图用于兼容部署的空数据目录演示。 |

轮式路线会导出质量区段，步态区段列表为空。足式补采和恢复沿用原录制的底盘模式与步态映射。缺失元数据的旧录制在恢复请求中显式提供经核对的 `legacy_locomotion_mode`，必要时再提供 `legacy_gait_code_map`。

## 录制、保存与使用地图

1. 在 Scene 等待输入与采集就绪，新建采集或补采兼容地图，然后人工遥控沿路线行驶。
2. 结束录制生成草稿。中心线处理过滤孤立跳点，保留暂停、无效定位和真实测量断流造成的区段断开。
3. 逐项检查并确认候选连接和重叠。两条道路相近或相交时，仍需确认才能连通。
4. 以新地图 ID 保存，再显式加载。Scene 将地图身份、版本和原点绑定给定位服务。`base_link` 地图使用部署原点，新建天线参考地图取首个可用 GNSS 点为原点。补采保留原地图原点。
5. 在 Scene 预览沿实测路网规划的路线。终点应在实测道路 2 米内。路外起步需要有适合接入、标为平地的道路。Navigation 就绪后，由独立执行服务接收参考路线。

原始事件和录制信息在 `recordings/<session>/events.jsonl` 与 `session.json`，处理后的轨迹在 `processed.json`，保存的地图在 `maps/<map_id>/map.json`。异常退出后，可调用 `capture` 并传入 `{"action":"recover","session_id":"<id>"}` 恢复完整事件，截断的末行会被跳过。合并最多允许 200 万次线段比较。超限时原始记录仍保留，可以拆成多张小地图处理。

## 接口与本地验证

- `robonix/service/map` 通过 gRPC/MCP 提供保存、加载、列表、删除和模式，通过 ROS 2 发布地图生命周期事件。
- `robonix/service/map_outdoor` 通过 gRPC/MCP 提供 `get_map`、`capture`、`status`、`preview_merge`、`apply_merge`、`plan_route`。请求使用 `request_json`，响应包含 `ok`、`detail`、`result_json`。路线字段和版本校验见[导航交接](docs/navigation-handoff.md)。

在包的运行环境执行 `PYTHONPATH=. python3 -m pytest -q tests`。如需查看合成数据示例，先加载 Humble 和已构建的 ROS 2 IDL overlay，安装 CycloneDDS 及 Scene 所需依赖，再在相同环境运行：

~~~bash
export PYTHONPATH="$(rbnx path robonix-api):${PYTHONPATH:-}"
python3 scripts/integration.py --robonix /absolute/path/to/robonix --serve --port 50109
~~~

打开 [Scene 室外合成演示](http://127.0.0.1:50109/outdoor)。示例使用独立 ROS 域和合成输入。检查范围见[验证记录](docs/validation.md)。
