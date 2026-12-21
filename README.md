# TPMS LAB 构造器 · Windows 桌面版（Tauri v2）

把单文件网页版 `TPMS_LAB_Constructor_v1.1_zh-CN.html` 装进 Tauri v2 的窗口里，  
得到可在 Windows 11 上双击运行的 exe。算内核仍是页面里的那份 JS；  
壳层只补了“原生另存为对话框”和“参数记忆”两件事，外加两个可脚本化的自检入口。

当前版本 **1.1.0**：在 1.0.0（汉化 + 浅色调 + 桌面封装）的基础上，曲面方程由 12 种扩充到  
**35 种**（新增 23 条，整理自 bilbo 的 OpenSCAD 方程库，见 §3.1 与 `NOTICE.md` §5）。

这份代码对应《TPMS LAB 构造器迁移策略评估（Windows 11）》里的 **路线 C（Tauri v2）**。

## 0. 署名与许可（CC BY 4.0）

本程序是 **bilbo** 对 **TPMS LAB · Constructor** 项目的桌面封装，遵循上游程序原有的许可协议 ——  
**Creative Commons Attribution 4.0 International（CC BY 4.0）**。

| 项目      | 内容                                                                                                    |
| ------- | ----------------------------------------------------------------------------------------------------- |
| 上游项目    | TPMS LAB · Constructor — Parametric Generation, Analysis and Export of TPMS Structures                |
| 数据集     | Mendeley Data，Version 1，DOI `10.17632/xxy8kzpgpc.1`，<https://data.mendeley.com/datasets/xxy8kzpgpc/1> |
| 贡献者     | Danila Ivanov、Anton Eremin、Sofya Zinina、Nikita Kechin、Igor Kuznetsov、Natalia Nikitchenko              |
| 机构 / 资助 | Samara State Technical University；Russian Science Foundation 项目 `23-79-10044-П`                       |
| 许可      | CC BY 4.0，<https://creativecommons.org/licenses/by/4.0/>                                              |

上游数据集文件的许可声明原文：

> The files associated with this dataset are licensed under a Creative Commons  
> Attribution 4.0 International licence.  
> What does this mean? You can share, copy and modify this dataset so long as you give  
> appropriate credit, provide a link to the CC BY license, and indicate if changes were  
> made, but you may not do so in a way that suggests the rights holder has endorsed you  
> or your use of the dataset. Note that further permission may be required for any  
> content within the dataset that is identified as belonging to a third party.

也就是说：可以共享、复制、修改（含商用），但必须**署名**、**给出许可链接**、**说明是否改动**，  
且不得暗示原作者或权利人背书；数据集内标明属于第三方的素材可能需另行取得许可。  
本封装的改动（汉化、浅色配色、桌面壳）与逐条对照见 [`NOTICE.md`](NOTICE.md)。

这份署名在程序里的落点：程序内「关于」对话框、右栏底部的常驻署名行、页头副标题、  
`TPMSLAB-Constructor.exe --version`、exe 资源里的「公司 / 版权」字段，以及发行包内的  
`使用说明.txt` 与 `NOTICE.md`。

## 1. 产物

| 文件                        | 说明                                              |
| ------------------------- | ----------------------------------------------- |
| `TPMSLAB-Constructor.exe` | x64 GUI 程序，约 3.5 MB                             |
| `WebView2Loader.dll`      | WebView2 加载器，**必须与 exe 同目录**（与 Tauri 官方安装包布局一致） |
| `使用说明.txt`                | 面向使用者的说明（含署名与许可一节）                              |
| `NOTICE.md`               | 署名与许可全文：上游出处、CC BY 4.0 条款、改动清单、方程整理来源           |

Windows 11 自带 WebView2 运行时（随系统分发的 Evergreen 版），因此不需要额外安装；  
若目标机是精简系统，装一次微软的 *WebView2 Runtime* 即可。

## 2. 目录结构

