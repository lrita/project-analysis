# 图表规范与回退规则

本 skill 的所有图表遵循以下规则。启动探测阶段已确定用 drawio(PNG) 还是 Mermaid,本文件规定各类图怎么画。

## 工具选择与回退

1. **优先 drawio**:能调用 `drawio:drawio-skill` 时,生成 `.drawio` 源文件并导出 **PNG**。**PNG 路径三步法(避免路径错误,务必严格执行):**
   1. **确保目录**:在**当前阶段文档所在目录**下创建 `diagrams/` 子目录(如不存在)。各阶段的确切目录见下方"各阶段 PNG 存放位置"表。
   2. **导出到该目录**:调用 drawio 导出时,把 PNG 和 `.drawio` 源文件的输出路径显式指定到那个 `diagrams/` 目录,不要用工具默认输出位置。
   3. **同级相对引用**:md 里始终用 `![](diagrams/<文件名>.png)` 引用。因为 PNG 就在文档同级的 `diagrams/` 下,引用路径永远是 `diagrams/xxx.png`——**不需要任何 `../`**。
   > 关键:引用路径是相对于"该 md 文件自身"的,不是相对于 `docs/analysis/` 根。只要 PNG 放在与 md 同级的 `diagrams/` 里,`diagrams/xxx.png` 就总是对的。
2. **回退 Mermaid**:环境无 draw.io CLI 时,直接把 Mermaid 代码块内嵌进 md(GitHub/多数 Markdown 渲染器原生支持),无需额外文件、也没有路径问题。回退时在文档顶部注明一次"图表已回退 Mermaid"。
3. 一次运行内保持一致:要么全 PNG,要么全 Mermaid,不混用。

## 各阶段 PNG 存放位置(drawio 模式必看)

PNG 与引用它的 md **同级**,放在该 md 同目录下的 `diagrams/`。因此引用一律写 `diagrams/xxx.png`:

| 阶段 | md 文件 | 该 md 所在目录 | PNG 存放目录 | md 里的引用写法 |
|---|---|---|---|---|
| S0 | `docs/analysis/00-overview.md` | `docs/analysis/` | `docs/analysis/diagrams/` | `![](diagrams/architecture.png)` |
| S1 | `docs/analysis/10-modules/<模块>.md` | `docs/analysis/10-modules/` | `docs/analysis/10-modules/diagrams/` | `![](diagrams/<模块>-structure.png)` |
| S2 | `docs/analysis/20-apis/<api>.md` | `docs/analysis/20-apis/` | `docs/analysis/20-apis/diagrams/` | `![](diagrams/<api>-flow.png)` |
| S3 | `docs/analysis/30-lifecycle.md` | `docs/analysis/` | `docs/analysis/diagrams/` | `![](diagrams/concurrency.png)` |

> 注意 S1/S2 的文档在**子目录**里,它们的 `diagrams/` 也在各自子目录下(如 `10-modules/diagrams/`),引用依然是同级的 `diagrams/xxx.png`。**绝不要**写成 `../diagrams/` 或 `docs/analysis/diagrams/` 这种跨目录路径——那正是之前 lifecycle 图片路径出错的原因。

## 各阶段图表类型

| 阶段 | 图 | 推荐形式 | 要点 |
|---|---|---|---|
| S0 | 系统整体架构图 | 分层/分组框图 | 模块分组 + 依赖箭头 + 请求主干流向;不下钻到函数 |
| S1 | 模块依赖关系图 | 有向图 | 本模块居中,上游(被本模块依赖)与下游(依赖本模块)分列两侧,箭头示依赖方向 |
| S1 | 模块内部结构图 | 类图 / 组件框图 | 模块内关键类/组件及其关系(持有/继承/调用);不下钻到方法级 |
| S2 | API 逻辑流程图 | 流程图(有分支/错误处理) 或 时序图(跨模块协作强时) | 从入口到返回;标注分支条件、错误路径、外部调用(DB/RPC/缓存) |
| S3 | 并发模型图 | 组件图 + 泳道 | 泳道 = 执行单元(线程/线程池/协程/事件循环/进程);框 = 对象,用颜色/形状区分三类生命周期;箭头标读/写并注明同步原语 |

## 生命周期三分类的视觉编码(S3 必须统一)

无论 drawio 还是 Mermaid,S3 的图对三类对象用一致的视觉区分:

- **常驻对象**:实线粗边框 / 一种固定色(如蓝),标注 `[常驻]`
- **请求上下文对象**:虚线边框 / 另一种色(如绿),标注 `[请求级]`
- **异步更新数据**:双边框或醒目色(如橙/红),标注 `[异步更新]`,并在旁注同步机制(视语言而定:双缓冲/RCU/读写锁/原子替换/不可变快照/CoW)

## Mermaid 速用片段

流程图:
```mermaid
flowchart TD
    A[入口: HandleXxx] --> B{参数校验}
    B -->|失败| E[返回错误码]
    B -->|通过| C[查询常驻缓存]
    C --> D[调用下游 RPC]
    D --> F[组装响应]
```

时序图(跨模块调用链):
```mermaid
sequenceDiagram
    participant C as Client
    participant S as Service层
    participant Core as Core引擎
    participant Ext as 下游RPC
    C->>S: Request
    S->>Core: 处理
    Core->>Ext: 拉取特征
    Ext-->>Core: 返回
    Core-->>S: 结果
    S-->>C: Response
```

并发模型(泳道 + 三类对象):
```mermaid
flowchart LR
    subgraph 请求线程池
      R1["RequestCtx [请求级]"]
    end
    subgraph 后台刷新线程
      U["ConfigLoader [异步更新]"]
    end
    subgraph 进程常驻
      P["ModelPool [常驻]"]
      C["ConfigSnapshot [异步更新]"]
    end
    R1 -->|读| P
    R1 -->|读原子指针| C
    U -->|双缓冲原子替换| C
```

模块依赖关系图(S1,本模块居中):
```mermaid
flowchart LR
    U1[上游模块A] --> M
    U2[上游模块B] --> M
    M[**本模块**] --> D1[下游模块X]
    M --> D2[下游模块Y]
```

模块内部结构图(S1,类/组件关系):
```mermaid
classDiagram
    class XxxManager {
      +DoXxx()
    }
    class XxxWorker
    class XxxConfig
    XxxManager --> XxxWorker : 持有
    XxxManager ..> XxxConfig : 读取
```
