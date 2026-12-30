# dnd-kit — 拖放工具包

来源：github.com/clauderic/dnd-kit（MIT，2026-12-31 核实）。文档 dndkit.com。
新版架构分层：框架无关核心 @dnd-kit/abstract + DOM 层 @dnd-kit/dom + 各框架适配（React/Vue/Svelte/Solid），另有 @dnd-kit/dom/sortable 做可排序列表。

## 是什么
- 现代拖放：列表、网格、多容器、嵌套、变高条目、虚拟列表、2D 场景。
- 输入全支持：指针/鼠标/触摸/键盘传感器；无障碍内置（ARIA、读屏播报、键盘操作）。
- 碰撞检测、动画、传感器都可自定义扩展。

## 安装（只记录，未装）
```bash
npm install @dnd-kit/dom            # 原生 JS
npm install @dnd-kit/react          # React
```
用法按 dndkit.com quickstart：注册 draggable/droppable、监听 dragstart/dragover/dragend 更新数据顺序；排序场景直接用 sortable 层。

## 适用与适配
- 羊毛情报局：收藏/已领取卡片拖动排序、专区之间拖拽归类时最对症；但 Space 是单文件 HTML，原生版 @dnd-kit/dom 可经 CDN ESM 引入，体积与外网依赖要权衡。
- Space 单文件优先原生实现：简单列表排序用 Pointer Events + transform 自己写（约百行），处理好触摸滚动冲突与落点占位即可；多容器/虚拟列表/键盘无障碍要求高时再引 dnd-kit。
- aivorka 站：后台配置排序类页面可用；营销页用不上。
- 注意移动端：拖拽与页面滚动手势冲突，长按起拖是惯例，别做成一摸就拖。