```
tauri-tpmslab/
├── NOTICE.md                     ★ 署名与许可：上游出处、CC BY 4.0、改动清单
├── Cargo.toml                    工作区：src-tauri（壳） + crates/tpms-host（纯逻辑）
├── .cargo/config.toml            交叉编译到 x86_64-pc-windows-gnu 的 linker 配置
├── crates/tpms-host/             ★ 可脱离窗口单测的宿主逻辑（18 个单测）
│   └── src/lib.rs                文件名净化、扩展名补全、设置快照、体积可读化、链接白名单
├── src-tauri/                    ★ Tauri 壳
│   ├── Cargo.toml
│   ├── build.rs                  把 vendor/wv2dll 加入链接搜索路径 + tauri_build
│   ├── tauri.conf.json           窗口 1500×940、标识符 ru.tpms.lab.constructor、withGlobalTauri
│   ├── capabilities/default.json 只放行 core:default（业务能力走自定义命令）
│   ├── icons/icon.ico            应用图标（三环相交的极小曲面意象）
│   └── src/
│       ├── main.rs               入口：命令行开关分流 + 装配 Builder
│       ├── commands.rs           save_export / load_settings / store_settings / app_info / open_url
│       ├── selftest.rs           --self-test：不开窗的宿主逻辑自检（14 项）
│       └── smoke.rs              --smoke：开窗跑页面探针的端到端自检
├── dist/                         ★ 前端（被嵌入 exe）
│   ├── index.html                中文版页面 + 两处 <script src>
│   ├── host-bridge.js            桥接层：把 __TAURI__.core.invoke 包成 TPMS_HOST
│   └── host-shell.js             适配层：替换 download()、参数记忆、探针
├── tools/make_dist.py            由浏览器版 HTML 生成 dist/index.html 的脚本
├── tools/verify_equations.py     ★ 35 条方程与参考式的逐点校验（Node + numpy，5 项）
├── tests/frontend_test.py        无头 Chromium 回归（96 项，无需 Windows）
└── vendor/wv2dll/                WebView2Loader.dll 与其导入库（交叉编译用）
```

## 3. 架构：壳很薄，桥很窄

```
┌──────────────────────── WebView2（系统组件）────────────────────────┐
│  dist/index.html  ← 由浏览器版生成（含 35 条曲面方程与方程预览）       │
│    ├─ 约 1500 行 JS：35 条方程 / Surface Nets / 热模型 / 着色器 / 导出 │
│    ├─ host-bridge.js   见 window.__TAURI__ → 构造 TPMS_HOST           │
│    └─ host-shell.js    只替换 download()，加参数记忆与探针            │
└───────────────┬──────────────────────────────────────────────────────┘
                │  invoke（6 个命令）
┌───────────────▼──────────────────────────────────────────────────────┐
│  src-tauri（Rust）                                                   │
│    save_export(name,text) → rfd 原生“另存为” → 写盘 → 回传路径与体积   │
│    load_settings / store_settings → %APPDATA%\ru.tpms.lab.constructor │
│    app_info → 版本 / 平台 / WebView2 版本 / 设置文件路径              │
│    open_url → 白名单内的署名/许可链接，交给系统浏览器打开              │
│    smoke_report → 仅 --smoke 模式下的探针回执                         │
└───────────────┬──────────────────────────────────────────────────────┘
                │  纯函数调用
┌───────────────▼──────────────────────────────────────────────────────┐
│  crates/tpms-host（无 Tauri、无 Windows 依赖，可在任何平台单测）       │
└──────────────────────────────────────────────────────────────────────┘
```

### 前端改动清单（全部在 host-shell.js，共 1 个函数被替换、3 处新增逻辑）

1. **导出**：`window.download(name, data)` 换成调用 `save_export`。  
   原实现是 `Blob + a[download].click()`，在 WebView2 里既没有路径提示也无法选目录；  
   现在弹系统“另存为”，成功后 toast 显示 `已保存：<路径>（<体积>）`。  
   页面里 5 处导出调用（STL / OBJ / CSV / PLY / 热分析 CSV）**一行未改**。
2. **参数记忆**：监听 `input`/`change`（捕获阶段），700 ms 防抖后把 53 个控件的值  
   （`input[id]` 与 `select[id]`，排除 `solidPreset`/`fluidPreset` 两个“动作型”下拉）  
   写入 `settings.json`。启动时读回，只对**值不同**的控件回填，并派发 `input`/`change`  
   让页面自己的处理器同步联动标签（如 `thick→thickV`）并触发重算。  
   三条防御：只接受确实存在的 `<select>` 选项（旧设置里的失效取值不会把下拉框清空）、  
   键名与长度由 Rust 侧二次过滤、版本号不符直接丢弃而不是硬套。
