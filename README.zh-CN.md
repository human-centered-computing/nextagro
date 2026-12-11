[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextAgro

**状态：仅处于规划及仓库搭建阶段。并不表示已实施、部署、获得研究结果或完成采购。拟由哈兰大学开展首个试点，须获得机构和伦理批准；先使用合成数据，之后邀请农户自愿参加。**

## 目标
以人为本的高校—农户平台，利用学术知识和获授权的田间证据支持生产和可衡量的收益。拟由哈兰大学承担首个试点，须获得机构授权，农户是后续外部用户。

## 子模块与范围
高校工作台（试验场地、复核过的咨询、有同意的数据集、试验及结果复核）；农户工作台（农场、土壤、水、气候、视觉、能源、顾问、支持、市场和表现）；学术研究，以及可访问的多语言移动及离线体验。

## 讨论与研究问题
- 与现有做法相比，经大学审核且可解释的建议能否提高产量、减少可避免的水、能源及投入品消耗？
- 有无传感器的农户如何平等获得支持，包括文字和语音、弱网与转交人工？
- 如何追溯建议、补助资格的官方来源与结果，同时不剥夺农户对数据的控制，也不夸大因果证据？

## 边界与职责
负责农事语境（农场和地块、作物和季节、任务、建议、支持案例与结果），复用 NextIoT、NextEnergy、NextVision、NextGeo 和 NextWater API。NextAI 只作辅助；实验室确证的土壤分析不同于传感器估计。禁止自动投放农药或肥料、保证补贴资格、代为提交申请或未经授权共享。高校和农户的租户记录相互隔离；研究须使用明确获准的数据，支持撤回且仅披露必要内容。

## 拟定的首个里程碑
以合成哈兰校园温室和农户案例开展试点，面板按获授权角色配置；展示土壤、水、能源、视觉观测及来源；经 NextVoice 提咨询，专家复核后提供农户能读懂的建议，跟踪后由 NextResult 评估；支持门户链接注明来源日期并经人工复核。无真实设备和农户数据，不提交补助申请。

## 拟定的评估与验收
防止农户和高校角色读取对方受限数据；模拟咨询从请求到独立复核结案；各建议关联证据和置信度，各补助关联注明日期的官方来源。对照预设基准比较获得有效答复的时间、kg/m²、用水 m³/kg、能耗 kWh/kg 和净投入成本并给出不确定性；监测可访问性、误报、结果不均和负担。

## 设计依赖（并非运行时集成）
[NextIoT](https://github.com/human-centered-computing/nextiot) · [NextEnergy](https://github.com/human-centered-computing/nextenergy) · [NextVision](https://github.com/human-centered-computing/nextvision) · [NextGeo](https://github.com/human-centered-computing/nextgeo) · [NextWater](https://github.com/human-centered-computing/nextwater) · [NextAI](https://github.com/human-centered-computing/nextai) · [NextData](https://github.com/human-centered-computing/nextdata) · [NextID](https://github.com/human-centered-computing/nextid) · [NextRole](https://github.com/human-centered-computing/nextrole) · [NextOrg](https://github.com/human-centered-computing/nextorg) · [NextVoice](https://github.com/human-centered-computing/nextvoice) · [NextApproval](https://github.com/human-centered-computing/nextapproval) · [NextNotify](https://github.com/human-centered-computing/nextnotify) · [NextReport](https://github.com/human-centered-computing/nextreport) · [NextResult](https://github.com/human-centered-computing/nextresult) · [NextArticle](https://github.com/human-centered-computing/nextarticle) · [NextEthics](https://github.com/human-centered-computing/nextethics)

## 相关工作与参考资料
- 独立产品仓库: [NextAgro](https://github.com/human-centered-computing/nextagro)
- 规范分析: [NAGRO-A01](https://github.com/human-centered-computing/nextroadmap/blob/main/NextAgro/ANALYSIS.md)
- 研究讨论: [NextAgora / NextAgro](https://github.com/human-centered-computing/nextagora/tree/main/discussions/next-agro)
- 框架规范: [NextAgro](https://github.com/human-centered-computing/nextlife-framework/tree/main/NextAgro)

协同提交的文档拉取请求通过审核并合并后，主分支上的规范链接方可使用。

**参考资料（2026-12-06 核查；候选资料，并非获批版本）:**
- [FAO WaPOR agricultural productivity](https://www.fao.org/land-water/resources/tools/databases/wapor/en)
- [FAO Crop Water Requirements](https://www.fao.org/land-water/land/land-governance-and-planning/land-resources-planning-toolbox/detail/crop-water-and-irrigation-requirements-program-of-fao-%28cropwat%29/en)
- [Türkiye Ministry of Agriculture rural development portal](https://kirsalkalkinma.tarimorman.gov.tr/)

实施前须登记负责维护人员和独立审查人员。文档由 AI 协助编写；研究问题与验收目标属于提案，不是研究结论。

HCC 的默认软件许可证为 AGPL-3.0。模型、数据集及导入资源可能适用其他许可证和权限。未复制第三方代码或数据。
