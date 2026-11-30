# 单文件工具集 · Single-File Tools

四个各自独立的 Web 工具，每一个都是**单个 HTML 文件**：双击打开即用，不装环境、不跑构建、不连服务器，数据只留在你自己的浏览器里。

这是四个仓库的入口页。

**在线体验**：<https://lryxfantasy.github.io/single-file-tools/>

![screenshot](docs/screenshot.png)

---

## 四个工具

| # | 工具 | 仓库 | 在线体验 | 一句话 |
|---|---|---|---|---|
| 01 | HTML 可视化编辑器 | [html-block-editor](https://github.com/lryxFantasy/html-block-editor) | [打开](https://lryxfantasy.github.io/html-block-editor/) | 打开 HTML，点选元素改属性、增删表格行列，导出新文件 |
| 02 | WBS &amp; 甘特图工作台 | [wbs-gantt-studio](https://github.com/lryxFantasy/wbs-gantt-studio) | [打开](https://lryxfantasy.github.io/wbs-gantt-studio/) | 树形任务表与时间轴联动，按工作日算工期，导出 Excel / PNG / PDF |
| 03 | 日常计划 | [tingfeng-plan](https://github.com/lryxFantasy/tingfeng-plan) | [打开](https://lryxfantasy.github.io/tingfeng-plan/) | 任务、项目、重复规则、工作日日历，本地存储 + JSON 交换 |
| 04 | 长图工坊 | [longshot-studio](https://github.com/lryxFantasy/longshot-studio) | [打开](https://lryxfantasy.github.io/longshot-studio/) | 把 HTML 页面渲染成完整长图，超长分段、批量 ZIP |

### 01 · HTML 可视化编辑器 `html-block-editor`

打开本地 HTML 文件 → 在 iframe 预览里直接点选元素 → 右侧面板改属性。
表格支持插行 / 插列 / 删行 / 删列 / 复制行 / 清空单元格，选中后出现列宽、行高、角部三个把手可拖拽，双击单元格按内容自适应整列。
有"选择 / 编辑文字"两种模式、撤销重做，导出时会清掉所有编辑器注入的标记与样式。

### 02 · WBS &amp; 甘特图工作台 `wbs-gantt-studio`

左侧树形 WBS（三级层级），右侧甘特时间轴，两侧滚动联动。
工期走工作日日历（可跳周末与节假日），可按当前日期自动推算状态与进度，也能切回手填。
冲刺（Sprint）分段筛选、缩放 / 适配 / 区间切换、搜索、撤销。
导出 Excel / JSON / WBS PNG / Gantt PNG / PDF，支持 Excel 导入与"刷新 Excel"，以及本地项目库。
**首次导出 Excel 或 PDF 需要联网**取一次 SheetJS 与 jsPDF（之后走浏览器缓存）；PNG 导出不依赖网络。

### 03 · 日常计划 `tingfeng-plan`

侧栏三类（工作 / 会议 / 重复），任务增删改、项目下拉与新建、日历视图（含调休表的工作日）。
六种重复规则：每日、每工作日、每周、每周最后一个工作日、每月、每月第一个周五。
逾期任务高亮并可「延至今天」；完成后收进「已完成」折叠区。
改动自动快照（保留最近 30 份，缓存异常时自动恢复），可把数据备份到你指定的本地文件夹，也能导入导出 JSON。

### 04 · 长图工坊 `longshot-studio`

把 HTML 文件（或整个文件夹）拖进来，工具会剥离脚本、内联 CSS、把图片等资源转成 data URI，
再用 `foreignObject` + SVG 渲染到 canvas 出 PNG。
支持缩放倍率、裁剪外侧空白、透明背景；页面过高时按高度分段输出多张；可批量处理并打包 ZIP。
出图后会校验像素，几乎全白时直接拦截，避免拿到一张空白图。

---

## 共同点

- **零依赖**：没有 `node_modules`，没有打包产物。仓库里那个 `index.html` 就是全部源码。
- **离线可用**：页面本身完全离线；只有 WBS 的 Excel / PDF 导出首次需要 CDN。
- **数据不出本机**：全部计算在浏览器内完成，存储走 `localStorage` 与 File System Access API。
- **MIT 许可**：可以直接改、直接商用，保留版权声明即可。

## 本仓库

这个仓库只有入口页本身：`index.html` + 截图 + 许可。四个工具各自的源码、文档、截图都在上面链接的仓库里。

```
.
├── index.html          # 入口页（单文件，无外部依赖）
├── docs/
│   ├── screenshot.png  # 本页截图
│   └── shots/          # 四个工具的缩略图
├── LICENSE
└── README.md
```

## 本地打开

```bash
git clone https://github.com/lryxFantasy/single-file-tools.git
# 直接双击 index.html，或
python -m http.server 8000   # 然后访问 http://127.0.0.1:8000
```

## License

[MIT](LICENSE) © lryxFantasy
