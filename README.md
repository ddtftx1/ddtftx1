<h1 align="center">AdroitHare8579</h1>

<p align="center">GitHub: ddtftx1</p>

<p align="center">我关心的是「这东西到底怎么跑起来的」，不是「它看起来好不好」。</p>

<p align="center"><a href="./README.md"><b>简体中文</b></a> · <a href="./README.en.md">English</a></p>

---

## 仓库

### Termux 工具箱

| 仓库 | 说明 |
|---|---|
| [trux-toolbox-core](https://github.com/ddtftx1/trux-toolbox-core) | 主包。Go + bubbletea 写的 Termux TUI 工具箱：多包管理器换源、TUI 文件管理器、下载、DNS 解析与 ping、文件校验等。 |
| [trux-toolbox-plugin-filemanager-ext](https://github.com/ddtftx1/trux-toolbox-plugin-filemanager-ext) | 文件管理器扩展附加包：格式归档 / MD5·SHA 校验 / SAF 本地存储。 |

架构约定：主包不扩张，功能域各自拆成独立附加包，语言无关。

### 安全研究

| 仓库 | 说明 |
|---|---|
| [xiaodu-qinghe-v20-security-audit](https://github.com/ddtftx1/xiaodu-qinghe-v20-security-audit) | 小度青禾学习手机 V20（Android 12 / 展锐 UMS9230）非官方系统应用安全审计：组件暴露清单、26 个有效漏洞、PoC 与 CVE-2024-31317 可用性评估。仅用于授权安全研究。 |

### 图形与游戏

| 仓库 | 说明 |
|---|---|
| [127M-Token-Maze](https://github.com/ddtftx1/127M-Token-Maze) | 100% 由 AI 编写的 3D 迷宫（Three.js）。一期开发 ¥19.6，二期 Agent 兼容重构 ¥2.1，人类只负责抠 SVG 和按回车。[在线体验](https://3dgames.mydesktop2026.dpdns.org) |
| [-mc-zhengren-java](https://github.com/ddtftx1/-mc-zhengren-java) | 「整人大师 Zhengren Master」——Minecraft 整人模组：571 个整人事件、14 大分类、5 档残酷等级。 |
| [mindbreak-1.0.0](https://github.com/ddtftx1/mindbreak-1.0.0) | 「精神污染 Mindbreak」——Minecraft 1.21.1 + Fabric 纯服务端整蛊模组，平均每 8～25 秒搞你一次，但不真让游戏崩溃。 |

### 工具

| 仓库 | 说明 |
|---|---|
| [mixbox](https://github.com/ddtftx1/mixbox) | 多算法图片混淆 / 解混淆启动器，支持可插拔的多语言算法后端。它只负责调度，本身不实现算法。 |

---

## 技术栈

| 层 | 内容 |
|---|---|
| 语言 | Go、Java、JavaScript、Python、Smali、Shell |
| 方向 | Termux TUI（bubbletea）、Fabric / Minecraft 模组、Three.js 前端、Android 组件审计与 PoC |
| 工程 | Git 工作流、deb 打包、口径对账脚本 |

---

## 工作方式

几条项目里一直在守的规矩，写在这里是因为它们直接决定了上面那些仓库长什么样：

1. **不接未经核实的结论。** 定级、可用性、兼容性都以实测结果为准；主链不成立就写成「不成立」，不硬凑。
2. **文档先于代码。** 命名、目录、接口边界这类结构性决策先落文档再动手。
3. **误判要回调并留痕。** 定级错了就改回来，保留修改记录，不悄悄删。
4. **口径可对账。** 文档里写的数量、版本、状态，必须能对上脚本输出或提交记录。

---

## 联系

- 邮箱：`ddtftx1@outlook.com`
- GitHub Issue 优先，任何仓库都可以开

---

<sub>本仓库只放自述。代码和文档在各自的项目仓库里一起提交。</sub>
