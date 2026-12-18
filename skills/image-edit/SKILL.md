---
name: image-edit
description: Apply deterministic crop, resize, compression, rotation, mosaic or watermark operations to a selected existing image in AiToEarn. 用于已有图片的裁剪、压缩、打码和水印。
---

# 已有图片处理

先遵循[连接与数据范围](../aitoearn/references/mcp-connector.md)。只对用户选定的已有图片做固定像素操作。超出下表范围时说明限制，不更换处理方式。水印和叠图只能使用用户指定的已有图片。

1. 核对源图片、操作及交付格式。需要像素坐标时优先复用已知尺寸。仅当确有必要且已确认费用时，调用一次 `probe_image_metadata`。透明度检查使用 `info_type=alpha`，普通尺寸检查用 `metadata`。
2. 通过 `image_edit` 传入 `url` 和 1 至 20 项 `operations`。按用户要求排序，考虑每步对坐标的影响。区域不明确时询问，不猜测打码位置。压缩和格式转换 `compress` 放在最后。需要透明背景的圆形裁剪或圆角使用 PNG。
3. 核实返回的 `width`、`height`、`format`、`sizeBytes`，交付结果链接和关键参数。无法核实目标体积时说明情况。失败不自动重新执行，不覆盖原图，不附带发布。

## Operations quick reference

| operation | key params | default |
|---|---|---|
| `rotate` | `angle` (1–359, counter-clockwise), `background` | transparent fill |
| `flip` | `direction`: `horizontal` (左右镜像) / `vertical` (上下翻转) | — |
| `crop` | `mode`: `free` + `region{x,y,width,height}`; `ratio` + `ratio:"16:9"` + `position`; `circle` (inscribed circle) | — |
| `resize` | `width`/`height` (one or both), `fit`: cover/contain/fill/inside/outside, `background` | `inside` |
| `compress` | `format`: jpeg/png/webp, `quality` (1–100), `targetMaxBytes` | keep source format, quality 80 |
| `adjust` | `brightness`, `saturation`, `contrast` (multipliers, 1 = unchanged) | — |
| `sharpen` | `strength`: light/medium/strong | — |
| `blur` | `sigma` (0.3–100, higher = blurrier) | — |
| `mosaic` | `region` (default whole image), `pixelSize` (2–200) | — |
| `watermark` | `url` inside `image` (with `width` or `scale`), `position` (9-grid), `margin`, `opacity`, `tile{spacingX,spacingY,rotate}` | bottom-right, opacity 1 |
| `overlay` | `url`, `position`/`margin`, `width`/`scale`, `opacity` | center |
| `draw` | `shapes`: rects (radius, fill), ellipses, lines, points, arrows — each with `color`/`lineWidth` | red, 4px line |
| `rounded-corners` | `radius` (px) | — |
| `negate` | — | — |

`position` is a 9-grid value: `top-left` … `center` … `bottom-right`.

## Example

将已有图片裁成 16:9，并压缩到 2 MB 以内时，可使用以下操作数组。

```json
[
  { "operation": "crop", "mode": "ratio", "ratio": "16:9" },
  { "operation": "compress", "format": "jpeg", "targetMaxBytes": 2000000 }
]
```
