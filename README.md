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

围绕企业级存量业务流程向新一代低代码平台智能化迁移、复杂研发管理域（IPD/PPM）领域建模验收及 AI Agent 工程化工具链开展实践。

- **跨平台业务流智能化迁移流水线**：设计“源端只读取证 → 结构化中间表示（`Flow IR`）编译 → 原生组件三波次并发部署”标准链路，独立完成 **28 条**跨部门业务审批流及配套数据台账（涵盖最长 43 节点链路、跨区域条件网关、分批循环回路及 1:N 主子表节点级动态权限矩阵）的端到端还原与统一门户治理；基于零硬编码托管数据源打通企业 API 网关（组织人事、ERP 物料/采购订单与实时待办同步），封装跨用户隔离复用 AI 迁移工具包，将单流构建周期由人工数天缩短至**分钟至数十分钟级**，并保持 **100% 可视化设计器原生兼容**
- **三层确定性质量门禁与独立红队验收体系**：构建“开发态生命周期 Hook 硬拦截 + 32 项线上配置实时回读静态门禁 + 空白上下文独立红队代理（QA Verifier）”审生分离防线，实现名下在用 **112 张页面、28 条工作流与 122 个自定义函数**线上实时回读审计 **`0 Error / 0 Warning`**；通过事件日志耗时剖析、模型推理档位解耦、源码物理禁读与声明式批量探针 CLI，将单轮运行态全链路红队验收（含逆向零脏写阻断、驳回重审与终态写锁对账）耗时从 **50+ 分钟压缩至 5 分钟以内**（增量复测 `<= 90 s`）
- **研发项目管理域（IPD/PPM）DDD 建模与全模块验收**：运用 **DDD（领域驱动设计）** 方法与八类业务对象五层递进建模梳理存量系统 **39 张业务表与 77 条逻辑关联**，完成集成项目管理域 **47 个业务实体、315 项属性与 52 条关联关系**收敛评审（实现 **110/110 条业务需求 100% 双向追溯**）；设计并执行新一代项目管理平台全 **8 大模块 177 条独立原子测试用例**运行态实测，精准定位建档 **39 项功能与权限边界缺陷**，并完成《AI 增强软件开发》交互式技术分享课件交付

**Key Learnings & Engineering Takeaways / 实习收获与技术沉淀**

- **Agent Harness 与多角色协同编排**：掌握渐进式四层 Skill 模块化治理（顶层 `AGENTS.md` 常驻上下文精简 **77%**）、`Builder + 只读 Reviewer / 独立红队` 审生分离、生命周期脏状态拦截钩子，以及 DAG 多智能体最小权限交集与预算熔断控制
- **Evidence-to-IR 编译与确定性验真**：践行“AI 语义解析提议 + 确定性编译器与消费端实时回读校验兜底（AI Proposes, Verifier Certifies）”工程范式，消除复杂系统配置生成中的隐性契约漂移与静默故障
- **可信 RAG、长文档解析自愈与桌面插件工程**：深入实践 BM25 + 内容寻址增量向量混合检索（RRF）、版本化引用清单“标号-定位-语义”三轴防幻觉审计、学术双栏 PDF/LaTeX 边界感知清洗与字体 CMap 错乱检测自愈、多态 Agent Memory 控制面，以及基于 MCP（Model Context Protocol）与原生桌面宿主的多组件插件化开发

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

