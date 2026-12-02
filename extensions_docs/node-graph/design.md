# node-graph 设计

| 字段 | 值 |
|---|---|
| 状态 | 草稿 |
| 关联能力 | node-graph |
| 创建日期 | 2026-12-02 |
| 更新日期 | 2026-12-02 |
| 生成器 | devflow-guard/new |

## 背景

> 需求已确认，探索记录见 explore/node-graph/explore.md（含已排除方向与重新可行的前提）。

本项目是 ok-script 3 的桌面自动化应用，任务逻辑全部是 Python 代码；`scene_manager` 解决了
「怎么到某个画面」，但没有解决「到了之后按什么顺序做什么」——动作组合、条件判断与失败重试
仍要手写任务类。node-graph 提供一套可视化节点图编排与运行能力：在画布上用节点表达动作原语
与场景能力，用执行流决定顺序、类型化数据流传递识别结果，流程保存为 JSON 并由通用任务执行。

## 要解决的问题

- 现象：自动化流程只能用 Python 任务类表达，动作序列与分支散落在代码里；项目没有动作流程的
  可视化编排手段（`ok_tasks/` 与 `assets/graphs/` 为空，现有画布只是 `scene_manager` 的
  场景流转图）。
- 不做的后果：每个自动化需求都要写一个任务类，非开发者无法参与；调整顺序、加条件、换模板
  都要改代码并重启；同一套「识别 → 判断 → 点击 → 等待」在不同任务里重复实现且互不兼容。
- 本能力提供：可视化节点图流程编排与运行——节点表达动作原语（点击 / OCR / 模板匹配 / 等待 /
  条件 / 循环）与场景能力（识别当前场景 / 跳转 / 获取区域 / 等待场景），执行流决定顺序、
  8 类类型化数据流传递结果；流程存 JSON（编辑区 `ok_graphs/` ↔ 产物区 `assets/graphs/`），
  通用任务按配置选择流程执行，运行中高亮当前节点并输出日志。

## 候选方案

以下列出 6 个候选：A 为选定方案，B–E 为被否决路线，F 为对照基线。

| 方案 | 做法 | 代价 | 前提 |
|---|---|---|---|
| A. ReactFlow + 本地 HTTP + Edge `--app`（选定） | React + TypeScript + Vite + `@xyflow/react` 构建编辑器页面；Python 本地 HTTP 服务提供流程 CRUD、静态资源、运行事件流与执行控制，随机令牌鉴权；Edge/Chrome `--app` 以专用 profile 打开独立单例窗口；执行器线程在服务端运行，前端只读展示运行状态；流程 JSON 存编辑区 `ok_graphs/`，发布到产物区 `assets/graphs/` | 引入 Node/Vite 前端构建链与 React 依赖，打包需带前端静态产物；需自建 HTTP 服务、令牌鉴权、事件流与执行器线程协同；ReactFlow 核心不含撤销重做与复制粘贴，需自行实现；调试链路长（前端 + 服务 + 执行器） | 接受引入前端工具链与本地 HTTP 服务；目标机器有 Edge/Chrome（无则降级默认浏览器）；接受独立窗口而非主界面内嵌；本机 Node 24.18 / npm 12 已实测可用 |
| B. PySide6 QtWebEngine 内嵌 ReactFlow | 用 QtWebEngine 在主窗口内嵌 ReactFlow 页面，WebChannel 桥接 Python/JS，无独立 HTTP 服务 | `ok-pyside-minimal` 实测不含 WebEngine/WebChannel；新增 `PySide6-Addons` 约 200MB，与精简包同名覆盖，打包体积显著增大；Qt/JS 桥接与线程模型复杂 | 项目放弃精简 Qt 包、接受体积翻倍；或上游改用完整 PySide6 |
| C. QGraphicsView 自绘画布 | 用 Qt QGraphicsView 自绘节点、端口、连线与参数控件，复用项目 `flow_canvas.py` 的缩放/拖拽经验 | 节点内嵌表单（下拉/文本/数字）与类型化端口需自绘；框选、吸附、撤销重做、右键菜单全自研；交互体验与 ReactFlow 差距大 | 用户放弃 ReactFlow 要求；或前端工具链不可用 |
| D. 复用 `scene_manager` 的 `flow_canvas` | 直接复用场景管理的画布代码与图模型，扩展为动作流程编辑器 | 语义不同（场景跳转 vs 动作流程），节点/边/端口需重写；现有画布无类型化数据端口与内联参数 | 放弃 ReactFlow，且场景画布已通用化为图编辑器 |
| E. pywebview 独立窗口 | pywebview 创建独立 WebView 窗口加载 ReactFlow 页面；或独立子进程 + IPC | GUI 事件循环必须在主线程，Qt 主循环已占用主线程，子线程调用直接报错；子进程方案需双进程架构、IPC、窗口生命周期与事件转发 | pywebview 支持外部事件循环或 Qt 后端且不引入 WebEngine；或接受双进程架构 |
| F. 什么都不做 | 继续用 Python 任务类手写流程，不提供可视化编排 | 非开发者无法参与；每个自动化需求都要写任务类；「识别 → 判断 → 点击 → 等待」在不同任务里重复实现；调整顺序、加条件、换模板都要改代码并重启 | 接受现状；或可视化编排需求由其他工具满足 |

