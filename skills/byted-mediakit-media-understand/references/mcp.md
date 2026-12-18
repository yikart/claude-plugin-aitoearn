# 媒体分析工具

在用户已核实的同一连接中使用下列工具。按实际 schema 选择参数，不使用本地路径、Base64、凭证或未经授权的媒体。

| 操作 | 提交 | 查询 |
| --- | --- | --- |
| 按时间抽取已有视频帧 | `extract_frames` | `get_extract_frames_result` |
| 分析指定素材 | `media_understanding` | `get_media_understanding_result` |

- 抽帧使用 `video_url`。等间隔采样可用 `snapshot_type=TimeInterval` 和 `time_interval`，核对拼图的行列与覆盖范围。精查时仅在支持的情况下使用 `snapshot_type=SpecifiedTime`、数值数组 `specified_time` 及 `enable_sprite=false`。
- 分析一次处理一个 `media_url`，只将当前问题和必要的来源说明放入 `prompt`。图片和音频省略 `scene` 与 `manual_option`。仅在用户明确要求直接分析视频声音且工具支持时，将 `manual_option` 中的 `need_audio` 设为 `true`。
- 返回最终结果时直接核对。若返回 `taskId`，以该编号调用对应查询工具，等待间隔遵循服务提示。结果不明时说明当前状态，保留已有证据，不重复提交。
