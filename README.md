# AiToEarn

Draft a post in Claude, adapt it for different audiences, then review the exact copy and timing before publishing through AiToEarn. You can write and check a draft or plan a calendar in the conversation without granting account access. Saving to your library, processing media and publishing require a connected AiToEarn account.

[中文说明](#中文说明) · [Setup](#setup) · [Data and permissions](#data-and-permissions) · [Support](#support)

## Try it

| Ask Claude | What to expect |
| --- | --- |
| “Write two AiToEarn drafts for our book club. We meet on 8 June at 3 pm in the library lobby. Bring one book. Give me a group message and a shorter reminder.” | Two versions in chat. Nothing is saved or published. |
| “Check my AiToEarn draft against the brief. Registration closes on 14 June, but the draft says ‘Join by 16 June.’” | The date discrepancy and a suggested correction. |
| “Plan an AiToEarn calendar for a newsletter launch at noon UTC on 8 April. Include a reminder two days before and a recap one day later, both at noon.” | A proposed calendar for 6, 8 and 9 April. No scheduled jobs. |
| “Which channels support publishing on my connected AiToEarn site?” | A platform list from the selected site. This is separate from your linked accounts. |

## Setup

Enable AiToEarn in Claude if it is already installed. To try a local checkout in Claude Code, open a terminal in this repository's root and run the following command for the current session.

```sh
claude --plugin-dir .
```

For account actions, open the MCP connection settings (`/mcp` in Claude Code) and verify the site before completing OAuth. The bundled connection targets **aitoearn.cn**. If you use **aitoearn.ai**, check that your host has an authorized connection to that site before requesting account actions. Stop if the site is wrong or unclear. Never paste an authorization code, key or token into chat.

To check access, ask Claude to list the publishing channels. An empty list does not establish whether you have linked social accounts.

## What you can do

- **Draft and review.** Compare copy with a brief or propose a calendar. Ask separately to save a new draft. Review the draft group, text and media before confirming.
- **Work with existing media.** Find a selected library item, crop or compress a picture, mask a region, extract subtitles or locate an event in a recording. For example, ask for a 16:9 crop of a specific library image under 2 MB. Supply only media you have permission to process.
- **Publish and track.** Review the site, account, final text, media, visibility and time zone before confirming a post. Changes to the target or content require a new review. Rescheduling and cancellation also require confirmation. A pending task may need action on the destination platform.

## Data and permissions

The package contains five skills, their reference notes, an icon and a remote MCP connection. It includes no executable scripts or background jobs. The skills describe the workflows above. The connected service may expose additional tools in Claude.

- **Account queries** request relevant platform rules, account status, drafts, media metadata or publishing records from the selected AiToEarn site.
- **Media processing** sends the selected media reference, requested operation and relevant question or settings to AiToEarn. Its processing services may retrieve the referenced media. Some operations cost credits. Review the estimate before confirming.
- **Saving and publishing** send the selected account or draft group, final text, media references and applicable scheduling details to AiToEarn. Publishing also shares the post with the selected social platform and its audience.
- **Storage** follows the services you use. The plugin has no separate database. Claude handles your conversation under your Claude settings. Saved drafts, processed assets and publishing records may remain in AiToEarn. See the [AiToEarn privacy policy](https://aitoearn.ai/en/websit/privacy-policy) and [terms of service](https://aitoearn.ai/en/websit/terms-of-service).

## Support

If authorization expires, reconnect on the same site. If a channel lacks server-side publishing, use the prepared copy for manual posting. If a submission times out, check publishing records before submitting again to avoid duplicates.

For product or security concerns, email [support@aitoearn.ai](mailto:support@aitoearn.ai). For privacy questions, email [privacy@aitoearn.ai](mailto:privacy@aitoearn.ai). Include the site, failed step and redacted error. Leave out credentials and private media links.

## 中文说明

在 Claude 中用 AiToEarn 起草文案、核对事实和拟定发布日历，无需登录。聊天草稿不会自动保存或发布。要保存到草稿箱、处理已有素材、查询账号或发布帖子，请先在宿主的连接设置中核对站点并完成 OAuth 授权。随包连接默认指向中国版 `aitoearn.cn`。使用国际版时，请先确认已连接 `aitoearn.ai`。详见[本地加载与验证](安装提示词.md)。

以下示例分别用于文案、渠道查询和图片处理。

- “为周六下午三点的读书会写一条社群通知，地点是市图书馆一楼，请大家带一本书。只给我文案。”
- “帮我列出当前 AiToEarn 站点支持的发布渠道。”
- “把我选中的素材库图片裁成 16:9，压缩到 2 MB 以内。只处理图片，不发布。”

账号查询会向所选站点请求相关记录。处理已有图片、提取字幕或分析媒体时，AiToEarn 和处理服务可能读取指定素材。涉及积分时先核对预估费用。保存草稿和对外发布分别确认。发布前请核对账号、正文、素材、可见范围和时区，确认后帖子会发送到目标社交平台。改期、取消也需要确认。超时后先查发布记录，避免重复提交。

插件不单独建库。草稿、处理结果及发布记录可能保留在 AiToEarn，详情见[隐私政策](https://aitoearn.ai/en/websit/privacy-policy)。授权失效时请在同一站点重新授权。遇到问题可联系 [support@aitoearn.ai](mailto:support@aitoearn.ai)，请勿发送密钥、授权码或私人素材链接。
