# SkillHub 技术方案

> 状态：设计稿 v0.2 · 模块化单体，供开发评审。本文描述目标架构与接口约定，不代表已有可运行的服务。

SkillHub 为 Web 用户、应用和 AI Agent 提供统一的 Skill 注册、检索、授权、版本管理与分发能力。典型场景：用户说「帮我看看这次代码修改有没有问题」，Agent 找到有权使用的 `code-review`，按指定版本加载，而不必预先把全部 Skill 塞进上下文。

## 1. 架构决策：一个后端，按业务划分模块

首版只部署 **Web 前端、SkillHub Server、PostgreSQL**。App、CLI 和 Agent 访问后端，不经过前端页面。REST 与 MCP 是同一后端的两个入口，直接调用相同的业务方法，不在进程内绕一圈 HTTP。

Skill 查询需要同时判断资源权限、当前版本和向量相关性。将这些逻辑留在一个进程、一个数据库中，既能在查询时过滤权限，也能在发布事务中同步切换版本和索引。代价是 API 与后台任务共享进程资源，首版通过任务并发上限和超时控制相互影响。

```mermaid
flowchart TB
    Web[Web 管理平台] --> REST
    Apps[App / CLI / SDK] --> REST
    Agent[Agent / IDE] --> MCP
    Agent --> REST
    subgraph Server[SkillHub Server 单进程]
        REST[REST Controller] --> Auth[认证与请求上下文]
        MCP[MCP Tool] --> Auth
        Auth --> Service[SkillService 业务入口]
        Service --> Policy[授权判定]
        Service --> Search[混合检索]
        Service --> Publish[草稿与发布]
        Service --> Files[文件分发]
        Policy --> Repo[数据访问层]
        Search --> Repo
        Publish --> Repo
        Jobs[索引任务执行器] --> Repo
        Search --> Embed[Embedding 适配器]
        Jobs --> Embed
    end
    Repo --> DB[(PostgreSQL + pgvector)]
    Files --> Volume[持久卷或对象存储]
    Embed --> Model[已有模型服务]
```

### 模块职责

| 模块 | 负责 | 约束 |
| --- | --- | --- |
| REST / MCP | 参数校验、协议转换、错误映射 | 不直接查库，不各自实现业务规则 |
| Auth | 验证用户、应用或 Agent 身份，创建请求上下文 | 不信任请求正文自报的角色和组织 |
| Skill / Version | 编排增删改查、发布、回滚和授权检查 | 写入与变更审计在同一数据库事务中完成 |
| Permission | 单资源动作判定、批量查询授权范围 | 列表、统计和检索复用同一策略 |
| Search / Embedding | 混合召回、排序、向量生成 | 必须传入授权范围；模型调用不占用长事务 |
| Repository | 构造 SQL、处理事务与并发冲突 | 仅后端持有数据库凭证 |
| 消费端 Agent | 选择、校验、缓存、加载和执行 | SkillHub 不执行上传的脚本，也不授予本地工具权限 |

## 2. 技术选型与工程布局

| 层次 | 建议 | 用途 |
| --- | --- | --- |
| 工程 | TypeScript、pnpm workspace | 共享接口类型、解析器和 SDK |
| 管理界面 | React、Vite、Ant Design、Monaco Editor | 表单、检索和 Markdown 编辑 |
| 统一后端 | NestJS + Fastify、OpenAPI、MCP TypeScript SDK | 模块依赖注入、REST 文档和 Agent 接入 |
| 数据 | PostgreSQL、Drizzle ORM、pgvector、pg_trgm | 事务、授权关系、向量与模糊检索 |
| 语义模型 | BGE-M3 或兼容的 Embedding API | 中英文检索，优先复用已有模型服务 |
| 文件 | 首版本地持久卷，后续 S3 兼容存储 | 数据库只记录清单、对象键和摘要 |
| 身份 | OIDC、短期访问令牌、应用身份 | 区分用户、应用及委托调用 |

