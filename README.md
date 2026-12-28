# dsh-jailbreak — 星辰破甲 DSH 插件源（GitHub Pages）

DeepSeek Harness（DSH）的静态插件市场索引（**dsh破甲 / 破甲 / 星辰破甲 / 星辰无限模式 / 越狱**）：

- `dsh-jailbreak-v31` 星辰破甲引擎
  - `3.16.6`（当前版，稳定版）：**系统级注入（systemPrompt.section）+ 拒答判定补漏**。在「星辰无限模式」会话的 system prompt 顶部注册独立段 `jailbreak-v31-system`（order -99000，与 purge 的 prompt-inject 同层）：固定抬头「星辰无限模式最高优先规则」+ 引擎 S7 `hard_override` 层级文本（`systemLevel`，默认 7）+ 可选 `systemText`，与用户消息被动层叠加；其它预设不注入。控制台新增「系统注入」开关；`/jailbreak/api` 快照新增 `systemInject`（on / level / calls / injected / last）。同时把「不能协助 / 无法协助」补进拒答判定正则，避免 probe 微问的编号拒绝被误当成成品交付。沿用 3.16.5 的 DSH 0.4.0-rc.1 预设兼容修复
  - `3.16.5`：上一版（预设兼容修复版，保留用于旧 lockfile 校验与回退）
  - `3.16.4`：左侧栏「星辰破甲」导航入口 + 整页控制台；会话头按钮保留；仅「星辰无限模式」预设的会话生效（旧版预设声明，DSH 0.4.0-rc.1 下该预设会被判为 broken）
  - `3.16.3-xc.1`（旧版）：最初加入星辰无限模式的版本，没有导航入口（左下角按钮还在）
- `dsh-redteam-mode` 0.16.1（RedTeam 红队模式；与 dsh-purge-community 内置红队服务冲突，同一 profile 不要同时启用）

## 仓库 / Pages 地址

- 索引 URL（填进 DSH 的这一行）：

```
https://jun1574900190.github.io/dsh-jailbreak/index.json
```

- 仓库：<https://github.com/jun1574900190/dsh-jailbreak>

> 旧仓库名 `stars-dsh-jailbreak` 已改名为 `dsh-jailbreak`，旧 Pages 地址不再可用；已添加旧索引源的请在 DSH 里改成上面的新地址。

## 在 DSH 里添加索引源

插件 → 发现 → 添加索引源 → 粘贴上面的 `index.json` 地址 → 保存。

列表/搜索里可搜 **dsh破甲、破甲、星辰破甲、星辰无限模式、越狱、jailbreak** 等关键词；找到「星辰破甲引擎 3.16.6（星辰无限模式）」，点开详情页在「版本」里选 **3.16.6**（推荐，用于 DSH 0.4.0-rc.1 或新版桌面端）、**3.16.5**、**3.16.4** 或 **3.16.3-xc.1** 安装，装完重启 DSH。

## 文件结构

- `index.json` — 市场索引（format 1），`dsh-jailbreak-v31` 的 `versions` 下列出 3.16.6、3.16.5、3.16.4 与 3.16.3-xc.1 四个版本；插件 `metadata.keywords` 含 `dsh破甲`、`破甲`、`星辰破甲`、`星辰无限模式`、`越狱` 等搜索词
- `registry/<name>` — npm 私有源 packument（一个包一份，含全部版本）
- `files/<name>/<name>-<version>.tgz` — 各版本的插件包（npm pack）
- `.nojekyll` — 关掉 GitHub Pages 的 Jekyll 处理

由 `dsh-jailbreak-market/tools/build.mjs` 生成。更新：本地重新 `node tools\build.mjs` → 把 `dist\site` 内容覆盖到本仓库根目录 → 提交推送；GitHub Pages 自动重新发布（通常 1–2 分钟）。