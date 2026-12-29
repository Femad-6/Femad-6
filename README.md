<div align="center">

# Hi, I'm femad  👋

### IoT Engineering Undergraduate · AI Agent Engineering · Multi-Sensor Fusion · Intelligent Optimization

一名热爱 AI Agent 开发的本科生，专注于智能体工程化（Agent Harness）、多源融合定位、智能优化与嵌入式系统开发。

[![GitHub](https://img.shields.io/badge/GitHub-Femad--6-181717?style=flat-square&logo=github)](https://github.com/Femad-6)
[![Email](https://img.shields.io/badge/Email-lsqfemad%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:lsqfemad@gmail.com)

</div>

## About Me / 关于我

- 🤖 AI Agent 工程：Agent Harness 质量门禁、多智能体编排、可信 RAG 知识系统与 Evidence-to-IR 确定性编译
- 🧭 融合定位研究：GNSS/IMU/PDR 多源融合定位、时序建模与地图约束
- 🦾 嵌入式与物联网：ESP32、多传感器融合、嵌入式控制与机器人交互
- 🧠 智能优化算法：VRP、EVRP、VRP-UAV 等组合优化问题

> I am an IoT Engineering undergraduate at Zhengzhou University, focusing on AI agent harness engineering, multi-sensor fusion positioning, intelligent optimization, and embedded systems.

## Internship Experience / 实习经历

### 🏢 超聚变数字技术有限公司 (xFusion Digital Technologies)

**产品与 AI 工程化实习生（企业数字化平台与 AI Agent 方向）** · *2026.10 – Present*

围绕企业存量业务系统向新一代低代码平台迁移、研发项目管理域（IPD/PPM）业务建模验收，以及企业级 AI Agent 自动化研发工具链开展实践。

**Core Deliverables / 核心工作产出**

- **业务需求拆解与 DDD 领域建模**：研读存量研发管理系统 **39 张业务表与 77 条逻辑关联**，运用 **DDD（领域驱动设计）** 方法完成集成项目管理域五层递进建模，将复杂业务收敛为 **47 个正式实体、315 项属性与 52 条关联关系**（实现 **110/110 条需求 100% 可追溯**）；设计并执行全 **8 大模块 177 条原子测试用例**运行态实测，定位建档 **39 项功能与权限边界缺陷**
- **跨平台审批流自动化迁移与网关集成**：搭建“源系统只读采集 → 中间表示（`Flow IR`）编译 → 原生组件分波次部署”自动化工具链，独立完成 **28 条**跨部门审批流与数据台账（涵盖最长 43 节点链路、跨区域条件分支、分批收货循环回路及主子表节点级动态权限）的端到端还原，接入组织人事、ERP 物料/采购订单与实时待办等企业 API 网关，将单条复杂流程交付周期由人工数天缩短至**分钟至数十分钟级**
- **自动化合规门禁、独立红队验收与团队赋能**：构建静态契约扫描、线上实时回读审计与独立红队代理验收流水线，实现名下 **112 张页面、28 条工作流与 122 个业务函数**线上审计 **`0 Error / 0 Warning`**；封装零硬编码跨用户复用工具包，并独立输出《AI 增强软件开发》17 页交互式技术分享课件

**What I Learned & Gained / 实习阶段具体收获**

1. **工程思维跃迁：学会把“重复业务配置”转化为“领域建模 + IR 编译器”问题**
   - **认知转变**：入职初期面对繁琐的跨系统配表与表单拖拽，不再停留在单次手工搬运，而是养成“第一次手工探路摸清契约，第二次立即抽象中间表示（IR）写编译器与校验脚本”的工程习惯。
   - **具体收获**：掌握了如何从零散业务文档中区分“角色/动作/规则”与“持久化数据实体”（开发图连通性校验脚本单次自动拦截 **400+ 处**跨表悬空引用与孤岛字段），学会将有环退回审批转译为无环 DAG 状态机，并确保生成产物 **100% 兼容可视化设计器二次编辑保存**（零黑盒注入）。
2. **AI 交付可靠性：摸透大模型“假完成”陷阱，建立“不信口头报喜、只认服务端回读与逆向实测”的验证闭环**
   - **真实踩坑**：实战中多次遇到“保存接口返回 `200` 但前端打开白屏/空画布”、“开发 Agent 自写自测改弱断言混过关”、“修复校验提示但脏数据已静默落库”等典型故障。
   - **具体收获**：学会设计**三道确定性防线**——① 生命周期 Hook 拦截未验真完工；② 直接调用消费端真实加载接口拉回线上配置全量比对；③ 引入无源码读取权限的**空白上下文红队子代理**执行“非法输入零脏写阻断 + 驳回重审 + 完结态写锁”对抗实测，彻底消除自评盲区。
3. **Agent 架构与性能优化：掌握隐性知识蒸馏、上下文瘦身与多智能体延迟治理**
   - **具体收获**：学会将散乱的群聊记录、会议纪要与冲突编码规范消解蒸馏为**四层渐进式 Skill**（`SKILL.md` 路由 + 按需 `references/` + 确定性 `scripts/` + `evals` 盲测），将常驻 `AGENTS.md` 上下文精简 **77%**；学会基于会话事件日志定位性能瓶颈（识别重型模型推理等待占总耗时 **88%+**），通过“主重子轻”模型解耦、调用预算熔断与声明式批量 CLI，把单轮端到端红队验收耗时从 **50+ 分钟压降至 5 分钟以内**。
4. **企业级协作与安全规范：建立多人共享环境防覆盖、凭据解耦与跨角色沟通意识**
   - **具体收获**：在多人共用同一应用与测试库的真实环境中，掌握了**“工号归属预检 + 独立槽位号段隔离 + 发布前实时回读幂等合并 + 测试数据留痕还原”**协作铁律；掌握将外部网关密钥下沉至平台托管数据源（业务代码零明文凭据）的安全集成方式，并学会将底层 JSON 配置前置转化为业务方易读的《业务规则与验收对账单》，显著降低跨部门对齐返工。
5. **技术迁移与反哺：将企业级工程标准迁移至个人 AI 知识工作台与科研系统研发**
   - **具体收获**：将实习锤炼的“确定性校验门禁、TDD 最小复现排障、跨层契约扫描”反哺至个人桌面端 AI 科研与知识库项目，独立落地 **BM25 + 增量向量混合检索（RRF）**、**引用“标号-定位-语义”三轴防幻觉审计**、双栏学术 PDF 字体乱码检测自愈、基于 **MCP** 的多组件插件架构，以及构建产物与本地安装副本 SHA-256 + 冷启动握手一致性校验。

## Research & Projects / 科研与项目

### 🛰️ Multi-Source Fusion Positioning for Challenging GNSS Environments

面向城市峡谷、室内外过渡等弱 GNSS 场景，研究高可靠连续定位方法。

- 构建 GNSS/IMU/PDR 多源融合算法框架，完成惯导误差建模与 EKF 状态更新
- 设计 **Rule-guided GRU-Rscale** 观测可信度模块
- 引入 CAD 地图可通行区域不等式约束
- 在弱信号遮挡与异常观测测试中，实现高可靠连续定位，P95 定位精度提升 **78%**
- 以第一作者身份撰写 EI 期刊论文（在投）

[View BeiDou-related code →](https://github.com/Femad-6/BeiDou-Code)

### 🦾 ESP32 Multi-Sensor Wearable Robotic Arm Control

基于 ESP32-S3、IMU 与柔性传感器构建穿戴式体感控制系统，解决手部动作与机械臂自由度匹配问题。

- 完成多通道传感器数据实时采集与动作映射
- 使用 EMA 滤波与零偏标定，将数据标准差降低 **60%**
- 实现端到端延迟 **< 150 ms** 的低延迟稳定控制
- 构建低成本、可复现的嵌入式控制系统

[View project →](https://github.com/Femad-6/Robot-arm-esp32)

### 🚚 Intelligent Logistics Route Optimization

围绕 VRP、EVRP 与 VRP-UAV 等复杂配送场景开展算法设计与 Web 应用开发。

- 研究并改进遗传算法，设计自适应适应度函数、启发式基因修补策略与多层级复合编码
- 综合考虑载重、电量、时间窗、充电行为及配送成本等约束
- 使用 Flask、Socket.IO、NumPy 与 Matplotlib 实现实时求解和结果可视化
- 已获得 **3 项软件著作权**

[EV Route Optimizer](https://github.com/Femad-6/ChargePath-Optimizer) · [UAV-Vehicle Delivery Optimization](https://github.com/Femad-6/UAV-Vehicle-Delivery-Optimization-System)

## Selected Achievements / 代表奖项

| Competition / 竞赛 | Award / 奖项 | Date |
|---|---|---:|
| 全国大学生数学建模大赛 | 省级一等奖 | 2025.11 |
| 全国大学生物联网设计竞赛 | 西北赛区一等奖 | 2026.08 |
| 第十九届中国大学生计算机设计大赛 | 省级一等奖 | 2026.05 |
| 第十七届蓝桥杯全国软件和信息技术竞赛 Python A 组 | 省级二等奖 | 2026.05 |
| 第十六届蓝桥杯全国软件和信息技术竞赛 C/C++ A 组 | 省级二等奖 | 2025.05 |
| 第十六届全国大学生数学竞赛（非数学 A 类） | 省级二等奖 | 2024.12 |

## Tech Stack / 技术栈

**Programming & Web**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript%20%2F%20Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue%203-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![C++](https://img.shields.io/badge/C%2FC%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-EF6C00?style=flat-square)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat-square&logo=latex&logoColor=white)

**AI Agent & Software Engineering**

`Agent Harness` · `MCP` · `Progressive Skills` · `Hybrid RAG` · `Evidence-to-IR Compiler` · `DDD Modeling` · `Deterministic E2E Gates` · `SQLite / MySQL`

**Embedded & IoT**

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=flat-square&logo=arduino&logoColor=white)
![IoT](https://img.shields.io/badge/IoT-Multi--Sensor%20Systems-4C8BF5?style=flat-square)

**Algorithms & Applications**

`Multi-Sensor Fusion` · `EKF` · `GNSS/IMU/PDR` · `GRU` · `TCN` · `Genetic Algorithms` · `VRP/EVRP` · `Flask` · `HTML/CSS` · `WeChat Mini Program`

## GitHub Statistics

<div align="center">

![Li Shiqi's GitHub stats](https://github-readme-stats.vercel.app/api?username=Femad-6&show_icons=true&hide_border=true&theme=transparent)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Femad-6&layout=compact&hide_border=true&theme=transparent)

</div>

## Contact / 联系我

- GitHub: [@Femad-6](https://github.com/Femad-6)
- Email: [lsqfemad@gmail.com](mailto:lsqfemad@gmail.com)

欢迎围绕 AI Agent 工程化、智能物联网、融合定位、嵌入式系统及智能优化算法进行交流与合作。

> Feel free to reach out for discussions and collaboration on AI agent engineering, intelligent IoT, positioning, embedded systems, and optimization algorithms.

