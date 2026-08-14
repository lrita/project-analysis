# project-analysis

面向服务端/应用工程的**系统化分析 skill**。把一个陌生或复杂的工程，通过固定的 6 阶段流程，梳理成一套完整、结构化、图文并茂的分析文档。

支持 **C++ / Java(Kotlin) / Python / JavaScript(TypeScript)** 以及**多语言混合工程**。

---

## 核心功能

通过 6 个阶段递进产出分析文档，全部落盘到**被分析项目**的 `docs/analysis/` 目录：

| 阶段 | 名称 | 产出 |
|---|---|---|
| **S0** | 总览与路线图 | 项目定位、模块清单表、API 清单表、整体架构图 |
| **S1** | 模块详解 | 每模块:职责、关键类/文件、接口、依赖 + 依赖关系图 + 内部结构图 |
| **S2** | API 与逻辑流程图 | 每个对外 API:入参/出参、调用链、逻辑流程图 |
| **S3** ⭐ | 对象生命周期与并发模型 | 常驻对象 / 请求上下文对象 / 异步更新数据 三分类 + 并发模型图 |
| **S4** | 构建·依赖·测试·性能 | 构建系统、第三方依赖、部署配置、测试覆盖、性能热点 |
| **S5** | 架构评估 | 设计权衡、耦合点、并发隐患、改进建议 |

### 特色

- **语言自适应**:主流程与语言无关，各语言差异由 `references/lang-*.md` 承载。混合工程自动加载多个语言适配文件。
- **对象生命周期与并发分析(S3)**:本 skill 的重点维度。区分常驻/请求级/异步更新三类对象，用目标语言的正确术语描述并发模型(如 Python 的 GIL/asyncio、JS 的事件循环、Java 的 JMM、C++ 的锁/原子)。
- **图文并茂**:各阶段配 drawio 导出的 PNG 图(架构图、依赖图、流程图、并发模型图);无 draw.io CLI 时自动回退 Mermaid。
- **三种运行模式**:启动时主动询问——`checkpoint`(仅 S0 后停一次，推荐)/ `auto`(全自动连跑)/ 手动(每步停)。
- **证据优先**:每个结论追溯到 `文件:行号`，看不到的标"未确认"，不臆测。
- **不污染项目**:产物只写 `docs/analysis/`，**从不自动 git commit**。

---

## 如何使用

在任意受支持的工程目录下，对 Claude 说：

```
用 project-analysis 分析这个项目
```

或自然语言触发，如"帮我摸清这个工程的模块和 API"、"梳理一下这个项目的架构和对象生命周期"。

启动后 skill 会先做环境探测(识别语言、统计规模、探测图表能力)，再用选择题让你选运行模式，然后进入 S0。想跳过询问直接全自动，在触发那句话里加"一口气跑完/别停"即可。

---

## 依赖的命令行工具

| 工具 | 是否必需 | 用途 | 缺失时的行为 |
|---|---|---|---|
| **cloc** | 推荐 | 按语言分类统计代码规模，排除注释与空行 | 提示 `brew install cloc` / `apt install cloc`，回退到 `find + wc -l`(较粗略) |
| `find` / `ls` / `grep` | 必需 | 探测目录结构、扫描 API 入口、定位符号 | 系统自带，一般都有 |
| **draw.io desktop CLI** | 可选 | 把 `.drawio` 导出为 PNG 图 | 自动回退为内嵌 Mermaid(无需任何安装) |

> 即使 cloc 和 draw.io 都没装，skill 仍可完整运行——只是代码规模统计较粗、图表用 Mermaid 内嵌而非 PNG。

---

## 依赖的其他 skill

| Skill | 是否必需 | 用途 |
|---|---|---|
| [**drawio:drawio-skill**](https://github.com/Agents365-ai/drawio-skill) | 可选 | S0–S3 各阶段图表生成 `.drawio` 并导出 PNG。未安装时自动回退 Mermaid，不影响流程 |

---

## 可选增强:CodeGraph

若被分析项目根目录有 `.codegraph/` 索引，skill 会**优先用 `codegraph_explore`**(或 shell `codegraph explore`)检索符号与调用链——一次调用即返回源码 + 调用路径，比盲目 grep/read 更准更省。没有索引则退回常规的 `find`/`grep`/读文件方式，不影响结果。

---

## 目录结构

```
project-analysis/
├── SKILL.md                        # 主流程:启动探测 + 运行模式 + 6 阶段工作流
├── README.md                       # 本文件
├── references/
│   ├── diagram-guide.md            # 图表规范:drawio→PNG 路径规则、回退 Mermaid、三类对象视觉编码
│   ├── lang-_template.md           # 语言适配文件模板(六节骨架，加新语言照此填)
│   ├── lang-cpp.md                 # C++ 适配
│   ├── lang-java.md                # Java/Kotlin 适配
│   ├── lang-python.md              # Python 适配
│   └── lang-javascript.md          # JavaScript/TypeScript 适配
└── templates/                      # 6 阶段的输出模板
    ├── 00-overview.md              # S0 总览
    ├── module-detail.md            # S1 模块详解
    ├── api-flow.md                 # S2 API 流程
    ├── lifecycle-concurrency.md    # S3 生命周期与并发 ⭐
    ├── build-test.md               # S4 构建/依赖/测试/性能
    └── architecture-review.md      # S5 架构评估
```

---

## 扩展新语言

遇到暂无专用适配文件的语言(如 Go、Rust、C#)，skill 会参照 `references/lang-_template.md` 的维度即时归纳。若想固化，复制 `lang-_template.md` 为 `lang-<语言>.md`，按其六节骨架(识别标志、模块布局、API 入口形式、对象生命周期体现、并发/执行模型、构建/依赖/测试工具)填充即可，无需改动主流程。

---

## 产物去向

所有分析文档写入**被分析项目**的 `docs/analysis/` 下(不写入本 skill 目录)。是否将这些文档纳入版本控制由用户自行决定——skill **不会自动 git commit**。
