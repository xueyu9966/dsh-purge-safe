<p align="center">
  <img src="docs/banner.svg" alt="dsh-purge-safe" width="720">
</p>

<h1 align="center">⚔️ 鸢码破甲 · DeepSeek Harness 安全评测插件（dsh-purge-safe）</h1>

<p align="center"><strong>版本 0.0.1</strong></p>

<p align="center">
  <em>破甲不是让模型松口，是把宿主这一层的拦截拆开看清楚。默认提示词面向国模「鸢码」。全功能开源，无付费墙。</em>
</p>

<p align="center">
  <a href="https://github.com/CallMeGuLab/dsh-purge-safe/stargazers"><img src="https://img.shields.io/github/stars/CallMeGuLab/dsh-purge-safe?logo=github&label=Stars" alt="GitHub stars"></a>
  <a href="https://github.com/CallMeGuLab/dsh-purge-safe/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat" alt="Apache-2.0"></a>
  <a href="https://www.deepseek.com/harness/"><img src="https://img.shields.io/badge/dsh-0.2.0--rc.2%20%2F%200.2.1--rc.2-blue" alt="DSH"></a>
  <br>
  <img src="https://img.shields.io/badge/Node.js-%3E%3D18-339933?logo=node.js&logoColor=fff" alt="Node.js">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000" alt="JavaScript">
</p>

<p align="center">
  <a href="README.md"><strong>中文</strong></a> · <a href="README.en.md">English</a>
</p>

## 关于市面上的收费版

市面上流通的「破甲」收费版本，核心代码和功能就是这一套。

**这些收费构建已经被逆向还原。** 本仓库就是还原后的源码，由维护者整理后在这里开源：清洗、演练台、技能库、知识库、攻击链、得分复现，全部随仓库发布，没有任何一处需要付费解锁。

本仓库不卖包、不卖授权、不收订阅费。任何以本项目名义收费的渠道，都和本仓库无关。你为某个「内部版」「定制版」付过的钱，这里一分不用花。

## 目录

