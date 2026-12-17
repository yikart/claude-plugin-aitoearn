---
name: aitoearn
description: Prepare social copy for AiToEarn, find existing media or drafts, save a draft on request, or check connected channels and publishing status. 用于 AiToEarn 文案、草稿、已有素材、渠道及发布记录。
license: Proprietary
---

# AiToEarn 内容助手

使用用户的语言回答。只执行用户要求的操作。文案起草、校对和排期建议可以直接在对话中完成，无需访问账号。

## 文案与排期

1. 提取受众、主题、时间、链接和必须保留的表述。缺少核心事实时只问影响交付的问题。不得编造活动、价格、数据或授权。
2. 多渠道文案按渠道分段，针对读者调整标题、开头和篇幅，保持事实一致。校对时指出具体矛盾并给出修订。将待核实的信息与可复制正文分开。
3. 排期建议列明渠道、当地日期、时间、时区和素材。先排固定事件，再安排提醒和跟进。标出同账号时间冲突和缺失信息。说明建议和聊天草稿尚未写入账号。

## 账号操作

- 账号操作仅支持 AiToEarn 国际站（`aitoearn.ai`）。先按[连接与数据范围](references/mcp-connector.md)核实国际站连接和 OAuth 授权。仅使用以下流程列出的工具。连接中新出现的其他工具不自动纳入技能。
- 查询渠道、账号、发布记录，查找已有素材或读写草稿时，按[账号与草稿流程](references/mcp-workflows.md)操作。
- 对外发布、定时、改期或取消时，先读[发布指南](../channel-publish/SKILL.md)，展示预览并取得确认。保存草稿与发布需要分别授权。
- 对已有图片做裁剪、压缩、打码等固定操作时，按[图片处理](../image-edit/SKILL.md)执行。
- 从已有媒体提取字幕时，按[字幕识别](../byted-mediakit-asr/SKILL.md)执行。查找画面或分析声音时，按[媒体分析](../byted-mediakit-media-understand/SKILL.md)执行。

## 范围与结果

仅处理文案、自然发布和用户指定的已有素材。遇到范围外请求，说明能力边界。明确区分草稿、待确认、已定时、已发布、失败与未知。只根据服务确认的结果报告成功或实际积分。不输出原始响应、凭证或无关账号数据。