3. **探针**：`window.__TPMS_SMOKE__()` 只在 `--smoke` 时被壳调用，读 `#tris/#verts/#phi`  
   与 `#view` 画布尺寸回执，不参与正常运行。
4. **版本与署名**：页头加「关于」按钮与版本副标题，右栏底部加常驻署名行，点开是「关于」对话框  
   （版本、上游项目与贡献者、CC BY 4.0 条款原文与解读、本版改动、运行时/设置文件路径）。  
   对话框里的外部链接走 `open_url` 命令，由 Rust 侧 `is_allowed_url` 白名单校验后交给系统浏览器；  
   界面文字与 `UPSTREAM` 常量集中在 `host-shell.js` 一处，便于日后改版本号。

### 3.1 页面本体（v1.1.0）新增的方程与预览

- `funcs` 由 12 条增至 35 条：前 12 条与 1.0.0 逐字一致；新增 23 条按  
  `tpmsFromNodalSurfaceEquationV3.scad` 转录，常数项（−0.95、+0.32 等）与原式一致并入方程；
- `tpmsEq` 为每条方程保存「显示用表达式 + 出处 / 亏格 / 建议分辨率 / 奇点提示」，  
  选中曲面时实时显示在「曲面类型」下方（`#eqPreview` / `#eqNote`）；
- 下拉框按 4 个 `<optgroup>` 分组：经典 TPMS（14）、Fischer–Koch 系列（6）、  
  复合/衍生与变体（14）、特殊单周期（1）；
- Scherk 塔按单周期特性处理：`clip()` 把每个单元的相位重映射到 ±2.2 rad（与 .scad 默认 `W` 相同），  
  因此每个单元内是一座居中的十字翼塔，多单元时各自独立并由外边界封闭；
- 构建完成时写入 `window.__TPMS_BUILD__`（seq / type / tris / verts / phi），  
  供壳探针与回归测试等待完成，不参与任何界面逻辑。

`f`（cos x cos y cos z）与 `w` 的零集含梯度趋零的线/点，距离加厚法会在那里局部收缩，  
方程提示中已注明；`f` 用「带状 |f| ≤ t」加厚也可正常出网格（测试已覆盖）。

## 4. 构建

### 4.1 在 Windows 上（推荐，可继续用 `tauri build` 打安装包）

前置：Rust（MSVC 工具链，`x86_64-pc-windows-msvc`）、Node 20+。

```powershell
cargo install tauri-cli --version "^2"
cd tauri-tpmslab
cargo tauri build            # 产出 exe、NSIS 安装包；dist/ 会被自动嵌入
```

本仓库没有用 `beforeBuildCommand`，因为 `dist/` 已经随仓库提交；  
若改了浏览器版 HTML，先执行 `python3 tools/make_dist.py <浏览器版.html> dist/index.html`。

### 4.2 在 Linux 上交叉编译（本次交付采用的方式）

前置：`mingw-w64`（`gcc-mingw-w64-x86-64`）、`rustup target add x86_64-pc-windows-gnu`。

```bash
cargo build --release --target x86_64-pc-windows-gnu
# 产物：target/x86_64-pc-windows-gnu/release/TPMSLAB-Constructor.exe
```

两点说明：

- Tauri 官方只在 Windows + MSVC 上支持打包安装程序，交叉编译只能出 exe，不出 NSIS/MSI；
- `webview2-com-sys` 在非 MSVC 工具链下链接 `WebView2Loader.dll`，所以  
  `src-tauri/build.rs` 把 `vendor/wv2dll/` 加进链接搜索路径，产物旁边要带这份 DLL。

## 5. 测试

五层，从快到慢：

