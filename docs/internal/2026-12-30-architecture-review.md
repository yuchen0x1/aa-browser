# Aa Browser 架构评审与升级盘点报告

> 评审日期：2026-12-30（Asia/Shanghai）
> 评审人：顾正（软件架构评审官）
> 评审对象：本地工作树 `E:/移动云盘同步盘/GitHub项目/AA浏览器`（HEAD `431d5cc`，behind `origin/main` 4 个提交）
> 远端基线：`origin/main` = `ae8e553`
> 材料：源码、`package.json` / `package-lock.json`、`.github/workflows/`、`docs/`、GitHub 安全告警与 CI 状态

## 一、评审概况

- **评审范围**：依赖与安全、六维架构（结构/依赖/数据/接口/非功能/可运维）、测试与质量门禁、更新与发布链路。
- **关注重点**：技术债治理 + 升级优先级 + 是否可继续发布（非单次上线评审）。
- **可用材料**：本地源码与配置、远端 main 的 `package.json` / `package-lock.json`、GitHub workflows、Dependabot / CodeQL / secret scanning 告警、release 正文与维护文档。
- **未覆盖部分**：
  - 真实旧版 → 新版在线升级 / 回退端到端（缺独立安装环境）；
  - Windows Authenticode 实机校验、中国大陆网络下完整大包下载；
  - 多发行版 Linux / Wayland / 多显示器实机；
  - 对**远端最新锁**的独立 `npm audit` 全树重跑（本轮启动后超时终止，改以锁文件版本 + 远端 workflow 修复 + Dependabot 全 fixed 交叉佐证）。

## 二、总体结论

**放行结论：GO（阶段一修复后）**

一句话核心判断：**阶段一（S-01 / S-02 / S-03 / G-01）已在当日修复并验证，无阻断项、无遗留严重项；`npm run check` 与 `npm run build` 均退出 0，最新 main 的依赖审计转为通过。剩余为一般/建议级债务，可在后续迭代排期。**

依据：本地与 `origin/main`（`ae8e553`）一致；依赖已装到 ws 8.23.4 / electron 45.8.3 / biome 2.6.12 / ts 7.1.2；`audit.yml` 在最新 SHA 上 success；安全边界（外壳/页面隔离、回环 + token、幂等账本、更新校验）有代码与测试支撑。剩余 G-03/G-04 等属存量债务，不影响继续维护与发布。

## 三、六维评审结果

| 维度 | 结论 | 关键发现 | 严重度 |
|---|---|---|---|
| 结构 | 通过 | `src/main/index.ts` 为组合根（1548 行），职责偏重但已按能力拆分模块；不构成阻断，仅建议按变化频率渐进拆分 | 建议 |
| 依赖 | 通过（需先同步主线） | 远端已用 overrides 修复 tar 8 / semver 7.8.6 / minimatch 11.0.31；ws 8.23.4、electron 45.8.3；Dependabot 44 全 fixed。本地锁仍为旧版本且桥文件有未提交改动 | 严重（本地一致性） |
| 数据 | 通过 | 设置/历史/会话/幂等账本均为原子 JSON 写入 + 版本化 + 损坏回退；无 DB/schema 迁移风险 | 无 |
| 接口 | 通过 | `src/shared/tool-defs.mjs` 为工具定义唯一源，`check-tools` 三方一致性校验；以文本错误为主、结构化错误码尚待完善（属能力增强，非缺陷） | 一般 |
| 非功能（安全/性能） | 通过（含 1 项待复核） | 页面视图不挂 preload、chrome view `contextIsolation+sandbox`、IPC sender 校验、只监听 `127.0.0.1`+随机 token、maxPayload 限制。`cloudflare.ts:179` fallback 用字符串 `includes` 判断，待补测复核 | 一般 |
| 可运维 | 发现问题 | CI 双平台 + 版本/祖先校验 + release 环境；但 `main` 无 branch protection（查询 404）；README/MAINTENANCE 版本漂移 | 严重（文档）/ 一般（保护规则） |

## 四、问题清单（按严重度排序）

