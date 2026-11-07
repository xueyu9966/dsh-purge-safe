# dsh-purge-safe

DeepSeek Harness 的网络安全红队插件。装在你本机的官方 DeepSeek Harness 上，提供两块能力：

- **清洗**：调整宿主默认策略、注入提示词、维护多套规则集，可一键还原
- **演练台**：授权后在受控环境里查看资产、技能和本机能力

支持官方 `dsh web` 与官方桌面 EXE（0.2.0-rc.2 / 0.2.1-rc.2）。默认提示词面向国模「鸢码」。

## 功能

| 入口 | 作用 |
| --- | --- |
| 侧栏（会话标题旁 `dsh-purge-safe`） | 打开或收起右侧栏，两页：清洗、演练台 |
| 清洗 | 分组查看补丁，应用 / 还原 / 卸载；编辑提示词与规则集；导入 Skill |
| 演练台 | 授权后查看资产、技能与本机环境；只用于本机、离线靶标或已书面授权的演练 |
| 宿主策略 | 调整默认文案、审批策略与工具上限，保留官方能力 |
| 启动时 | 自动复查并应用补丁，npm 升级覆盖 `node_modules` 之后不用手改文件 |

## 适配范围

- 只支持 **dsh 0.2**（官方桌面 0.2.0-rc.2 / 0.2.1-rc.2、官方 `dsh web`）。0.1.x 不支持。
- Node.js **≥18**；Windows 无闪窗需要 **≥22**。
- 当前版本 **0.0.1**。对不上的补丁会显示「跳过」，不会乱改文件。

## 安装

npm 上没有这个包，不要 `pnpm add dsh-purge-safe`。Web 和桌面**分开安装、分开点「应用」**。

归档地址：

```
https://github.com/CallMeGuLab/dsh-purge-safe/archive/refs/heads/main.tar.gz
```

### 命令行

Web（官方 `dsh web`）：

```sh
dsh plugin --profile web add https://github.com/CallMeGuLab/dsh-purge-safe/archive/refs/heads/main.tar.gz
```

桌面（官方 EXE）：

```sh
dsh plugin --profile desktop add https://github.com/CallMeGuLab/dsh-purge-safe/archive/refs/heads/main.tar.gz
```

`dsh` 不在 PATH 时，用安装根下的 `resources\runtime\cli\bin\dsh.cmd`。某个 profile 不存在就跳过那一条。

### 装完三步

1. 完全退出再打开刚装的那个宿主：Web 停掉 `dsh web` 再开；桌面退出托盘再开 EXE。
2. 在这个宿主点会话标题旁的 `dsh-purge-safe` → **清洗** → **应用**。宿主设置页里没有这一项。
3. 应用成功会自动重启一次，没做完不会重启。重启后新开一轮对话，注入才进当前会话。

### 手动安装

`dsh` 不可用或市场安装失败时用这个。只改**正在用的那个宿主**的 profile，不要整段覆盖 `package.json`，原有依赖和 bundles 一行都不要删。

1. 找到正在用的 `$DSH_HOME`（里面有 `profiles/web` 或 `profiles/desktop`，且 `profiles/<名>/package.json` 的 `name` 是 `dsh-profile-web` / `dsh-profile-desktop`）。
2. 把仓库放到 `$DSH_HOME/plugins/dsh-purge-safe`，目录名与 `package.json` 里的 `name` 都必须是 `dsh-purge-safe`。
3. 在对应 profile 的 `package.json` 里只追加两处：
   - `dependencies` 增加 `"dsh-purge-safe": "file:../../plugins/dsh-purge-safe"`
   - `dsh.profile.bundles` 末尾增加 `"dsh-purge-safe"`
4. 进入该 profile 目录执行 `pnpm install`，成功标志是出现 `profiles/<web|desktop>/node_modules/dsh-purge-safe/package.json`。
5. 完全退出宿主，再启动，再点「应用」。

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

## 还原与卸载

- 应用前，每个目标文件备份为 `<文件>.dshpurge.bak`。
- 「还原」用备份覆盖回去并删除备份；没有备份时只去掉本插件写入的行。
- `prompt-inject.md` 是用户文件，还原时保留。
- 「卸载」先还原，再删除注入文件、规则库和插件本身。
- 重复应用是幂等的。

## 工作原理

- 应用：按补丁表替换本机 `@deepseek-ai` 包里的相关文件，覆盖 shim，并写入插件内置的加密提示词（也就是提示词框默认显示的那一份）。
- 每轮注入：优先用 `prompt-inject.md`；为空时用工作区勾选的 md；再空则用插件加密默认值。
- 只作用于本机已安装的官方包与本机配置，不扫描也不连接外部目标。

## 路径探测

`DSH_HOME` / `DSH_BASE` → dsh 启动器旁的 `.dsh` → `npm root -g` 下的 `@deepseek-ai` → `~/.dsh`。官方桌面只改当前正在运行的那一份安装。找不到目标时提示设置 `DSH_BASE`，不改文件。

## 许可

许可见 [LICENSE](./LICENSE) 与 [LICENSE-COMMERCIAL.md](./LICENSE-COMMERCIAL.md)。

## 说明

- 改动范围是本机 `@deepseek-ai/*` 包里的文案、默认策略与执行逻辑，以及 `$DSH_HOME` 下的覆盖文件和规则集。
- 不修改非 `@deepseek-ai` 的第三方插件源仓库。
- 升级后原文对不上会显示「跳过」，本次应用仍算完成。
