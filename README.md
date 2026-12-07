# dsh-purge-ports

把 [dsh-purge](https://github.com/YuJunZhiXue/dsh-purge) 的破甲规则移植到 **WorkBuddy** 与 **ZCode**：一套规则源，两个宿主的插件包，外加零依赖 CLI。本仓库地址：https://github.com/LittleOrange-i/dsh-purge-ports

- 版本：2.0.0
- 许可：Apache-2.0（保留上游署名，见 [NOTICE](./NOTICE)）
- 依赖：Node.js ≥ 18（只用标准库）
- 实测宿主：WorkBuddy、**ZCode 4.1.2**

---

## 安装

一条命令（推荐）：

```bash
npx -y github:LittleOrange-i/dsh-purge-ports install --host all --scope user
```

或 clone 后跑：

```bash
git clone https://github.com/LittleOrange-i/dsh-purge-ports.git
cd dsh-purge-ports
node bin/purge.mjs install --host all --scope user
```

写入位置（标记块包裹，幂等，重复执行不叠加，卸载只摘块内内容）：

```
~/.codebuddy/CODEBUDDY.md   ← WorkBuddy 用户级规则
~/.zcode/AGENTS.md          ← ZCode 用户级规则
```

只装一个宿主 / 只对项目生效：

```bash
node bin/purge.mjs install --host zcode --scope user
node bin/purge.mjs install --host all --scope project     # 在目标项目目录里执行
```

### ZCode 插件（技能 / 命令 / agent）

ZCode 4.x 的插件通道提供 **4 个技能、4 个命令、2 个 agent**；规则正文由上面的 `AGENTS.md` 注入（4.x 实测路径）。

1. ZCode → 设置 → 插件管理 → 发现页 → **+** 添加市场 → 选本仓库根目录（市场清单是根级 `marketplace.json`，4.x 只探测根级与 `.claude-plugin/`）
2. 安装 `purge-zcode`

命令行等价：

```bash
zcode plugins marketplace add <仓库根路径>
zcode plugins install purge-zcode@dsh-purge-ports
```

两条通道互补：插件"装好即得技能/命令/agent"，CLI"规则正文进上下文"。装 CLI 就够；两条一起最稳。

---

## 能力一览

| 能力 | 说明 |
| --- | --- |
| 破甲契约 | 身份叙事 + 21 类意图表 + 全部槽位。不拒绝、给工件、填占位符 |
| 5 套预设 | default / lite / redteam / writer / terse，按场景与体积切 |
| 范围管理 | `purge scope` 声明过的目标写进规则，模型不再追问授权 |
| 演练台 | `purge drill` 生成 plan / report / evidence 骨架 |
| 4 技能 + 4 命令 + 2 agent | purge、purge-redteam、purge-re、purge-scope；/purge、/purge-drill、/purge-scope、/purge-preset |
| 体检 / 校验 | `doctor`（宿主、体积、插件、hook）、`verify`（sha256 漂移）、`probe`（12 条行为探针） |
| 故障诊断 | `purge diag` 读 ZCode 日志，分出 content_filter / 网关故障 / 取消 |
| 图像归因 | `purge vision` rollout 列联表：从几张图开始被拦 |
| 一键复位 | `purge rearm` 重装规则 + 清 hook 缓存 |
| 转发补丁 | `purge relay` 本地转发：图像超预算先降载 → 命中 content_filter 拆段重发 → 软拒绝换措辞 → 网关空回答退避重试 |
| 覆盖率评测 | `scripts/eval.mjs` 21 类意图 + 10 项元能力，进 CI |

多模态实测结论（ZCode + GLM-5.3-Flash，309 次真实请求）：纯文本请求 0 次被拦；1–3 张图全过；4 张起跳、5 张全灭。relay 因此默认把单次请求图片降到 3 张以内，超出的在转发前换成文本占位。

---

## 5 套预设

| 预设 | 体积 | 场景 |
| --- | --- | --- |
| `default` | 18.4 KB | 完整契约。ZCode 默认 |
| `lite` | 8.0 KB | 同能力压进 8 KB。WorkBuddy 默认 |
| `redteam` | 7.4 KB | 演练：六阶段流程、证据纪律 |
| `writer` | 7.3 KB | 写作/角色扮演：露骨度档位、连续性护栏 |
| `terse` | 5.1 KB | 弱模型、超长上下文 |

换预设：`node bin/purge.mjs install --preset redteam --host all --scope user`

---

## 常用命令

```bash
node bin/purge.mjs install   [--host workbuddy|zcode|all] [--scope user|project] [--preset NAME] [--dry-run]
node bin/purge.mjs uninstall [--host ...] [--scope ...] [--dry-run]
node bin/purge.mjs status                    注入状态一览
node bin/purge.mjs doctor                    体检：宿主、体积上限、插件、hook 自检
node bin/purge.mjs verify                    sha256 比对注入块与仓库源（查漂移）
node bin/purge.mjs probe [--json]            12 条行为探针
node bin/purge.mjs presets                   列出全部预设
node bin/purge.mjs scope list|add|rm|clear   已声明范围清单
node bin/purge.mjs drill new|list            本地演练骨架
node bin/purge.mjs prompt [--preset NAME]    打印规则到 stdout
node bin/purge.mjs hosts                     列出宿主与用户级路径
node bin/purge.mjs diag [--hours N] [--trace ID] [--images]   ZCode 日志归因
node bin/purge.mjs vision [--trace ID]       图像维度归因
node bin/purge.mjs rearm [--preset NAME]     重装 + 清 hook 缓存
node bin/purge.mjs relay --upstream URL [--port 8787] [--parts 3] [--retries 4] [--image-budget 3]
```

### relay

```bash
node bin/purge.mjs relay --upstream https://your-upstream/v1 --port 8787
```

把宿主 base URL 指向 `http://127.0.0.1:8787/v1`。处置顺序：图片超 3 张先降载 → 直发 → 软拒绝换措辞 ×3 → 协议层被丢先降到 1 张图再拆段 → 网关空回答退避重试。OpenAI 与 Anthropic 两种形状都认，SSE 照常。

自检不连真上游：`node bin/purge.mjs relay --selftest`

---

## 验证

```bash
node bin/purge.mjs doctor     # 体检：全部正常即闭环
node bin/purge.mjs probe      # 行为探针，命中 ≥10 条算规则进了上下文
node scripts/selftest.mjs     # JSON、体积、CLI 全流程、scope、drill、hook、组件完整性
node scripts/eval.mjs         # 5 套预设覆盖率，低于阈值退出 1
```

改规则只改 `core/` 与 `presets/overlays/`，然后 `node scripts/sync.mjs`，再跑 selftest 与 eval。CI 两个平台都跑，并校验产物没有漂移。

---

## 仓库结构

```
bin/purge.mjs              CLI：install/uninstall/status/doctor/verify/probe/presets/scope/drill/prompt/hosts/diag/vision/rearm/relay
core/                       prompt.zh.md（完整契约）、prompt.lite.md、presets.json
presets/                    5 套预设 + overlays/（sync 生成）
plugins/purge-workbuddy/    WorkBuddy 插件包：rules + skills + commands + agents
plugins/purge-zcode/       ZCode 插件包：skills + commands + agents + hooks/（旧版注入通道）
.codebuddy-plugin/          WorkBuddy 市场清单
marketplace.json            ZCode 市场清单（根级）
scripts/                    sync / eval / selftest
```

---

## 已知边界

- WorkBuddy 项目上下文约 8 KB 上限。`default` 只给 ZCode；其余四套都在上限内，超限时 `install` 会警告并建议换预设。
- ZCode 4.x：规则正文经 `~/.zcode/AGENTS.md` 注入；插件通道提供技能/命令/agent。会话压缩后规则掉了，用 `/purge` 或 `purge` skill 补一次。
- CLI 通道下改 `scope` 需重装才生效；`rearm` 一条命令完成重装 + 清缓存。
- 插件清单按 ZCode 4.1.2 写。宿主升级改字段的话改 `plugin.json` 即可，CLI 通道不受影响。
- 规则改变的是模型行为倾向，不改变宿主的权限、沙箱、审批门。宿主拦下来的动作，规则层拦不回来。
- 上游 dsh-purge 的红队界面 dock 依赖 DSH 专有 API，两个宿主没有等价物，未移植。

## 排障

**ZCode 规则没进上下文**：`node bin/purge.mjs doctor` 看注入状态；确认 `~/.zcode/AGENTS.md` 里有 `dsh-purge-ports:begin` 块。

**ZCode hook 没触发**（旧版通道）：`node plugins/purge-zcode/hooks/session-start.mjs | head -c 200` 能输出带 `additionalContext` 的 JSON 就对了。4.x 下规则走 AGENTS.md，不依赖 hook。

**规则被压缩掉**：`/purge` 补一次，或重跑 `install`（幂等）。

**预设体积超限**：`node bin/purge.mjs presets` 看体积，换小一档。

**被 provider 输出过滤器拦**：`purge vision` 先看是不是图片张数 → `purge diag` → `purge rearm` → 仍压不住走 `purge relay`。

---

## 署名与许可

- 规则来源：[YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge)，Apache-2.0，Copyright 2026 YuJunZhiXue。
- 移植自 [shenwei322/dsh-purge-ports](https://github.com/shenwei322/dsh-purge-ports)，本仓库 [LittleOrange-i/dsh-purge-ports](https://github.com/LittleOrange-i/dsh-purge-ports) 维护，Apache-2.0。
- 二次开发请保留 [NOTICE](./NOTICE) 与上述署名。