B–E 的否决理由与重新可行的前提已逐行写入「前提」列，与探索记录「已排除」一节一致；F 是对照基线，其「前提」即需求消失或他处满足。

## 实现手段

按依赖深度从浅到深：显式扩展点 → 继承覆写 → 观察事件 → 侵入式替换。

- 选定哪一级：**显式扩展点**。项目在 `src/config.py:129` 提供唯一接线点
  `from extensions import bootstrap; bootstrap.apply(config)`；能力清单在
  `extensions/capabilities/registry.py` 的 `CAPABILITIES`。新增
  `extensions/capabilities/node_graph/` 并在清单追加一行即可，装配逻辑不改。
- 注册内容：能力包 `register(config)` 向 `custom_tabs` 追加主界面 Tab、向 `onetime_tasks`
  追加通用执行任务；Tab 继承框架 `CustomTab`，任务继承 `BaseTask`。
- Tab 分组：设置 `section = "develop"`，复用项目既有的
  `extensions/patches/main_window_tab_section.py`（该 patch 已存在并服务 `scene_manager`），
  不新增对上游的侵入。
- 编辑器窗口：独立浏览器进程 + 本地 HTTP 服务，不修改上游 Qt UI；服务与前端产物是能力包
  自有代码，随 `extensions/` 交付。
- 若上升过级别，逐级说明上一级为何不可行：无。除复用既有 Tab 分组 patch 外，不需要继承
  覆写、事件订阅或侵入式替换，也不需要修改任何上游文件。

## 节点集

| 分组 | 节点 |
|---|---|
| 流程控制 | 开始、条件、计数循环、条件循环、序列（固定 4 出口）、跳出循环、停止流程（可选成功 / 失败） |
| 基础动作 | 点击、等待、按键、输入文本 |
| 识别 | OCR、模板匹配、OCR 并点击、模板并点击 |
| 场景 | 识别当前场景、跳转指定场景、获取场景区域、等待场景出现 |
| 数据 | point 构造 / 解包、rect 构造 / 解包 |

参数细节：OCR 三种匹配模式（包含 / 精确 / 正则，正则校验语法）；点击支持左 / 中 / 右键、双击、长按、
拖动、中键滚动；条件循环支持 while / do-while 与必填最大轮数。

## 端口类型与颜色

执行端口为圆形（进入 / 成功 / 失败）；数据端口为方形，8 类各占独立色相，悬停显示「中文名 + 英文标识」。
浅色用 500 系、深色用 400 系，前后端类型表同源（Q32–Q36）。