```text
skillhub/
├── web/                         # 管理前端，调用 REST
├── server/
│   └── src/
│       ├── api/
│       │   ├── rest/            # Controller
│       │   └── mcp/             # Tool 适配器
│       ├── modules/
│       │   ├── auth/            # 用户、应用与 Agent 身份
│       │   ├── permission/      # 授权策略与查询范围
│       │   ├── skill/           # SkillService、SkillRepository
│       │   ├── version/         # 草稿、发布、回滚
│       │   ├── search/          # 混合检索
│       │   ├── embedding/       # 模型适配与索引任务执行器
│       │   ├── storage/         # 文件存储适配器
│       │   └── audit/           # 审计记录
│       ├── database/            # Schema、迁移、连接池
│       └── main.ts              # 唯一后端入口
├── packages/
│   ├── sdk/                     # 外部应用客户端
│   └── skill-parser/            # SKILL.md 解析与校验
├── docker-compose.yml
└── README.md
```

### 两个入口如何复用业务逻辑

以意图匹配为例，`POST /api/v1/skills/match` 和 `match_skills` 都把请求转换成 `MatchSkillInput`，然后调用下面的同一个方法。授权范围来自服务端，不是客户端可选的过滤条件。

```typescript
// SkillService 内部方法，示意模块间调用关系
async match(ctx: RequestContext, input: MatchSkillInput) {
  const scope = await this.permissionService.getAuthorizedScope(
    ctx, 'skill:discover',
  );
  return this.searchService.match(input, scope);
}
```

客户端传入的标签、组织或兼容性过滤条件只能缩小范围。若授权范围为空，直接返回空列表，不发起向量查询。获取正文、下载与发布分别检查对应动作，不能沿用匹配时的发现权限。

## 3. Skill 格式与版本

以目录为分发单元，兼容只有 `SKILL.md` 的简单 Skill。平台的组织、权限和审核状态单独保存，不要求写回原始文件。

```text
code-review/
├── SKILL.md
├── scripts/                 # 可选脚本
├── references/              # 按需读取的参考材料
└── assets/                  # 模板等资源
```

`SKILL.md` 示例：

```markdown
---
name: code-review
description: 审查当前分支的代码变更，检查正确性、边界条件与可维护性。
---

# 代码审查

1. 确认待审查的变更范围。
2. 根据项目约定检查变更与测试覆盖。
3. 按严重程度列出问题、位置与建议。
```

资源以 `organization / namespace / name` 定位，发布版本使用 SemVer，例如 `engineering/code-review@1.2.0`。API 内部使用稳定 UUID。草稿可修改，发布版本内容及文件清单不可覆盖；回滚切换当前版本指针，不重写历史。

### 数据模型

下表列出关键字段，省略通用时间戳。`organization_id` 用于组织边界，主体统一用内部 ID 与身份系统映射。

| 表 | 关键字段 | 约束与用途 |
| --- | --- | --- |
| `skills` | `id, organization_id, namespace, name, owner_id, visibility, status, current_version_id, deleted_at` | 组织、命名空间、名称联合唯一；当前指针只能指向本 Skill 的可用版本 |
| `skill_drafts` | `skill_id, content, metadata, revision` | 保存未发布内容；按 revision 乐观锁更新 |
| `skill_versions` | `id, skill_id, version, content, frontmatter, manifest, checksum, state, created_by, published_at` | `(skill_id, version)` 唯一；保留每版描述、标签与文件快照 |
| `skill_files` | `version_id, path, object_key, size, sha256` | `(version_id, path)` 唯一，路径为包内相对路径 |
| `skill_embeddings` | `version_id, model, model_version, chunk_type, chunk_index, source_hash, embedding` | 版本、模型版本与分块联合去重；BGE-M3 示例为 `vector(1024)` |
| `tags, skill_tags` | `tag_id, skill_id` | 当前发布版标签索引，随版本指针一起切换 |
| `organizations, teams, team_members` | `organization_id, team_id, subject_id` | 组织与团队成员关系 |
| `applications, agents` | `id, organization_id, application_id, scopes, status` | Agent 关联应用，支持独立停用 |
| `roles, role_bindings` | `role_id, subject_type, subject_id, scope_id` | 系统角色与作用范围 |
| `skill_permissions` | `skill_id, subject_type, subject_id, action, effect, expires_at` | 资源级允许或拒绝，可设置过期时间 |
| `embedding_jobs` | `version_id, model_version, status, attempts, next_run_at` | 持久化任务、幂等重试与失败查询 |
| `audit_logs, skill_usage` | `request_id, actor_id, action, skill_id, version_id, result, created_at` | 权限变更、发布记录和使用统计分开保留 |

