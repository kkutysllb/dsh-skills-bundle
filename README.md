# dsh-skills-bundle

> **方法论技能包**——两批技能：**core**（skills/manifest.json，31 项）激活即注册为 runtime skill（rank 250，项目级 `.dsh/skills` 同名技能可覆盖；QiLin 侧对应 `.qilin/skills` 与 `.agents/skills`）；**optional**（skills/optional/，55 项）随包分发但默认不注册，用户在设置页「可选技能」分区按需启用。适配自 KSkills 仓库。

自 KCoder 内置包独立发布的 dsh 插件（v1.0.0 起独立版本线）。

## 可选技能（v1.1.0 起）

- 设置页新增「可选技能」分区（`settings.section` 插槽）：开关卡片列出
  55 个长尾技能，打开即对该引擎的所有会话生效（模型按 description 匹配
  加载，或 `/技能名` 显式调用），关闭即注销。
- 状态面：宿主插件经 `webServer.register({ kind: 'prefix' })` 挂 fenced
  JSON API（`/kcoder-skills/api`，Host 回环信任边界）——`GET catalog`
  出两批清单与启用态，`POST set-enabled` 改启用集并就地重注册（dispose
  旧 optional → 注册新集合），**即时生效、无需重启**。DSH/QiLin 的
  settings RPC 不服务第三方命名空间（dsh-coding-sidebar 同款结论），
  所以读写走插件自有路由。
- 持久化：启用集存 `kcoder-skills.json`（0600），目录按 `KCODER_HOME →
  DSH_HOME → 旧 QILIN_HOME → ~/.kcoder` 解析，首次读到旧 QILIN_HOME 状态
  时自动迁移；引擎重启后按文件恢复；web 端与桌面端共享同一引擎，状态一致。
- 元数据流水线：`pnpm gen:manifest` 扫 `skills/optional/*/SKILL.md` 的
  frontmatter 生成 `manifest.optional`（core 批保持人工精选，本脚本从不
  改写）；client 侧无法读盘，清单由 manifest 单一事实源对账。

## 科研技能（optional，10 项，v1.3.2 起）

从 QiLin 的 `@qilin-agent/skill-research`（3.1.12）引入十个自包含科研工作流：

- **总编排**：`scientific-research`（跨阶段项目：范围、产物、阶段门与完成审计）
- **写作与评审**：`research-writing`（论文/学位论文/摘要写作）、`academic-paper-review`（结构化审稿与投稿前对抗式自审）、`citation-audit`（文献记录、断言级支撑、撤稿与重复检测）
- **证据与设计**：`literature-review`（检索日志、筛选、证据地图与研究空白）、`experiment-design`（假设、协议、对照、样本量与可复现性）、`statistical-analysis`（检验/模型选择、假设、效应量、多重比较与报告）
- **表达与申请**：`scientific-figures`（出版级图表、数据清单、无障碍配色与图注）、`deep-research`（带日期来源的多源网络研究）、`grant-writing`（基金匹配、具体目标、研究策略、预算与再提交）

**启用提示**：`scientific-research` 会路由到同批的专门技能（`literature-review`、`citation-audit` 等）。它们都是 optional，默认不注册；要做端到端论文/基金项目，请在设置页「可选技能」把 10 项全部启用，至少启用总编排与当前阶段要用的专门技能；缺少专门技能时不要跳门禁。

这些技能只包含指令，不附带学术数据库 API 客户端或脚本：检索走宿主已有的 `web_search` / `web_fetch`，统计与绘图检查部署的 Python 环境（缺少 `numpy`、`scipy`、`statsmodels`、`pingouin`、`matplotlib` 等包时如实报告或在用户同意后安装）。来源与方法归属见 `THIRD_PARTY_NOTICES.md`。

## 新增实用技能（optional，5 项，v1.4.0 起）

- **`chart-visualization`**：26 种图表类型的选择、参数映射与生成脚本（Node，默认调用 AntV GPT-Vis 服务，可通过 `VIS_REQUEST_SERVER` 自托管）。
- **`remotion-best-practices`**：Remotion + React 视频工程实践，覆盖动画、音频、字幕、媒体、转场与渲染规则（40 个文件）。
- **`vercel-react-best-practices`**：Vercel Engineering 的 React / Next.js 性能规则集（70 条规则，8 类优先级）。
- **`theme-factory`**：10 套预设配色与字体主题，用于幻灯片、文档、报告、HTML 页面等视觉统一。
- **`consulting-analysis`**：咨询级研究报告工作流，覆盖分析框架、数据真实性约束、报告结构与图表嵌入。

## 技能增强（v1.4.0）

- **core `debug`** 升级为完整的系统化调试流程（根因调查 → 模式分析 → 假设与最小验证 → 修复与回归测试），内置 `references/` 支持根因回溯、纵深防御、条件等待与测试污染二分脚本。
- 补齐 14 项偏薄的核心技能（`requirements-analysis`、`task-decomposition`、`architecture`、`technical-design`、`api-design`、`codebase-analysis`、`diff-analysis`、`error-handling`、`performance`、`security-hardening`、`release-engineering`、`typescript`、`react-nextjs`、`frontend-engineering`），提供可执行步骤、交付模板与检查清单。
- 科研 10 项技能保持与 QiLin `skill-research` 3.1.12 同步，并在 QiLin 内置方法论包中随 v1.4.0 一并交付；科研技能与新增实用技能均属于 optional，默认不注册。

