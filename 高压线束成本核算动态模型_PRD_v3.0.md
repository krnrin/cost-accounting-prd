# 高压线束成本核算动态模型 - 完整PRD

> **版本**: v3.0
> **日期**: 2026-04-24
> **状态**: 活跃开发中

---

## 修订历史

| 版本 | 日期 | 变更内容 |
|------|------|---------|
| v1.0 | 2026-04-03 | 初版 PRD：离线单机 + 飞书协作双模方案 |
| v1.3 | 2026-04-06 | Banknote UI 方向、异常熔断、Logic Drill-down |
| v2.0 | 2026-04-07 | 全面重构：定位从"报价工具"转为"实绩成本管理平台" |
| **v3.0** | **2026-04-24** | **成本因素版本化**：三态生命周期、影响关系DAG、存档触发通知、场景组合推演 |

---

## 目录

1. [产品定位与核心目标](#1-产品定位与核心目标)
2. [行业背景与问题定义](#2-行业背景与问题定义)
3. [用户角色与职责矩阵](#3-用户角色与职责矩阵)
4. [成本因素体系](#4-成本因素体系)
5. [核心功能模块](#5-核心功能模块)
6. [计算引擎规格](#6-计算引擎规格)
7. [数据模型](#7-数据模型)
8. [技术架构](#8-技术架构)
9. [UI/UX 设计方案](#9-uiux-设计方案)
10. [实施路径与里程碑](#10-实施路径与里程碑)
11. [附录](#11-附录)

---

## 1. 产品定位与核心目标

### 1.1 产品定位

**一句话定位**：面向汽车高压线束 Tier1 供应商的「工厂实绩成本内部管理 + 客户报价决策」双引擎平台。

### 1.2 核心目标

1. **实绩穿透**：基于财务发布的"运营工时费报价基准"（7工厂 × 6维制造费），穿透工厂 0.1% 级损耗偏差
2. **精确分摊**：一次性费用（工装/试验/研发）按线束号独立、按根分摊，与客户确认版完全一致
3. **回收跟踪**：跟踪每条线束的分摊回收进度（基于装车比 × 累计产量），分摊完毕自动提醒销售调价
4. **双线核算**：同一条线束同时展示内部实绩成本和客户报价，一眼看到利润空间
5. **离线优先**：PWA 架构，IndexedDB 本地存储，无网络环境完整可用
6. **因素版本化**：成本因素三态管理（草稿→存档→发布），存档触发影响评估通知

### 1.3 与行业工具的差异

| 维度 | Excel 手工 | ERP 成本模块 | 本产品 |
|:---|:---|:---|:---|
| 核算颗粒度 | 单线束号（手工维护） | 通常到总成级 | 单线束号（自动化） |
| 分摊方式 | 按套笼统（财务习惯） | 不支持或需定制 | **按根/线束号独立分摊** |
| 分摊跟踪 | 无 | 无 | ✅ 累计产量 → 调价提醒 |
| 内部/客户双视角 | 两张表手工对比 | 通常只有一套 | 同屏双线对比 |
| 因素版本管理 | 无 | 无 | ✅ 三态生命周期 |
| 变更响应 | 半天~1天 | 跨模块操作 | 实时联动 |
| 离线能力 | ✅ (Excel) | ❌ | ✅ (PWA) |

---

## 2. 行业背景与问题定义

### 2.1 高压线束成本核算特点

| 特征 | 对核算工具的要求 |
|:---|:---|
| **铜/铝用量大** — 单根高压线缆截面积可达 70mm²，铜重占材料成本 40-60% | 金属价格联动，铜价每波动 1000 元/吨，单车成本变化 2-5 元 |
| **连接器价值高** — 高压连接器单价 30-200 元/个，占材料成本 20-35% | 必须逐件核算，不能用系数近似 |
| **BOM 层级深** — 一条线束 10-50 种散件 | BOM 逐行解析，支持导线/连接器/端子/辅料分类 |
| **装车比差异大** — 同一总成族 3-5 个衍生型号，装车比 3%~60% | 加权汇总 + 分摊回收进度差异 |
| **一次性费用分摊复杂** — 工装/试验/研发各有不同分摊基数和参与范围 | 按线束号独立分摊，不能笼统打包 |
| **客户模板各异** — 吉利/比亚迪/蔚来各有不同的成本分解格式 | 报价输出适配多客户模板 |
| **设变频繁** — 6年生命周期，20-50次设变 | 变更报价引擎是核心功能 |

### 2.2 当前痛点

1. **分摊算法不一致**：财务核算表按"套"笼统分摊 ¥8.36/套，客户确认的吉利模板按"根"独立分摊（¥0~¥6.46/件不等）
2. **无法跟踪分摊回收**：装车比 0.525 的线束不到1年分摊完5万根，但装车比 0.03 的线束需16.7年
3. **内部/客户两套表**：内部实绩成本和客户报价分散在不同 Excel，无法同屏对比
4. **费率调整无法溯源**：销售调整中间费率后，无法追踪变更历史
5. **金属价格联动全手工**：铜铝价格硬编码在 BOM 公式中，价格变动需逐个修改
6. **因素变更无通知**：某部门修改数据后，其他依赖部门不知情，导致成本计算结果不一致

---

## 3. 用户角色与职责矩阵

### 3.1 角色定义

| 角色 | 代表人物 | 核心职责 |
|:---|:---|:---|
| **助理/协调** | 刘婧 | 需求对齐、进度跟踪、逻辑纠偏 |
| **产品经理** | 钱佳玲 | PRD 管理、需求优先级、路线图 |
| **财务专家** | 王强 | 费率基准发布、成本利润模型、审核 |
| **客户经理/销售** | 翁骏 | 客户报价编制、价格谈判、模板填写 |
| **工艺专家** | 张滔滔 | 工时数据、审批流程、合规审计 |
| **开发** | 肖锐娟 | 算法实现、UI/UX、测试 |

### 3.2 跨部门协作矩阵

| 流程环节 | 线束开发 | 采购 | 工艺/IE | 财务 | 销售 | 包装物流 | 管理层 |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| BOM 录入/维护 | ●主责 | | | | | | |
| 材料询价/协议价 | | ●主责 | | | | | |
| 工时测算/填写 | | | ●主责 | ○ | | | |
| 制造费率核定 | | | ○ | ●主责 | | | |
| 包装方案 | | | ●主责 | | | ○ | |
| 包装物流费用 | | | | | | ●主责 | |
| 成本核算/审核 | ○ | | | ●主责 | | | |
| 一次性费用填写 | | | | | ●主责 | | |
| 客户报价编制 | | | | ○ | ●主责 | | |
| 价格审批 | | | | ○ | ○ | | ●主责 |
| 分摊回收跟踪 | | | | ●主责 | ○ | | |

---

## 4. 成本因素体系

### 4.1 核心概念

- **场景 = 各成本因素某版本的集合**（非快照，而是引用绑定）
- **三态模型**：草稿(draft) → 存档(archived) → 发布(published)
- **存档的意义**：敏捷推动各部门并行工作，不等审批完成即可流转
- **存档后触发**：关联工程师收到变更影响评估通知，需确认"无影响"或"有影响需更新"
- **项目经理**：可将存档版本因素组合推演成本变化

### 4.2 成本因素清单与责任矩阵

| # | 成本因素 | 责任部门 | 录入人 | 当前页面 | 数据存储 |
|---|---------|---------|-------|---------|---------|
| F01 | 生命周期 | 销售 | 销售工程师 | ProjectWizard | project.volumes |
| F02 | 车型量纲 | 销售 | 销售工程师 | ConfigMatrixPage | scenario.vehicleConfigs |
| F03 | 年降 | 销售 | 销售工程师 | (待开发) | - |
| F04 | 配置清单 | 开发 | 开发工程师 | ConfigMatrixPage | scenario.vehicleConfigs |
| F05 | BOM | 开发 | 开发工程师 | BomWorkbookPage | db.harnesses |
| F06 | 资源投入 | 工艺 | 工艺工程师 | HarnessEditPage | harness.input |
| F07 | 包装方案 | 工艺 | 工艺工程师 | PackagingSchemePage | db.packagingSchemes |
| F08 | 包装物流费用 | 包装物流 | 物流工程师 | PackagingLogisticsPage | db.packagingLogistics |
| F09 | 连接器协议价 | 销售 | 销售工程师 | ConnectorPricingPage | server: ConnectorPricing |
| F10 | 导线价格组成 | 采购 | 采购工程师 | WirePricingPage | server: WirePricing |
| F11 | 铜铝基价 | 财务 | 财务工程师 | (待开发) | - |
| F12 | 开发件定价 | 采购 | 采购工程师 | DevPartPricingPage | server: DevPartPricing |
| F13 | 辅材定价 | 采购 | 采购工程师 | (待开发) | server: AuxiliaryPricing |
| F14 | 一次性费用 | 财务 | 财务工程师 | AllocManagerPage | db.onetimeCosts |
| F15 | 费率参数 | 财务 | 财务工程师 | ProjectConfig | project.costRates |

### 4.3 影响关系图（DAG）

```
F01 生命周期 ──────────────────────────────────────────┐
    │ (年产量影响分摊、年降)                              │
    ▼                                                    │
F02 车型量纲 ──────────────────────────────────────────┤
    │ (装车比影响加权)                                    │
    ▼                                                    │
F03 年降 ─────────────────────────────────────────────┤
    │ (年降率影响逐年成本)                                │
    ▼                                                    │
F04 配置清单 ─────────────────────────────────────────┤
    │ (配置→线束映射)                                    │
    ▼                                                    │
F05 BOM ──────────────────────────────────────────────┤
    │ (物料清单→材料成本)                                │
    │ (连接器清单→F09需求)                               │
    │ (导线清单→F10需求)                                 │
    │ (开发件清单→F12需求)                               │
    ├──────────────┬──────────────┐                     │
    ▼              ▼              ▼                     │
F09 连接器协议价  F10 导线价格  F12 开发件定价          │
    │              │              │                     │
    │              ▼              │                     │
    │         F11 铜铝基价        │                     │
    │              │              │                     │
    ▼              ▼              ▼                     │
    └──────────────┴──────────────┘                     │
                   │                                    │
                   ▼                                    │
              材料成本计算                               │
                   │                                    │
F06 资源投入 ─────┤ (工时→人工+制造费)                   │
F07 包装方案 ─────┤ (方案→包装费)                        │
F08 包装物流费用──┤ (物流→运输费)                        │
F13 辅材定价 ─────┤ (辅材→材料成本补充)                  │
F14 一次性费用 ───┤ (分摊→单车成本)                      │
F15 费率参数 ─────┤ (费率→各项加成)                      │
                   │                                    │
                   ▼                                    │
              成本计算引擎                               │
                   │                                    │
                   ▼                                    │
              客户报价 / 内部实绩 ◄───────────────────────┘
```

### 4.4 存档触发的影响通知链

当某因素存档时，需通知下游因素的责任人评估影响：

| 存档因素 | 触发通知 → 受影响因素 | 受影响部门 | 评估内容 |
|---------|---------------------|-----------|---------|
| **F01 生命周期** | F03年降, F14一次性费用 | 销售, 财务 | 年产量变化影响年降基数和分摊回收 |
| **F02 车型量纲** | F05 BOM, F14一次性费用 | 开发, 财务 | 装车比变化影响加权成本和分摊 |
| **F04 配置清单** | F05 BOM | 开发 | 配置变化可能增减线束 |
| **F05 BOM** | F09连接器协议价, F10导线价格, F12开发件定价, F13辅材定价 | 销售, 采购 | BOM变更可能引入新物料或改变用量 |
| **F07 包装方案** | F08包装物流费用 | 包装物流 | 包装规格变化影响物流费用 |
| **F11 铜铝基价** | F10导线价格组成 | 采购 | 基价变化需采购重算导线价格 |

### 4.5 先后/并行逻辑

#### 阶段1：项目基础（串行）
```
F01 生命周期 → F02 车型量纲 → F04 配置清单
```

#### 阶段2：BOM与定价（并行+串行混合）
```
F04 配置清单 ──→ F05 BOM ──┬──→ F09 连接器协议价  (并行)
                            ├──→ F10 导线价格组成 ←── F11 铜铝基价 (串行子链)
                            ├──→ F12 开发件定价    (并行)
                            └──→ F13 辅材定价      (并行)
```

#### 阶段3：工艺与物流（并行）
```
F05 BOM ──→ F06 资源投入  (并行)
         ──→ F07 包装方案 ──→ F08 包装物流费用  (串行)
```

#### 阶段4：财务参数（并行）
```
F14 一次性费用  (并行)
F15 费率参数    (并行)
F03 年降        (并行)
```

#### 阶段5：计算与输出
```
所有因素就绪 → 成本计算引擎 → 客户报价 / 内部实绩
```

---

## 5. 核心功能模块

### 5.1 模块总览

```
┌─────────────────────────────────────────────────────────────────┐
│                     高压线束精算与决策引擎                         │
│                                                                 │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │ M1       │  │ M2       │  │ M3       │  │ M4       │       │
│  │ 项目管理  │  │ BOM核算  │  │ 报价引擎  │  │ 分摊管理  │       │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │ M5       │  │ M6       │  │ M7       │  │ M8       │       │
│  │ 决策舱   │  │ 内部实绩  │  │ 变更引擎  │  │ 导出适配  │       │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘       │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                     │
│  │ M9       │  │ M10      │  │ M11      │                     │
│  │ 预警系统  │  │ 跟踪系统  │  │ 因素版本  │                     │
│  └──────────┘  └──────────┘  └──────────┘                     │
└─────────────────────────────────────────────────────────────────┘
```

### 5.2 M1: 项目管理

- 项目创建向导（项目名称、客户、工厂、生命周期产量、年产能）
- 多项目切换（IndexedDB 持久化）
- 项目元数据（OEM、车型、SOP日期、金属基价）
- 费率配置入口（链接到财务基准管理）

### 5.3 M2: BOM 核算工作台

**输入**：
- Excel 上传（SheetJS 解析 .xlsx/.xls）
- Univer 表格手工编辑
- 支持两套价格体系：报价版 + 定点版

**核算逻辑**：
```
每行材料成本:
  if 非导线物料:
    lineCost = unitPrice × quantity
  if 导线物料:
    metalCost = Al(g)/1000 × alPrice + Cu(g)/1000 × cuPrice
    nonMetalCost = unitPrice - metalCost
    lineCost = unitPrice × quantity

线束总材料成本 = Σ(BOM行 lineCost)
```

**关键规则**：
- **unitPrice 优先**：当 `unitPrice > 0` 时，以 `unitPrice × qty` 作为权威 `lineCost`
- BOM 分 11 条线束，每条 10-50 行散件
- 支持分类统计（导线/连接器/端子/辅料/其他）

### 5.4 M3: 报价引擎（客户报价逻辑）

**客户报价公式链**：

```
wasteCost     = materialCost × wasteRate        // 默认 1%
directLabor   = processHours × laborRate        // 默认 35 元/H
manufacturing = processHours × mfgRate          // 默认 46.69 元/H
mgmtFee       = (materialCost + directLabor + manufacturing) × mgmtRate  // 默认 6%
profit        = (materialCost + wasteCost + directLabor + manufacturing + mgmtFee) × profitRate
exFactoryPrice = materialCost + wasteCost + directLabor + manufacturing + mgmtFee + profit
deliveredPrice = exFactoryPrice + packSubtotal + freightSubtotal
vehicleCost    = Σ(deliveredPrice × vehicleRatio)
```

### 5.5 M4: 一次性费用分摊管理

#### 5.5.1 核心业务规则

**规则1：按线束号独立分摊**
- 一次性费用必须按线束号独立分摊，不能回退为按项目整体或按套笼统平均分摊
- 同一项目下不同线束号的分摊不应互相平均覆盖
- 例：工装费 ¥88,000 分摊到线束A，不与线束B平均分摊

**规则2：按根分摊**
- 分摊口径以线束号产出单位为基础，按根分摊
- `unitAlloc = totalAmount / allocBase`
- 分摊基数（allocBase）由费用类型决定：
  - 工装费：按参与线束的生命周期总产量
  - 试验费：按参与线束的生命周期总产量
  - 研发费：按项目所有线束的生命周期总产量

**规则3：回收进度 = 装车比 × 累计产量**
```typescript
// 回收进度计算
cumRecovery = cumProduced × vehicleRatio × unitAlloc
remaining = totalAmount - cumRecovery
recoveryProgress = cumRecovery / totalAmount

// 回收完成判断
isCompleted = remaining <= 0
```

**规则4：分摊与回收是两层概念**
- **分摊**：回答"这笔一次性费用应该如何进入成本口径"
- **回收**：回答"这笔一次性费用在执行过程中已经收回多少"
- 二者必须分层实现，不能混成一个字段

**规则5：回收完成后触发调价提醒**
- 当某笔一次性费用回收完成时，系统自动触发提醒
- 提醒对象：销售工程师、财务工程师
- 提醒内容：线束号、费用类型、回收完成时间、建议调价金额

**规则6：不同场景下的分摊状态允许独立**
- 不同场景下，同一线束号或同一费用项允许存在不同的分摊与回收判断结果
- 场景切换时，分摊状态不得丢失

#### 5.5.2 分摊计算公式

```typescript
// 每条线束独立计算
toolingPerUnit = toolingTotal / allocBase    // 例：88,000 / 50,000 = 1.76
testingPerUnit = testingTotal / allocBase    // 例：222,000 / 50,000 = 4.44
rdPerUnit      = rdTotal / allocBase         // 通常 = 0
totalAllocPerUnit = toolingPerUnit + testingPerUnit + rdPerUnit

// 含分摊的到厂价
deliveredPriceWithAlloc = deliveredPrice + totalAllocPerUnit
```

#### 5.5.3 分摊回收跟踪

| 线束ID | 装车比 | 年产量(根) | 分摊回收年数 | 状态 |
|--------|-------|----------|------------|------|
| 6608442962 | 0.525 | 52,500 | 0.95 | ✅ 1年内 |
| 6608442963 | 0.525 | 52,500 | 0.95 | ✅ 1年内 |
| 6608544875 | 0.07 | 7,000 | 7.14 | ❌ 超出周期 |

**回收年数计算**：
```typescript
// 年回收量 = 年产量 × 装车比
annualRecovery = annualVolume × vehicleRatio

// 回收年数 = 总金额 / (年回收量 × 单根分摊)
recoveryYears = totalAmount / (annualRecovery × unitAlloc)
```

#### 5.5.4 分摊项状态

| 状态 | 含义 | 触发条件 |
|------|------|---------|
| 待分摊 | 费用已录入，未分配到线束 | 创建时 |
| 已分摊待回收 | 已分配到线束，回收未开始 | 分摊计算完成 |
| 回收中 | 累计产量 > 0，回收进度 < 100% | cumProduced > 0 |
| 已回收完成 | 回收进度 ≥ 100% | remaining ≤ 0 |
| 已关闭 | 业务终止或费用核销 | 人工操作 |

#### 5.5.5 回收异常状态（预留）

| 状态 | 含义 | 触发条件 |
|------|------|---------|
| 回收滞后 | 实际回收 < 计划回收 | cumRecovery < plannedRecovery |
| 数据异常 | 产量/装车比数据缺失 | 数据校验失败 |
| 已超额回收 | 回收金额 > 总金额 | cumRecovery > totalAmount |
| 待复核 | 需人工确认 | 异常标记 |

### 5.6 M5: 决策舱（Dashboard）

**KPI 卡片**：
- 单车成本（含分摊 / 不含分摊）
- 客户目标价 vs 我方报价差距
- 内部实绩毛利率
- 分摊回收完成度

**图表**：
- 成本桥（单线束成本瀑布图）
- 11条线束利润对比（柱状图）
- 分摊回收进度（甘特图/进度条）
- 金属价格敏感度（曲线图）

### 5.7 M6: 内部实绩核算

**与客户报价的区别**：

| 维度 | 客户报价（M3） | 内部实绩（M6） |
|------|--------------|--------------|
| 人工费率 | 35 元/H（对外报价） | 29.19 元/H（实际） |
| 制造费率 | 46.69 元/H（对外） | 19.74 元/H（6维实际） |
| 材料损耗 | 1%（客户模板要求） | 0.5%（内部基线） |
| 管理费 | 6%（含利润） | 按实际管理费率 |
| 利润 | 5.6627% | 不含（内部成本视角） |

### 5.8 M7: 变更报价引擎

- 设变影响评估（BOM 行级 diff）
- 金属联动计算（铜/铝价格变动 → 自动重算）
- 年降管理
- 变更前后对比（快照 diff）

### 5.9 M8: 报价导出与客户模板适配

- 吉利模板（A1/A2/B1/B2/C/D/E/F/G 结构）
- 比亚迪模板（待定）
- 蔚来模板（待定）
- SheetJS 生成 .xlsx 文件

### 5.10 M9: 预警系统

**预警类型**：
- cost_overrun: 成本超支
- price_discrepancy: 价格差异
- recovery_delay: 回收延迟
- metal_spike: 金属价格飙升
- budget_exceeded: 预算超限

### 5.11 M10: 跟踪系统

**跟踪状态流转**：
```
pending → in_progress → to_confirm → completed → closed
```

### 5.12 M11: 因素版本管理（新增）

**功能**：
- 成本因素三态管理（草稿→存档→发布）
- 存档触发影响评估通知
- 场景因素版本绑定
- 成本推演沙盘（组合不同版本因素）

---

## 6. 计算引擎规格

### 6.1 引擎架构

```
┌──────────────────────────────────────────────────────────┐
│                    计算引擎 (Engine.ts)                    │
│                                                          │
│  输入层                                                   │
│  ├─ HarnessInput (BOM + 工时 + 包装)                      │
│  ├─ RateConfig (费率参数)                                  │
│  ├─ MetalPrices (铜/铝实时价格)                            │
│  └─ OnetimeCostInput (一次性费用)                          │
│                                                          │
│  计算层                                                   │
│  ├─ computeBomLineCost()     — BOM 行级材料成本             │
│  ├─ computeHarnessCost()     — 单线束客户报价               │
│  ├─ computeInternalCost()    — 单线束内部实绩               │
│  ├─ computeOnetimeAlloc()    — 一次性费用分摊               │
│  └─ computeProjectSummary()  — 项目级汇总                  │
│                                                          │
│  输出层                                                   │
│  ├─ HarnessResult (单线束完整成本明细)                      │
│  ├─ InternalHarnessResult (内部实绩)                       │
│  ├─ AllocResult (分摊明细)                                 │
│  └─ ProjectResult (项目汇总 + 单车成本)                    │
└──────────────────────────────────────────────────────────┘
```

### 6.2 函数签名

```typescript
// BOM 行级
computeBomLineCost(line: BomLine, metalPrices: MetalPrices): BomLineCost

// 客户报价 — 单线束
computeHarnessCost(input: HarnessInput, rates: RateConfig, metalPrices: MetalPrices): HarnessResult

// 内部实绩 — 单线束
computeInternalHarnessCost(input: HarnessInput, internalRates: InternalRateConfig, metalPrices: MetalPrices): InternalHarnessResult

// 一次性费用分摊 — 单线束
computeOnetimeAlloc(input: OnetimeCostInput): AllocResult

// 项目级汇总
computeProjectFromHarnesses(results: HarnessResult[]): ProjectResult
computeInternalProjectFromHarnesses(results: InternalHarnessResult[]): InternalProjectResult
```

### 6.3 精度要求

- 金额精度：小数点后 2 位（四舍五入）
- 费率精度：小数点后 4 位
- 工时精度：小数点后 15 位（工艺部门原始精度）
- 装车比精度：小数点后 3 位
- 验证基准：客户报价单车成本 = ¥526.63（E281 参考数据），偏差 < 0.01%

---

## 7. 数据模型

### 7.1 实体关系概览

```
Project 1──N Scenario 1──N Harness 1──N BomRow
                 │
                 ├── 1──N QuoteSnapshot
                 ├── 1──N AllocationItem 1──N RecoveryRecord
                 ├── 1──N ChangeEvent
                 ├── 1──N SimulationTask
                 ├── 1──N TrackingItem
                 └── 1──N FactorBinding
```

### 7.2 核心 TypeScript 接口

```typescript
// 项目
interface Project {
  id: string;
  meta: ProjectMeta;
  config: ProjectConfig;
}

interface ProjectMeta {
  projectName: string;
  customer: string;      // 吉利/比亚迪/蔚来...
  factory: string;       // 昆山/宁波/保定...
  sopDate: string;
  lifecycleYears: number;
  annualCapacity: number; // 年产能（台）
}

// 线束
interface Harness {
  id: string;            // 零件号
  projectId: string;
  name: string;
  vehicleRatio: number;  // 装车比
  bomItems: BomItem[];
  processHours: number;
  packaging: PackagingCost;
  onetimeCost: OnetimeCostAllocation;
}

// 费率
interface RateConfig {
  laborRate: number;      // 客户报价人工费率 (35)
  mfgRate: number;        // 客户报价制造费率 (46.69)
  wasteRate: number;      // 废品率 (0.01)
  mgmtRate: number;       // 管理费率 (0.06)
  profitRate: number;     // 利润率 (0.056627)
}

// 因素版本（新增）
interface FactorVersion {
  id: string;
  factorType: CostFactorType;
  version: number;
  lifecycle: 'draft' | 'archived' | 'published';
  data: Json;
  createdBy: string;
  createdAt: string;
  archivedAt?: string;
  publishedAt?: string;
}

// 影响通知（新增）
interface ImpactNotification {
  id: string;
  projectId: string;
  sourceFactorType: CostFactorType;
  sourceVersionId: string;
  targetFactorType: CostFactorType;
  targetUserId: string;
  status: 'pending' | 'no_impact' | 'has_impact';
  createdAt: string;
  evaluatedAt?: string;
}
```

### 7.3 存储策略

| 存储方式 | 用途 | 技术 |
|:---|:---|:---|
| **IndexedDB** | 主存储（离线优先） | Dexie.js |
| **SQLite** | 服务端存储 | Prisma ORM |
| **JSON 文件** | 费率基准导入/导出 | 文件系统 |

---

## 8. 技术架构

### 8.1 技术栈

| 层级 | 技术 | 说明 |
|:---|:---|:---|
| **框架** | React 18 + TypeScript | 组件化 UI |
| **构建** | Vite | 快速 HMR |
| **UI 库** | Semi Design | 企业级组件 |
| **表格引擎** | Univer | 类 Excel 交互 |
| **图表** | ECharts 5.0 | 决策舱可视化 |
| **状态管理** | Zustand | 轻量级状态 |
| **本地存储** | Dexie.js (IndexedDB) | 离线优先 |
| **服务端** | Express + Prisma | REST API |
| **数据库** | SQLite (开发) / PostgreSQL (生产) | 关系型数据库 |
| **PWA** | Workbox | 离线缓存 |
| **Excel I/O** | SheetJS | .xlsx 解析和导出 |

### 8.2 架构原则

1. **No Hardcoding（严格）**：所有费率必须从财务发布的基准动态加载
2. **Finance-Driven**：计算引擎是费率基准的纯执行器
3. **Offline-First**：所有核心功能离线完整可用
4. **DAG 增量计算**：参数变更时只重算受影响的下游节点

### 8.3 项目结构

```
app/
├── src/
│   ├── engine/               # 计算引擎（纯函数）
│   │   ├── harness_costing.ts
│   │   ├── internal_costing.ts
│   │   ├── onetime_alloc.ts
│   │   └── metal_linkage.ts
│   ├── store/                # Zustand 状态管理
│   │   ├── projectStore.ts
│   │   ├── harnessStore.ts
│   │   ├── allocStore.ts
│   │   └── factorVersionStore.ts
│   ├── db/                   # Dexie IndexedDB
│   ├── pages/                # 页面组件
│   ├── components/           # 共享组件
│   └── types/                # TypeScript 类型定义
server/
├── src/routes/               # API 路由
├── src/services/             # 业务服务层
└── prisma/                   # 数据库 Schema
```

---

## 9. UI/UX 设计方案

### 9.1 设计方向：Clean White Factory + 彩色图表 + 玻璃面板

| 属性 | 规格 |
|:---|:---|
| **背景图** | 白色工业工厂，opacity: 0.6 |
| **布局** | 浮动胶囊岛，border-radius: 28px |
| **玻璃卡片** | rgba(255,255,255,0.78)，backdrop-filter: blur(40px) |
| **主色** | 蓝色 #2563eb |
| **文字** | 纯黑 #000，数字用 JetBrains Mono |
| **按钮** | 蓝色渐变，border-radius: 12px |
| **图表** | 彩色（ECharts 默认主题） |
| **主题** | 强制亮色模式 |

### 9.2 页面结构

```
┌─────────────────────────────────────────────────────────────────┐
│ ┌─ 侧边胶囊栏 ─┐  ┌─ 主内容区 ──────────────────────────────┐ │
│ │ [项目列表]   │  │  ┌─ 48px 顶栏 ──────────────────────┐  │ │
│ │ [决策舱]     │  │  │ [项目名] [客户] [工厂] [同步状态] │  │ │
│ │ [BOM核算]    │  │  └──────────────────────────────────┘  │ │
│ │ [报价引擎]   │  │                                        │ │
│ │ [分摊管理]   │  │  ┌─ 95% 内容区 ─────────────────────┐  │ │
│ │ [内部实绩]   │  │  │                                   │  │ │
│ │ [变更引擎]   │  │  │  (各页面内容：看板/表格/图表)       │  │ │
│ │ [预警]       │  │  │                                   │  │ │
│ │ [跟踪]       │  │  └───────────────────────────────────┘  │ │
│ │ [设置]       │  └──────────────────────────────────────────┘ │
│ └──────────────┘                                              │
└─────────────────────────────────────────────────────────────────┘
```

---

## 10. 实施路径与里程碑

### 10.1 阶段规划

```
Phase 0: 脚手架 (1周) — ✅ 已完成
Phase 1: 核心引擎 + BOM核算 (3周) — ✅ 已完成
Phase 2: 分摊 + 报价 + 决策舱 (4周) — ✅ 已完成
Phase 3: 变更引擎 + 高级功能 (3周) — 🔄 进行中
Phase 4: 因素版本化基础设施 (2周) — 📋 待开始
Phase 5: 现有页面因素版本化改造 (4周) — 📋 待开始
Phase 6: 影响通知与场景组合推演 (2周) — 📋 待开始
Phase 7: 审批流与发布管理 (2周) — 📋 待开始
```

### 10.2 因素版本化开发计划

#### Sprint 1：因素版本化基础设施
- 类型系统重构（costFactor.ts）
- Prisma Schema 更新
- 因素版本服务端路由
- 影响通知服务端路由
- factorVersionStore

#### Sprint 2：现有页面因素版本化改造
- FactorStatusBar 组件
- 15个页面逐一改造

#### Sprint 3：影响通知与场景组合推演
- 影响通知中心页面
- 场景因素绑定
- 成本推演沙盘

#### Sprint 4：计算引擎因素版本集成
- 因素版本数据解析器
- 计算引擎改造
- 因素变更级联计算

#### Sprint 5：审批流与发布管理
- 审批流引擎
- 审批页面
- 发布管理

### 10.3 发布节点

```
发布节点 1: 离线单机版 (Phase 0-2, ~8周) — ✅ 已发布
发布节点 2: 变更引擎版 (Phase 3, ~3周) — 🔄 进行中
发布节点 3: 因素版本化版 (Phase 4-7, ~10周) — 📋 待开始
```

---

## 11. 附录

### 附录 A：E281 参考数据验证结果

- 11条线束 × 17个字段 = 187个数据点
- 种子数据 vs Excel 定点核算：**100% 精确匹配，0处差异**
- 客户报价单车成本 = **¥526.63**（偏差 < 0.01%）
- 内部实绩单车成本 = **¥425.78**

### 附录 B：运营工时费报价基准（7工厂）

| 工厂 | 人工费率 | 6维制造费合计 | 材料损耗 |
|:---|:---|:---|:---|
| K1K2（昆山） | 29.19 | 19.74 | 0.5% |
| K3 | (待填) | (待填) | 0.5% |
| 宁波 | (待填) | (待填) | 0.5% |
| 保定 | (待填) | (待填) | 0.5% |
| 重庆(低压) | (待填) | (待填) | 0.5% |
| 重庆(高压) | (待填) | (待填) | 0.5% |
| 天津 | (待填) | (待填) | 0.5% |

### 附录 C：影响关系配置表（程序可读）

```typescript
export const FACTOR_IMPACT_MAP: Record<CostFactorType, CostFactorType[]> = {
  lifecycle: ['annual_drop', 'onetime_cost'],
  vehicle_dimension: ['bom', 'onetime_cost'],
  annual_drop: [],
  config_list: ['bom'],
  bom: ['connector_pricing', 'wire_pricing', 'dev_part_pricing', 'auxiliary_pricing'],
  resource_input: [],
  packaging_scheme: ['packaging_logistics'],
  packaging_logistics: [],
  connector_pricing: [],
  wire_pricing: [],
  metal_base_price: ['wire_pricing'],
  dev_part_pricing: [],
  auxiliary_pricing: [],
  onetime_cost: [],
  cost_rates: [],
};
```

### 附录 D：相关文件索引

| 文件 | 路径 | 用途 |
|:---|:---|:---|
| 核算逻辑说明书 | `核算表数据结构与计算逻辑说明书.md` | Excel 公式链完整分析 |
| 成本因素影响关系 | `成本因素影响关系与开发计划.md` | 影响关系DAG与开发计划 |
| E281 种子数据 | `_e281_harness_seed_data.json` | 11条线束完整数据 |
| 财务基准 | `release/Internal_Actual_Rate_Master.json` | 7工厂内部费率 |

---

> **下一步**：实施 Phase 4 因素版本化基础设施，优先实现 `costFactor.ts` 类型系统和 `factorVersionStore.ts` 状态管理。