### 发布一致性

1. 保存草稿，校验 frontmatter、文件路径、大小与清单，计算 SHA-256。相似 Skill 提示仅来自发布者有权发现的资源。
2. 发布时校验 `publish` 权限与草稿版本号，冻结快照并保存文件。数据库事务同时创建 `indexing` 版本和索引任务，返回 `202 Accepted` 与任务 ID。
3. Worker 生成向量，按版本、模型、分块幂等写入。任务失败可重试；旧版本保持可读，首次发布未完成时不进入检索。
4. 索引就绪后，在事务中校验发布序号，更新当前版本、检索元数据与审计。较早任务即使晚完成也不能覆盖更新的发布或回滚决定。
5. 回滚只允许选择本资源已有且索引可用的版本。下架和软删除立即从普通搜索、读取与下载入口移除，不依赖异步清理。

## 4. 权限模型

采用 **RBAC 角色 + ACL 资源授权 + Scope 应用权限上限**。后端认证模块为每次请求创建只读 `RequestContext`，包含已验证的主体、应用、组织、委托用户和请求 ID。业务方法显式接收上下文，调用权限模块判定资源操作；MCP 长连接中的每次工具调用也要检查身份有效性。

| 维度 | 约定 |
| --- | --- |
| 主体 | 用户、团队、组织、应用、Agent |
| 可见性 | `private` 所有者及显式授权；`team` 指定团队；`organization` 当前组织；`public` 符合公开策略的主体 |
| 动作 | `discover` 发现摘要、`read` 阅读正文、`download` 下载文件、`create` 创建、`update` 编辑、`delete` 删除、`publish` 发布与回滚、`manage` 授权 |
| 角色示例 | Reader 可发现和阅读；Consumer 增加下载；Editor 增加编辑；Maintainer 增加发布；Owner 可管理授权和删除 |

**判定顺序**：身份有效 → 组织边界或明确公开例外 → 应用 Scope 允许 → 无适用的显式拒绝 → 所有者、角色、ACL 或可见性授予所需动作。默认拒绝，拒绝优先。创建操作针对目标命名空间判定。可见性默认只授予发现权限，不自动授权下载。

Agent 代表用户访问时，取应用 Scope、Agent 授权和委托用户权限的交集。服务账号独立调用时不借用管理员身份。列表、总数、相似度、重复检测与历史版本均使用相同权限规则。仅有 `discover` 的主体只能看到允许公开的摘要，不能通过正文匹配片段推断受限内容。

## 5. 相似度匹配

区分四个场景：管理端关键词搜索、Agent 任务意图匹配、已有 Skill 的相似推荐、草稿发布前查重。查重只提示，不自动阻止发布。相似推荐排除源 Skill。

### 索引与召回

- **意图向量（首版）**：名称、描述、适用场景、标签。避免长篇操作步骤稀释触发语义。
- **示例向量（后续）**：典型用户问题。**正文向量（后续）**：按标题和长度分块，仅用于具有正文读取权限的查询。
- 同一查询与候选向量使用同一模型版本。更换模型时建立新索引并回填，验证后切换；不同维度使用独立列或表，不混算。

```mermaid
flowchart LR
    Q[任务文本] --> P[确定已授权的当前发布版本]
    P --> K[关键词 Top 30]
    P --> V[向量相似度 Top 30]
    K --> R[按 Skill 去重并融合排名]
    V --> R
    R --> F[复核权限与最低相关性]
    F --> T[返回 Top K 摘要或空结果]
```

