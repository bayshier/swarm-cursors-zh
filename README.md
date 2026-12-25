> **中文翻译版说明**：本仓库是 [DhvanilPatel/swarm-cursors](https://github.com/DhvanilPatel/swarm-cursors)（4.5k+ star）的**README 中文翻译，不含上游任何源代码**。翻译锚定上游提交 [`eef4b5e`](https://github.com/DhvanilPatel/swarm-cursors/tree/eef4b5e38dcfe30064d5272d8ce5ee738d855f80)，文中链接均已指向该提交下的上游文件。演示素材（动图/视频）来自上游 `media/`，版权归原作者。
>
> ⚠️ **上游未提供开源许可证**。原 README 的 License 一节明确写道：「None yet（暂无）。原版 Swarm 站点同样以无许可证方式发布，而本项目改编了其中部分内容，因此**在未与 [Joel Califa](https://joelcalifa.com) 确认之前，请勿复用本项目代码**。」本仓库因此只做文档翻译导读，不镜像代码；如需使用代码请直接联系原作者与原版作者。

# Swarm Rebuild

一个 Chrome 扩展：把任意网页抹成一张空白画布，然后让一群多人协作光标把它**现场重建**出来——十字准星拖框、打字、钢笔工具画线、标尺参考线、⌥ 拖动复制，直到页面看起来和原来一模一样。

![Swarm Rebuild 重建一个页面](media/demo.webp)

<p align="center">
  <video src="media/demo.mp4" controls autoplay muted loop playsinline preload="metadata" width="720"></video>
</p>

<p align="center"><sub>36 秒完整演示：页面被抹空后，光标群按设计工具的操作方式把它一块块画回来。<br>
视频版权归原作者；播放不了？<a href="media/demo.mp4">直接打开视频文件</a>，或看上游的<a href="https://github.com/DhvanilPatel/swarm-cursors/blob/eef4b5e38dcfe30064d5272d8ce5ee738d855f80/media/demo-with-sound.mp4">60 秒有声版</a>。</sub></p>

**[从 Chrome 应用商店安装](https://chromewebstore.google.com/detail/swarm-rebuild/diaeaocnhdhbknkbfbnkjikfcgokainm)** · [完整演示视频（36s）](media/demo.mp4) · [有声演示（60s）](https://github.com/DhvanilPatel/swarm-cursors/blob/eef4b5e38dcfe30064d5272d8ce5ee738d855f80/media/demo-with-sound.mp4)

## 致敬

本项目是向 **[Joel Califa](https://joelcalifa.com)**（[@califa](https://github.com/califa)，[源码](https://github.com/califa/swarm-site)）的作品 **[Swarm](https://califa.github.io/swarm-site/)** 致敬——那是一个随着你滚动而自我构建的网站。

动效设计出自他手：光标组、蜂群与群集物理、构建编排（矩形、打字、参考线、复制）、标尺与整体视觉。本项目动画引擎的大部分直接改编自他的站点。本项目新增的是把那套动效**指向任意页面**的部分：把活动 DOM 快照成一份蜂群可重建的蓝图，以及外面包着的这层扩展。

**去看看原作吧，原作比这个更好。**

## 安装

**[从 Chrome 应用商店添加](https://chromewebstore.google.com/detail/swarm-rebuild/diaeaocnhdhbknkbfbnkjikfcgokainm)**，然后固定它（拼图图标 → 固定）。

商店版本在更新审核期间可能落后于本仓库。要运行最新代码，用「加载已解压的扩展程序」方式安装：

1. 克隆或下载上游仓库。
2. 打开 `chrome://extensions`，打开右上角的**开发者模式**。
3. 点**加载已解压的扩展程序**，选择上游的 [`swarm-rebuild/`](https://github.com/DhvanilPatel/swarm-cursors/tree/eef4b5e38dcfe30064d5272d8ce5ee738d855f80/swarm-rebuild) 目录。
4. 固定它（拼图图标 → 固定）。

## 使用

- 点工具栏图标，或在任意页面按 **Alt+Shift+S**。
- 页面淡出，光标们绕着站点 favicon 转圈，然后散开、开始构建。
- **滚动**页面，蜂群会追着你跑；你滚得越快，加入的 agent 越多。
- **Tour** 按蜂群跟得上的节奏自动滚动。适合录屏。
- **1× / 2× / 3×** 切换构建速度。
- **Sound** 默认开启（工具栏的 🔊，或按 **M**）。如果页面此前还没被点击过，Chrome 会锁住音频，按钮会显示 **Tap for sound**；在页面任意处点一下即可开启。
- **Hide** 隐藏工具栏，方便录干净的屏（或按 **H**）。把鼠标移到屏幕底部，或再按一次 **H** 即可恢复。
- 构建完成后，光标群会聚向你的鼠标。**Go live** 淡出回真实可点击的页面；**Replay** 再来一遍。
- 任意时刻按 **Esc**、点 **✕**，或再点一次图标即可退出。
- **Play automatically**（默认关闭）：右键图标 → **选项**，选择*仅在我选定的站点*或*在所有站点*。Chrome 会先要求你授权访问这些站点；切回*仅在我点击时*即归还该权限。

上游的 [`demo/index.html`](https://github.com/DhvanilPatel/swarm-cursors/blob/eef4b5e38dcfe30064d5272d8ce5ee738d855f80/demo/index.html) 里有一个自包含的测试页（一个带浮动元素、表单、卡片和媒体的内部滚动应用外壳）。打开本地文件需要为扩展开启**允许访问文件网址**。

## 工作原理

1. **快照。** 上游的 [`swarm.js`](https://github.com/DhvanilPatel/swarm-cursors/blob/eef4b5e38dcfe30064d5272d8ce5ee738d855f80/swarm-rebuild/swarm.js) 遍历活动 DOM（包括已展开的 shadow root），把它变成一份蓝图：
   - 带填充、边框、圆角、阴影、渐变、遮罩和背景模糊的盒子 → **矩形（rects）**
   - 文本块 → **文本图层**，连同其计算样式一起克隆（字体、链接、行内代码、图标、`::before`/`::after`）
   - 单边边框与 `<hr>` → **钢笔工具线条**
   - `<img>`、`<svg>`、`<video>`、`<canvas>`、iframe → **媒体**。WebGL canvas、正在播放的视频与跨域 iframe，会在点击那一刻、仅这些元素可见时截取的截图中被裁出来
   - 重复的兄弟元素（导航链接、卡片、列表行、logo）→ 一个**母本**加若干**副本**
   - 共享的左边缘与基线 → 文本吸附其上的**标尺参考线**
2. **抹白。** 一个铺满视口、在 shadow root 中与页面 CSS 隔离的图层，用自身背景色盖住页面。在此之前先做一次快速的隐藏滚动，触发懒加载图片和滚动显现内容。
3. **重建。** 每个光标按任务跑一段小生成器脚本。任务随你滚动自上而下解锁，子任务等待父盒子，副本等待母本：
   - **矩形 / 媒体：** 十字准星拖拽，实时显示 `宽 × 高` 徽标与灰色占位块，随后真实填充淡入（图片自上而下扫过）
   - **文本：** 拖出文本框，用 I 形光标与闪烁的插入符打字；大标题从 18px 起步逐级放大
   - **线条：** 钢笔工具、锚点、拉向光标的橡皮筋
   - **参考线：** Figma 风格标尺滑入，拖出一条红色参考线，文本吸附其上
   - **副本：** 选中母本，⌥ 拖动复制，带红色间距测量，然后重打它的文字、换掉它的图片或改它的样式
   - **蜂群物理：** 开场与收尾时的绕行、对齐，以及避让鼠标的群集行为
4. **声音。** 用 Web Audio API 实时合成（不含任何音频文件），以点击感为主，带一点音乐性：
   - 打字是机械键盘声（一声清脆咔哒叠在短促 thock 上，空格更深沉），每次鼠标按下都是一次按下-回弹的点击声
   - 参考线吸附是清脆的一响，逐渐放大的标题音高逐级上扬
   - 盒子、图片与副本会加一个稀疏、安静的玻璃钢琴音，取自 E 大调五声音阶，落在八分音符网格上：大区块音低、小物件音高，音高从左到右升高，每个音都按光标位置做声像
   - 页面消散时一片空气感的涌动，蜂群散开时一段短琶音，页面完成时一个柔和的 E 大三和弦，Go live 时一下下坠的扫频

### 文件

| 路径 | 说明 |
| --- | --- |
| `swarm-rebuild/manifest.json` | Manifest V3；权限为 `activeTab`、`scripting`、`storage`。站点访问权限是可选的，只有开启自动播放时才会申请 |
| `swarm-rebuild/background.js` | 工具栏点击 → 仅媒体截图 → 注入 `swarm.js`（或关闭） |
| `swarm-rebuild/swarm.js` | 快照、渲染器与蜂群引擎（单文件、零依赖的内容脚本） |
| `swarm-rebuild/options.html`、`options.js` | 自动播放设置 |
| `swarm-rebuild/autoplay.js` | 一个极小的加载器，仅在开启自动播放的站点上注册 |
| `demo/index.html` | 边界情况测试页 |
| `store/` | Chrome 应用商店的商店文案、截图与宣传图 |
| `scripts/package.sh` | 构建用于上传商店的 zip 包 |

## 限制

- Chrome 不允许扩展在 `chrome://` 页面、应用商店或 PDF 阅读器上运行，图标在那里会显示红 ×。
- 这是视觉重建，不是克隆。动画会在你点击的瞬间定格；装饰性伪元素在无法确定其位置时会被跳过；首屏之下的 canvas、视频与 iframe 会变成占位块。
- Web 组件会被重建为普通的带样式元素，因此页面自身的脚本不会在蜂群图层内运行。
- 超长页面被限制在约 4,000 个图层 / 40,000px。
- 当蜂群在你选定的站点（而非所有站点）上自行启动时，canvas、视频与内嵌框架会变成占位块：Chrome 只允许在点击之后、或拥有所有站点访问权限时才截图。

## 发布

`./scripts/package.sh` 会生成 `dist/swarm-rebuild-<version>.zip`，用于 [Chrome 应用商店开发者后台](https://chrome.google.com/webstore/devconsole)。商店文案、权限说明与素材在上游的 [`store/`](https://github.com/DhvanilPatel/swarm-cursors/tree/eef4b5e38dcfe30064d5272d8ce5ee738d855f80/store) 目录，隐私政策见上游的 [`PRIVACY.md`](https://github.com/DhvanilPatel/swarm-cursors/blob/eef4b5e38dcfe30064d5272d8ce5ee738d855f80/PRIVACY.md)。

## 许可证

**暂无（None yet）。** 原版 Swarm 站点同样以无许可证方式发布，而本项目改编了其中部分内容，因此**在未与 [Joel Califa](https://joelcalifa.com) 确认之前，请不要复用本项目代码**。

> 译注：无许可证 = 默认保留所有权利。本翻译仓库据此只提供文档中文导读，不包含也不授权任何上游代码。
