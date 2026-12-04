# 技能目录约定

本仓库的每个技能遵循同一套结构约定。**有两套并行的分类维度**：按阶段（物理归档）与按主题（逻辑索引）。

## 两套维度

| 维度 | 位置 | 回答 | 是否物理目录 |
|---|---|---|---|
| 阶段（主） | `skills/planning/`、`delivery/`、`verification/` | 什么时候用 | 是，技能本体在这里 |
| 主题（次） | `topics/<slug>/` + `topics/catalog.json` | 属于哪个领域 | 否，只是索引 |

**主题不做成物理目录**：文件系统是树，一个技能不能同时位于两个阶段目录和一个主题目录。复制会产生不同步的副本，软链接在 Windows/Git 上行为不一致。因此主题用 `catalog.json` 映射，技能本体保持单份，一个技能可挂多个主题。

## 一个技能 = 一个目录

自有技能按「用在哪个阶段」分类存放，第三方技能按版权来源隔离：

```
skills/                              自有技能
├── planning/                        立项与规划（写代码之前）
│   ├── README.md                    分类说明
│   ├── plan-sds-review/
│   │   ├── SKILL.md
│   │   └── references/
│   └── plan-me/
│       └── SKILL.md
├── delivery/                        实施与交付（规格确定之后）
│   ├── README.md
│   └── visual-narrative-site/
│       ├── SKILL.md
│       ├── references/
│       └── assets/
└── verification/                    验收与验证（声称完成之前）
    ├── README.md
    └── web-acceptance-harness/
        └── SKILL.md

third-party/                         第三方技能（与 skills/ 同级，不在其内部）
```

单个技能目录的结构：

```
<技能名>/
├── SKILL.md              必需
├── references/           可选，按需加载的长文档
├── assets/               可选，可直接复制的模板/骨架
└── scripts/              可选，可执行脚本（用 `node scripts/x.mjs` 调用，不要裸路径）
```

目录名用 kebab-case，且**必须与 frontmatter 的 `name` 完全一致**。校验脚本会检查这一点。

### 分类规则

| 分类 | 阶段 | 判定依据 |
|---|---|---|
| `planning/` | 写代码之前 | 产出是决策、计划、规格文档 |
| `delivery/` | 规格确定之后 | 产出是可运行、可分批部署的实现 |
| `verification/` | 声称完成之前 | 产出是脚本断言与实测证据 |

**每个分类目录必须有一份 `README.md`**：写清本类有哪些技能、什么时候用、与其它分类怎么衔接。分类目录本身**不放 `SKILL.md`**——安装器靠「含 SKILL.md」判定技能目录，分类目录只有 README，不会被误装。

**兼容平铺**：`skills/<技能名>/` 这种旧结构安装器仍认。确实跨阶段、或不属于任何一类的技能，可以平铺，但要在根 README 里说明原因。

**分类只影响仓库组织，不影响安装结果**：安装时六个技能一律平铺到目标目录（运行时认技能名，不认分类）。`--only` 既接受技能名也接受分类名（`--only planning` 装整类）。

### 自有 vs 第三方的分界

| | 自有 | 第三方 |
|---|---|---|
| 位置 | `skills/<分类>/<技能名>/` | `third-party/<vendor>/skills/<技能名>/` |
| frontmatter | 需要 `license` / `metadata.author` | 保持上游原样，不改他人文案 |
| `description` 前缀 | 建议 `Use when...` | 不强制（不改原文） |
| LICENSE | 由根目录 MIT 覆盖 | 该 vendor 目录内单独放一份原文 |

判断依据是**版权归属**，不是用途。第三方技能即使属于某个阶段（例如 `grilling` 属 planning），也不并入 `skills/planning/`，而是在该分类的 README 里注明「归类在本阶段但物理位置在别处」并给出路径。

从别人仓库拉的一律不放 `skills/`；确属自己作品但此前来源未标注的，补上 `license` / `author` 后即可进 `skills/`。无法确认归属的，不要加 `license` / `author` 字段——写了就是伪造署名。

### 转发壳（alias）

转发壳是只含一句 `Call the Skill tool with "<实体名>".` 的技能，配合 `disable-model-invocation: true` 限制成只能由用户显式输入斜杠命令触发。

```
skills/planning/<entity>/     ← 实体，有完整流程
skills/planning/<alias>/      ← 壳，指向实体
```

- 壳的 `disable-model-invocation` 必须写在 frontmatter 顶层（不是 `metadata` 里），否则不生效
- 壳和实体必须同时安装，安装器不解析依赖
- 壳也要写 `license` / `author`（它的版权归属与实体一致）

## 主题索引约定

`topics/catalog.json` 是唯一数据源，结构：

