# 字体文件（HarmonyOS Sans SC）

FlowCanvas 的中文字体是 **HarmonyOS Sans SC**，西文与数字是 **IBM Plex Sans**（CLAUDE.md §6）。

- IBM Plex Sans 已经通过 npm 包 `@fontsource/ibm-plex-sans` 自托管（400 / 500 / 600），在 `src/design/fonts.css` 引入，不需要额外操作。
- HarmonyOS Sans SC **没有放进仓库**：npm 上没有华为官方发布的包，第三方重新打包的版本标注的许可证与原字体许可不一致（见 `docs/assumptions.md` A-012）。需要按下面的步骤从官方渠道获取。

## 1. 从官方渠道下载

1. 打开华为开发者联盟的 HarmonyOS 设计资源页（「设计 → 资源下载」，地址一般为 `https://developer.huawei.com/consumer/cn/design/resource/`，以官网实际页面为准），下载 HarmonyOS Sans 字体包。
2. 下载前阅读并遵守包内的《HarmonyOS Sans 字体许可协议》。本项目为公司内部工具，按协议可免费商用；**是否允许把字体文件提交到公司代码仓库，请先与法务确认**，未确认前只放在本地或部署机器上。
3. 不要从镜像站、网盘、第三方 CDN 或非官方 npm 包获取字体文件。

## 2. 需要的文件

解压后在 `HarmonyOS_Sans_SC` 目录下找到以下三个字重，转换为 woff2 后放在本目录（`public/fonts/`），文件名必须完全一致：

| 字重 | CSS `font-weight` | 文件名 |
| --- | --- | --- |
| Regular | 400 | `HarmonyOS_Sans_SC_Regular.woff2` |
| Medium | 500 | `HarmonyOS_Sans_SC_Medium.woff2` |
| Bold | 700 | `HarmonyOS_Sans_SC_Bold.woff2` |

界面里的 `font-semibold`（600）会按浏览器的字重匹配规则使用 Bold。

## 3. 转换为 woff2

官方包提供的是 TTF。任选一种方式转换：

```bash
# 方式一：fonttools（推荐）
python3 -m pip install fonttools brotli
for w in Regular Medium Bold; do
  python3 -c "from fontTools.ttLib import TTFont; f = TTFont('HarmonyOS_Sans_SC_${w}.ttf'); f.flavor = 'woff2'; f.save('HarmonyOS_Sans_SC_${w}.woff2')"
done

# 方式二：Google woff2 工具（macOS：brew install woff2）
for w in Regular Medium Bold; do woff2_compress "HarmonyOS_Sans_SC_${w}.ttf"; done
```

可选：完整字库单个字重约 8 MB（woff2 后约 4–5 MB）。如需减小体积，可以用 `pyftsubset` 按常用字（如 GB 2312 + 通用规范汉字表）裁剪，但生僻字会回退到系统字体；是否裁剪由设计与前端共同决定。

## 4. 放入后如何生效

- `config/vite-plugins.ts` 中的 `harmonyFontPlugin` 在构建和开发时检查 `public/fonts/HarmonyOS_Sans_SC_Regular.woff2` 是否存在，**存在时**自动在 `index.html` 注入 `<link rel="stylesheet" href="/fonts/harmonyos-sans-sc.css">`。放入文件后重启 `pnpm dev` 即可。
- `harmonyos-sans-sc.css` 为三个字重各写了一条 `@font-face`：先尝试 `local()`（系统已安装同名字体时不下载），再加载本目录的 woff2；`font-display: swap`，字体加载完成前先用回退字体显示文字；`unicode-range` 只覆盖 CJK 汉字与全角标点，西文与数字始终由 IBM Plex Sans 渲染。
- 三个文件请一起放入。只放 Regular 时样式表也会被注入，Medium / Bold 会请求失败并回退到下一个字体。

## 5. 缺少字体文件时

不注入样式表，也不会产生 404。中文按 `--font-sans`（`src/design/tokens.css`）的回退链渲染：

```
'IBM Plex Sans', 'HarmonyOS Sans SC', 'PingFang SC', 'Microsoft YaHei', system-ui, sans-serif
```

即：已安装 HarmonyOS Sans SC 的设备直接使用系统字体；macOS / iOS 使用苹方；Windows 使用微软雅黑；其余使用系统默认字体。开发页 `/__dev/tokens` 的截图在没有字体文件的机器上显示的是回退字体。