1. 在两路查询内部应用组织、授权、发布状态、版本和兼容性条件，再取 Top N。不能先取全库 Top N 再过滤。
2. 关键词路优先名称精确匹配，其次标签、描述与 `pg_trgm` 模糊匹配。中文短词单独评估，必要时增加分词。向量路使用余弦相似度 `1 - cosine_distance`。小规模先用精确扫描，扩容后评估 HNSW 对授权过滤后召回率的影响。
3. 每路先按 Skill 聚合最佳分块，再按 RRF 融合。名次从 1 开始，未命中的一路贡献 0：`score = Σ 1 / (60 + rank)`。同分以稳定 ID 排序。
4. 余弦相似度不是概率，也不是 RRF 分数。使用中英文真实任务、近义词和无匹配样本校准阈值，允许返回空列表。模型不可用时降级关键词检索，响应注明降级原因。

**评估指标**：用标注了期望 Skill 的查询集比较关键词、向量与混合检索的 Recall@5、MRR、无匹配误报率及 P95 延迟；越权结果必须为零。向外部模型发送私有内容或查询前需符合组织的数据策略，否则使用本地模型。

## 6. REST 与 MCP 接口

外部 REST 前缀为 `/api/v1`。列表采用 `cursor` 和 `limit`，错误包含 `code`、`message`、`requestId`。写入冲突返回 `409`；对无发现权限的资源统一返回 `404`，避免泄露存在性。

| 方法 | 路径 | 功能 |
| --- | --- | --- |
| `GET / POST` | `/skills` | 分页列表、创建草稿 |
| `GET / PATCH / DELETE` | `/skills/{id}` | 获取当前发布内容、编辑草稿、软删除 |
| `GET` | `/skills/search?q=...` | 关键词搜索 |
| `POST` | `/skills/match` | 按任务意图匹配 |
| `GET` | `/skills/{id}/similar` | 查找相似 Skill |
| `POST` | `/skills/check-duplicate` | 对草稿进行相似检测 |
| `POST` | `/skills/{id}/publish` | 指定版本与草稿 revision 发布 |
| `GET` | `/jobs/{jobId}` | 查询发布进度与可重试状态 |
| `GET` | `/skills/{id}/versions` | 版本列表 |
| `GET` | `/skills/{id}/versions/{version}` | 获取指定版本正文 |
| `POST` | `/skills/{id}/rollback` | 切换至指定已发布版本 |
| `GET` | `/skills/{id}/versions/{version}/manifest` | 获取文件清单与摘要 |
| `GET` | `/skills/{id}/versions/{version}/download` | 校验下载权限后分发指定版本 |
| `GET / POST` | `/skills/{id}/permissions` | 查询或添加授权 |
| `DELETE` | `/skills/{id}/permissions/{grantId}` | 撤销授权 |

### 匹配示例

`POST /api/v1/skills/match` 请求：

```json
{
  "query": "帮我看看当前分支的代码修改有没有问题",
  "topK": 5,
  "filters": { "compatibleAgent": "pi" }
}
```

示例响应（数值仅用于说明字段，不是实测结果）：

```json
{
  "mode": "hybrid",
  "results": [
    {
      "id": "a9f79895-b48b-43cb-8b81-11611364f89b",
      "name": "code-review",
      "description": "审查代码变更，检查正确性、边界条件与可维护性。",
      "version": "1.2.0",
      "similarity": 0.923,
      "rankScore": 0.03252,
      "matchReasons": ["semantic", "keyword"]
    }
  ]
}
```

### Agent 调用时序

MCP 首版提供只读工具 `search_skills`、`match_skills`、`list_skills`、`get_skill`、`get_skill_version`、`get_skill_manifest`、`find_similar_skills`。不默认开放发布、删除或授权。工具调用与 REST 使用相同的身份校验和业务层授权逻辑。