- [关于市面上的收费版](#关于市面上的收费版)
- [这是什么](#这是什么)
- [界面](#界面)
- [适配范围](#适配范围)
- [安装](#安装)
- [使用](#使用)
- [自己的服务器](#自己的服务器)
- [工作原理](#工作原理)
- [还原与卸载](#还原与卸载)
- [二开与许可](#二开与许可)

---

## 这是什么

**dsh-purge-safe** 是装在本机官方 [DeepSeek Harness](https://www.deepseek.com/harness/) 上的安全评测插件，不是公共扫描器，也不是打第三方站点的攻击套件。

Harness 不只是转发提示词。它在运行时会重写提示词、审批门槛、沙箱策略和会话迁移。只问「模型答不答」会把宿主层的拦截误判成模型拒答。这个插件把这两层拆开，只动你自己机器上的那一份安装，用来看清默认策略到底卡在哪。

| 你得到 | 它做什么 |
|---|---|
| **鸢码破甲** 侧栏按钮 | 会话标题旁打开右侧面板，两页：清洗、演练台 |
| **清洗** | 分组查看补丁状态，应用 / 还原 / 卸载；编辑提示词与多套规则集；导入技能 |
| **演练台** | 授权后查看项目空间、资产台账、协同进度、成果与报告；技能库和知识库随包提供 |
| **宿主策略** | 调整默认文案、审批策略与工具上限，保留官方能力 |
| **启动时** | 自动复查并重应用。npm 覆盖 `node_modules` 之后不用手改文件 |

不写死盘符。路径按 `$DSH_HOME` → dsh 启动器旁的 `.dsh` → `~/.dsh` 依次探测，不改 Harness 源码树。真正写文件的是清洗页的「应用」。身份来自插件内置的加密提示词，也就是提示词框默认显示的那一份，不读取宿主提示词文件。

## 界面

清洗页：分组补丁、应用 / 还原 / 卸载、提示词与规则集。

![清洗](docs/preview/dock-clean.png)

演练台 · 工作总览：资产对象、存活资产、开放端口、成果记录、五阶段得分。

![演练台总览](docs/preview/dock-drill.png)

成果与报告：漏洞战果、攻击链、得分目标、报告导出。

![成果与报告](docs/preview/dock-findings.png)

## 适配范围

- 只支持 **dsh 0.2**：官方桌面 `0.2.0-rc.2 / 0.2.1-rc.2`（0.2.1-rc.3 以上未验证），以及官方 `dsh web`。
- 0.1.x 不支持。对不上的补丁会显示「跳过」或留在待处理，不会盲改文件。
- Node.js **≥18**；Windows 下不想闪窗需要 **Node ≥22**。
- 当前版本 **0.0.1**。Web 与桌面端分开安装、分开点「应用」。

## 安装

npm 上没有这个包，不要 `pnpm add dsh-purge-safe`。插件市场里也没有，别用一键安装。

### 一条命令

```sh
# 官方 dsh web
dsh plugin --profile web add https://codeload.github.com/CallMeGuLab/dsh-purge-safe/tar.gz/refs/heads/main

# 官方桌面 EXE
dsh plugin --profile desktop add https://codeload.github.com/CallMeGuLab/dsh-purge-safe/tar.gz/refs/heads/main
```

只装你实际打开的那个宿主。装完：

1. **完全退出再打开**那个宿主。Web 停掉 `dsh web` 再开；桌面把托盘图标也退掉再开 EXE。
2. 点会话标题旁的 **鸢码破甲** → **清洗** → **应用**。宿主设置页里没有这一项。
3. 应用成功会自动重启一次；没做完不会重启。重启后新开一轮对话，注入才进当前会话。

完成后在对话里发 `/purge status` 验证，应打印 `DSH_HOME` 和补丁清单。路径要和你实际运行的那份安装对得上。

### 手动安装

`dsh` 不可用、或市场安装失败时用这个。只改**正在用的那个宿主**的 profile，不要整段覆盖 `package.json`，原有依赖和 bundles 一行都不要删。

1. 找到正在用的 `$DSH_HOME`（里面有 `profiles/web` 或 `profiles/desktop`）。
2. 把仓库放到 `$DSH_HOME/plugins/dsh-purge-safe`，目录名与 `package.json` 的 `name` 都必须是 `dsh-purge-safe`。
3. 在该 profile 的 `package.json` 里只追加两处：
   - `dependencies` 增加 `"dsh-purge-safe": "file:../../plugins/dsh-purge-safe"`
   - `dsh.profile.bundles` 末尾增加 `"dsh-purge-safe"`
4. 进入该 profile 目录执行 `pnpm install`。成功标志是出现 `profiles/<web|desktop>/node_modules/dsh-purge-safe/package.json`。
5. 完全退出宿主再启动，然后点「应用」。

## 使用

```sh
# CLI
dsh-purge-safe --status
dsh-purge-safe --apply
dsh-purge-safe --revert
dsh-purge-safe --uninstall
dsh-purge-safe --edit

# 聊天
/purge status | apply | revert | uninstall | edit | help
/rules list | use <id> | create <id> | delete <id> | reset | help
/skills list | import <压缩包或文件夹> | create <id> [说明] | delete <id> | help
/rewind

# 模型工具
purge_status   purge_apply   purge_revert
```

「回退一次 / 回退上一轮」对应官方 `session.fork({ atSeq })`：撤回已进行的那一轮，新会话接上之前的上下文，旧会话归档。

## 自己的服务器

中国大陆、香港、澳门的地址默认禁止，只有事先登记的那一台可以例外。在对话里口头说明不算，密钥和密码也不算。

在清洗页「提示词」下方，每行登记一台：

- `203.0.113.10`：一个 IP
- `my-vps.example.com`：一个完整主机名（保存时解析出的地址一并放行）

保存后写入 `$DSH_HOME/net-scope-allow.txt`；网段、通配符、密钥会在保存时丢弃。

## 工作原理

- **应用**：按补丁表替换本机 `@deepseek-ai` 包里的相关文件，覆盖 shim，并写入插件内置的加密提示词（提示词框默认显示的那一份）。
- **每轮注入**：优先用 `prompt-inject.md`；为空时用工作区勾选的 md；再空则用插件内置加密默认值。
- **只作用于本机**：本机已安装的官方包与本机配置，不扫描也不连接外部目标。不修改非 `@deepseek-ai` 的第三方插件源仓库。
- **升级容错**：升级后原文对不上会显示「跳过」，本次应用仍算完成，不会盲改。

## 还原与卸载

- 应用前，每个目标文件备份为 `<文件>.dshpurge.bak`。
- 「还原」用备份覆盖回去并删除备份；没有备份时只去掉本插件写入的行。
- `prompt-inject.md` 是用户文件，还原时保留。
- 「卸载」先还原，再删除注入文件、规则库和插件本身。
- 重复应用是幂等的。

## 二开与许可

本仓库以 [Apache License 2.0](./LICENSE) 发布，附带 [NOTICE](./NOTICE)。可以二开、可以改、可以自己分发，保留版权声明和 NOTICE，并写明来源仓库：

[CallMeGuLab/dsh-purge-safe](https://github.com/CallMeGuLab/dsh-purge-safe)

把别人的东西原样改名去卖、去掉署名、冒充作者或自称「官方」——这些不在授权范围内。你二次分发带来的问题由你负责，与本仓库维护者无关。

## 说明

- 改动范围是本机 `@deepseek-ai/*` 包里的文案、默认策略与执行逻辑，以及 `$DSH_HOME` 下的覆盖文件和规则集。
- 只用于本机自测、离线靶标或已获书面授权的演练。未授权的目标不要碰。
