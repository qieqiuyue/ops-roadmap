<div align="center">

# Ops Roadmap

**一份持续整理的个人运维学习笔记与交互式路线图合集。**

![Topics](https://img.shields.io/badge/topics-43-1f2933?style=flat-square)
![Markdown notes](https://img.shields.io/badge/markdown_notes-127-1f2933?style=flat-square)
![Roadmaps](https://img.shields.io/badge/roadmaps-127-f4c95d?style=flat-square)
[![License: MIT](https://img.shields.io/badge/license-MIT-8bcf8b?style=flat-square)](./LICENSE)

[快速开始](#快速开始) · [新手学习路线](#新手学习路线) · [内容导航](#内容导航) · [提示词资料库](#提示词资料库) · [案例库](#企业案例库整理中) · [生成方式](#内容如何生成) · [仓库结构](#仓库结构)

</div>

Ops Roadmap 是我在学习和实践过程中整理的个人知识库，目前涵盖 Linux、计算机网络、容器、Kubernetes、架构设计、可观测性、数据系统、Python 与 Go 运维开发、持续交付、Web 基础设施、AI 基础设施、AIOps 和 AI Agent 等主题。`topics/` 中的系统学习笔记同时提供适合检索与编辑的 Markdown，以及适合系统学习的 Roadmap HTML；`cases/` 则保存尚在持续核验和提炼的企业实践案例。

> [!NOTE]
> 运维与平台工程涉及的领域非常广泛，本仓库不以构建完整知识体系为目标。现有内容主要反映我的个人学习路径、工作经验和关注方向，难免存在遗漏，也会随着学习进度持续补充和修订。
![Ops Roadmap 首页预览](./assets/index-preview.png)

## 核心特性

- **个人学习沉淀**：围绕实际学习路径持续整理，不追求面面俱到，更关注知识之间的联系和可复习性。
- **结构化中文笔记**：以章节和知识点组织内容，包含 Mermaid 图、表格和可复制的代码示例。
- **交互式学习路线**：支持小节搜索、详情面板以及“待学 / 在学 / 已学”三态进度。
- **适合长期维护**：Markdown 是内容源文件，HTML 可以通过脚本统一重新生成。
- **大文档分卷**：巨型笔记按自然章节拆分，单个 Markdown 控制在约 5,000 行以内。
- **纯静态页面**：无需安装前端依赖，可直接打开，也可以部署到任意静态托管服务。

## 快速开始

1. 克隆仓库：

   ```bash
   git clone https://github.com/luozijian1990/ops-roadmap.git
   cd ops-roadmap
   ```

2. 启动本地静态服务：

   ```bash
   ./scripts/serve.sh 8000
   ```

   它会为所有文本响应补上 `charset=utf-8`：`python3 -m http.server` 对 `.md` 只返回
   `text/markdown` 而不带字符集，浏览器会回退到系统默认编码，中文在部分环境（例如中文 Windows）
   会显示成乱码。若不想用脚本，`python3 -m http.server 8000` 仍可运行，但打开 `.md` 链接可能乱码。

3. 打开 <http://127.0.0.1:8000/>。

> [!TIP]
> 直接打开 `index.html` 和各个 Roadmap 也能阅读。使用本地 HTTP 服务后，所有页面共享同一个 origin，学习进度的 `localStorage` 读取会更加稳定。

## 新手学习路线

如果还不确定先学什么，可以从 [运维学习路线](./learning-paths/index.html) 开始。它按岗位方向组织六条路径：Linux / 应用运维、云运维 / 阿里云、Kubernetes、DevOps / 交付、SRE / 稳定性、运维开发。

每条路线按「阶段 → 能力模块 → 学习节点」展开，提供前置知识、掌握目标与实践验收，支持搜索、分层筛选、前置自测、验收笔记和进度导入导出。配套[贯穿实验室](./learning-paths/labs/index.html)提供可运行应用、故障与恢复练习。节点链接到 `topics/` 中的专题笔记，便于继续深入。[使用说明与截图](./learning-paths/README.md)

## 内容导航

根目录的 [`index.html`](./index.html) 是全部 Roadmap 的入口，包含 127 份标准路线图，以及 Linux 性能优化和 Kubernetes 的完整动画版。知识版图的思维导图预览见 [`roadmap.md`](./roadmap.md)（覆盖 `topics/` 分类，其余目录见[仓库结构](#仓库结构)）。

| 分类 | 主题 |
| --- | --- |
| 系统基础 | [计算机网络基础](./topics/systems/network-fundamentals/README.md) · [容器核心技术](./topics/systems/container-fundamentals/README.md) · [Linux 底层原理](./topics/systems/linux/README.md) · [Linux 性能优化](./topics/systems/linux-performance/README.md) · [eBPF 运维与故障排查](./topics/systems/ebpf/README.md) |
| 架构设计 | [架构设计学习指南](./topics/architecture/README.md) |
| 云原生 | [Docker](./topics/cloud-native/docker/README.md) · [Helm](./topics/cloud-native/helm/README.md) · [Kubernetes](./topics/cloud-native/kubernetes/README.md) · [Kubernetes 容器网络](./topics/cloud-native/kubernetes-networking/README.md) · [CoreDNS](./topics/cloud-native/coredns/README.md) · [Consul](./topics/cloud-native/consul/README.md) · [etcd](./topics/cloud-native/etcd/README.md) · [Terraform](./topics/cloud-native/terraform/README.md) |
| 可观测性 | [ELK 与 OpenSearch](./topics/observability/elk/README.md) · [Loki](./topics/observability/loki/README.md) · [OpenTelemetry](./topics/observability/otel/README.md) · [Prometheus](./topics/observability/prometheus/README.md) · [Kube-Prometheus](./topics/observability/kube-prometheus/README.md) · [VictoriaMetrics](./topics/observability/victoria-metrics/README.md) · [VictoriaMetrics Flags](./topics/observability/victoria-metrics-flags/README.md) · [VictoriaMetrics PromQL](./topics/observability/victoria-metrics-promql/README.md) |
| 可靠性 | [SRE 思维导图](./topics/reliability/sre/README.md) |
| 数据系统 | [MySQL](./topics/data-systems/mysql/README.md) · [Kafka](./topics/data-systems/kafka/README.md) · [RabbitMQ](./topics/data-systems/rabbitmq/README.md) |
| 编程与自动化 | [Python 运维自动化与工程实践](./topics/programming/python-for-operations/README.md) · [Go 运维开发与云原生工程](./topics/programming/go-for-operations/README.md) |
| 持续交付 | [FDE 的一些理解](./topics/delivery/fde/README.md) · [Ansible](./topics/delivery/ansible/README.md) · [Jenkins](./topics/delivery/jenkins/README.md) · [GitOps](./topics/delivery/gitops/README.md) · [Argo CD](./topics/delivery/argo-cd/README.md) · [交付治理与容量保障](./topics/delivery/delivery-governance/README.md) · [AI 原生 SDLC](./topics/delivery/ai-native-sdlc/README.md) |
| Web 基础设施 | [Nginx](./topics/web/nginx/README.md) · [Traefik](./topics/web/traefik/README.md) |
| AI 基础设施 | [GPU AI Infrastructure](./topics/ai-infrastructure/gpu/README.md) |
| AIOps | [AIOps 的一些理解](./topics/aiops/fundamentals/README.md) · [LLM-AIOps 中文学习路线](./topics/aiops/llm-aiops/README.md) |
| AI Agent | [DeepAgent](./topics/ai-agents/deepagent/README.md) · [Claude Agent SDK](./topics/ai-agents/claude-agent-sdk/README.md) · [Agent 扩展工程：Skills 与 MCP](./topics/ai-agents/agent-extensions/README.md) |

## 提示词资料库

[`prompts/`](./prompts/README.md) 收录七份面向 Agentic Coding 环境的模型专项提示词参考文档，覆盖 GPT-6 Astra（提示指南与 Agent 工作指令）、Codex / GPT-5.6、DeepSeek V4、Claude Fable 5.1、GLM-5.3 和 Kimi K3。资料库说明、模型用途、官方来源和安全提醒见 [`prompts/README.md`](./prompts/README.md)。这些文档是独立参考资料，不参与 `topics/` 学习笔记和 Roadmap 生成。


## 面试与简历准备

[`interview/`](./interview/README.md) 收录从写简历、准备面试，到现场回答与事后复盘的整理笔记：说明面试官想了解什么，怎样用真实经历作答，以及如何复盘每一轮面试。
## 企业案例库（整理中）

[`cases/`](./cases/README.md) 收录来自公开技术分享和文章的企业实践，按可靠性、可观测性、DevOps、AIOps、云原生、FinOps 与工程管理分类。案例保留具体组织和场景的约束，`topics/` 则负责把多个案例进一步提炼成通用学习笔记。

案例分为 `draft`、`reviewed` 和 `verified` 三种状态。当前从历史分享材料导入的案例均为 `draft`，表示已经完成归类和基础结构整理，但来源链接、ASR 内容和关键数据仍待核验，因此暂不计入上方学习笔记和 Roadmap 数量。

## 内容如何生成

```text
课程 / 官方文档 / 公开分享 / 已收集材料
                    │
        ┌───────────┴───────────┐
        │                       │
        ▼                       ▼
  单案例整理与核验          多材料归纳与提炼
        │                       │
        ▼                       ▼
     cases/                  topics/
                                │
                                ▼
                       learning-roadmap
                                │
                                ▼
                      交互式 Roadmap HTML
```

- 企业案例先按 [`cases/`](./cases/README.md) 的分类、状态和来源规范单独整理；积累多个已复核案例后，再提炼进相关学习主题。
- Markdown 学习笔记遵循 [`learning-notes-builder`](https://github.com/luozijian1990/personal-skill/tree/main/skills/learning-notes-builder) 的结构与写作风格：使用 H2/H3 组织章节和小节，并结合详细讲解、图表与代码示例。
- Roadmap HTML 通过 [`learning-roadmap`](https://github.com/luozijian1990/personal-skill/tree/main/skills/learning-roadmap) 从整理后的 Markdown 生成，提供章节卡片、详情阅读、搜索和本地进度记录。

## 仓库结构

```text
.
├── index.html                      # 全部路线图入口
├── roadmap.md                      # topics/ 知识版图思维导图
├── AGENTS.md                       # 仓库约定与协作说明
├── assets/                         # 首页预览图、共享样式/脚本与本地第三方库
├── assets/vendor/                  # 随仓库发布的 MathJax / marked / highlight.js / Mermaid
├── cases/                          # 分类后的企业实践案例库
├── prompts/                        # 模型专项双语提示词资料库
├── interview/                      # 面试与简历准备笔记
├── learning-paths/                 # 六条岗位学习路线、使用说明与截图
├── docs/                           # 维护记录、决策记录（ADR）与代理约定（内部文档）
├── scripts/build-roadmaps.sh       # Roadmap 批量生成脚本
├── scripts/refresh-roadmap-payloads.sh  # 仅刷新页面内嵌数据载荷
├── scripts/validate-roadmaps.sh    # 生成契约校验（笔记、回链、index、载荷、表格）
├── scripts/build-roadmap-md.sh     # 由 index.html catalog 生成 roadmap.md
└── topics/<category>/<topic>/
    ├── guide.md                    # 未分卷的 Markdown 笔记
    ├── guide-roadmap.html          # 未分卷的 Roadmap
    ├── 01-<volume>.md              # 分卷 Markdown
    ├── 01-<volume>-roadmap.html    # 分卷 Roadmap
    └── roadmap-animations/         # 可选的教学动画 sidecar
```

公开路径统一使用小写 kebab-case。Markdown 使用唯一 H1 作为文档标题，并以 H2、H3、H4 表达章节、小节和内部知识点。

## 重新生成 Roadmap

安装 [`learning-roadmap`](https://github.com/luozijian1990/personal-skill/tree/main/skills/learning-roadmap) 后，在仓库根目录执行：

```bash
./scripts/build-roadmaps.sh
```

也可以传入具体笔记路径，仅重新生成对应的 Roadmap：

```bash
./scripts/build-roadmaps.sh topics/ai-agents/agent-extensions/skills.md
```

如果 Skill 不在默认位置，可以通过 `LEARNING_ROADMAP_BUILDER` 指定 `build_roadmap.py`：

```bash
LEARNING_ROADMAP_BUILDER=/path/to/build_roadmap.py ./scripts/build-roadmaps.sh
```

> [!WARNING]
> 公开的 `build_roadmap.py` 与生成当前页面的版本**模板已不同**（新版本增加了 MathJax、可拖拽抽屉和编辑态样式），而 Markdown 解析部分与仓库中的载荷逐字节一致。因此**不要**直接运行 `./scripts/build-roadmaps.sh`：它会把 118 个页面整体换成新模板。内容改动请只刷新数据载荷：

```bash
LEARNING_ROADMAP_BUILDER=/path/to/build_roadmap.py ./scripts/refresh-roadmap-payloads.sh
```

该脚本同样支持传入具体笔记路径，并可用 `--check` 只报告过期载荷而不写入。

> [!IMPORTANT]
> `topics/systems/linux-performance/full-animated-roadmap.html` 和 `topics/cloud-native/kubernetes/full-animated-roadmap.html` 是保留的完整动画版，不会由普通批量生成命令重建。它们各自的 `roadmap-animations/` sidecar，以及存在的配套截图，需要与动画版一起维护。

## 校验

仓库的生成契约可以本地或 CI 校验（只需要 `python3`，不依赖 ripgrep）：

```bash
./scripts/validate-roadmaps.sh        # 笔记↔Roadmap 对账、回链深度、index 收录、载荷 JSON、标题与表格结构
./scripts/validate-topic-readmes.sh   # 每个专题目录的 README 规则
./scripts/validate-cases.sh           # 案例文件命名、唯一 H1 与分类 README 收录
node --test learning-paths/tests/curriculum.test.cjs
./scripts/validate-cases.sh --strict  # 案例来源行缺失时作为门禁失败
./scripts/build-roadmap-md.sh         # 重新生成 roadmap.md（--check 只检查是否过期）
```

页面共享的样式与脚本集中在 [`assets/roadmap.css`](./assets/roadmap.css) 与 [`assets/roadmap.js`](./assets/roadmap.js)；
第三方库（MathJax 3.2.2 `tex-svg`、marked 15.0.12、highlight.js 11.9.0、Mermaid 10.9.8 UMD）已随仓库
发布于 [`assets/vendor/`](./assets/vendor/README.md)，页面**不发出任何外部请求**，离线可用；来源与校验值见
[`assets/vendor/README.md`](./assets/vendor/README.md)。学习路线页提供进度导出/导入，首页提供
「最近学习」与「其他内容」入口。

[`.markdownlint.json`](./.markdownlint.json) 是编辑器可选配置，**未接入 CI**：现有笔记的围栏语言与
空行风格会触发较多提示，需要单独一轮整理后才适合作为门禁。