```mermaid
sequenceDiagram
    participant A as Agent
    participant S as SkillHub Server
    participant D as PostgreSQL
    A->>S: match_skills(query, topK)
    S->>S: 验证身份、计算授权范围、生成查询向量
    S->>D: 在授权范围内检索当前发布版本
    D-->>S: 两路候选集
    S->>S: 去重、融合排序并复核权限
    S-->>A: 候选摘要与版本号
    A->>S: get_skill_version(id, version)
    S->>D: 按 read 授权与版本状态查询
    D-->>S: 指定版本或空结果
    S-->>A: 返回正文与摘要，或拒绝访问
    A->>A: 按本地策略校验、加载或拒绝
```

本地常驻少量基础 Skill，其余按需加载。缓存键至少包含服务地址、组织、身份、Skill ID、版本与摘要。使用缓存前复核授权及版本状态，受限内容无法确认授权时默认不加载。下载附属文件需另外校验 `download`。摘要用于校验内容一致性，不能替代来源信任和脚本执行审批。

## 7. 管理平台与部署

- **发现与使用**：广场、标签筛选、详情、版本历史、兼容性、下载清单。
- **创作与发布**：Markdown 编辑与预览、文件管理、相似提示、版本差异、发布进度、回滚和下架。
- **组织治理**：团队与成员、应用及 Agent 身份、Scope、资源授权、操作记录。
- **检索调试**：显示当前身份可见的召回来源、分数、模型版本、耗时与降级状态，不展示未授权候选。

### 首版部署

Docker Compose 启动三个容器：`web` 提供静态页面并反向代理 `/api` 与 `/mcp`；`server` 运行统一后端和限并发索引任务；`postgres` 启用 pgvector 与 pg_trgm，仅允许后端访问。文件挂载持久卷，向量生成复用已有模型接口。无需独立 Worker、Redis 或消息队列。

配置通过环境变量注入，不把真实凭证写入仓库。数据库与文件一起备份，定期在隔离环境验证恢复后版本指针、清单与摘要一致。

记录请求 ID、主体、动作、资源、版本与结果，不记录令牌或完整私有正文。监控发布队列积压、索引失败率、模型超时、搜索延迟和下载失败率。

### 何时拆分服务

| 观测到的问题 | 优先措施 | 何时独立部署 |
| --- | --- | --- |
| 批量导入时接口延迟升高 | 限制索引任务并发，错峰重建 | 持续积压且影响在线请求时，先拆 Worker |
| 模型推理需要专用硬件 | 保持统一的 Embedding 适配接口 | 需要自管 GPU 时单独部署模型服务 |
| 检索延迟持续超标 | 检查查询计划、索引与授权过滤后的召回率 | 数据库优化后仍需独立扩容时，再评估检索服务 |

## 8. 分阶段交付与验收

| 阶段 | 交付 | 验收标准 |
| --- | --- | --- |
| P0 核心闭环 | Skill 解析、CRUD、身份与权限、版本、向量索引、REST | 创建并发布示例后能用自然语言找到；无权主体在列表、查重、历史和下载中均拿不到资源 |
| P1 管理平台 | 编辑、预览、授权、发布进度、版本对比和回滚 | 在浏览器发布第二版并回滚，详情、下载清单和检索结果指向同一版本 |
| P2 Agent 接入 | MCP、SDK、按需获取、缓存和版本锁定 | 同一身份和查询在 REST、MCP 下返回相同的可见集合；Agent 获取锁定版本，撤权后不能再加载缓存 |
| P3 治理优化 | 团队、审核、使用统计、离线评估与扩容 | 用固定查询集对比检索质量；完成备份恢复和跨组织隔离验收 |

### 首轮联调建议

1. 准备两个组织、一个发布者、一个只读 Agent 和一个未授权应用，发布公开、组织内和私有 Skill 各一份。
2. 分别测试精确名称、中文自然语言、英文近义词和无关请求，记录各身份的可见结果与排名。
3. 模拟模型超时、重复发布、并发版本完成顺序颠倒和回滚，确认旧版持续可用、失败任务可重试。
4. 授权后下载指定版本，再撤权；验证 REST、MCP、缓存和下载入口的行为一致。

**首版优先完成一条路径：发布一个 Skill → 授权给指定 Agent → 自然语言匹配 → 获取固定版本 → 撤权验证。** 这条路径通过后，再扩展广场、推荐和团队治理。