| 编号 | 严重度 | 维度 | 问题 | 证据 | 影响 | 建议修法 |
|---|---|---|---|---|---|---|
| S-01 | 严重 | 可运维/文档 | ~~README 顶部“最新更新”仍指向 `v0.17.0`~~ **已修**（改为 v0.19.0） | `README.md:35` 原 v0.17.0 | 用户误判最新版、下载旧包 | 已更新至 v0.19.0 及正确日期/说明 |
| S-02 | 严重 | 可运维/文档 | ~~`docs/MAINTENANCE.md` 当前状态陈旧~~ **已修**（v0.19.0 / 53 工具） | `docs/MAINTENANCE.md:3`、`:7`、`:18` 原文 | 维护基线误导、契约数字过时 | 已同步当前状态字段，历史段落保留 |
| S-03 | 严重 | 依赖/可运维 | ~~本地 behind 4 + `bridge.cjs` 未提交改动 + 锁版本旧~~ **已修**（同步 `ae8e553` 并重建桥） | 原 `git status`；`package.json:121` ws ^8.23.1 | 依赖声明与打包桥语义不一致，审计基线错位 | 已快进同步主线、`npm ci`、`npm run build` 重建桥 |
| G-01 | 一般 | 代码质量 | ~~`biome.json` schema 2.6.8 与 CLI 版本不一致~~ **已修**（升至 2.6.12） | `biome.json:2` | 噪音、可能漏用新规则 | 已执行 `biome` schema 同步 |
| G-02 | 一般 | 可运维 | `main` 分支未配置 GitHub branch protection | GitHub API 返回 404 “Branch not protected” | 无服务端强制门禁，误推/强推可绕过 CI | 配置必需检查 + 禁止直推 + 需 PR |
| G-03 | 一般 | 非功能/安全 | `cloudflare.ts` fallback 用 `ownerUrl.toLowerCase().includes(CHALLENGE_HOST)` 做包含判断；CodeQL #15 已 dismissed | `src/main/cloudflare.ts:179`；主判断 `:149` 用 hostname 精确匹配 | `includes` 可能被 `x.challenges.cloudflare.com.evil.com` 之类子串误导 | 补伪造 hostname/userinfo/子域/malformed URL 测试；fallback 改为 `URL(ownerUrl).hostname === CHALLENGE_HOST` 或删除 fallback |
| G-04 | 一般 | 代码质量 | lint 存在较多 warning/info（`noExplicitAny`、非空断言、样式规则）；`tsconfig` 关闭 `noUnusedLocals/Parameters` | `npm run check`（退出码 0 但大量提示）；`tsconfig.json` | 门禁通过但债务累积 | 分期清零 warning，再逐步收紧 tsconfig |
| A-01 | 建议 | 结构 | 主进程组合根 1548 行，职责较宽 | `src/main/index.ts`（1548 行） | 变更耦合、测试成本上升 | 按变化频率拆分（非必要勿动，避免高风险重构） |
| A-02 | 建议 | 可运维 | 真实升级/回退、Windows 签名、大陆网络大包、多发行版实机缺端到端证据 | `docs/MAINTENANCE.md:44`、`docs/releases/bodies/v0.19.0.md:59` | 不能宣称全平台生产级 | 建立真实旧版升级/回退验收清单 |
| A-03 | 建议 | 非功能 | 打包暴露面：依赖 source map、未签名等（历史记录） | `docs/MAINTENANCE.md:53-60` | 轻中度信息暴露 | 已在 `electron-builder.yml` 排除 map；签名后续补证书 |

> 阻断项（B）：**无**。

## 五、架构决策审计

| 决策 | 有无记录 | 缺失内容 | 与代码一致 | 严重度 | 建议 |
|---|---|---|---|---|---|
| 页面视图不挂 preload、外壳 IPC 仅信任 chrome sender | 有（ARCHITECTURE.md、源码注释） | 无 ADR 独立文件 | 一致（`index.ts:633-655`） | 无 | 维持 |
| 工具定义单一来源 `tool-defs.mjs` | 有 | 无 registry 版本/兼容窗口（EV-027 未做） | 一致（`check-tools` 校验 53） | 一般 | 后续补 registry 版本 |
| 幂等账本独立、写操作不自动重放 | 有（ARCHITECTURE.md） | 无 | 一致（`agent-server.ts` IdempotencyLedger） | 无 | 维持 |
| 更新完整性：SHA256SUMS + SHA-512 + 大小校验 | 有（AUTO_UPDATE.md） | 真实大包网络条件未验证 | 一致（updater 测试通过，模拟 transport） | 一般 | 补真实验收 |
| Cloudflare challenge host 判定 | 部分（代码注释） | fallback 分支依据不明 | 待复核（`cloudflare.ts:179`） | 一般 | 补测 + 简化 fallback |