| 命令                                    | 验证什么                                                                                                                                      | 本次结果                                               |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| `cargo test -p tpms-host`             | 文件名净化、路径穿越、保留设备名、扩展名补全、设置快照与版本拒绝、体积可读化、外部链接白名单（含伪装域名）                                                                                     | **18 项通过**                                         |
| `python3 tools/verify_equations.py`   | 35 条方程与参考式逐点比对（44 点，最大误差 8.9e-15）、方程元数据/选项一致性、每条方程跨零且零集非空                                                                                 | **5 项通过**                                          |
| `python3 tests/frontend_test.py`      | 无头 Chromium + 假 `__TAURI__`：桥接、导出、参数落盘/恢复、探针、关于对话框，以及 **35 种曲面逐一构建**（薄壁 / 正相 / 负相共 105 次）、方程预览、新曲面 STL 导出与热防护联动、Scherk 多胞、F 曲面两种加厚法、新选项恢复 | **96 项通过**                                         |
| `TPMSLAB-Constructor.exe --self-test` | 真实 exe 的宿主逻辑 14 项（含链接白名单）+ 真实写盘（1.2 MB 导出文本、settings.json 往返）                                                                             | **14 项通过**（Wine 中实跑）                               |
| `TPMSLAB-Constructor.exe --smoke`     | 开窗 → 内嵌页面加载 → 默认构建 → 探针回执                                                                                                                 | Linux 同源构建 **3/3 通过**；exe 未能在沙箱里验证（无 WebView2 运行时） |

`--smoke` 报告示例（Linux 构建，WebKitGTK 跑同一份 Rust 与前端代码；`about` / `types=35` / `eqPreview`  
确认内嵌的是带署名与 35 条方程的那份前端）：

```
ok=true
退出码=0
{"tris":"59,328","verts":"29,600","phi":"60.94 %","canvas":"872x870","webgl2":true,"about":true,"types":35,"eqPreview":true,"mode":"sheet"}
```

## 6. 命令行开关

| 开关            | 行为                                             | 退出码                |
| ------------- | ---------------------------------------------- | ------------------ |
| 无             | 正常开窗                                           | —                  |
| `--version`   | 打印版本、封装者、上游出处与 CC BY 4.0 许可                    | 0                  |
| `--self-test` | 不开窗，只测宿主逻辑；报告写到 `%TEMP%\tpms-lab-selftest.txt` | 0 通过 / 1 失败        |
| `--smoke`     | 开窗轮询探针约 40 秒；报告写到 `%TEMP%\tpms-lab-smoke.txt`  | 0 通过 / 1 失败 / 2 超时 |

GUI 子系统程序没有自己的控制台，`--self-test` 会 `AttachConsole` 借父进程的控制台，  
所以在 `cmd`/PowerShell 里能直接看到输出，重定向到文件也可以。


## 7. 已知边界

- **x64 only**：只编了 `x86_64`，未做 ARM64。
- **未做代码签名与安装包**：首次运行会有 SmartScreen 提示；正式分发应加签名与 NSIS。
- **三维渲染未在真 Windows 上验证**：沙箱里没有 WebView2 运行时，帧率、ANGLE 后端  
  切换（混合显卡下的已知抖动）需要在你机器上用 `--smoke` 与目视确认。
- **注册表/安全**：`settings.json` 只写在自己的配置目录，文件名经 `tpms-host` 净化，  
  不含路径穿越；导出文本由用户通过系统对话框选择落点，壳不写任意路径。
- 网页版仍保留全部浏览器能力（拖放、缩放、剖切、热分析），桌面版只是换了承载方式，  
  并未禁用其中任何一项。
- 高亏格曲面（如 CD g=121、FK C(S) g=65）在低分辨率下细长通道会欠采样，体积分数偏高属正常；
  方程提示里给出了建议分辨率（可用 `resNumber` 数字框输入到 128）。
- `scherk` 为单周期曲面，X/Y 窗口 ±2.2 rad 之外被截断；多单元时相邻塔不拼接，属该曲面的定义使然。

## 8. 版本记录

| 版本 | 日期 | 变更 |
| --- | --- | --- |
| 1.0.0 | 2026-12-21 | 汉化 + 浅色主题 + Tauri 桌面封装（原生另存为、参数记忆、关于/署名、`--self-test`/`--smoke`/`--version`） |
| 1.1.0 | 2026-12-21 | 曲面方程 12 → 35 种（新增 23 条，整理自 bilbo 的 `tpmsFromNodalSurfaceEquationV3.scad`，MIT）；下拉分组、方程预览、分辨率/奇点提示；Scherk 塔单周期裁剪；新增 `tools/verify_equations.py` 与全量曲面回归测试 |
