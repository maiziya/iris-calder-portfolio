# 素材包使用说明

本目录是「Iris Calder｜Internet Alchemist」单页作品集所需的全部本地素材：**37 张图片 + 6 个字体文件**。页面 `index.html` 与 `素材包/` 同级放置，所有路径相对于 `素材包/`（`manifest.json` 中 `base` 为 `./`）。

## 目录

| 目录 | 数量 | 内容 |
|---|---:|---|
| `01-hero/` | 6 | 五件作品主图（`lumen-ceramics.webp`、`cobalt-cyclists.webp`、`orbo.webp`、`crumbhouse.webp`、`sierra-retreat.webp`，均 1536×1024）与共用背景 `violet-horizon.webp`（1664×936） |
| `02-destinations/` | 18 | 16 张已旋转带白框的拍立得 PNG（`Iceland.png` … `Istanbul.png`）+ 两张贴纸 `Sticker1-art.png`、`Sticker4.png` |
| `03-philosophy/` | 2 | 航拍入海口背景 `pexels-arthousestudio-4344885.jpg`（2880×3200）与透明拼贴 `Collage.png`（1504×1616） |
| `04-travel/` | 4 | 四联摄影面板 `OpenedImage1.png` … `OpenedImage4.png`（均 1440×1600） |
| `05-plan/` | 7 | 山景层：`BackgroundImage.png`、`03_mountains_midground 1.png`、`02_steam_screen_blend 1.png`、`01_foreground 1.png`；便签 `Pin.png`；手绘下划线 `Vector1.svg`、`Vector2.svg` |
| `fonts/` | 6 woff2 + 许可 | Archivo、Inter、Instrument Serif（正体/斜体）、Inter Tight、Caveat 的本地 WOFF2；`fonts.css` 与各家族 OFL 许可文本 |

文件名中的空格保持原样（如 `New Zealand.png`、`03_mountains_midground 1.png`），引用时请用 `encodeURI` 或在 URL 中写 `%20`。

## manifest.json

`素材包/manifest.json` 提供实现页面时所需的全部尺寸、英文 alt 与版式数据：

- `identity`：`Iris Calder`、`Iris Calder — Internet Alchemist`、`hello@iriscalder.studio`、`January 2027`、`© 2026`。页面文案与身份以最终提示词为准。
- `images`：每张图的 `path`（相对 `素材包/`）、`size`、`alt`、许可/来源类型。
  - 五件作品带 `project` 字段：年份、类别、角色、服务、色板、`accent`、`accentHi`、两个 `crops` 局部裁切点（`x% y%`）。
  - 16 张拍立得带 `number` 与 `layout`：`cx/cy`（1440×687 画框中的中心坐标）、`w`（显示宽度）、`z`（叠放顺序）、`ar`（宽高比）以及窄屏位置 `mx/my/mw`（百分比）。
  - 两张贴纸带 `layout`（`cx/cy/w/ar/mx/my/mw`）。
- `fonts`：字体家族、路径、字重/样式与 OFL 许可文件。

作品与拍立得的对应关系（首屏作品序号 → 拍立得）：01 Alder Ceramics → 04 Morocco；02 Spoke Club → 03 Japan；03 Trace → 10 Greece；04 First Crumb → 08 Portugal；05 Mesa Retreat → 15 Slovenia。

## 许可与脱敏

- 逐项来源、作者、许可与链接见 [许可与来源.md](./许可与来源.md)：31 张 CC0 1.0 / 原创图片、6 张演示用 AI 生成图、6 个 OFL 1.1 字体文件（许可全文在 `fonts/`）。
- 全部图片已检查不含 EXIF/GPS、作者署名、设备、联系方式等可识别元数据；包内只保留角色设定所需的虚构姓名 `Iris Calder` 与演示邮箱 `hello@iriscalder.studio`，不含真实个人隐私、证件、住址、账号、定位或可识别身份的原声信息。画面中人物为 AI 生成形象或旅行场景，未附真实身份；车辆与远景无可读车牌。
- 页面与素材均无需联网或远程字体；页面运行只读取 `素材包/` 下的本地文件。
