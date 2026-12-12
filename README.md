# Blinvo · Offblink

> 在约束里造系统 —— 终端里、cmd 里、0.56MB 里的那种。

`Python` · `Qt（PyQt5 / PyQt6 / PySide6）` · `Java（Spring Boot + Spring Cloud）` · `TypeScript` · `C#（WinUI 3 / WinForms）` · `Rust（Tauri 2）` · `Batch` · `PowerShell`

---

### 1 · Fungi — 多主机房间式分布式 agent

每台主机是一个节点，节点内可以继续下派子 Agent；房间协议负责发现、加入与广播，带 WebUI 与 i18n。CI 是 `pytest + ruff + Playwright` 三道门禁，release 自动发版。

→ [CN-Fungi/Fungi](https://github.com/CN-Fungi/Fungi)

<sub>[Pot](https://github.com/Offblink/Pot) 同源，是受 Dot 类「常驻总管 + 任务看板」模型启发的复刻：Kotlin Compose 启动器 + Python 引擎 + UI Automation。</sub>

### 2 · GhostWorld — 自研 3D 引擎 + 编辑器 + 元世界

0.56MB，纯软件渲染。引擎、地图编辑器、元世界是一起长出来的；[GhostMaze](https://github.com/Offblink/GhostMaze_Made_By_LightCasting) 是同一套光照与射线思路的原型。

→ [GhostWorld](https://github.com/Offblink/GhostWorld)

### 3 · Spore — 一个需求，五个端

浏览器扩展（MV3 + sidePanel）、Android、桌面、云后端（Spring Boot + Spring Cloud：Eureka 注册中心 + 网关 + JWT）、宣传片（Remotion）。一个需求拆到五个端，共用同一套同步协议。

→ [Spore](https://github.com/Offblink/Spore) · [Spore-Mobile](https://github.com/Offblink/Spore-Mobile) · [Spore-GUI](https://github.com/Offblink/Spore-GUI) · [Spore-Cloud](https://github.com/Offblink/Spore-Cloud) · [Spore-Promo](https://github.com/Offblink/Spore-Promo)

### 4 · Qt 桌面应用 — 三代都上手过

PyQt5 → PyQt6 → PySide6（+ qfluentwidgets）。代表作：[Feel](https://github.com/Offblink/Feel)（音视频/图片查看）、[MDPad](https://github.com/Offblink/MDPad)（Markdown 阅读器与编辑器）、[VIMD](https://github.com/Offblink/VIMD)（同一需求的 Textual TUI 版）、[Flower](https://github.com/Offblink/Flower)（多流分段下载）。

### 5 · Batch — 6217 行纯 cmd

`●＆▲`（3460 行字符世界，`○ △ ▲ ■ □ ☆` 全靠字符渲染）、`黎明之后`（2486 行，`mode con 56×21` 固定画布）、兰顿蚂蚁、Game of Life 2.0。没有画布、没有库、没有 API，只能跑在 Windows cmd 里，零维护价值 —— 但它是我第一次自己造渲染。

→ [batch](https://github.com/Offblink/batch)

### 6 · 三件黑科技 — 极端约束下达成

[F6T](https://github.com/Offblink/F6T)：FFmpeg + Sixel，在终端里放电影。
[whereami](https://github.com/Offblink/whereami)：不用 GPS、不要 API Key，扫 Wi-Fi + protobuf 反查定位。
[beep_player](https://github.com/Offblink/Beep_Player)：没有声卡，照样放音乐。

### 7 · 系统原生

[Dyn](https://github.com/Offblink/Dyn)：DirectComposition + D3D11 动态壁纸。
[TongQue](https://github.com/Offblink/TongQue)：WinUI 3。
[Ake](https://github.com/Offblink/Ake)：Tauri 2 + Svelte。
[Unlock](https://github.com/Offblink/Unlock)：WinForms / net48。

### 8 · 手写前端 + 自研设计体系

刻意不用框架：[Metro.css](https://github.com/Offblink/Metro.css)（Win8 Metro）、[Mobile-Design](https://github.com/Offblink/Mobile-Design)（M3 Expressive / Apple HIG / 液态玻璃）、[AA-Design](https://github.com/Offblink/AA-Design)（灵动岛）、[Gasp-Design](https://github.com/Offblink/Gasp-Design)（2D/3D 组件）、[meta-design](https://github.com/Offblink/meta-design)（StyleX + esbuild）。前端侧 [TRead](https://github.com/Offblink/TRead)、[Riddle--](https://github.com/Offblink/Riddle--) / [RiddlePlus](https://github.com/Offblink/RiddlePlus)、[DAS](https://github.com/Offblink/DAS) 也全是零构建。

### 9 · Note — 93 篇笔记 + 答案核查

[Big3-A-Review](https://github.com/Offblink/Big3-A-Review)：分科笔记 93 篇，外加「答案出入」「未决题目」两套自查表 —— 记下来之后要能对得上账。

<sub>论文侧：[Ouro-Paper](https://github.com/Offblink/Ouro-Paper)，LaTeX 版论文，合著，负责撰写与实验协作。</sub>

---

### 在补的短板

- **数据层** —— 关系型只有 MySQL，没有版本化迁移（Flyway / Alembic），没有缓存与队列。下一步把 Fungi 的房间状态搬出内存，Redis 管在线成员。
- **并发模型** —— 现在停在 `threading` + 标准库 HTTP。要走到事件循环、背压、断线重连，而且带实测数字。
- **一条深水区** —— 所有系统都停在应用层。二选一扎下去：把 GhostWorld 从软件渲染推到 GPU，或者写一个真跑得动的字节码 VM。
- **被外人使用** —— 最高星仓库 15，没有一个库被别人依赖过。要把 [VisioRender](https://github.com/Offblink/VisioRender) / [whereami](https://github.com/Offblink/whereami) 正式发到 PyPI，接受兼容性与 issue 的压力。

---

<sub>Always Curious & Love Everything.</sub>
