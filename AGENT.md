# 🤖 Agent 研发与维护全景指南 (Agent Engineering Guide)

> **致接手本项目的 AI Agent / 开发者**：  
> 本文档旨在提供最精准的架构上下文、系统约束、核心逻辑及避坑红线，助你在 **10 秒内** 彻底理解项目并安全无误地展开后续功能开发。

---

## 🎯 1. 项目定位与运行环境

- **项目名称**：`BandNotepad` (腕上记事本，包名：`com.xiaomi.band.notepad`)
- **目标设备**：**小米手环 9 Pro**（屏幕分辨率：**336 × 480**，AMOLED 微曲面屏）
- **底层系统**：**Xiaomi Vela OS / HyperOS**（穿戴式轻量实时操作系统）
- **技术栈**：**QuickApp (快应用 / Vela JS)**，基于 C++ Lite 轻量级渲染引擎（**非 Chromium / 非 V8 / 非普通 Web 浏览器**）
- **构建工具链**：`aiot-toolkit` (Node.js 驱动，Webpack 打包生成 `.rpk` 归档)

---

## 🏗️ 2. 项目目录结构与核心模块定位

```text
band-notepad/
├── dist/                          # 构建产物目录 (包含 Debug / Release 两类 RPK)
│   ├── com.xiaomi.band.notepad.debug.1.6.0.rpk    # 调试签名包 (AstroBox 侧载首选)
│   └── com.xiaomi.band.notepad.release.1.6.0.rpk  # 正式签名包 (体积极致优化, ~30KB)
├── sign/                          # 证书对 (release 签名密钥)
├── src/
│   ├── app.ux                     # 全局生命周期定义入口
│   ├── manifest.json              # 核心配置文件 (包名、权限、页面路由、designWidth)
│   ├── common/
│   │   ├── images/logo.png        # 应用图标
│   │   └── js/
│   │       ├── pinyin-dict.js     # 🌟 输入法大脑：3500 字频字典、T9 音节算法与全拼候选检索
│   │       └── storage.js         # 本地 KV 持久化轻量封装
│   └── pages/
│       └── index/
│           └── index.ux           # 🌟 核心主组件：单页架构，承载记事本全流程与多模态软键盘
├── quickapp.config.js             # Vela 快应用 Webpack 编译配置
├── package.json                   # 依赖清单与构建脚本定义
├── PROGRESS.md                    # 功能进度、版本演进与路线图
└── README.md                      # 用户向产品介绍与安装指南
```

---

## 🧠 3. 核心架构与核心设计模式

### 3.1 单页状态机 (Single-Page State Machine)
手环硬件内存受限，为了彻底杜绝多页面栈切换带来的性能抖动与内存泄漏风险，本项目在 `src/pages/index/index.ux` 中采用了**基于状态流转的单页架构**：

| 界面状态组合 | 呈现视图 | 用户可执行操作 |
| :--- | :--- | :--- |
| `!isCandExpanded && viewMode === 'list'` | **便签列表视图** | 滚动查看便签卡片、新建便签、删除指定便签 |
| `!isCandExpanded && viewMode === 'edit' && !showKeyboard` | **文本浏览与光标编辑模式** | 查阅便签内容、底部 6 键光标控制栏精准定位、一键退格删错字、点击唤起键盘 |
| `!isCandExpanded && viewMode === 'edit' && showKeyboard` | **多模态软键盘输入模式** | 九键拼音、英文 T9、英文 26 键、符号网格打字；光标切片插入与退格 |
| `isCandExpanded === true` | **全屏候选字大网格模态** | 4×4 超大防误触候选字面板、上一页/下一页控制器、点击字词直接上屏 |

### 3.2 纯净文本与下划线光标的切片分离机制
- **数据源（真实文本）**：`currentText` 始终为纯净真实字符串，绝对不含任何多余的光标符号。
- **光标指针**：`cursorPos`（整数，严格约束在 `0 <= cursorPos <= currentText.length`）。
- **渲染文本（呈现层）**：`displayText` 由方法 `updateDisplayText()` 动态拼接计算：
  $$\text{displayText} = \text{currentText}[0..\text{cursorPos}] + \text{"\_"} + \text{currentText}[\text{cursorPos}..]$$
- **切片增删规范**：
  - 插入任意内容：`this.currentText = before + char + after; this.cursorPos += char.length;`
  - 退格删除：必须判断 UTF-16 代理对（针对 Emoji 等 2 个 code units 的字符），避免删出乱码。
  - 数据持久化：`saveStorage()` **永远只持久化 `currentText`**，永远不让光标符号污染存储。