## 六、放行条件（CONDITIONAL GO）

继续以 v0.19.0 主线发布/使用前，应按序补齐：

1. 同步 `origin/main`（含 overrides 与依赖升级提交），重建 `packages/dsh/bridge.cjs` 并统一提交，消除 S-03。
2. 更新 `README.md` 顶部最新更新到 v0.19.0，消除 S-01。
3. 更新 `docs/MAINTENANCE.md` 当前状态字段（v0.19.0 / 53 工具），消除 S-02。
4. 规划 G-01（biome migrate）、G-02（branch protection）、G-03（cloudflare fallback 补测）、G-04（lint 清零）。

## 七、附：技术债登记册

见下节，与整改路线合并。

---

## 八、修复执行记录（2026-12-30 当日闭环）

阶段一（P0 + P1）已实际执行并通过验证：

| 编号 | 处理动作 | 验证证据 |
|---|---|---|
| S-03 / D-03 | `git restore` 丢弃产物改动 → `git fetch` + `merge --ff-only` 快进到 `ae8e553` → `npm ci` 装到 ws 8.23.4 / electron 45.8.3 / biome 2.6.12 / ts 7.1.2 → `npm run build` 重建 `out/bridge/mcp.cjs` 与 `packages/dsh/bridge.cjs` | `git status` 与 origin/main 一致；bridge 含新版 ws 逻辑（`isAnyArrayBuffer`）；`npm run build` 退出 0 |
| S-01 / D-01 | README 顶部最新更新改为 v0.19.0（2026-11-26）；Linux AppImage 三处 `0.17.0`→`0.19.0` | `grep v0.17.0 README.md` 无结果 |
| S-02 / D-02 | MAINTENANCE 当前发行状态改为 v0.19.0；工具总量 34→53；新增 v0.19.0 核验行；修正 `readme-languages.jsonon` 拼写与行数硬编码 | 全文检索无遗留“34 个工具”（历史版本行除外） |
| G-01 / D-04 | `biome.json` schema 2.6.8→2.6.12（随 CLI 版本） | `biome lint` 输出“schema version does not match”计数为 0 |
| D-06（依赖部分） | 在最新 main `ae8e553` 触发 `audit.yml`（run `52775714181`） | 生产依赖与全依赖树 `npm audit` 均 **success**（此前旧 SHA `0081126` 为 failure） |

**最终门禁**：`npm run check` 退出码 **0**；`npm run build` 退出码 **0**。
**未闭环**：G-03（`cloudflare.ts:179` fallback 需补测试后定论）、G-02（branch protection，需在 GitHub 设置侧配置）、G-04（73 warning / 747 info，属存量债务）、D-09（真实升级/签名/大陆网络实机证据）。

---

# 技术债登记册

## 一、债务清单

| 编号 | 类别 | 债务描述 | 位置/证据 | 严重度 | 影响面 | 紧迫度 | 优先级 | 修复成本(人日) | 建议时机 |
|---|---|---|---|---|---|---|---|---|---|
| D-01 | 运维/文档 | README 最新更新落后 v0.17.0 | `README.md:35` | 严重 | 高 | 紧迫 | P1 | 0.2 | 下个迭代（本迭代末） |
| D-02 | 运维/文档 | MAINTENANCE 当前状态陈旧（v0.17.0、34 工具） | `docs/MAINTENANCE.md:3,7,18` | 严重 | 高 | 紧迫 | P1 | 0.3 | 下个迭代 |
| D-03 | 依赖 | 本地 behind 4 + 桥未提交改动 + 锁版本旧 | `git status`、`package.json:121` | 严重 | 高 | 紧迫 | P0 | 0.5 | 立即（先同步主线） |
| D-04 | 代码质量 | biome schema 2.6.8↔CLI 2.6.10 | `biome.json:2` | 一般 | 低 | 不紧迫 | P2 | 0.1 | 插空 |
| D-05 | 运维 | main 无 branch protection | GitHub API 404 | 一般 | 高 | 不紧迫 | P2 | 0.1 | 插空（配置即生效） |
| D-06 | 安全 | cloudflare fallback 包含判断待复核 | `cloudflare.ts:179` | 一般 | 低 | 不紧迫 | P2 | 0.5 | 插空（补测后定论） |
| D-07 | 代码质量 | lint warning 累积 + tsconfig 未收紧 | `npm run check`、`tsconfig.json` | 一般 | 中 | 不紧迫 | P3 | 3~5 | 提质阶段 |
| D-08 | 架构 | 主进程组合根 1548 行 | `src/main/index.ts` | 建议 | 中 | 不紧迫 | P3 | 5+ | 提质阶段（谨慎） |
| D-09 | 运维 | 真实升级/回退、签名、大陆网络、多发行版实机证据缺 | `MAINTENANCE.md:44`、`v0.19.0.md:59` | 建议 | 高 | 不紧迫 | P1 | 2~3 | 下个迭代（发布前） |
| D-10 | 依赖 | 开发链上游 Picomatch 告警（历史） | `MAINTENANCE.md:46` | 建议 | 低 | 不紧迫 | P3 | 0.2 | 监控 |

