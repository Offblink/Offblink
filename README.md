# Blinvo 的个人主页！

> I wonder, I love.

`Python` · `Java（Spring Boot + Spring Cloud）` · `TypeScript`<br>
`C++（C++20 / Qt 6 QML / Win32）` · `Qt（PyQt5 / PyQt6 / PySide6）` · `C#（WinUI 3 / WinForms）`<br>
`Rust（Tauri 2）` · `Batch` · `PowerShell`

<sub>深浅差很多，见文末「我会一点 / 不会，正在学」。</sub>

---




### 1 · Tender — Windows 上的子操作系统

不止是外壳 —— 在 Windows 上自己长出一套桌面：不注入进程、不改系统文件、不要管理员权限、不引入 WebView。C++20 + Qt 6 Quick/QML + Win32 + OpenCV，约 8.9 万行 C++（含头文件，不含生成的拼音数据）+ 4.5 万行 QML。

- [Tender](https://github.com/Offblink/Tender) — 前身 Wag

开始屏幕 / 搜索 / 替代任务栏 / Charms / Alt+Tab·Win+Tab 切换器 / 文件窗口与桌面图标层（垃圾桶 / 涂抹多选）/ 动态壁纸 / 文件解锁 / 通知接管与通知中心 / Win+R 运行框 / 任务管理器 / 铜雀应用锁（含人脸 · 指纹）/ 闲置锁屏 / 待机 / 凤辣子使用时长 / 截屏·录屏·OCR·滚动截屏 / Win+H 本地语音输入 / 媒体查看器 Feel / 附近传输 / 离开一下 Agent / 自定义光标与放大镜 / 剪贴板历史（Win+V）/ 音量·静音键接管 / Picker API / 专属铃声·低电量接管 / 提醒·状态·月历，全在同一个 exe 里。

<sub>把 Dyn、TongQue、Unlock、凤辣子、Feel 等单点作品收成原生子系统；旧仓库保留。</sub>

<sub>[Breezer](https://github.com/Offblink/Breezer) — 配套默认浏览器（C++ / Qt 6 QML + WebView2），通过 Tender Picker API 调用文件选择器。</sub>

<sub>[Tender-Promo](https://github.com/Offblink/Tender-Promo) — Remotion 合成的宣传片工程与真实抓图素材。</sub>

### 2 · Fungi — 多主机房间式分布式 agent

每台主机是一个节点，节点内可以继续下派子 Agent；房间协议负责发现、加入与广播。CI 是 `pytest + ruff + Playwright` 三道门禁，release 自动发版。

- [CN-Fungi/Fungi](https://github.com/CN-Fungi/Fungi) — 房间协议、WebUI、i18n

<sub>[Pot](https://github.com/Offblink/Pot) — 同源，受 Dot 类「常驻总管 + 任务看板」模型启发的复刻：Kotlin Compose 启动器 + Python 引擎 + UI Automation。</sub>

<sub>[fungi-defense](https://github.com/Offblink/fungi-defense) — 这门课的答辩稿（open-slide，一页一个 React 组件）。</sub>

### 3 · GhostWorld — 自研 3D 引擎 + 编辑器 + 元世界

0.56MB，纯软件渲染。引擎、地图编辑器、元世界是一起长出来的。

- [GhostWorld](https://github.com/Offblink/GhostWorld) — 引擎 + 编辑器 + 元世界

### 4 · Spore — 一个需求，五个端

一个需求拆到五个端，共用同一套同步协议。

- [Spore](https://github.com/Offblink/Spore) — 浏览器扩展（MV3 + sidePanel）
- [Spore-Mobile](https://github.com/Offblink/Spore-Mobile) — Android
- [Spore-GUI](https://github.com/Offblink/Spore-GUI) — 桌面（PySide6）
- [Spore-Cloud](https://github.com/Offblink/Spore-Cloud) — 云后端（Spring Boot + Spring Cloud：Eureka + 网关 + JWT）
- [Spore-Promo](https://github.com/Offblink/Spore-Promo) — 宣传片（Remotion）

<sub>[spore-defense](https://github.com/Offblink/spore-defense) — 27 页系统详细设计答辩稿：BCE 抽取、PIM 类图、接口契约、E-R 与数据表、UI 原型（open-slide + React）。</sub>

### 5 · Qt 桌面应用 — 三代都上手过

PyQt5 → PyQt6 → PySide6（+ qfluentwidgets），一批带发版流程的成品。

- [Feel](https://github.com/Offblink/Feel) — 音视频与图片查看（已并入 Tender 为原生内置媒体查看器，旧独立版 EOL）
- [MDPad](https://github.com/Offblink/MDPad) — Markdown 阅读器与编辑器
- [VIMD](https://github.com/Offblink/VIMD) — 同一需求的 Textual TUI 版
- [Flower](https://github.com/Offblink/Flower) — 多流分段下载

### 6 · Batch — 13 岁，6217 行纯 cmd

十三岁，在正式学编程之前，是这门没有画布、没有库、没有 API 的语言，让我第一次自己造出渲染。它只能跑在 Windows cmd 里，今天也已经没有维护价值 —— 但后来所有「在约束里把东西造出来」的习惯，都是从这里开始的。七年过去，我二十岁。

那三个游戏（`●＆▲`、`黎明之后`、2048）的清单放在下一条。这一条我只想留给它教给我的东西：手上没有能力的时候，就先用手边唯一会的那样东西，把它做出来。

### 7 · 游戏 — 从字符像素到光线投射

从十三岁在 cmd 里用字符拼出画面，到十九岁自己写碰撞、渲染与对手 AI —— 十来个作品，每一个都能跑完、打通。

**13 岁 · 没有画布，只有字符**

- [batch](https://github.com/Offblink/batch) — `●＆▲`：3460 行文字冒险，生命 / 攻击 / BOSS / 商店 / `.jy` 存档，两小时剧情；`黎明之后` 是它的前作，2486 行
- 同在仓内 — `2048` 批处理版、`兰顿蚂蚁`、`Game of Life 2.0`

**之后 · 有库了，渲染、音效与对手都自己写**

- [GhostMaze_Made_By_LightCasting](https://github.com/Offblink/GhostMaze_Made_By_LightCasting) — 光线投射（raycasting）恐怖迷宫：A\* 寻路幽灵、三关卡 + HUD；另有单文件 Canvas 网页版，也是 GhostWorld 的前身 — 4499 行
- [STARBOOM](https://github.com/Offblink/STARBOOM) — 街机射击：粒子池、实时音效生成、权重 AI（目标锁定 / 规避 / 泥石流边界策略）、人机与双人模式 — 4333 行
- [Meteor](https://github.com/Offblink/Meteor) — STARBOOM 的 2D 前身：躲陨石、吃星星，碰撞与循环自己写，手感调过一遍 — 309 行
- [Big-Two](https://github.com/Offblink/Big-Two) — 《锄大地》广东 / 潮汕玩法：三条可出、A 当 1 作最小顺子、花色定胜负；带 AI 对手（能压就压、优先不拆牌、对手报单时改出多张）— 1165 行

其中两个原本是单文件脚本，2026 年回头重构成了包：规则与界面分开、能 `python -m` 起、各自带单测（两仓合计 30 个用例）。

### 8 · 「黑」科技 — 终端是黑的

字面意思：这三件都活在黑底白字的终端里，没有一行 GUI。

- [F6T](https://github.com/Offblink/F6T) — FFmpeg + Sixel，在终端里放电影
- [whereami](https://github.com/Offblink/whereami) — 一行命令定出位置：不用 GPS、不要 API Key，扫 Wi-Fi + protobuf 反查
- [Beep_Player](https://github.com/Offblink/Beep_Player) — 没有声卡，借 cmd 的蜂鸣声把音乐放出来

### 9 · 系统原生

- [Dyn](https://github.com/Offblink/Dyn) — DirectComposition + D3D11 动态壁纸
- [TongQue](https://github.com/Offblink/TongQue) — WinUI 3
- [Ake](https://github.com/Offblink/Ake) — Tauri 2 + Svelte
- [Unlock](https://github.com/Offblink/Unlock) — WinForms / net48

### 10 · 手写前端 + 自研设计体系

刻意不用框架，六套设计库都是自己写的。

- [Metro.css](https://github.com/Offblink/Metro.css) — Win8 Metro
- [Mobile-Design](https://github.com/Offblink/Mobile-Design) — M3 Expressive / Apple HIG / 液态玻璃
- [AA-Design](https://github.com/Offblink/AA-Design) — 灵动岛
- [Gasp-Design](https://github.com/Offblink/Gasp-Design) — 2D/3D 组件
- [meta-design](https://github.com/Offblink/meta-design) — StyleX + esbuild
- [Tonight](https://github.com/Offblink/Tonight) — Tender 的 QML 组件库与设计系统（81 个组件）

前端侧也全是零构建：

- [TRead](https://github.com/Offblink/TRead) — 纯前端 Markdown 阅读
- [Riddle--](https://github.com/Offblink/Riddle--) — 不需要 e-ink 的浏览器重生版
- [RiddlePlus](https://github.com/Offblink/RiddlePlus) — Riddle-- 的进化版

### 11 · Note — 93 篇笔记 + 答案核查

记下来之后要能对得上账。

- [Big3-A-Review](https://github.com/Offblink/Big3-A-Review) — 分科笔记 93 篇，外加「答案出入」「未决题目」两套自查表

<sub>论文侧：[Ouro-Paper](https://github.com/Offblink/Ouro-Paper) — LaTeX 版论文，合著，负责撰写与实验协作；研究本身出自 [zhihumomo](https://github.com/zhihumomo) 的 [ouro](https://github.com/zhihumomo/ouro)。</sub>

### 12 · 写作 — 从六岁的打油诗，到十九岁的长篇

《性转之梦》写于十二三岁，五千字。那时什么都不会，只有非写不可的劲。

**写身边的人** —— 不写「我很难过」，只写六块钱一袋的包子，和开了半个世纪的铺子。

- 《我的表姐》
- 《沙县老板》
- 《送别舍友》
- 《我们的林小姐》《萍萍》 — 同一个人，写了两篇
- 《湿漉漉的七年前》

**写虚构的人**

- 《一个市井女孩的独白》 — 六七岁视角，把纽扣埋进土里等它开花
- 《Freud》 — 白、蓝、黑的童话
- 《绿茶辩护书》 — 把死写成玩笑，两杯都没有毒
- 《碎彩窗》 — 十九岁写下的长篇：末日里的兄妹，与病房里的书写者，双线交叉，最后合流

另有文言三篇（《至暗时刻》《闲人浅话》《高考前七日夜记》）与若干旧体诗，都收在一本叫《拾荒集》的集子里 —— 捡回来的东西，一件也没丢。

→ 知乎：[Blinvo](https://www.zhihu.com/people/momo-91-4-42)

---

### 我会一点，但都不深

- **C#** —— WinUI 3 与 WinForms 各一个成品，别的没碰。
- **C++** —— 只做过 Tender（原 Wag）一个成品（C++20 + Qt 6 QML + Win32 + OpenCV），语言和 Win32 都还在边写边查。
- **Rust** —— 只会用 Tauri 2 做桌面壳，语言本身刚起步。
- **Go** —— 只写过 gorilla/mux + websocket 的小服务。
- **Kotlin** —— 只会写 Compose Desktop 启动器。
- **TypeScript** —— 前端写得多，类型系统用得浅。

### 不会，正在学

- **高并发下的服务治理** —— Java 是我主要写的语言之一（Spore-Cloud 那套 Eureka + 网关 + JWT 的多模块服务端是自己搭的），但限流、熔断、压测、容量估算还没真正做过。
- **数据层** —— 只会 MySQL 建表；版本化迁移（Flyway / Alembic）、缓存与消息队列都没用过。下一步想把 Fungi 的房间状态搬出内存。
- **并发模型** —— 停在 `threading` + 标准库 HTTP；事件循环、背压、断线重连还在补，补完会带实测数字。
- **深层系统** —— 所有项目都停在应用层。GPU 渲染和字节码 VM 都不熟，准备选一条从头学。
- **开源发布** —— 最高星仓库 16，没有库被别人依赖过。要学着正式发 PyPI，处理别人的 issue 和兼容性要求。

---

<sub>Always Curious & Love Everything.</sub>