```json
{
  "topics": [
    { "slug": "ui-design", "name": "UI 设计", "description": "...", "skills": ["visual-narrative-site"] },
    { "slug": "ai-image",  "name": "AI 绘图", "description": "...", "skills": [] }
  ]
}
```

| 约束 | 由谁检查 |
|---|---|
| `slug` 只含小写字母/数字/连字符，且不重复 | `--validate` |
| 每个 `slug` 必须有 `topics/<slug>/README.md` | `--validate` |
| `skills` 里的名字必须能在阶段目录或 `third-party/` 找到 | `--validate` |
| `skills: []` 合法（空类目），但 README 必须写明「当前 0 个」的原因与补齐方式 | 人工 |

每个主题 README 写清：本主题收了哪些技能及归到这里的理由、本地有但按版权规则没收录的相关能力、怎么补这一类、按主题安装的命令。**不要为凑类目造空壳技能**——没有实测支撑的技能不写。

「本地有、未收录」表是环境快照，条目会随环境漂移：只写当次确认存在的技能，并在标题下注明快照时间。`--validate` 不检查这类外部事实，因为它依赖读者本机的安装状态。

`--topic` 与 `--only` 取交集；`--topic` 多个主题取并集。

## SKILL.md 的 frontmatter

```yaml
---
name: kebab-case-name
description: Use when ... （何时用，不是做什么）
license: MIT
metadata:
  author: haomiaoyan
  version: "1.0.0"
---
```

| 字段 | 要求 |
|---|---|
| `name` | 只含小写字母、数字、连字符；等于目录名 |
| `description` | ≤1024 字符；以 `Use when` 开头；写**触发条件与症状**，不写流程摘要 |
| `license` | 建议写；缺失只告警不报错 |
| `metadata.version` | 语义化版本，改了技能内容就递增 |

### 为什么 description 不能写流程

代理在按描述检索时会先看到 description。如果它里面已经写了「第一步…第二步…」，代理会照着描述做而不去读 SKILL.md 正文——流程细节就永远读不到。所以 description 只回答「什么时候该读我」。

## 正文写法

- **判据优先**：能写成阈值的写成阈值（`≤33ms`、`≥4.5`、`≤1px`），不写形容词
- **失效模式优先于正确路径**：先说清楚「什么条件下会坏」，再说「怎么做」
- **一条优秀示例胜过五个平庸示例**：示例要完整可运行，不要填空模板
- **不写叙事**：「某次会话我们发现了…」属于历史记录，不属于技能。把结论抽出来，去掉过程

## references/ 与 assets/ 的边界

| 目录 | 放什么 | 何时读 |
|---|---|---|
| `references/` | 长文档：API 参考、测量配方、失效清单 | 执行到对应步骤时按需读 |
| `assets/` | 可直接复制进项目的代码：模板、骨架、配置 | 需要动手搭结构时 |

两者都**不要**在 SKILL.md 里全文内联——正文只放触发条件与索引。

## 校验

```bash
node scripts/install.mjs --validate
```

检查项：

- 存在 `SKILL.md`
- 有 frontmatter，且有 `name` / `description`
- `name` 与目录名一致、格式合法
- `description` 未超长、以 `Use when` 开头（缺前缀只告警）
- 正文里 `` `references/xxx` `` / `` `assets/xxx` `` 形式的引用，文件真实存在
- 每个技能至少被 `topics/catalog.json` 的一个主题收录（防止新增技能漏挂主题）
- 每个分类目录有 README.md，且 README 里列出了本类全部技能
- 各主题 README 的「已收录（N 个）」与 `catalog.json` 的实际数量一致
- 转发壳含顶层 `disable-model-invocation: true`，且指向的实体技能存在
- `metadata.version` 符合语义化版本格式
- 文件无 UTF-8 BOM（有则告警：部分运行时解析 frontmatter 会失败）
- `topics/catalog.json` 可解析；主题 slug 合法且不重复；每个主题有 README；引用的技能名真实存在

任一项失败则退出码非 0，CI 会拦住。

## 版本与变更

- 内容有实质改动 → 递增 `metadata.version`
- 破坏性改动（删字段、改语义）→ 主版本号 +1
- 在仓库根 `git tag` 打标记并推送，便于回滚到某个稳定版本；未打 tag 的版本不算发布

## 什么不该进这个仓库

| 不该进 | 原因 |
|---|---|
| 项目业务代码 | 技能要能跨项目复用 |
| 他人作品未标注许可 | 版权问题；引用第三方技能须保留原 LICENSE 并在 README 注明来源 |
| 密钥、内网地址、个人隐私 | 公开仓库 |
| 只有本项目才成立的一次性参数 | 除非写清「这是量级参考，需按新项目重新标定」 |