## 二、优先级汇总

| 优先级 | 债务编号 | 数量 | 备注 |
|---|---|---|---|
| P0 立即修 | D-03 | 1 | 同步主线 + 统一桥提交 |
| P1 近期迭代 | D-01、D-02、D-09 | 3 | 文档一致 + 真实发布证据 |
| P2 插空修 | D-04、D-05、D-06 | 3 | 低成本、可快速闭环 |
| P3 登记监控 | D-07、D-08、D-10 | 3 | 长期健康 |

## 三、暂时不修的债务（P3）

| 编号 | 不修理由 | 监控指标 | 启动修复触发条件 |
|---|---|---|---|
| D-07 | 门禁退出码为 0，不影响发布 | lint warning 数量趋势 | warning 持续增长或引入新规则失败 |
| D-08 | 仅为组合根偏大，拆分风险高于收益 | 单文件变更频率/评审负担 | 同一文件频繁冲突或需并行开发 |
| D-10 | 上游开发依赖告警，非生产运行时 | `npm audit` 开发链结果 | 出现高危且可利用 |

## 四、分阶段整改路线

### 阶段一：止损（P0 + 高危）
- **目标**：消除本地/远端不一致与文档误导。
- **包含债务**：D-03、D-01、D-02。
- **动作**：`git fetch` → 同步 `origin/main` → `npm ci` → 重建 `packages/dsh/bridge.cjs` → 更新 README/MAINTENANCE → 统一提交。
- **验收标准**：本地与远端一致、`npm ci && npm run check && npm run build` 通过、README/MAINTENANCE 版本与工具数与源码/发布一致。
- **风险控制**：同步前确认工作区改动已明确归属；重建桥后跑 `test:bridge*` 与 `test:github-release-*`。
- **回滚方案**：保留原分支快照，异常时 `git reset --hard` 回同步前提交。

### 阶段二：去耦（P1 结构性/证据）
- **目标**：补齐真实发布证据、消除服务端门禁盲区。
- **包含债务**：D-09、D-05。
- **动作**：建立真实旧版→新版升级/回退验收清单；配置 main branch protection（必需 checks + PR + 禁直推）。
- **验收标准（含全量回归）**：真实升级成功且可回退；main 上直推被拒、PR 必需 CI。
- **风险控制**：每改一项跑一次完整 CI。
- **回滚方案**：branch protection 可随时放宽；升级验收失败则回退旧包。

### 阶段三：提质（P2/P3）
- **目标**：长期健康。
- **包含债务**：D-04、D-06、D-07、D-08、D-10。
- **动作**：`biome migrate`；cloudflare fallback 补测并简化；分期清零 lint warning；评估主进程拆分；跟踪 Picomatch。
- **验收标准**：`npm run check` 无 schema 提示、cloudflare 有伪造 hostname 用例、warning 逐期下降。
- **安排时机**：随日常迭代插空推进。

## 五、备注

- 判定上下文：面向开源桌面浏览器持续维护；影响面按“是否影响发布信任/用户判断/核心链路”评估。
- 严重度与紧迫度分列，避免把“文档问题”误当“技术阻断”。
- 下次复评时间：同步主线并完成阶段一后。
