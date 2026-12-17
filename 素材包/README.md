# 素材包使用说明

本目录是「Iris Calder｜Internet Alchemist」单页作品集的本地素材：页面实际引用的图片与字体（共 35 张图片 + 6 个字体文件）。`index.html` 与 `素材包/` 同级；全部路径相对于 `素材包/`，`manifest.json` 的 `base` 为 `./`。文件名中的空格保持原样，引用时用 `encodeURI` 或 `%20`。

- `01-hero/`：5 张作品图（`lumen-ceramics.webp`、`cobalt-cyclists.webp`、`orbo.webp`、`crumbhouse.webp`、`sierra-retreat.webp`，1536×1024）与 `violet-horizon.webp` 星云背景（1664×936）。
- `02-destinations/`：16 张拍立得 PNG（`Iceland.png` … `Istanbul.png`）与两张贴纸 `Sticker1-art.png`、`Sticker4.png`。
- `03-philosophy/`：`sal-river.webp` 航拍河景与透明拼贴 `Collage.png`。
- `04-travel/`：`turquoise-falls.webp` 与 `OpenedImage4.png` 两张竖幅摄影。
- `05-plan/`：`BackgroundImage.png`、`03_mountains_midground 1.png`、`02_steam_screen_blend 1.png`、`01_foreground 1.png`、`Pin.png`、`Vector1.svg`、`Vector2.svg`。
- `fonts/`：Archivo、Inter、Instrument Serif（正/斜）、Inter Tight、Caveat 的 WOFF2 与 OFL 许可。

`manifest.json` 记录图片尺寸、英文 alt、五件作品的 project 数据（含色板、accent、accentHi、crops）、拍立得 layout（1440×687 画框内 cx/cy/w/z/ar 与窄屏 mx/my/mw）及字体清单。作品与拍立得对应：Alder Ceramics→Morocco，Spoke Club→Japan，Trace→Greece，First Crumb→Portugal，Mesa Retreat→Slovenia。

许可：31 张为 CC0 1.0 / 原创生成，6 张首屏图像为演示用 AI 生成（OpenAI 图像生成，仅演示用），字体为 SIL OFL 1.1；来源与许可见 `许可与来源.md` 与 `fonts/*-OFL.txt`。素材均已检查不含 EXIF/GPS/联系方式等可识别元数据；仅保留虚构身份 Iris Calder 与演示邮箱 hello@iriscalder.studio。