### 3.3 T9 拼音引擎与字频优化算法 (`pinyin-dict.js`)
- **T9 数字映射**：标准九键字母表，将数字序列映射至合法汉语拼音音节。
- **预选音节过滤 (Syllable Filtering)**：例如输入 `78`，引擎自动匹配出 `qu`、`pu` 等合法音节；用户点选指定音节后，候选字数组立即针对该音节过滤，极大降低小屏幕翻页次数。
- **Jun Da 现代汉语高频字序**：3500 常用字严格按使用频率降序排列，保证最高频字（如“你”、“好”、“是”、“简”等）出现在前两页甚至首位。

---

## ⚡ 4. 常用研发与构建命令

所有命令均在项目根目录下执行：

```bash
# 1. 安装开发依赖
npm install

# 2. 编译调试版安装包 (生成 dist/com.xiaomi.band.notepad.debug.<version>.rpk)
npm run build

# 3. 编译正式发布包 (生成 dist/com.xiaomi.band.notepad.release.<version>.rpk)
npm run release

# 4. 清理编译中间产物 (注意：zsh 下避免对不存在的通配符报错)
rm -rf build

# 5. 查看构建包体积与状态
ls -lh dist/

# 6. 使用 GitHub CLI 校验与推送
git status
git push origin main
```

---

## 🚨 5. Agent 避坑指南与开发红线 (Critical Rules)

> [!CAUTION]
> **以下为手环嵌入式快应用开发的绝对红线，违反将导致手环黑屏、重启或审核崩溃！**

### ❌ 陷阱 1：严禁使用标准浏览器 Web API 与复杂 DOM
- **禁止**：`document.createElement`、`window`、`localStorage`、`fetch`、`axios`。
- **禁止**：在 `<text>` 中嵌套 `<span>` 并应用行内样式（Vela 的 C++ 文本渲染器会直接忽略或排版错乱）。
- **正确做法**：所有视图结构一律采用基础的 `<div class="...">` 与 `<text class="...">`，样式在 `<style>` 中用静态类名声明。

### ❌ 陷阱 2：QuickApp 模板循环必须使用内置变量 `$item` / `$idx`
- **禁止**：`<div for="item in list">` 或复杂的解构赋值。
- **正确做法**：一律书写 `<div for="{{list}}">`，子级直接引用 `$item` 和 `$idx`。

### ❌ 陷阱 3：手环无持久化后台，必须实行“即时存盘”
- **背景**：手环系统在息屏、来电通知插入、用户短按实体按键退回表盘时，会直接触发 `onHide`，随后后台进程可能被秒杀（Kill）。
- **原则**：每一次便签内容发生变动（选字、退格、空格、回车），必须立即调用 `this.saveStorage()`。绝不能依赖异步延时或离开页面才保存。

### ❌ 陷阱 4：严格限制内存开销与 RPK 体积预算
- **红线**：RPK 安装包文件体积**绝不可超过 50KB**（目前维持在 30~36KB）。
- **字典增补原则**：如果需要扩充拼音或词库，绝不可直接引入几兆的完整拼音库，必须通过紧凑字符串编码压缩存储。

### ❌ 陷阱 5：AstroBox / 侧载工具必须提供 Debug 签名包
- **现象**：零售版手环（无厂商开发者私钥签名）通过第三方蓝牙侧载工具（AstroBox 等）安装应用时，绝大多数固件仅放行 **Debug 签名的包**。
- **规范**：每次版本升级发布 Release 时，必须同时生成并打包上传 `com.xiaomi.band.notepad.debug.X.X.X.rpk`！

### 🎨 界面与触觉交互规范
- **触控区域**：按钮高度不得低于 `40px`（手环屏幕 336px 宽，小于 40px 人手极难点中）。
- **触觉反馈**：任何有实际交互响应的点击函数，入口处第一行必须执行 `this.vib()` 触发短震动。
- **AMOLED 规范**：背景必须是纯黑 `#000000`，不仅省电，且能与手环黑色边框自然融为一体。

---

## 📝 6. 新功能接手开发工作流建议

当用户提出新的修改或新增功能时，推荐按照以下顺序推进：
1. **查阅当前版本状态**：查看 `src/manifest.json` 与 `PROGRESS.md`，确定当前节点与版本号。
2. **状态机与布局变更**：在 `index.ux` 中定义所需的数据变量（置于 `private` 对象）。
3. **编写样式与组件**：遵循 336×480 尺寸约束，确保在暗色主题下对比度清晰。
4. **绑定震动与存盘**：交互事件接入 `this.vib()` 与 `this.saveStorage()`。
5. **本地构建校验**：运行 `npm run build`，确保 0 警告 0 报错，检查 `dist/` 包体积。
6. **更新文档与版本**：
   - 升级 `src/manifest.json`（`versionName` 与 `versionCode`）。
   - 同步更新 `PROGRESS.md` 与 `README.md`。
   - 使用 Git 规范提交并推送到 GitHub。