| 类型 | 中文名 | 浅色 | 深色 |
|---|---|---|---|
| `text` | 文本 | `#3b82f6` | `#60a5fa` |
| `point` | 坐标点 | `#10b981` | `#34d399` |
| `rect` | 矩形 | `#f59e0b` | `#fbbf24` |
| `scene` | 场景 | `#8b5cf6` | `#a78bfa` |
| `area` | 区域 | `#06b6d4` | `#22d3ee` |
| `template` | 模板 | `#ec4899` | `#f472b6` |
| `int` | 整数 | `#eab308` | `#facc15` |
| `bool` | 布尔 | `#ef4444` | `#f87171` |

## 实测证据

本机实测（环境：Windows 10 Pro for Workstations · 项目 `.venv` · 2026-12-02）：

```text
# 1) PySide6 精简包不含 QtWebEngine（否决候选 B 的关键事实）
.venv/Scripts/python.exe -c "import PySide6; print(PySide6.__version__)"
→ PySide6 6.12.0
.venv/Scripts/python.exe -c "from PySide6 import QtWebEngineWidgets"
→ ImportError: cannot import name 'QtWebEngineWidgets' from 'PySide6'

# 2) 前端工具链可用（候选 A 的前提）
node --version → v24.18.1
npm --version  → 12.0.2

# 3) 框架可导入
.venv/Scripts/python.exe -c "import ok"
→ import 成功（ok 包未暴露 __version__）

# 4) 项目扩展接线点与主窗口尺寸
src/config.py:129  from extensions import bootstrap; bootstrap.apply(config)
src/config.py:11   window_size 1560×820
extensions/capabilities/registry.py:22  CAPABILITIES 清单
```

外部资料（非本地实测，检索 2026-11-26，来源见探索记录「既有方案调研」）：

```text
@xyflow/react 13.0.3（MIT，peer React >=18）：节点/连线/框选/缩放/isValidConnection/
snapToGrid 内置；撤销重做、复制粘贴、对齐辅助线不在核心（Pro 示例）。
pywebview 6.2.1：GUI 事件循环强制主线程，子线程调用抛 WebViewException（否决候选 E）。
```

## 结论

选 A（ReactFlow + 本地 HTTP + Edge `--app`）。理由：

- 唯一同时满足「ReactFlow 交互」「独立窗口可控尺寸与单例」「不引入 QtWebEngine」的路径；
- 前端工具链已实测可用（Node v24.18.1 / npm 12.0.2），框架与扩展接线点无需改动上游；
- 代价（HTTP 服务、令牌鉴权、构建链、撤销重做自研）已在候选表列明，且探索记录已对窗口、
  发布、保存、端口与场景集成给出决策。

此处只是建议，最终结论以决策记录为准：`extensions_docs/explore/node-graph/explore.md`
（Q1–Q45）与后续补充的 ADR（`decisions/`）。

范围边界以探索记录「不做」清单为准：首版不做导出/导入、并行 DAG / 状态机、表达式引擎、任务/子图
节点、内联模板图片、QtWebEngine 内嵌、pywebview、复用 `scene_manager` 画布、MiniMap 与对齐辅助线、
全局展开/折叠开关、通用 pack/unpack 与 area 构造节点、运行期屏蔽外部 submit；不允许流程在编辑器
关闭后继续运行（服务本身常驻）；不修改任何上游文件。

## 未解问题

- 打包（`pyappify`）后前端静态资源与 HTTP 服务的路径解析。
- 执行器线程向事件循环投递事件的方式与线程安全。
- 类型化端口连线校验在前端与后端 schema 的一致性。
- 单窗口「聚焦已有窗口」的实现方式。
- 编辑器运行与框架执行器/任务暂停语义的对接。
- 撤销重做与复制粘贴的具体实现（ReactFlow 核心不含，需选库或自研）。

前 5 条与探索记录「未定项」一致；第 6 条是设计阶段新识别项，实施时一并验证并记入偏差。