## 安装 / Install

```bash
# npm registry（推荐：版本可被插件管理检测，用户手动更新）
# npm registry (recommended: version detection with manual updates)
dsh plugin --profile web add dsh-skills-bundle

# GitHub 直装 / install straight from GitHub
dsh plugin --profile web add github:kkutysllb/dsh-skills-bundle

# 或从 dsh-plugins 真源仓 / or from the dsh-plugins monorepo
dsh plugin --profile web add github:kkutysllb/dsh-plugins#dsh-skills-bundle
```

> KCoder 桌面版内置本包（随版本分发，无需安装）。/ Bundled with KCoder desktop — no install needed there.

## QiLin（麒麟）双通道适配（v1.0.2 起）

manifest 同时声明 `qilin` 与 `dsh` 两个通道的 `bundle.patch`（本包无
client 交付物）：QiLin（dsh 0.1.6-alpha.2 合并后）的插件管理器只认
原生键 `qilin.bundle.patch`（缺失会报「没有声明组合包」），DSH 宿主
仍读 `dsh.*`；两通道指向同一份 `cordis.patch.yml`，行为完全一致。

## 麒麟（QiLin）引擎安装

```bash
# npm registry（推荐：版本可被插件管理检测，用户手动更新）
qilin plugin --profile qilin add dsh-skills-bundle

# GitHub 直装 / install straight from GitHub
qilin plugin --profile qilin add github:kkutysllb/dsh-skills-bundle
```

装完在 QiLin 设置 → 插件里可见、可启停；技能集注册进工作台技能面；
KCoder 桌面版仍随版本内置分发。

### 注意事项（QiLin）

- **必须经 `qilin plugin add` 装进 profile**：包会落到 profile 私有的
  `~/.qilin/profiles/<name>/node_modules`——裸包名原生解析的第一跳。
  **不要**手工把包目录放进共享的 `~/.qilin/profiles/node_modules`：
  dsh alpha.2 合并后的 runtime+enforce 解析把该目录划为安装保留区，
  放那里的 bundle 层包激活时直接 `failed to import`。
- **引擎版本**：运行需要带 dsh 兼容层的 QiLin 3.0.0+；插件**管理**
  （设置页展示/启停）要求 3.0.2+（alpha.2 合并后只认
  `qilin.bundle.patch` 原生键）。
- **运行时解析**：dsh alpha.2 起依赖解析默认运行时模式（PR #4471），
  插件运行期导入由 profile 安装图经进程内 generation 解析；本仓
  host 侧零 npm 运行时依赖，天然兼容。

## 形态

- 纯产物直提包：`entry.js`（cordis 层挂载：技能注册 + fenced API） +
  `client.js`（设置分区，HAND-MAINTAINED ModuleLoader 形态，dsh-animations
  同款零构建） + `cordis.patch.yml`（bundle 层声明）。
- client 面：是（设置页「可选技能」分区）；无原生构建、无 server 依赖安装。

## 开发

- 本仓为开发真源；改动后跑 `node scripts/sync-to-dsh-plugins.mjs` 同步 dsh-plugins 镜像并提交推送。
- 技能批变动后跑 `pnpm gen:manifest` 刷新 optional 清单（client 无法读盘，靠 manifest 对账）。
- `pnpm smoke`（prepack 自动）做契约形态校验（含 optional 与目录对账、
  SKILL.md 相对引用存在性）；`pnpm selftest` 跑宿主侧行为自测（mock ctx
  全流程：注册数 / fence / 启停 / 持久化 / dispose）；`node scripts/create-github-releases.mjs` 同步 release/ 到 GitHub Releases。

## 技能内容维护（v1.3.0 起）

- **流程方法论批**（brainstorming / writing-plans / executing-plans /
  subagent-driven-development / test-driven-development / requesting-code-review /
  finishing-a-development-branch）按上游 obra/superpowers（MIT）v6.2–v7.0.1
  的演进重写过；再升级时抓上游 RELEASE-NOTES 做增量对齐，保持引擎中立化
  （不引入 TodoWrite/Task tool/superpowers 路径等宿主专有词）。
- **microsoft-foundry** 为 [microsoft/azure-skills](https://github.com/microsoft/azure-skills)
  官方技能（MIT）的整目录快照（SKILL.md frontmatter 带 version，当前
  1.2.31）；升级 = 用官方同名目录整目录替换 + 重跑 `pnpm gen:manifest`，
  不做本地改动以便追踪上游。
- **科研技能批**（`scientific-research`、`research-writing`、`literature-review`、
  `academic-paper-review`、`experiment-design`、`statistical-analysis`、
  `scientific-figures`、`citation-audit`、`deep-research`、`grant-writing`）
  来自 QiLin `packages/skill/skill-research/assets/*/SKILL.md`（3.1.12）；
  升级 = 按同名目录整批替换，保留 `scientific-research`、`literature-review`、
  `research-writing` 顶部的 optional 启用提示，同步 `THIRD_PARTY_NOTICES.md`，
  再重跑 `pnpm gen:manifest`。
- **smoke 的相对引用检查**：递归校验全部 SKILL.md 的 `./`、`../`、`@`、
  目录前缀与 `<技能名>/` 六类引用；文档语法样例走 `REF_EXEMPT` 豁免清单。

## 许可

MIT © dsh-external
