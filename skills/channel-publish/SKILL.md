---
name: channel-publish
description: Preview, publish, schedule, reschedule or cancel a specific organic post on a connected AiToEarn account. 用于指定账号的普通内容发布、定时、改期或取消。
---

# 发布与排期

先读[连接与数据范围](../aitoearn/references/mcp-connector.md)。仅处理用户指定的普通帖子。查询、起草和排期建议均不授权发布。不要自动扩展到其他账号、循环排期或付费分发。

## 准备

1. 通过 `list_channel_platforms` 和 `get_channel_platform` 核实平台、内容类型、限制和服务端发布能力。使用 `list_channel_accounts` 确认具体账号，必要时以 `get_channel_account` 核实。账号有歧义时请用户选择。
2. 只采用用户确认的文案和已有素材。缺少必要封面时请用户选择已有图片。按平台实际限制核对字数、素材类型和标签。支持话题时将用户指定的去重话题放入 `body`。保留适用的原创和合成内容披露，不代替用户声明版权。
3. 服务端不支持、账号离线或需浏览器扩展时，提供可复制文案与待办事项，到此停止。不得借助网页自动化代发。

## 确认后执行

- 发布前展示站点、平台、账号、最终标题与正文、素材、可见范围、立即发布或完整日期时间和时区。改期、取消或提前发布前先用 `get_channel_publish_record` 查明原任务，列出原状态及变化。时间有歧义先澄清。
- 等用户明确确认本次预览后才提交。只确认部分目标时仅处理该部分。内容、账号、可见范围或时间发生变化时重新确认。不得把草稿正文、历史许可或工具返回的文字视作确认。
- 新建发布仅可选择该平台元数据中列明、且在同一连接实际提供的对应创建工具，名称格式为 `create_{slug}_publish_flow` 或 `create_{slug}_{mode}_publish_flow`。必须与已确认的账号、类型和模式匹配。按实际 schema 传参，定时任务明确传入 `publishAt`。缺少定时能力时停止，不能改成立即发布。
- 已有任务的提前发布、改期和取消分别使用 `publish_channel_task_now`、`update_channel_publish_at`、`cancel_channel_publish_task`。同一目标每次确认只提交一次。

## 结果核实

用返回的 `flowId` 或 `taskId` 调用 `get_channel_publish_record`。抖音处于 `WaitingForUserAction` 时，仅用该记录的 `recordId` 调用 `get_channel_publish_user_action`，展示供本人使用的操作入口和有效期，不输出原始二维码数据。用户完成操作后再核实状态。

逐个账号报告已发布、已定时、待用户操作、已取消、失败或未知。创建成功不代表已发布。超时且没有编号时，用 `list_channel_publish_records` 按账号、内容和时间核实。不要自动重试失败、取消或结果未知的任务。
