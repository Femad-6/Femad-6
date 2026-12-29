<div align="center">

# Hi, I'm femad 👋

### AI Agent Engineering · AI Product · Enterprise Digitalization

郑州大学物联网工程本科生，关注 AI Agent 工程化与产品实践。

**从业务需求与领域建模出发，把 AI 能力转化为可验证、可维护的工具与工作流程。**

[GitHub](https://github.com/Femad-6) · [Email](mailto:lsqfemad@gmail.com)

</div>

## About Me / 关于我

- **AI Agent 工程化**：围绕 Skill、工具调用与多角色协作构建 Agent Harness，通过权限边界、确定性校验和独立验收提高交付可靠性。
- **产品与业务建模**：关注企业数字化场景中的需求拆解、流程设计、领域模型与验收标准，推动业务规则向可执行配置转化。
- **工程与研究基础**：持续开展可信 RAG、桌面插件、多源融合定位与智能优化实践，重视问题复现、证据追溯和端到端验证。

## Internship Experience / 实习经历

### 超聚变数字技术有限公司 · xFusion Digital Technologies

**产品与 AI 工程化实习生（企业数字化平台与 AI Agent 方向）**  
*2026.10 – 至今*

围绕企业业务流程向新一代低代码平台迁移、研发项目管理域（IPD/PPM）建模与验收，实践 AI 辅助交付工具链。

- **AI 辅助业务流程迁移**：设计并实现“源系统只读取证 → Flow IR 编译 → 原生组件部署”流水线，独立完成 **28 条跨部门审批流及配套台账**迁移，支持复杂条件分支、循环审批与主子表动态权限；接入组织人事、ERP 物料/采购订单与实时待办等企业 API，将单流构建周期由人工数天缩短至**分钟至数十分钟级**，保持可视化设计器原生兼容。
- **Agent 质量保障与验收提效**：构建“生命周期 Hook + **32 项线上配置回读检查** + 独立验收 Agent”三层质量门禁，验证权限隔离、非法输入阻断、驳回重审及终态写锁等关键场景；通过事件日志分析、模型推理配置解耦与批量探针，将单轮运行态全链路验收由 **50+ 分钟压缩至 5 分钟以内**。
- **业务需求拆解与领域建模**：运用 DDD 方法梳理存量研发管理系统 **39 张业务表与 77 条逻辑关联**，完成 **47 个业务实体、315 项属性与 52 条关联关系**的模型收敛评审，建立覆盖 **110 条业务需求**的双向追溯，支撑新平台业务模型评审与需求对齐。
- **产品验收与知识交付**：针对项目管理平台 **8 大模块**设计并执行 **177 条原子测试用例**，发现并建档 **39 项功能及权限边界缺陷**；将工程实践整理为《AI 增强软件开发》交互式技术分享课件。

<details>
<summary><strong>实现细节与验证范围</strong></summary>

### 迁移工具链

- 以源端只读取证和结构化中间表示（Flow IR）分离业务语义与目标平台配置，通过分波次部署生成可二次编辑的原生组件。
- 已迁移流程包含最长 **43 节点**链路、跨区域条件网关、分批循环及 **1:N 主子表节点级动态权限**。
- 将外部网关凭据交由平台托管数据源管理，封装跨用户隔离复用的迁移工具包。

### 可靠性与性能

- 将生成角色与只读审查、独立运行态验收角色分离，以消费端配置回读和实际运行结果判定交付状态，而非仅依赖接口成功响应或 Agent 自述。
- 在既定 **32 项检查**范围内，对名下在用的 **112 张页面、28 条工作流与 122 个自定义函数**执行线上回读审计，结果为 `0 Error / 0 Warning`。
- 已执行场景的单轮全链路验收耗时为 **5 分钟以内**，增量复测为 **≤ 90 s**；这些结果不等同于平台零缺陷，也不代表所有场景均已覆盖。
- 采用渐进式 Skill 与按需加载，将顶层 `AGENTS.md` 常驻上下文精简 **77%**，并引入调用预算与权限边界控制。

> 时间指标对应上述实践中的单流构建与验收轮次，不包含全部需求沟通或项目交付周期。企业内部源码、业务数据与配置不在个人公开仓库中展示。

</details>

## AI Agent & Product Projects / AI Agent 与产品项目

### Agent Skills & Engineering Harness

**场景：让跨项目重复使用的 Agent 工程经验成为可维护、可校验的工作规范。**

- 整理个人实战技能与第三方通用技能，覆盖项目接管、领域建模、规范驱动变更、调试和交付验证；明确区分来源与许可证。
- 沉淀渐进式 Skill、生成与审查角色分离、确定性脚本及评测用例，将提示词约定转化为可执行检查。
- 提供同步预览、完整性校验与来源哈希记录；仅公开经过脱敏、许可明确且允许再分发的通用内容。

**关键词：** `Agent Harness` · `Skills` · `Context Engineering` · `Deterministic Verification`

[查看项目 →](https://github.com/Femad-6/my-skills)

### Lumen Market / 流明插件市场

**场景：在 AI 桌面宿主中串联插件发现、来源查验、安装与更新。**

- 开发 DeepSeek Harness 插件市场，聚合 npm、GitHub 与用户添加的安装源，提供搜索、详情、安装诊断与更新管理。
- 以宿主官方管理器为安装入口，区分明确失败、取消与状态未知；设计兼容性检查、来源校验及有条件的回退路径，避免不确定状态下重复安装。
- 提供配置备份、只读恢复差异预览及受限的卸载重装流程，让用户能够了解变更范围与失败后的恢复状态。

**关键词：** `Plugin Architecture` · `Product Workflow` · `Compatibility` · `Failure Recovery`

[查看项目 →](https://github.com/Femad-6/dsh-lumen-market)

### MoonPet / 月伴

**场景：让用户直观看到 Agent 的任务状态、待审批操作与专注进度。**

- 在 MIT 开源项目基础上开发状态联动插件，将真实会话事件映射为思考、工作、等待审批、完成与异常等反馈，支持多会话状态聚合和审批定位。
- 实现番茄钟、多语言界面与可配置提醒，兼顾交互反馈、专注期间的低打扰体验及本地配置持久化。
- 不新增模型调用、不代替用户审批；明确社区插件定位与第三方代码来源。

**关键词：** `Agent UX` · `Event-driven UI` · `Human-in-the-loop` · `Desktop Plugin`

[查看项目 →](https://github.com/Femad-6/deepseek-moonpet)

## Research & Other Projects / 科研与其他项目

<details>
<summary><strong>多源融合定位、嵌入式控制与智能优化</strong></summary>

### 多源融合定位 · Multi-Source Fusion Positioning

面向城市峡谷、室内外过渡等弱 GNSS 场景，研究连续定位方法。

- 构建 GNSS/IMU/PDR 多源融合框架，完成惯导误差建模与 EKF 状态更新。
- 设计 Rule-guided GRU-Rscale 观测可信度模块，引入 CAD 地图可通行区域约束。
- 在弱信号遮挡与异常观测测试中，P95 定位精度提升 **78%**；以第一作者身份撰写 EI 期刊论文（在投）。

[查看相关代码 →](https://github.com/Femad-6/BeiDou-Code)

### ESP32 多传感器穿戴式机械臂控制

基于 ESP32-S3、IMU 与柔性传感器，实现动作采集与机械臂控制。

- 完成多通道传感器采集和动作映射，使用 EMA 滤波与零偏标定，将数据标准差降低 **60%**。
- 实现端到端延迟 **< 150 ms** 的低延迟控制，形成可复现的嵌入式系统。

[查看项目 →](https://github.com/Femad-6/Robot-arm-esp32)

### 智能物流路径优化

围绕 VRP、EVRP 与 VRP-UAV 场景，开展算法设计与 Web 应用开发。

- 改进遗传算法的适应度函数、基因修补策略和复合编码，处理载重、电量、时间窗、充电与配送成本约束。
- 使用 Flask、Socket.IO、NumPy 与 Matplotlib 实现实时求解和结果可视化；获得 **3 项软件著作权**。

[电动车路径优化 →](https://github.com/Femad-6/ChargePath-Optimizer) · [无人机与车辆协同配送 →](https://github.com/Femad-6/UAV-Vehicle-Delivery-Optimization-System)

</details>

## Selected Achievements / 代表奖项

| 竞赛 | 奖项 | 时间 |
|---|---|---:|
| 全国大学生数学建模大赛 | 省级一等奖 | 2025.11 |
| 全国大学生物联网设计竞赛 | 西北赛区一等奖 | 2026.08 |
| 第十九届中国大学生计算机设计大赛 | 省级一等奖 | 2026.05 |
| 第十七届蓝桥杯全国软件和信息技术竞赛 Python A 组 | 省级二等奖 | 2026.05 |
| 第十六届蓝桥杯全国软件和信息技术竞赛 C/C++ A 组 | 省级二等奖 | 2025.05 |
| 第十六届全国大学生数学竞赛（非数学 A 类） | 省级二等奖 | 2024.12 |

## Toolkit / 技术与方法

| 方向 | 技术与方法 |
|---|---|
| AI Agent 工程 | Agent Harness、渐进式 Skills、多角色编排、MCP、权限与预算控制 |
| 产品与业务分析 | 需求拆解、业务流程设计、DDD、需求追溯、功能与权限验收 |
| 知识与可靠性 | BM25 / 向量混合检索、RRF、引用追溯、Evidence-to-IR、配置回读与端到端验证 |
| 软件开发 | Python、JavaScript / Node.js、Vue 3、Flask、SQLite / MySQL |
| 科研与嵌入式 | C/C++、MATLAB、LaTeX、ESP32、EKF、GRU、遗传算法 |

## Contact / 联系我

- GitHub：[Femad-6](https://github.com/Femad-6)
- Email：[lsqfemad@gmail.com](mailto:lsqfemad@gmail.com)

欢迎交流 **AI Agent 工程化、AI 产品、企业数字化与开发者工具**。
