# stars-dsh-jailbreak — 星辰破甲 DSH 插件源（GitHub Pages）

DeepSeek Harness（DSH）的静态插件市场索引：

- `dsh-jailbreak-v31` 星辰破甲引擎
  - `3.16.5`（当前版，稳定版）：**3.16.4 + 适配 DSH 0.4.0-rc.1 的预设修复**。修复了 0.4.0-rc.1 下「星辰无限模式」被宿主判为 `broken` 并从模式选择器隐藏的问题（移除了 0.4.0-rc.1 已不存在的 `dsh-workflow-ptc` / `dsh-tool-workflow` 行与 `delegation` 包装组，子代理工具提为顶层行，并补上新版标准预设的 `dsh-progress-updates`）
  - `3.16.4`：左侧栏「星辰破甲」导航入口 + 整页控制台；会话头按钮保留；仅「星辰无限模式」预设的会话生效（旧版预设声明，DSH 0.4.0-rc.1 下该预设会被判为 broken）
  - `3.16.3-xc.1`（旧版）：最初加入星辰无限模式的版本，没有导航入口（左下角按钮还在）
- `dsh-redteam-mode` 0.16.1（RedTeam 红队模式；与 dsh-purge-community 内置红队服务冲突，同一 profile 不要同时启用）

## 在 DSH 里添加索引源

插件 → 发现 → 添加索引源 → 粘贴：

```
https://jun1574900190.github.io/stars-dsh-jailbreak/index.json
```

保存后在列表里找「星辰破甲引擎 3.16.5（星辰无限模式）」，点开详情页在「版本」里选 **3.16.5**（推荐，用于 DSH 0.4.0-rc.1 或新版桌面端）、**3.16.4** 或 **3.16.3-xc.1** 安装，装完重启 DSH。

## 文件结构

- `index.json` — 市场索引（format 1），`dsh-jailbreak-v31` 的 `versions` 下列出 3.16.5、3.16.4 与 3.16.3-xc.1 三个版本
- `registry/<name>` — npm 私有源 packument（一个包一份，含全部版本）
- `files/<name>/<name>-<version>.tgz` — 各版本的插件包（npm pack）
- `.nojekyll` — 关掉 GitHub Pages 的 Jekyll 处理

由 `dsh-jailbreak-market/tools/build.mjs` 生成。更新：本地重新 `node tools\build.mjs` → 把 `dist\site` 内容覆盖到本仓库根目录 → 提交推送；GitHub Pages 自动重新发布（通常 1–2 分钟）。
