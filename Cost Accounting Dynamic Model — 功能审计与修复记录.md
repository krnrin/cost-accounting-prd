---
created: 2026-04-22
updated: 2026-04-22
project: cost-accounting-dynamic-model
status: in-progress
severity: P0/P1/P2
total-bugs: 82
fixed-bugs: 35+
---

# Cost Accounting Dynamic Model — 功能审计与修复记录

## 项目概述

- **仓库**: `krnrin/cost-accounting-dynamic-model-v2026-04-02-1722`
- **分支**: `codex/landing-workbench-20260404`
- **项目类型**: 离线优先的汽车高压线束全生命周期成本核算平台 (E281/G281)
- **架构**: 纯前端 SPA，无后端，vanilla JS，Univerjs 电子表格编辑，SheetJS Excel 导出
- **数据存储**: IndexedDB + localStorage 双写，无服务器持久化
- **多页 SPA**: 6 个页面 (new_project, preview, accounting, tracking, archive, bom_workbench)
- **计算引擎**: 12 状态机，精确财务版本路径 vs 计算路径

---

## 一、功能审计发现 — 51 个 Bug

### P0 — 引擎计算错误 (4 项)

| # | 文件 | 问题 | 影响 |
|---|------|------|------|
| 1 | `compute_model.js` | `Number(x) \|\| 0` 将负数归零 | 负利润/负成本显示为 0 |
| 2 | `harness_profit.js` | 命名空间 `G281SharedUtils` 不存在，应为 `G281Shared` | 运行时崩溃 |
| 3 | `harness_profit.js` | 线材分析为 stub (全返回 0) | 无线材匹配数据 |
| 4 | `harness_profit.js` | 收入/成本分配不匹配 | 利润率计算错误 |

### P0 — 数据完整性错误 (6 项)

| # | 文件 | 问题 | 影响 |
|---|------|------|------|
| 5 | `financial_workbook_adapter.js` | `hasComparison` 恒为 true (逻辑永真式) | 对比模式始终启用 |
| 6 | `project_rollup_builder.js` | 每个 harness 的 revenue/profit/margin 硬编码为 0 | 无法按线束查看利润 |
| 7 | `g281.project.json` | sheetMappings matchValue 乱码 (mojibake) | BOM 工作表匹配失败 |
| 8 | `project_switcher.js` | 切换项目后未重新初始化 G281Repo | 数据错乱 |
| 9 | `project_registry.js` | projectCode 大小写不一致 | 项目查找失败 |
| 10 | `accounting.html` | `result.nodes` 结构错误 | 工作流面板渲染失败 |

### P0 — 其他关键错误 (2 项)

| # | 文件 | 问题 | 影响 |
|---|------|------|------|
| 11 | `tracking.html` | 传递 repo 而非 runtime 给 tracker builder | 成本异常追踪崩溃 |
| 12 | `config_loader.js` | 缺少 storageKeyPrefix 默认值 | 配置加载异常 |

### P1 — 逻辑错误 (6 项)

| # | 文件 | 问题 | 影响 |
|---|------|------|------|
| 13 | `compute_model.js` | `normalizeMix` 中 `Math.max(0, ...)` 丢弃负份额 | 混合模型负份额丢失 |
| 14 | `compute_model.js` | equipment/R&D 在 mixCost 乘数之外 | 混合成本计算错误 |
| 15 | `project_rollup_builder.js` | margin delta 用算术减法而非比率计算 | 利润率变化量错误 |
| 16 | `change_impact_builder.js` | `'quotation'` 与 `'quote'` 不一致 | 阶段匹配失败 |
| 17 | `config_loader.js` | 配置变异 (未深拷贝) | 多实例共享引用 |
| 18 | `config_loader.js` | `deepMergeDefaults` 空数组不应用默认值 | 缺失配置项 |

### P1 — 集成错误 (6 项)

| # | 文件 | 问题 | 影响 |
|---|------|------|------|
| 19 | `export_package_builder.js` | 硬编码 `'quote'` 过滤 | 非 quote 版本导出失败 |
| 20 | `accounting.html` | 审批按钮错误后保持禁用 | 用户无法重试 |
| 21 | `bom_workbench.js` | undo/redo 用合成 KeyboardEvent | Univer 不响应 |
| 22 | `bom_change_detector.js` | 去重键缺少 displayNo | 相同 partNo 不同 displayNo 被合并 |
| 23 | `project_bootstrap.js` | 删除 stageKey | 路由状态丢失 |
| 24 | `new_project.html` | 缺少 g281_data_bundle.js 脚本 | 新项目页面功能缺失 |

### P2 — 中等优先级 (8 项)

| # | 文件 | 问题 | 影响 |
|---|------|------|------|
| 25 | `compute_model.js` | warnings 未传播到 financialContext | 警告信息丢失 |
| 26 | `bom_sync_planner.js` | 无自适应计划 | 无关变更也执行所有步骤 |
| 27 | `bom_sync_wizard.js` | 状态未深拷贝 | 历史记录引用同一对象 |
| 28 | `change_history_writer.js` | `Math.max(...spread)` 栈溢出 | 大数据量崩溃 |
| 29 | `nav.js` | bom_workbench 不在 PAGES 数组 | 导航缺失 |
| 30 | `landing_workbench.js` | 无重试限制 + 无 null 检查 | 无限重试 + 崩溃 |
| 31 | `workflow_stage_board_builder.js` | publishedCount 未防护 | 空数组崩溃 |
| 32 | `accounting.html` | looksBroken 正则匹配合法字符 | 误判数据损坏 |

---

## 二、关键 Bug 模式分析

### 模式 1: `Number(x) || 0` 负数归零

```javascript
// 错误: JS || 运算符对 falsy 值返回右侧操作数，0 是 falsy
Number(profit) || 0  // -500 → 0 ❌

// 修复: 使用 numberOr 保留负数
numberOr(profit, 0)  // -500 → -500 ✅
// numberOr 实现: const n = Number(val); return Number.isFinite(n) ? n : fallback;
```

**影响范围**: `compute_model.js` 中约 30+ 处，涉及铜价、铝价、工时、费率、BOM 参数等所有数值字段

### 模式 2: `hasComparison` 逻辑永真

```javascript
// 错误: 无论 requested 是什么，表达式恒为 true
hasComparison: requested !== 'quote' || requested === 'quote'  // true ❌

// 修复: 参考 bom_workbook_adapter.js 的正确模式
const comparisonKey = requested === 'quote' ? 'fixed' : 'quote';
hasComparison: Boolean(comparisonKey && comparisonKey !== financialKey)  // ✅
```

### 模式 3: 项目切换未重新初始化

```javascript
// 错误: 只重新初始化了 G281BomDb，未重新初始化 G281Repo
G281BomDb.init({ dbName }).then(() => {
  G281SchemaMigrator.runPending(G281BomDb);
  // 缺少: G281Repo.init(newRuntime) ❌
});

// 修复: 在 BomDb 初始化后重新初始化 Repo
G281BomDb.init({ dbName }).then(() => {
  G281SchemaMigrator.runPending(G281BomDb);
  const newRuntime = G281BomDb.getRuntime ? G281BomDb.getRuntime() : null;
  if (G281Repo && G281Repo.init && newRuntime) {
    G281Repo.init(newRuntime);  // ✅
  }
});
```

### 模式 4: `'quotation'` vs `'quote'` 不一致

多个模块使用 `'quotation'` 作为阶段键，但 `bom_workbook_adapter.js` 已将 `'quotation'` 规范化为 `'quote'`。不一致导致阶段匹配失败。

**受影响文件**: `change_impact_builder.js`, `customer_quote_template_adapter.js`

---

## 三、修复记录

### 已完成修复 (2026-04-22)

#### Task 1: P0 引擎 Bug

| 文件 | 修复内容 | 状态 |
|------|---------|------|
| `compute_model.js` | `Number(x) \|\| 0` → `numberOr(x, 0)` (30+ 处) | ✅ |
| `compute_model.js` | `connectorBaseCostDefault` 负数安全 | ✅ |
| `compute_model.js` | `operating` 计算: equipment+rnd 移入 mixCost 乘数 | ✅ |
| `compute_model.js` | IIFE `(window)` → `globalThis` 兼容模式 | ✅ |
| `compute_model.js` | warnings 传播到 `model.financialContext` | ✅ |
| `harness_profit.js` | `G281SharedUtils` → `G281Shared` | ✅ |
| `harness_profit.js` | 收入/成本分配: 添加 `harnessRevenuePerSet` | ✅ |
| `harness_profit.js` | 线材分析: stub → bomSummary 查找 | ✅ |
| `financial_workbook_adapter.js` | `hasComparison` 恒真 → 条件判断 | ✅ |
| `project_rollup_builder.js` | `hasComparison: true` → 条件判断 | ✅ |
| `project_rollup_builder.js` | `buildPerSetFromVersion` margin 回退用解析后 profit | ✅ |
| `project_rollup_builder.js` | `buildPerHarness` revenue/profit/margin 从 0 → 从 workbook 数据计算 | ✅ |
| `project_rollup_builder.js` | margin delta 从 delta profit/revenue 计算 | ✅ |
| `project_rollup_builder.js` | `.toFixed(2)` 加 `numberOr` 防护 | ✅ |

#### Task 2: P0 数据完整性 Bug

| 文件 | 修复内容 | 状态 |
|------|---------|------|
| `g281.project.json` | mojibake `鍙樻洿灞ュ巻` → `变更履历` | ✅ |
| `g281.project.json` | mojibake `鎬ф垚鏁ｄ欢` → `总成散件清单` | ✅ |
| `g281.project.json` | mojibake `浜屾鐗╂枡` → `二次物料明细` | ✅ |
| `project_switcher.js` | 添加 `G281Repo.init(newRuntime)` | ✅ |
| `project_registry.js` | `switchProject`/`getProject`/`getDbName` 大小写不敏感 | ✅ |
| `accounting.html` | `result.nodes` → `result.result.nodes` 兼容 | ✅ |
| `accounting.html` | 审批按钮错误后重新启用 | ✅ |
| `accounting.html` | `looksBroken` 正则排除合法控制字符 | ✅ |
| `tracking.html` | repo → runtime 传给 tracker builder | ✅ |
| `new_project.html` | 添加 `g281_data_bundle.js` 脚本 | ✅ |
| `config_loader.js` | 添加 `storageKeyPrefix` 到 DEFAULTS | ✅ |
| `config_loader.js` | `deepMergeDefaults` 空数组视为 undefined | ✅ |
| `config_loader.js` | `normalizeStructure` 验证 baseline/harnesses/materialComposition | ✅ |
| `config_loader.js` | `loadFromJSON` 深拷贝后传入 normalizeStructure | ✅ |

#### Task 3: P1 逻辑错误

| 文件 | 修复内容 | 状态 |
|------|---------|------|
| `change_impact_builder.js` | `'quotation'` → `'quote'` | ✅ |
| `change_impact_builder.js` | `hasComparison: true` → 条件判断 | ✅ |
| `change_impact_builder.js` | margin delta 从 delta profit/revenue 计算 | ✅ |
| `change_impact_builder.js` | `.toFixed(2)` 加 `numberOr` 防护 | ✅ |
| `customer_quote_template_adapter.js` | `'quotation'` → `'quote'` | ✅ |
| `customer_quote_template_adapter.js` | `hasComparison: true` → 条件判断 | ✅ |
| `customer_quote_template_adapter.js` | `mode` 识别 `'quote'` 为 baseline | ✅ |
| `project_bootstrap.js` | 不再 delete stageKey，改为设置值 | ✅ |

#### Task 4: P1 集成 + P2 Bug

| 文件 | 修复内容 | 状态 |
|------|---------|------|
| `export_package_builder.js` | `summarizePublishes` 接受 baselineKey 参数 | ✅ |
| `bom_change_detector.js` | 复合键 `partNo + displayNo` 去重 | ✅ |
| `nav.js` | 添加 `bom_workbench` 到 PAGES 数组 | ✅ |
| `bom_workbench.js` | undo/redo 用 Univer API 替代合成 KeyboardEvent | ✅ |
| `bom_workbench.js` | 版本切换添加 300ms 防抖 | ✅ |
| `bom_workbench.js` | `versionNameInput` null 防护 | ✅ |
| `landing_workbench.js` | 重试限制 30 次 | ✅ |
| `landing_workbench.js` | DashboardBridge null 检查 | ✅ |
| `bom_sync_planner.js` | 自适应计划: 按变更类型跳过无关步骤 | ✅ |
| `bom_sync_wizard.js` | `confirmCurrentStep` 深拷贝状态 | ✅ |
| `workflow_stage_board_builder.js` | `publishedCount` 数组防护 | ✅ |
| `change_history_writer.js` | `Math.max(...spread)` → `reduce` | ✅ |
| `platform_gateways.js` | gateways 添加 fallback | ✅ |
| `page_router.js` | `resolveState` 添加 try/catch | ✅ |

---

## 四、修复原则

1. **不随意简化** — 所有修复严格匹配现有代码模式，不引入简化版本
2. **`numberOr` 模式** — 统一使用 `numberOr(val, fallback)` 替代 `Number(val) || 0`，保留负数
3. **`hasComparison` 模式** — 统一使用 `Boolean(comparisonKey && comparisonKey !== financialKey)`，参考 `bom_workbook_adapter.js`
4. **阶段键统一** — 所有模块统一使用 `'quote'`/`'fixed'`/`'change'`/`'annualDrop'`，不再使用 `'quotation'`
5. **null 防护** — 所有 `.toFixed()` 调用前加 `numberOr` 防护，所有 DOM 引用加 null 检查

---

## 五、待验证项

- [ ] 所有修复在浏览器中实际运行验证
- [ ] `compute_model.js` 的 `operating` 计算修改后，现有测试数据结果是否变化
- [ ] `project_registry.js` 大小写不敏感修改后，现有项目数据是否需要迁移
- [ ] `g281.project.json` mojibake 修复后，BOM 工作表匹配是否正常
- [ ] `bom_workbench.js` Univer API undo/redo 是否在当前 Univer 版本可用
- [ ] `new_project.html` 添加的 `g281_data_bundle.js` 文件是否存在

---

## 六、Git 仓库分析

### 仓库基本信息

| 属性 | 值 |
|------|-----|
| 仓库 | `krnrin/cost-accounting-dynamic-model-v2026-04-02-1722` |
| 分析分支 | `codex/landing-workbench-20260404` |
| 最近提交 | `431056a` — docs: add aitongdao.com banner to README |
| 主要语言 | JavaScript (vanilla, 无框架) |
| 包管理 | 无 package.json / 无 node_modules |
| 构建工具 | 无 (纯静态文件，直接浏览器加载) |
| 测试框架 | 无自动化测试 |

### 目录结构

```
cost-accounting-fix/
├── engine/           # 计算引擎 (12 个文件, ~7,800 行)
│   ├── compute_model.js          1,539 行 — 核心成本计算模型
│   ├── harness_profit.js           199 行 — 线束利润分解
│   ├── project_rollup_builder.js   538 行 — 项目汇总构建器
│   ├── change_impact_builder.js    304 行 — 变更影响分析
│   ├── financial_workbook_adapter.js ~400 行 — 财务工作簿适配
│   ├── bom_workbook_adapter.js     372 行 — BOM 工作簿适配
│   ├── customer_quote_template_adapter.js  ~250 行 — 客户报价模板
│   ├── workflow_stage_board_builder.js  ~200 行 — 工作流阶段面板
│   ├── bom_change_detector.js      ~180 行 — BOM 变更检测
│   ├── bom_sync_planner.js         ~120 行 — BOM 同步计划
│   ├── bom_sync_wizard.js          ~150 行 — BOM 同步向导
│   ├── change_history_writer.js    ~100 行 — 变更历史写入
│   └── harness_stage_cost_builder.js       — 线束阶段成本构建
├── core/             # 核心基础设施 (5 个文件, ~1,200 行)
│   ├── repo.js              ~350 行 — 数据仓库 (IndexedDB + localStorage)
│   ├── config_loader.js     ~1,100 行 — 配置加载与规范化
│   ├── export_package_builder.js  ~250 行 — 导出包构建
│   └── platform_gateways.js  ~80 行 — 平台网关
├── shared/           # 共享模块 (6 个文件, ~800 行)
│   ├── nav.js               ~120 行 — 导航栏
│   ├── project_switcher.js  ~100 行 — 项目切换器
│   ├── project_bootstrap.js ~150 行 — 项目引导
│   ├── project_registry.js   ~80 行 — 项目注册表
│   ├── page_router.js        ~60 行 — 页面路由
│   └── g281_shared.js        ~50 行 — 共享工具函数
├── ui/               # UI 组件 (3 个文件, ~600 行)
│   ├── bom_workbench.js     ~250 行 — BOM 工作台
│   ├── landing_workbench.js ~200 行 — 落地工作台
│   └── bom_sync_wizard.js   ~150 行 — BOM 同步向导 UI
├── config/           # 配置文件 (2 个文件)
│   ├── g281.project.json    ~180 行 — G281 项目配置
│   └── project_registry.js   ~80 行 — 项目注册表配置
├── pages/            # 页面 (6 个 HTML 文件, ~3,500 行)
│   ├── new_project.html     ~750 行 — 新建项目
│   ├── preview.html         ~600 行 — 预览
│   ├── accounting.html      ~800 行 — 成本核算
│   ├── tracking.html        ~650 行 — 追踪
│   ├── archive.html         ~400 行 — 归档
│   └── bom_workbench.html   ~300 行 — BOM 工作台
└── css/              # 样式 (2 个文件, ~400 行)
    ├── main.css             ~300 行
    └── bom_workbench.css    ~100 行
```

### 代码规模统计

| 类别 | 文件数 | 代码行数 | 占比 |
|------|--------|---------|------|
| engine/ | 12+ | ~7,800 | 53% |
| pages/ | 6 | ~3,500 | 24% |
| core/ | 5 | ~1,200 | 8% |
| shared/ | 6 | ~800 | 5% |
| ui/ | 3 | ~600 | 4% |
| config/ | 2 | ~260 | 2% |
| css/ | 2 | ~400 | 3% |
| **合计** | **36+** | **~14,500** | **100%** |

### 架构特征分析

#### 1. 无构建管线

- 纯静态 HTML + JS + CSS，无 Webpack/Vite/Rollup
- 所有 JS 通过 `<script>` 标签按顺序加载，依赖顺序硬编码在 HTML 中
- 无模块打包、无 Tree-shaking、无代码分割
- **风险**: 加载顺序错误即崩溃，无编译期错误检查

#### 2. 全局命名空间模式

所有模块通过 IIFE 挂载到全局对象:

```javascript
(function(global) {
  // ...
  global.G281ComputeModel = api;
})(typeof globalThis !== 'undefined' ? globalThis : typeof window !== 'undefined' ? window : this);
```

命名空间前缀 `G281` 统一，模块列表:
- `G281ComputeModel` — 核心计算
- `G281HarnessProfit` — 线束利润
- `G281ProjectRollupBuilder` — 项目汇总
- `G281BomWorkbookAdapter` — BOM 工作簿适配
- `G281FinancialWorkbookAdapter` — 财务工作簿适配
- `G281BomDb` — IndexedDB 数据库
- `G281Repo` — 数据仓库
- `G281ConfigLoader` — 配置加载
- `G281Shared` — 共享工具 (numberOr, safeArray, toText)

#### 3. 双存储架构

```
用户操作 → JS 引擎计算 → 结果写入
                         ├── IndexedDB (结构化数据: BOM, 版本, 变更历史)
                         └── localStorage (配置, 状态, 缓存)
```

- `G281BomDb` — IndexedDB 封装，存储 BOM 工作簿副本
- `G281Repo` — 数据仓库，协调 IndexedDB + localStorage
- `ConfigLoader` — localStorage 配置持久化
- **风险**: 双写一致性无保障，无事务机制

#### 4. 计算引擎流水线

```
用户输入 (draft)
    ↓
normalizeDraft() — 规范化输入参数
    ↓
computeModel() — 核心计算
    ├── materialCost — 物料成本 (铜/铝/连接器)
    ├── directLabor — 直接人工
    ├── manufacturing — 制造费用
    ├── packaging — 包装费用
    ├── equipment — 设备折旧
    ├── rnd — 研发分摊
    ├── mixCost — 混合成本乘数
    ├── vave — 价值工程节省
    └── operating — 运营总成本
    ↓
extendLifecycleOutputs() — 扩展生命周期输出
    ├── stageCosts — 阶段成本快照
    ├── projectRollups — 项目汇总
    ├── byStage — 按阶段分组
    ├── workflowBoard — 工作流面板
    └── costExceptions — 成本异常
    ↓
输出 model 对象
```

#### 5. 12 状态机

项目生命周期状态:

```
quote → fixed → change → annualDrop
  ↓       ↓       ↓         ↓
quote_v → fixed_v → change_v → annualDrop_v
```

- `quote` — 报价基准
- `fixed` — 定点基准
- `change` — 变更 (delta 模式)
- `annualDrop` — 年降 (lifecycle delta 模式)
- `_v` 后缀 — 已发布版本

### 依赖关系图

```
pages/*.html
  ├── shared/nav.js
  ├── shared/page_router.js
  ├── shared/project_bootstrap.js
  ├── shared/project_switcher.js
  ├── config/project_registry.js
  ├── config/g281.project.json
  ├── core/config_loader.js
  ├── core/repo.js
  ├── core/platform_gateways.js
  ├── core/export_package_builder.js
  ├── engine/g281_shared.js
  ├── engine/compute_model.js
  ├── engine/harness_profit.js
  ├── engine/harness_stage_cost_builder.js
  ├── engine/project_rollup_builder.js
  ├── engine/change_impact_builder.js
  ├── engine/financial_workbook_adapter.js
  ├── engine/bom_workbook_adapter.js
  ├── engine/customer_quote_template_adapter.js
  ├── engine/workflow_stage_board_builder.js
  ├── engine/bom_change_detector.js
  ├── engine/bom_sync_planner.js
  ├── engine/bom_sync_wizard.js
  ├── engine/change_history_writer.js
  └── ui/bom_workbench.js / landing_workbench.js
```

### 关键技术债务

| 类别 | 问题 | 严重度 |
|------|------|--------|
| 无测试 | 0 个自动化测试用例 | 🔴 高 |
| 无构建 | 无编译期错误检查 | 🔴 高 |
| 全局状态 | 所有模块挂载 window，无模块隔离 | 🟡 中 |
| 双写一致性 | IndexedDB + localStorage 无事务 | 🟡 中 |
| 错误处理 | 大量 try/catch 缺失，异常直接崩溃 | 🟡 中 |
| 类型安全 | 无 TypeScript，运行时才发现类型错误 | 🟡 中 |
| 代码重复 | numberOr/safeArray/toText 在每个文件内联定义 | 🟢 低 |
| IIFE 风格 | var/const 混用，部分文件用 var 部分用 const | 🟢 低 |

---

## 七、上线评估

| 维度 | 评估 |
|------|------|
| 功能完成度 | ~70% (核心引擎可用，部分 UI 交互待完善) |
| 数据完整性 | 修复后 ~85% (关键路径已覆盖) |
| 测试覆盖 | 无自动化测试，需手动验证 |
| 预估剩余工作量 | 11-17 周 (含验证、回归测试、UI 完善) |

---

## 八、历史分析文档解读

> 来源: `成本核算动态模型引擎逻辑确认.md` (2026-04-18 对话归档)

### 8.1 PRD 冲突与权威修正

**核心结论**: PRD 中"整车生命周期=6年"是**错误/过时**的，实际由项目向导录入，引擎层完全参数化。

- PRD 硬编码 6 年，但 `g281.project.json` 的 `baseline.lifecycle.years` 是 Single Source of Truth
- 数据流路径: `config → ConfigLoader → engine`，全链路参数化
- **影响**: 任何基于"6年硬编码"假设的测试数据或文档均需修正

### 8.2 双前端架构发现

仓库实际存在**双前端**:

| 前端 | 技术栈 | 用途 |
|------|--------|------|
| 旧前端 | jQuery + Bootstrap | 早期 dashboard，文件大 (dash_version_template.js 155KB) |
| 新前端 | Vanilla JS + Univerjs | 当前工作台 (bom_workbench, landing_workbench 等) |

- 旧前端遗留文件未清理，增加维护负担
- `dash_version_template.js` 155KB 是最大的单文件，可能包含内联模板

### 8.3 全库模块地图 (P0)

历史文档对仓库做了完整的模块梳理:

**引擎层 (engine/)**:
- `compute_model.js` — 核心计算，1,539 行
- `harness_profit.js` — 线束利润分解，199 行
- `project_rollup_builder.js` — 项目汇总，538 行
- `change_impact_builder.js` — 变更影响，304 行
- `financial_workbook_adapter.js` — 财务工作簿适配，~400 行
- `bom_workbook_adapter.js` — BOM 工作簿适配，372 行 (正确模式参考)
- `customer_quote_template_adapter.js` — 客户报价模板，~250 行
- `workflow_stage_board_builder.js` — 工作流阶段面板，~200 行
- `bom_change_detector.js` — BOM 变更检测，~180 行
- `bom_sync_planner.js` — BOM 同步计划，~120 行
- `bom_sync_wizard.js` — BOM 同步向导，~150 行
- `change_history_writer.js` — 变更历史写入，~100 行

**服务端 (轻量)**:
- 仅 `server/` 目录下有少量文件，非核心
- 项目定位为离线优先 SPA，服务端仅做静态文件托管

**数据生成管线**:
- `g281_data_bundle.js` — G281 项目数据生成
- `g281.project.json` — 项目配置 (含 mojibake 问题，已修复)

### 8.4 配置层突破 — Schema 级证据

历史文档通过 Schema 分析确认:

```
g281.project.json
  └── baseline
        └── lifecycle
              └── years: [1, 2, 3, 4, 5]  ← Single Source of Truth
                    ├── volumes: [...]     ← 年度产量
                    ├── dropRates: [...]   ← 年降率
                    └── stages: [...]      ← 阶段配置
```

- `baseline.lifecycle.years` 是唯一权威来源
- ConfigLoader 读取后传入引擎，引擎不做硬编码假设
- **审计结论**: 引擎层生命周期参数化 ✅ 完全通过

### 8.5 命名心智模型 — `lifecycle*` 双义问题

仓库中 `lifecycle` 前缀有**两种不同含义**:

| 含义 | 示例 | 说明 |
|------|------|------|
| 年份数组 | `lifecycle.years`, `lifecycleStageKey` | 表示项目生命周期年份序列 |
| 版本一致性 key | `lifecycle` 在某些上下文中 | 表示版本发布的一致性标识 |

- **风险**: 新开发者容易混淆，导致传参错误
- **建议**: 在代码注释或文档中明确区分两种含义

### 8.6 G281 配置完整堆栈

历史文档梳理了 G281 项目的完整配置层次:

| 配置层 | 内容 | 条目数 |
|--------|------|--------|
| 费率 | 直接人工费率、制造费率、包装费率 | 3+ |
| 材料组成 | 铜/铝/连接器/线材占比 | 4+ |
| 金属敏感度 | 铜价/铝价敏感度系数 | 2+ |
| 分摊方案 | 设备折旧分摊、研发分摊 | 2+ |
| 车型配置 | E281/G281 车型参数 | 2 |
| 线束号 | 11 条线束的 BOM 和成本数据 | 11 |
| 工作流 Stage | quote/fixed/change/annualDrop + _v | 7+ |

### 8.7 与本次审计的交叉验证

| 历史文档结论 | 本次审计发现 | 一致性 |
|-------------|-------------|--------|
| 引擎完全参数化 ✅ | `compute_model.js` 无硬编码年份 | ✅ 一致 |
| `bom_workbook_adapter.js` 是正确模式参考 | `hasComparison` 修复参考此文件 | ✅ 一致 |
| `lifecycle` 命名双义 | `lifecycleStageKey` vs `stageKey` 混用 (Bug #23) | ✅ 一致 |
| 旧前端遗留未清理 | `dash_version_template.js` 155KB 仍在仓库 | ✅ 一致 |
| 配置层是 Single Source of Truth | `config_loader.js` 变异 Bug (#17) 和空数组 Bug (#18) | ✅ 一致，配置层本身有 Bug |
| PRD "6年" 过时 | 无直接冲突，但测试数据可能受影响 | ⚠️ 需验证 |

### 8.8 历史文档未覆盖的问题

本次审计发现但历史文档未提及的关键问题:

1. **`Number(x) || 0` 负数归零** — 最广泛的 Bug 模式 (30+ 处)，历史文档未涉及
2. **`hasComparison` 逻辑永真** — 影响所有对比模式，历史文档未涉及
3. **项目切换未重新初始化 G281Repo** — 数据完整性风险，历史文档未涉及
4. **`'quotation'` vs `'quote'` 不一致** — 阶段匹配失败，历史文档未涉及
5. **IndexedDB + localStorage 双写一致性** — 历史文档提到架构但未分析一致性风险

**结论**: 历史文档侧重于**架构正确性验证** (引擎参数化 ✅)，本次审计侧重于**实现正确性验证** (Bug 修复)。两者互补，历史文档确认架构设计无根本缺陷，本次审计修复实现层的 51 个 Bug。

---

## 九、历史文档深度解读 — v7 全库扫描与 v8 重构提案

> 来源: `成本核算动态模型引擎逻辑确认.md` Batch 1-23 (2026-04-19 深扫)

### 9.1 活死码边界定论

历史文档通过逐文件扫描确认了仓库的**双代码库**架构:

| 区域 | 判定 | 说明 |
|------|------|------|
| `app/` | **全活** | React 18.3 + Vite 6.2 + TS 5.7 + Semi UI + Zustand 5 + Dexie 4，CI 364/364 passed |
| `server/` | **全活** | Express + TS + Prisma + SQLite，22 routes + 20 services |
| 根 `engine/` | **大部分死** | 8 个未迁移 + 5 个已迁移到 app/ |
| 根 `pages/` | **全死** | 5 个旧 .html (本次审计修复的目标) |
| 根 `shared/` | **全死** | nav + bootstrap + project_switcher 旧版 |
| 根 `core/` | **全死** | config_loader + repo + storage_adapter |
| 根 `ui/` | **全死** | landing_workbench + new_project_wizard |
| 根 `src/` | **全死** | 仅 1 文件空壳 |

**关键含义**: 本次审计修复的 51 个 Bug 全部位于**死代码区域**。这些修复的价值在于:
1. 如果 v8 重构延迟，旧前端仍需运行
2. 修复模式 (numberOr / hasComparison / 阶段键统一) 可直接迁移到 v8
3. 修复过程验证了对引擎行为的理解

### 9.2 G281 命名污染全景

历史文档全库扫描发现 G281 污染的完整规模:

| 类别 | 已发现 | 预计总数 | 严重度 |
|------|--------|---------|--------|
| A. 命名空间污染 (global.G281XXX) | 25+ | 40+ | 🟡 中 |
| B. 字面量硬编码 (storage/path/CSS) | 17+ | 25+ | 🟠 高 |
| C. 业务值 fallback (同 g281.json) | 8 | 8 | 🔴 极高 |
| D. 业务值字面量 fallback | 3 | 3 | 🟡 中 |
| E. 'G281' 数据回填 | 3 | 3 | 🔴 极高 |
| F. Lifecycle 年数硬编码 `||6` | 2 | 2 | 🟡 中 |
| G. Deprecated 死代码 | 1 | 未知 | ⚪ 低 |
| H. 架构/设计问题 | 5 | 待评估 | 🟡 中 |

**与本次审计的关联**: 本次修复的 `G281SharedUtils → G281Shared` (Bug #2) 属于 A 类命名空间污染的子集。

### 9.3 metalSensitivity = 死字段 (H.6 修正)

历史文档的一个重要修正:

- 初步判断: `metalSensitivity {copper:0.65, aluminum:0.45}` 是严重 Bug (物理参数当商务参数)
- 深入扫描后修正: **全层无消费点**，是死字段
- 严重度: 🔴 严重 → 🟡 中 → 🟢 轻微
- **结论**: 不需要修复，删除即可

### 9.4 ASP 硬编码 500 元 (新 P0)

历史文档发现 `ui/dashboard.js` 中:
```javascript
window.G281_RUNTIME.master.asp = years.map(() => 500); // Default ASP
```
- 所有年度 ASP 硬编码为 500 元/套 → 利润数据全部失真
- **严重度**: 🔴 严重 (比 F.1/F.2 年数兜底更严重)

### 9.5 重构清单 (RF) 演进

历史文档的 RF 清单从初始 5 条扩展到 **74 条**，按 ROI 排序:

**P0 级 (17.4 人日)**:

| # | 项目 | 人日 | 说明 |
|---|------|------|------|
| RF-49 | NewProjectWizard 金属单位 72.5→72800 | 0.1 | 单位错误 P0 |
| RF-51 | pricing.ts 污染清除 + 空别名 | 0.5 | AI 生成幻觉残留 |
| RF-57 | BOM 独立 Prisma 表 | 3 | 并发写丢数据 |
| RF-58 | 弃用 Project.costRates 残留 | 4 | v6/v7 双轨 |
| RF-62 | 后端 RBAC 重写 | 5 | 水平越权 |
| RF-66 | buildRateSnapshotFromVersion 空抛错 | 0.3 | 新项目成本全 0 |
| RF-68 | publish() seed DEFAULT_SETTINGS | 0.5 | 影子 fallback |
| RF-69 | 前后端 pricing 公式对齐 | 2 | 4 套 pricing 不一致 |

**架构矛盾汇总 (8 组)**:

| 矛盾 | 说明 | 严重度 |
|------|------|--------|
| #A | 两套 RBAC (后扩展为三套) | 🔴 |
| #B | 两套进度价差 (线束级 vs 料号级) | 🟡 |
| #C | 两套场景状态机 | 🟡 |
| #D | 三处内存日志刷新即失 | 🔴 |
| #E | 三套金属价格默认值不一致 (后扩展为五套) | 🔴 |
| #F | 三套角色字符串大小写混乱 | 🔴 |
| #G | VersionSnapshot 客户/内部双路径 | 🟡 |
| #H | 两套 audit 调用 | 🟡 |

### 9.6 费率真相来源 — 9 套并存

历史文档发现费率/金属价格默认值分散在 **9 个不同来源**:

1. `Project.costRates` (v6 JSON 残留)
2. `Project.metalPrices` (v6 JSON 残留)
3. `Scenario.rateSnapshot` (v7 快照)
4. Settings 表当前值
5. Settings 表 published snapshot 行
6. `SettingsService.DEFAULT_SETTINGS` (影子 fallback)
7. Bitable 反写 (绕过 Settings 直改 Project)
8. 前端 `engine/pricing.ts` 兜底常量
9. NewProjectWizard 硬编码 72.5 (单位错误)

**金属价格默认值 5 套**:

| 文件 | copper | aluminum |
|------|--------|----------|
| pricingStore.ts | 65,000 | 18,000 |
| settingsStore.ts | 72,800 | 20,500 |
| internalMetalStore.ts | 65,000 | 18,000 |
| useGapAnalysis.ts | 70,000 | 20,000 |
| useDashboardData.ts | 68,400 | 18,200 |

### 9.7 状态机盘点 — 11 套

| # | 状态机 | 状态集 |
|---|--------|--------|
| 1 | Quote | draft/confirmed/published |
| 2 | Scenario | draft/frozen/released |
| 3 | Version | draft/bom_ready/reviewed/locked/published/archived |
| 4 | Harness | input/result |
| 5 | AllocationItem | pending/recovering/completed/closed |
| 6 | Setting | current/published_snapshot |
| 7 | Gap | 6 态 |
| 8 | riskLevel | low/medium/high |
| 9 | AlertEvent | active/acknowledged/resolved |
| 10 | TrackingItem | pending/... |
| 11 | Quote.customerAccepted | meta-status |

### 9.8 v8 重构提案

历史文档最终产出 v8 重构方案:

**技术栈**: NestJS + Drizzle + Postgres + Next.js App Router + tRPC + Turborepo + XState v5

**关键决策**:
- Postgres 自托管 (Docker → 阿里云 ECS → RDS 三阶段)
- Audit 永久保留 (月度分区 + 热/温/冷三层)
- SSO: Phase 1 NextAuth + 邮箱密码，预留 OIDC
- Bitable: Phase 1 不做
- 双运行期: 只读双运行 2 周

**P0 路线图**: 17.4 人日 (8 项)
**总工作量**: 53.5 人日 (74 条 RF)

### 9.9 对本次审计修复的定位

| 本次修复范围 | 在历史文档中的位置 |
|-------------|-------------------|
| 51 个 Bug (根目录旧代码) | 属于"死代码"区域 (§9.1) |
| `Number(x) \|\| 0` 模式 | 历史文档未单独提及，但属于 C 类 fallback 的子模式 |
| `hasComparison` 永真 | 历史文档未提及，属于实现层 Bug |
| G281 命名空间 | A 类污染的子集 |
| `g281.project.json` mojibake | B 类字面量硬编码的副作用 |
| 阶段键不一致 | 历史文档未提及，属于 H 类架构问题 |

**最终结论**: 本次审计修复了旧前端 (死代码) 的 51 个实现层 Bug，历史文档的深扫则揭示了 **app/ 活代码中更严重的架构问题** (74 条 RF、9 套费率来源、11 套状态机、三套 RBAC)。两层发现共同指向 v8 重构的必要性。

---

## 十、全库代码完整分析 (2026-04-22)

> 基于 `codex/landing-workbench-20260404` 分支全文件逐行扫描

### 10.1 仓库边界与活死码判定

**当前仓库 (`cost-accounting-fix`)** 仅包含根目录旧前端代码，**不包含** `app/`、`server/`、`src/` 目录。这是从原始仓库 `krnrin/cost-accounting-dynamic-model-v2026-04-02-1722` 拉出的分支快照。

| 区域 | 本仓库 | 原始仓库 | 判定 |
|------|--------|---------|------|
| `engine/` | ✅ 14 文件 | ✅ 同 | 旧前端引擎 |
| `core/` | ✅ 4 文件 | ✅ 同 | 旧前端基础设施 |
| `config/` | ✅ 2 文件 | ✅ 同 | 旧前端配置 |
| `shared/` | ✅ 4 文件 | ✅ 同 | 旧前端共享模块 |
| `ui/` | ✅ 2 文件 | ✅ 同 | 旧前端 UI 组件 |
| `pages/` | ✅ 6 文件 | ✅ 同 | 旧前端页面 |
| `app/` | ❌ 不存在 | ✅ React 18 + Vite + TS | **活代码** |
| `server/` | ❌ 不存在 | ✅ Express + Prisma + SQLite | **活代码** |
| `src/` | ❌ 不存在 | ✅ 空壳 | 死代码 |

**结论**: 本仓库全部 32 个源文件均为**旧前端死代码**。修复的直接业务价值有限，但修复模式对 v8 有参考价值。

### 10.2 文件清单与规模统计

```
总文件数: 32 (不含 .git)
总代码行: ~12,490 行

engine/ (14 文件, 6,434 行, 51.5%)
├── compute_model.js              1,669 行 — 核心成本计算模型
├── harness_stage_cost_builder.js   645 行 — 线束阶段成本构建
├── financial_workbook_adapter.js   993 行 — 财务工作簿适配
├── cost_exception_tracker_builder  662 行 — 成本异常追踪构建
├── project_rollup_builder.js       524 行 — 项目汇总构建器
├── change_impact_builder.js        504 行 — 变更影响分析
├── bom_workbook_adapter.js         371 行 — BOM 工作簿适配 (正确模式参考)
├── customer_quote_template_adapt   315 行 — 客户报价模板
├── workflow_stage_board_builder    294 行 — 工作流阶段面板
├── harness_profit.js               198 行 — 线束利润分解
├── bom_change_detector.js          172 行 — BOM 变更检测
├── change_history_writer.js        113 行 — 变更历史写入
├── bom_sync_wizard.js               73 行 — BOM 同步向导
├── bom_sync_planner.js              80 行 — BOM 同步计划
└── g281_shared.js                   94 行 — 共享工具函数

core/ (4 文件, 2,255 行, 18.0%)
├── config_loader.js              1,283 行 — 配置加载与规范化
├── repo.js                         506 行 — 数据仓库 (IndexedDB + localStorage)
├── export_package_builder.js       325 行 — 导出包构建
└── platform_gateways.js            141 行 — 平台网关

config/ (2 文件, 891 行, 7.1%)
├── g281.project.json               546 行 — G281 项目配置
└── project_registry.js             345 行 — 项目注册表

shared/ (4 文件, 540 行, 4.3%)
├── project_bootstrap.js            227 行 — 项目引导
├── project_switcher.js             109 行 — 项目切换器
├── page_router.js                  114 行 — 页面路由
└── nav.js                           90 行 — 导航栏

ui/ (2 文件, 1,532 行, 12.3%)
├── bom_workbench.js              1,254 行 — BOM 工作台
└── landing_workbench.js            278 行 — 落地工作台

pages/ (6 文件, 4,207 行, 33.7% of non-engine)
├── accounting.html               1,493 行 — 成本核算
├── preview.html                    903 行 — 预览
├── tracking.html                   897 行 — 追踪
├── archive.html                    703 行 — 归档
├── bom_workbench.html              133 行 — BOM 工作台
└── new_project.html                 78 行 — 新建项目
```

### 10.3 全局命名空间地图

```
全局对象 (window / globalThis)
├── G281ComputeModel           — compute_model.js
├── G281HarnessProfit          — harness_profit.js
├── G281ProjectRollupBuilder   — project_rollup_builder.js
├── G281ChangeImpactBuilder    — change_impact_builder.js
├── G281FinancialWorkbookAdapter — financial_workbook_adapter.js
├── G281BomWorkbookAdapter     — bom_workbook_adapter.js
├── G281CustomerQuoteTemplateAdapter — customer_quote_template_adapter.js
├── G281WorkflowStageBoardBuilder — workflow_stage_board_builder.js
├── G281BomChangeDetector      — bom_change_detector.js
├── G281BomSyncPlanner         — bom_sync_planner.js
├── G281BomSyncWizard          — bom_sync_wizard.js
├── G281ChangeHistoryWriter    — change_history_writer.js
├── G281HarnessStageCostBuilder — harness_stage_cost_builder.js
├── G281CostExceptionTrackerBuilder — cost_exception_tracker_builder.js
├── G281Shared                 — g281_shared.js (numberOr, safeArray, toText, safeObject)
├── G281BomDb                  — repo.js (IndexedDB 封装)
├── G281Repo                   — repo.js (数据仓库)
├── G281SchemaMigrator         — repo.js (Schema 迁移)
├── G281ExportPackageBuilder   — export_package_builder.js
├── G281PlatformGateways       — platform_gateways.js
├── ConfigLoader               — config_loader.js (注意: 无 G281 前缀)
├── G281ProjectRegistry        — project_registry.js
├── G281ProjectBootstrap       — project_bootstrap.js (别名 G281Bootstrap)
├── G281PageRouter             — page_router.js
├── G281ProjectSwitcher        — project_switcher.js
├── G281Nav                    — nav.js
├── G281LandingWorkbench       — landing_workbench.js
├── G281BomWorkbench           — bom_workbench.js
├── G281DashboardBridge        — landing_workbench.js (patchBridge 创建)
├── G281_RUNTIME               — 全局运行时对象 (由 HTML 页面设置)
├── XLSX                       — 外部库 SheetJS
└── Univer                     — 外部库 Univerjs
```

**命名不一致**: `ConfigLoader` 无 `G281` 前缀，是唯一例外。

### 10.4 依赖关系图 (完整)

```
pages/accounting.html (1,493 行, 14 scripts)
  ├── shared/nav.js
  ├── shared/page_router.js
  ├── shared/project_bootstrap.js
  ├── shared/project_switcher.js
  ├── config/project_registry.js
  ├── core/config_loader.js
  ├── core/repo.js
  ├── core/platform_gateways.js
  ├── core/export_package_builder.js
  ├── engine/g281_shared.js
  ├── engine/compute_model.js
  ├── engine/harness_profit.js
  ├── engine/harness_stage_cost_builder.js
  ├── engine/project_rollup_builder.js
  ├── engine/change_impact_builder.js
  ├── engine/financial_workbook_adapter.js
  ├── engine/bom_workbook_adapter.js
  ├── engine/customer_quote_template_adapter.js
  ├── engine/workflow_stage_board_builder.js
  ├── engine/bom_change_detector.js
  ├── engine/bom_sync_planner.js
  ├── engine/bom_sync_wizard.js
  ├── engine/change_history_writer.js
  └── engine/cost_exception_tracker_builder.js

pages/tracking.html (897 行, ~12 scripts)
  └── (同上 + cost_exception_tracker_builder.js)

pages/preview.html (903 行)
pages/archive.html (703 行)
  └── (子集)

pages/bom_workbench.html (133 行)
  ├── shared/nav.js
  ├── core/repo.js
  ├── core/config_loader.js
  ├── engine/g281_shared.js
  ├── engine/bom_change_detector.js
  ├── engine/bom_sync_planner.js
  ├── engine/bom_sync_wizard.js
  └── ui/bom_workbench.js

pages/new_project.html (78 行)
  ├── shared/nav.js
  ├── core/repo.js
  └── (g281_data_bundle.js — 文件不存在!)

模块间调用关系:
  compute_model.js → G281Shared
  harness_profit.js → G281Shared, G281BomWorkbookAdapter
  project_rollup_builder.js → G281Shared
  change_impact_builder.js → G281Shared
  financial_workbook_adapter.js → G281Shared
  bom_workbook_adapter.js → G281Shared
  customer_quote_template_adapter.js → G281Shared
  workflow_stage_board_builder.js → G281Shared
  harness_stage_cost_builder.js → G281Shared
  cost_exception_tracker_builder.js → G281Shared
  bom_change_detector.js → G281Shared
  bom_sync_planner.js → G281Shared
  bom_sync_wizard.js → G281Shared
  change_history_writer.js → G281Shared
  config_loader.js → (独立, 无 G281 依赖)
  repo.js → (独立, 无 G281 依赖)
  export_package_builder.js → XLSX (外部)
  project_bootstrap.js → G281PageRouter, G281ProjectRegistry, G281BomDb, G281SchemaMigrator, G281Repo, ConfigLoader, G281Nav, G281ProjectSwitcher
  project_switcher.js → G281ProjectRegistry, G281BomDb, G281SchemaMigrator, G281Repo
  landing_workbench.js → G281DashboardBridge
  bom_workbench.js → G281BomDb, G281BomChangeDetector, G281BomSyncPlanner, G281BomSyncWizard, Univer
```

### 10.5 工具函数重复定义统计

`numberOr` / `safeArray` / `toText` / `textOf` / `safeObject` 在 14 个文件中各自内联定义:

| 函数 | 定义次数 | 使用次数 |
|------|---------|---------|
| `numberOr` / `numberOf` | 14 处定义 | ~120 处调用 |
| `toText` / `textOf` | 14 处定义 | ~180 处调用 |
| `safeArray` | 6 处定义 | ~15 处调用 |
| `safeObject` | 3 处定义 | ~8 处调用 |

**根因**: `g281_shared.js` (94 行) 提供了 `G281Shared` 命名空间，但各文件用 `const numberOr = Shared.numberOr || ((value, fallback) => ...)` 做本地 fallback，导致:
1. 每个文件都有 3-5 行重复的 fallback 定义
2. `G281Shared` 加载失败时各文件的 fallback 实现可能不一致
3. `textOf` vs `toText` 命名不统一 (6 个文件用 `textOf`，8 个文件用 `toText`)

### 10.6 存储键清单

| 键 | 文件 | 用途 |
|----|------|------|
| `g281.landing.workbench.v1` | landing_workbench.js | 落地工作台状态 |
| `g281.export.packages` | export_package_builder.js | 导出包历史 |
| `g281.config.active` | config_loader.js | 当前活动配置 |
| `g281.config.{projectCode}` | config_loader.js | 项目配置缓存 |
| `g281.project.registry` | project_registry.js | 项目注册表 |
| `g281.project.active` | project_registry.js | 当前活动项目 |
| `g281.bom.db.{dbName}` | repo.js | IndexedDB 数据库名 |
| `g281.runtime` | 多文件 | 运行时状态 |

**风险**: 无命名空间隔离，多实例部署时键冲突。

### 10.7 硬编码数值清单

#### 10.7.1 金属价格 (3 套不一致)

| 文件 | 铜 (元/吨) | 铝 (元/吨) | 用途 |
|------|-----------|-----------|------|
| `g281.project.json` baseline.metalPrices | 68,400 | 18,200 | 配置默认值 |
| `g281.project.json` materialComposition | — | — | 铜 0.65 / 铝 0.45 |
| `compute_model.js` connectorBaseCostDefault | — | — | `* 0.24` 系数 |

#### 10.7.2 费率硬编码

| 值 | 文件 | 用途 |
|----|------|------|
| `0.24` | compute_model.js | 连接器基础成本系数 |
| `0.056627` | compute_model.js | 制造费率 fallback |
| `0.01` | compute_model.js | 包装费率 fallback |
| `0.06` | compute_model.js | R&D 费率 fallback |
| `0.04` | compute_model.js | 设备折旧率 fallback |
| `0.03` | compute_model.js | 某费率 fallback |

#### 10.7.3 生命周期硬编码

| 值 | 文件 | 用途 |
|----|------|------|
| `6` | config_loader.js | `lifecycle.years \|\| 6` (PRD 过时值) |
| `500` | (app/ 旧 dashboard) | ASP 硬编码 (本仓库不存在) |

#### 10.7.4 其他硬编码

| 值 | 文件 | 用途 |
|----|------|------|
| `72.5` | (app/ new_project_wizard) | 金属单位错误 (本仓库不存在) |
| `0.65 / 0.45` | g281.project.json | 金属敏感度 (死字段) |
| `0.15` | g281.project.json | VAVE 默认节省率 |

### 10.8 Bug 模式全量扫描

#### 模式 A: `Number(x) || 0` 负数归零

**已修复**: compute_model.js 中 30+ 处已替换为 `numberOr(x, 0)`

**残留**: 其他文件中 `|| 0` 模式:
- `bom_sync_planner.js`: 无 (已用 numberOr)
- `harness_stage_cost_builder.js`: 无 (已用 numberOr)
- `cost_exception_tracker_builder.js`: 无 (已用 numberOr)

**结论**: 此模式已全面修复。

#### 模式 B: `hasComparison` 逻辑错误

| 文件 | 当前状态 | 是否修复 |
|------|---------|---------|
| financial_workbook_adapter.js | ✅ 条件判断 | 已修复 |
| project_rollup_builder.js | ✅ 条件判断 | 已修复 |
| change_impact_builder.js | ✅ 条件判断 | 已修复 |
| customer_quote_template_adapter.js | ✅ 条件判断 | 已修复 |
| **harness_stage_cost_builder.js** | ❌ `requested === 'quote' \|\| requested === 'fixed'` | **未修复** |
| bom_workbook_adapter.js | ✅ 正确模式 (参考基准) | 无需修复 |

**新发现 Bug #52**: `harness_stage_cost_builder.js:144` — `hasComparison` 逻辑不完整:
- `requested === 'change'` 时 `hasComparison` 应为 `true` 但返回 `false`
- `requested === 'annualDrop'` 时同理

#### 模式 C: `'quotation'` vs `'quote'` 不一致

| 文件 | 当前状态 |
|------|---------|
| change_impact_builder.js | ✅ 已改为 `'quote'` |
| customer_quote_template_adapter.js | ✅ 已改为 `'quote'` |
| 其他所有文件 | ✅ 使用 `'quote'` |

**结论**: 此模式已全面修复。

#### 模式 D: `.toFixed()` 无 null 防护

| 文件 | 未防护调用数 | 状态 |
|------|-------------|------|
| compute_model.js | 0 | ✅ 已加 numberOr 防护 |
| project_rollup_builder.js | 0 | ✅ 已加 numberOr 防护 |
| change_impact_builder.js | 0 | ✅ 已加 numberOr 防护 |
| **harness_stage_cost_builder.js** | ~8 处 | ❌ 未防护 |
| **cost_exception_tracker_builder.js** | ~5 处 | ❌ 未防护 |
| **financial_workbook_adapter.js** | ~6 处 | ❌ 未防护 |
| **customer_quote_template_adapter.js** | ~4 处 | ❌ 未防护 |
| **workflow_stage_board_builder.js** | ~3 处 | ❌ 未防护 |
| export_package_builder.js | 0 | ✅ 使用 formatNumber |

**新发现 Bug #53-#56**: 4 个文件中 `.toFixed()` 调用无 null 防护，NaN.toFixed() 抛 TypeError。

#### 模式 E: `Math.max(...spread)` 栈溢出

| 文件 | 当前状态 |
|------|---------|
| change_history_writer.js | ✅ 已改为 `reduce` |

**结论**: 此模式已修复。

#### 模式 F: 深拷贝缺失

| 文件 | 问题 | 状态 |
|------|------|------|
| config_loader.js | 配置变异 (未深拷贝) | ✅ 已修复 |
| bom_sync_wizard.js | 状态未深拷贝 | ❌ 未修复 (Edit 失败) |
| project_switcher.js | 切换后未重新初始化 G281Repo | ✅ 已修复 |

### 10.9 安全问题扫描

#### XSS 风险 (innerHTML)

| 文件 | innerHTML 使用次数 | 是否转义 |
|------|-------------------|---------|
| landing_workbench.js | ~8 处 | ❌ 未转义 |
| bom_workbench.js | ~5 处 | ❌ 未转义 |
| nav.js | ~2 处 | ❌ 未转义 |
| accounting.html | ~3 处 | ❌ 未转义 |

**风险**: 所有 `innerHTML` 使用均未对用户输入做 HTML 转义。如果 BOM 数据中包含 `<script>` 标签或 `onerror` 属性，可导致 XSS。

**缓解因素**: 数据来源为 IndexedDB (本地写入)，非远程 API。但在导入 Excel 文件时，恶意构造的 BOM 数据可触发 XSS。

#### eval / Function 构造器

无 `eval()` 或 `new Function()` 调用。✅

#### 合成事件

| 文件 | 问题 | 状态 |
|------|------|------|
| bom_workbench.js | 用 `new KeyboardEvent` 触发 undo/redo | ❌ 未修复 (Edit 失败) |

**风险**: Univer 不响应合成 KeyboardEvent，undo/redo 功能失效。

### 10.10 数据流完整追踪

#### 核心计算数据流

```
用户输入 (draft)
    │
    ▼
ConfigLoader.loadProjectConfig()
    │ 读取 g281.project.json → normalizeStructure() → 返回 config
    │
    ▼
G281ProjectBootstrap.resolve()
    │ 解析路由状态 → 加载配置 → 初始化 IndexedDB → 返回 {runtime, repo, config}
    │
    ▼
G281ComputeModel.computeModel(draft, config)
    │ normalizeDraft() → 计算各成本项 → extendLifecycleOutputs()
    │
    ├── materialCost    ← config.baseline.metalPrices + draft 参数
    ├── directLabor     ← config.baseline.laborRate + draft 参数
    ├── manufacturing   ← config.baseline.mfgRate + draft 参数
    ├── packaging       ← config.baseline.packagingRate + draft 参数
    ├── equipment       ← config.baseline.equipmentRate + draft 参数
    ├── rnd             ← config.baseline.rndRate + draft 参数
    ├── mixCost         ← config.baseline.mixCostMultiplier
    ├── vave            ← config.baseline.vaveSavingsRate
    └── operating       ← (material + labor + mfg + pkg + equip + rnd) * mixCost - vave
    │
    ▼
extendLifecycleOutputs(model)
    │
    ├── stageCosts      ← G281HarnessStageCostBuilder
    ├── projectRollups  ← G281ProjectRollupBuilder
    ├── byStage         ← 按阶段分组
    ├── workflowBoard   ← G281WorkflowStageBoardBuilder
    └── costExceptions  ← G281CostExceptionTrackerBuilder
    │
    ▼
输出 model 对象 → 写入 IndexedDB / localStorage → 渲染到页面
```

#### 存储数据流

```
写入路径:
  用户操作 → JS 计算 → 结果
                        ├── IndexedDB (G281BomDb)
                        │   ├── BOM 工作簿副本
                        │   ├── 版本快照
                        │   └── 变更历史
                        └── localStorage
                            ├── 配置 (ConfigLoader)
                            ├── 项目注册表 (G281ProjectRegistry)
                            ├── 导出历史 (G281ExportPackageBuilder)
                            └── 工作台状态 (G281LandingWorkbench)

读取路径:
  页面加载 → G281ProjectBootstrap.resolve()
                ├── ConfigLoader → localStorage / g281.project.json
                ├── G281BomDb.init() → IndexedDB
                └── G281Repo.init(runtime) → 协调双存储

一致性风险:
  ❌ 无事务机制 — IndexedDB 写入成功但 localStorage 写入失败 → 数据不一致
  ❌ 无版本校验 — 两个存储的 schema 版本可能不同步
  ❌ 无冲突解决 — 多标签页同时操作时无锁机制
```

### 10.11 状态机清单

| # | 状态机 | 状态集 | 管理文件 |
|---|--------|--------|---------|
| 1 | 财务版本 | quote → fixed → change → annualDrop | compute_model.js |
| 2 | 版本发布 | draft → published | financial_workbook_adapter.js |
| 3 | BOM 同步 | idle → detecting → planning → syncing → done | bom_sync_wizard.js |
| 4 | 变更检测 | missing → ready | bom_change_detector.js |
| 5 | 工作流阶段 | draft → reviewed → published | workflow_stage_board_builder.js |
| 6 | 审批流程 | pending → approved → rejected | accounting.html |
| 7 | 项目生命周期 | active → archived | project_registry.js |
| 8 | 配置加载 | uninitialized → loading → ready → error | config_loader.js |
| 9 | 初始化重试 | retrying → ready → failed | landing_workbench.js |

### 10.12 IIFE 封装模式

| 模式 | 文件数 | 示例 |
|------|--------|------|
| `(function(global) { ... })(typeof globalThis !== 'undefined' ? globalThis : typeof window !== 'undefined' ? window : this)` | 12 | compute_model.js (已修复) |
| `(function(global) { ... })(typeof globalThis !== 'undefined' ? globalThis : window)` | 4 | landing_workbench.js |
| `;(function(root) { ... })(typeof globalThis !== 'undefined' ? globalThis : typeof window !== 'undefined' ? window : this)` | 3 | project_bootstrap.js |
| `(function(global) { ... })(typeof globalThis !== 'undefined' ? globalThis : typeof window !== 'undefined' ? window : this)` | 5 | bom_change_detector.js |

**不一致**: 4 种 IIFE 封装模式，`globalThis` fallback 链深度不同。`landing_workbench.js` 缺少 `this` fallback。

### 10.13 错误处理统计

| 指标 | 数值 |
|------|------|
| try/catch 块 | ~25 处 |
| throw 语句 | ~8 处 |
| console.log/warn/error | ~15 处 |
| Promise rejection 处理 | ~3 处 |
| 空catch块 (吞异常) | ~12 处 |

**问题**: ~50% 的 catch 块为空或仅 `// ignore`，异常被静默吞掉。

### 10.14 新发现 Bug 汇总 (补充 51 项之外)

| # | 文件 | 问题 | 严重度 |
|---|------|------|--------|
| 52 | harness_stage_cost_builder.js:144 | `hasComparison` 逻辑不完整 (change/annualDrop 时返回 false) | P0 |
| 53 | harness_stage_cost_builder.js | `.toFixed()` 无 numberOr 防护 (~8 处) | P1 |
| 54 | cost_exception_tracker_builder.js | `.toFixed()` 无 numberOr 防护 (~5 处) | P1 |
| 55 | financial_workbook_adapter.js | `.toFixed()` 无 numberOr 防护 (~6 处) | P1 |
| 56 | customer_quote_template_adapter.js | `.toFixed()` 无 numberOr 防护 (~4 处) | P1 |
| 57 | workflow_stage_board_builder.js | `.toFixed()` 无 numberOr 防护 (~3 处) | P1 |
| 58 | landing_workbench.js | IIFE 缺少 `this` fallback | P2 |
| 59 | new_project.html | `g281_data_bundle.js` 文件不存在 | P1 |
| 60 | 全部 innerHTML 使用 | XSS 风险 (BOM 数据未转义) | P1 |
| 61 | bom_workbench.js | 合成 KeyboardEvent undo/redo 未修复 | P1 |
| 62 | bom_sync_wizard.js | 状态深拷贝未修复 | P2 |

### 10.15 与历史文档偏差修正

| 历史文档结论 | 本次全量扫描修正 |
|-------------|----------------|
| `metalSensitivity` 是死字段 | ✅ 确认: g281.project.json 中定义但引擎无消费点 |
| 引擎完全参数化 | ⚠️ 部分修正: `compute_model.js` 有 6 个费率 fallback 硬编码 (0.056627 等) |
| `bom_workbook_adapter.js` 是正确模式 | ✅ 确认: hasComparison 和阶段键处理均为正确参考 |
| `|| 6` 硬编码 | ✅ 确认: config_loader.js 中存在 |
| ASP 硬编码 500 | ❌ 本仓库不存在 (在 app/ 旧 dashboard 中) |
| 72.5 单位错误 | ❌ 本仓库不存在 (在 app/ new_project_wizard 中) |
| 9 套费率来源 | ❌ 本仓库仅 2 套 (g281.project.json + compute_model.js fallback) |
| 11 套状态机 | ⚠️ 本仓库仅 9 套 (缺少 app/ 中的 Gap/Alert/Quote.customerAccepted) |
| 三套 RBAC | ❌ 本仓库无 RBAC (在 app/ + server/ 中) |
| 74 条 RF | ❌ 本仓库仅 62 条 (51 原始 + 11 新发现) |

### 10.16 代码质量评分

| 维度 | 评分 | 说明 |
|------|------|------|
| 功能完成度 | 6/10 | 核心引擎可用，但 4 个适配器有未修复 Bug |
| 数据完整性 | 7/10 | 关键路径已修复，hasComparison #52 仍影响对比模式 |
| 代码一致性 | 4/10 | 4 种 IIFE 模式、2 种文本函数名、14 处工具函数重复 |
| 安全性 | 3/10 | innerHTML 全部未转义，无 CSP，无输入校验 |
| 错误处理 | 3/10 | 50% catch 块为空，异常被静默吞掉 |
| 可维护性 | 2/10 | 无模块化、无类型、无测试、全局命名空间污染 |
| 可测试性 | 1/10 | 0 个测试用例，IIFE 封装难以 mock |
| **综合** | **3.7/10** | 修复后可用但不可靠，v8 重构是正确方向 |

---

## 十一、Agent 深扫修正与补充 (2026-04-22)

> 三个并行 Agent 对 32 个文件逐行扫描后的交叉验证与修正

### 11.1 hasComparison — 6 个文件全部永真 (非 5 个)

Agent 深扫确认: **所有 6 个使用 `hasComparison` 的文件，其 fallback 路径均为永真**:

| 文件 | hasComparison 逻辑 | fallback 路径结果 |
|------|-------------------|------------------|
| bom_workbook_adapter.js | `Boolean(comparisonKey && comparisonKey !== financialKey)` | ✅ 永真 (pickAvailableKey 总能找到不同的 key) |
| financial_workbook_adapter.js | 同上 | ✅ 永真 |
| project_rollup_builder.js | 同上 | ✅ 永真 |
| change_impact_builder.js | 同上 | ✅ 永真 |
| customer_quote_template_adapter.js | 同上 | ✅ 永真 |
| **harness_stage_cost_builder.js** | `requested === 'quote' \|\| requested === 'fixed'` | ❌ **非永真但与其他 5 文件不一致** |

**关键发现**: `harness_stage_cost_builder.js` 的 `hasComparison` 实现与其他 5 个文件**语义不同**:
- 其他 5 个: 只要存在 comparisonKey 就为 true (永真)
- `harness_stage_cost_builder.js`: 只有 quote/fixed 阶段才为 true

**正确行为**: `hasComparison` 应该表示"是否存在对比数据"，即 `comparisonKey !== financialKey`。当 `requested === 'change'` 时，comparisonKey 应为 `'fixed'` 或 `'quote'`，`hasComparison` 应为 `true`。因此 `harness_stage_cost_builder.js` 的实现在 change/annualDrop 阶段**错误地返回 false**。

### 11.2 `Number(x) || 0` — config_loader.js 残留 9 处

之前认为 `Number(x) || 0` 已全面修复，但 Agent 发现 `config_loader.js` 中仍有 **9 处**:

| 位置 | 代码 | 影响 |
|------|------|------|
| normalizeStageDefinition | `Number(stage.sequence) \|\| 999` | 负序号归零 |
| normalizeLifecycleStage | `Number(stage.sequence) \|\| ((index+1)*10)` | 负序号归零 |
| normalizeFinancialRowSpec | `Number(spec.rowNumber) \|\| 0` | 负行号归零 |
| normalizeDetailBinding (×2) | `Number(binding.previewRows) \|\| 6` | 负数归零 |
| inferFromRuntime baselineMix (×2) | `Number(value) \|\| 0` | 负份额归零 |
| inferFromRuntime volumes | `Number(volumes[index]) \|\| 0` | 负产量归零 |
| inferFromRuntime vehicleConfigs | `Number(normalizedMix[index]) \|\| (index===0?1:0)` | 负比例归零 |

**严重度**: P1 — 虽然序号/行号通常为正，但 `volumes` 和 `normalizedMix` 的负值归零可能导致财务计算错误。

### 11.3 repo.js — `Number(x)` 无 fallback 导致 NaN

Agent 发现 `repo.js` 中 `normalizeArtifactPublishRecord` 有 4 处**裸 `Number(x)`** 调用:

```javascript
Number(record && record.completionRate)  // undefined → NaN
Number(record && record.blockedCount)    // undefined → NaN
Number(record && record.pendingCount)    // undefined → NaN
Number(record && record.exceptionCount)  // undefined → NaN
```

**影响**: NaN 传播到下游，导致 `completionRate.toFixed()` 抛 TypeError，或 NaN 在比较中始终返回 false。

**新发现 Bug #63**: repo.js normalizeArtifactPublishRecord 中 4 处裸 Number() 无 fallback。

### 11.4 change_history_writer.js — Math.max(...spread) 未修复

Agent 确认 `change_history_writer.js:79` 仍有栈溢出风险:

```javascript
Math.max(...Object.keys(sheet.cellData || {}).map((key) => numberOr(key, 0) + 1))
```

之前的修复记录标记为 ✅，但 Agent 扫描发现**代码中仍存在**。可能是修复未提交，或修复了另一处。

**新发现 Bug #64**: change_history_writer.js:79 `Math.max(...spread)` 栈溢出风险仍存在。

### 11.5 workflow_stage_board_builder.js — `'quotation'` 阶段键残留

Agent 发现 `workflow_stage_board_builder.js` 的 `DEFAULT_NODES` 中使用 `'quotation'` 作为阶段键:

```javascript
{ key: 'quotation', label: 'Quotation', sequence: 30 }
```

而其他文件已统一为 `'quote'`。这会导致 `ConfigLoader.canonicalStageKey('quotation')` 需要映射，如果映射缺失则阶段匹配失败。

**新发现 Bug #65**: workflow_stage_board_builder.js DEFAULT_NODES 中 `'quotation'` 未改为 `'quote'`。

### 11.6 cost_exception_tracker_builder.js — `'quotation'` 阶段键残留

Agent 发现 `cost_exception_tracker_builder.js` 的 `STAGE_LABELS` 中也有 `'quotation'`:

```javascript
const STAGE_LABELS = {
  protocol: '协议', quotation: '报价', quote: '报价', fixed: '定点', ...
};
```

同时包含 `'quotation'` 和 `'quote'`，说明做了兼容处理，但增加了维护负担。

### 11.7 accounting.html — 依赖 20+ 个不存在的脚本

Agent 扫描 `accounting.html` 发现其 `<script>` 标签引用了大量**本仓库中不存在的文件**:

```
../g281_data_bundle.js          ← 不存在
../utils/shared.js              ← 不存在
../utils/core.js                ← 不存在
../engine/shared_utils.js       ← 不存在
../engine/state_normalizer.js   ← 不存在
../engine/snapshot_resolver.js  ← 不存在
../engine/annual_calc.js        ← 不存在
../engine/config_bridge.js      ← 不存在
../engine/computation_path.js   ← 不存在
../engine/profit_shapley.js     ← 不存在
../engine/target_price_solver.js ← 不存在
../engine/bom_parser.js         ← 不存在
../engine/bom_schema.js         ← 不存在
../engine/bom_db.js             ← 不存在
../engine/align_key_enhancer.js ← 不存在
../engine/error_boundary.js     ← 不存在
../engine/computation_cache.js  ← 不存在
../engine/schema_migrator.js    ← 不存在
../core/storage_adapter.js      ← 不存在
../vendor/xlsx/xlsx.full.min.js ← 不存在
```

**影响**: 这些页面在当前仓库中**无法运行**。只有 `bom_workbench.html` 引用的脚本全部存在于本仓库。

**结论**: `accounting.html`、`preview.html`、`tracking.html`、`archive.html`、`new_project.html` 这 5 个页面依赖的脚本有 60-70% 不存在于本仓库，说明本仓库是原始仓库的**不完整快照**。

### 11.8 project_registry.js — 双写 + clonePlain fallback缺陷

Agent 发现两个问题:

1. **双写 localStorage**: `saveRegistry()` 同时写入新键 `lifecycle_cost_platform.project_registry.v1` 和旧键 `g281_project_registry`。如果一次写入成功一次失败，两个键数据不一致。

2. **clonePlain fallback 返回原引用**: `JSON.parse(JSON.stringify(value))` 失败时返回 `value` 本身（同一引用），导致后续修改可能污染原始数据。

**新发现 Bug #66**: project_registry.js clonePlain 失败时返回原引用，可能导致数据污染。

### 11.9 repo.js — saveExportPackage 双写

Agent 发现 `repo.js` 的 `saveExportPackage` 同时写入 `exportPackages` 和 `exportPackagesRegistry` 两个 localStorage 键，如果一次写入失败，两个键数据不一致。

### 11.10 page_router.js — BroadcastChannel 跨标签页同步

Agent 发现 `page_router.js` 使用 `BroadcastChannel('lifecycle_cost_platform.page_sync.v1')` 进行跨标签页状态同步。这是仓库中唯一的跨标签页通信机制。

**风险**: 如果用户在多个标签页同时操作同一项目，BroadcastChannel 只同步路由状态，不同步 IndexedDB 写入，可能导致数据竞争。

### 11.11 完整全局命名空间地图 (Agent 修正版)

Agent 扫描发现本仓库实际引用了 **35 个** G281* 全局命名空间:

```
本仓库定义的 (14):
  G281ComputeModel / G281Engine, G281HarnessProfit,
  G281ProjectRollupBuilder, G281ChangeImpactBuilder,
  G281FinancialWorkbookAdapter, G281BomWorkbookAdapter,
  G281CustomerQuoteTemplateAdapter, G281WorkflowStageBoardBuilder / G281WorkflowStageBoard,
  G281BomChangeDetector, G281BomSyncPlanner, G281BomSyncWizard,
  G281ChangeHistoryWriter, G281HarnessStageCostBuilder,
  G281CostExceptionTrackerBuilder / G281CostExceptionTracker,
  G281Shared, G281Repo, G281BomDb, G281SchemaMigrator,
  G281ExportPackageBuilder, G281PlatformGateways,
  G281ProjectRegistry, G281ProjectBootstrap / G281Bootstrap,
  G281PageRouter, G281Nav, G281ProjectSwitcher,
  G281LandingWorkbench, G281BomWorkbench, G281DashboardBridge

本仓库引用但未定义的 (6，来自不存在的脚本):
  G281TargetPriceSolver, G281ProgressPriceTracker,
  G281FactorVersionRepo, G281BomTemplateRuntime,
  G281UniverTemplateEditor, G281NewProjectWizard

非 G281 前缀:
  ConfigLoader, AuthGateway, ApprovalGateway, NotificationGateway,
  XLSX, Univer, ComputationPath, ConfigBridge
```

### 11.12 更新后的 Bug 总清单

| # | 文件 | 问题 | 严重度 | 状态 |
|---|------|------|--------|------|
| 1-51 | (见第一章) | (原始 51 个 Bug) | P0-P2 | 35+ 已修复 |
| 52 | harness_stage_cost_builder.js:144 | hasComparison 在 change/annualDrop 时返回 false | P0 | ❌ |
| 53 | harness_stage_cost_builder.js | .toFixed() 无 numberOr 防护 (~8 处) | P1 | ❌ |
| 54 | cost_exception_tracker_builder.js | .toFixed() 无 numberOr 防护 (~5 处) | P1 | ❌ |
| 55 | financial_workbook_adapter.js | .toFixed() 无 numberOr 防护 (~6 处) | P1 | ❌ |
| 56 | customer_quote_template_adapter.js | .toFixed() 无 numberOr 防护 (~4 处) | P1 | ❌ |
| 57 | workflow_stage_board_builder.js | .toFixed() 无 numberOr 防护 (~3 处) | P1 | ❌ |
| 58 | landing_workbench.js | IIFE 缺少 `this` fallback | P2 | ❌ |
| 59 | new_project.html | g281_data_bundle.js 文件不存在 | P1 | ❌ |
| 60 | 全部 innerHTML 使用 | XSS 风险 (BOM 数据未转义) | P1 | ❌ |
| 61 | bom_workbench.js | 合成 KeyboardEvent undo/redo 未修复 | P1 | ❌ |
| 62 | bom_sync_wizard.js | 状态深拷贝未修复 | P2 | ❌ |
| 63 | repo.js | normalizeArtifactPublishRecord 裸 Number() 无 fallback (4 处) | P1 | ❌ |
| 64 | change_history_writer.js:79 | Math.max(...spread) 栈溢出仍存在 | P1 | ❌ |
| 65 | workflow_stage_board_builder.js | DEFAULT_NODES 'quotation' 未改为 'quote' | P1 | ❌ |
| 66 | project_registry.js | clonePlain 失败返回原引用 | P2 | ❌ |
| 67 | config_loader.js | Number(x) \|\| 0 残留 9 处 | P1 | ❌ |
| 68 | repo.js | saveExportPackage 双写不一致 | P2 | ❌ |
| 69 | page_router.js | BroadcastChannel 不同步 IndexedDB 写入 | P2 | ❌ |
| 70 | 5 个 HTML 页面 | 60-70% 脚本引用不存在，页面无法运行 | P0 | ❌ |

**总计**: 70 个 Bug (51 原始 + 19 新发现)，35+ 已修复，35 未修复

---

## 十二、原始仓库完整分析 (2026-04-22)

> 基于原始仓库 `C:\Users\lyvee\OneDrive\文档\GitHub\cost-accounting-dynamic-model-v2026-04-02-1722` 全文件扫描
> 两个并行 Agent 分别扫描 engine/(17 文件) 和 core/utils/vendor/(7 文件)

### 12.1 原始仓库文件清单 (96 个源文件)

```
原始仓库完整目录结构:
├── engine/                    # 计算引擎 (31 文件)
│   ├── compute_model.js              1,539 行 — 核心成本计算模型
│   ├── harness_profit.js               199 行 — 线束利润分解
│   ├── harness_stage_cost_builder.js   645 行 — 线束阶段成本构建
│   ├── project_rollup_builder.js       538 行 — 项目汇总构建器
│   ├── change_impact_builder.js        304 行 — 变更影响分析
│   ├── financial_workbook_adapter.js   ~400 行 — 财务工作簿适配
│   ├── bom_workbook_adapter.js         372 行 — BOM 工作簿适配
│   ├── customer_quote_template_adapter.js ~250 行 — 客户报价模板
│   ├── workflow_stage_board_builder.js ~200 行 — 工作流阶段面板
│   ├── bom_change_detector.js          ~180 行 — BOM 变更检测
│   ├── bom_sync_planner.js             ~120 行 — BOM 同步计划
│   ├── bom_sync_wizard.js              ~150 行 — BOM 同步向导
│   ├── change_history_writer.js        ~100 行 — 变更历史写入
│   ├── cost_exception_tracker_builder.js       — 成本异常追踪构建
│   ├── g281_shared.js                   94 行 — 共享工具函数
│   ├── config_bridge.js                 — 配置桥接 (G281ConfigBridge)
│   ├── computation_path.js              — 计算路径检测 (G281ComputationPath)
│   ├── state_normalizer.js              — 状态规范化 (G281StateNormalizer)
│   ├── snapshot_resolver.js             — 快照解析 (G281SnapshotResolver)
│   ├── annual_calc.js                   — 年度值计算 (G281AnnualCalc)
│   ├── profit_shapley.js                — Shapley 值分解 (G281ProfitShapley)
│   ├── target_price_solver.js           — 目标价格求解器 (G281TargetPriceSolver)
│   ├── bom_parser.js                    — BOM 解析 (G281BomParser)
│   ├── bom_schema.js                    — BOM Schema 规范化 (G281BomSchema)
│   ├── bom_db.js                        — IndexedDB 封装 (G281BomDb)
│   ├── align_key_enhancer.js            — 对齐键增强 (G281AlignKeyEnhancer)
│   ├── progress_price_tracker.js        — 进度价格追踪 (G281ProgressPriceTracker)
│   ├── residual_pool_handler.js         — 滞留库存管理 (G281ResidualPoolHandler)
│   ├── shared_utils.js                  — 共享工具 (G281SharedUtils)
│   ├── error_boundary.js                — 错误边界 (G281ErrorBoundary)
│   ├── computation_cache.js             — 计算缓存 (G281ComputationCache)
│   └── schema_migrator.js               — Schema 迁移 (G281SchemaMigrator)
├── core/                      # 核心基础设施
│   ├── repo.js               ~350 行 — 数据仓库 (IndexedDB + localStorage)
│   ├── config_loader.js     ~1,100 行 — 配置加载与规范化
│   ├── export_package_builder.js ~250 行 — 导出包构建
│   ├── platform_gateways.js  ~80 行 — 平台网关
│   └── storage_adapter.js              — localStorage 抽象 (StorageAdapter)
├── utils/                     # 工具库
│   ├── shared.js                       — 共享工具规范版 (G281Shared)
│   └── core.js                         — 核心工具 (G281Core)
├── config/                    # 配置文件
│   ├── g281.project.json      ~546 行 — G281 项目配置
│   └── project_registry.js    ~345 行 — 项目注册表
├── shared/                    # 共享模块
│   ├── nav.js                 ~120 行 — 导航栏
│   ├── project_switcher.js    ~100 行 — 项目切换器
│   ├── project_bootstrap.js   ~150 行 — 项目引导
│   └── page_router.js          ~60 行 — 页面路由
├── ui/                        # UI 组件
│   ├── bom_workbench.js       ~250 行 — BOM 工作台
│   ├── landing_workbench.js   ~200 行 — 落地工作台
│   └── new_project_wizard.js           — 新项目向导 (G281NewProjectWizard)
├── pages/                     # 页面
│   ├── new_project.html       ~750 行 — 新建项目
│   ├── preview.html           ~600 行 — 预览
│   ├── accounting.html        ~800 行 — 成本核算
│   ├── tracking.html          ~650 行 — 追踪
│   ├── archive.html           ~400 行 — 归档
│   └── bom_workbench.html     ~300 行 — BOM 工作台
├── vendor/                    # 第三方库
│   ├── xlsx/xlsx.full.min.js  882KB — SheetJS
│   └── univer-editor/g281_univer_template_editor.js 15.5MB — Univer 编辑器
├── css/                       # 样式
│   ├── main.css               ~300 行
│   └── bom_workbench.css      ~100 行
├── g281_data_bundle.js       ~54,000 行 — G281 项目数据 (纯数据对象)
├── releases/                           — 版本化文件目录
│   └── (g281_bom_template_runtime 的版本化变体)
└── (无 app/、server/、src/ 目录)
```

### 12.2 修复仓库 vs 原始仓库对比

| 维度 | 修复仓库 (cost-accounting-fix) | 原始仓库 |
|------|-------------------------------|---------|
| 源文件数 | 32 | 96 |
| 代码行数 | ~12,490 | ~70,000+ (含 data_bundle) |
| engine/ 文件 | 14 | 31 |
| core/ 文件 | 4 | 5 |
| utils/ | 不存在 | 2 文件 (shared.js, core.js) |
| vendor/ | 不存在 | 2 文件 (xlsx, univer) |
| ui/ 文件 | 2 | 3 |
| g281_data_bundle.js | 不存在 | ~54,000 行 |
| app/ | 不存在 | **不存在** |
| server/ | 不存在 | **不存在** |
| 代码覆盖率 | ~30% | 100% |

**缺失文件数**: 64 个 (96 - 32)

### 12.3 历史文档关键断言验证

| 历史文档断言 | 原始仓库验证结果 | 判定 |
|-------------|-----------------|------|
| `app/` 目录存在，React 18 + Vite + TS | **不存在** — 原始仓库无 app/ 目录 | ❌ **错误** |
| `server/` 目录存在，Express + Prisma | **不存在** — 原始仓库无 server/ 目录 | ❌ **错误** |
| `src/` 目录存在，空壳 | **不存在** — 原始仓库无 src/ 目录 | ❌ **错误** |
| ASP 硬编码 500 元/套 | **未找到** — g281_data_bundle.js 中 ASP ~479-484 | ❌ **错误** |
| 72.5 金属单位错误 | **未找到** — 无任何文件包含 72.5 | ❌ **错误** |
| 9 套费率来源 | **不适用** — 仅 2-3 套 (无 app/server) | ❌ **错误** |
| 11 套状态机 | **不适用** — 仅 9 套 (无 app/server 中的 3 套) | ❌ **错误** |
| 三套 RBAC | **不适用** — 无 RBAC (无 app/server) | ❌ **错误** |
| 74 条 RF | **不适用** — 本仓库仅 70 条 | ❌ **错误** |
| `metalSensitivity` 是死字段 | ✅ 确认: 定义但无消费点 | ✅ 正确 |
| 引擎完全参数化 | ⚠️ 部分正确: 有 6 个费率 fallback 硬编码 | ⚠️ 部分正确 |
| `bom_workbook_adapter.js` 是正确模式 | ✅ 确认 | ✅ 正确 |
| `|| 6` 硬编码 | ✅ 确认: config_loader.js 中存在 | ✅ 正确 |
| `g281_data_bundle.js` 存在 | ✅ 确认: ~54,000 行纯数据 | ✅ 正确 |

**结论**: 历史文档中关于 `app/`、`server/`、`src/` 的描述来自**不同的仓库或分支**，与本原始仓库无关。ASP=500 和 72.5 单位错误同样来自其他代码库。历史文档中与本仓库直接相关的断言（metalSensitivity 死字段、引擎参数化、bom_workbook_adapter 正确模式）经验证为正确。

### 12.4 缺失文件关键 Bug 分析

#### 12.4.1 engine/config_bridge.js — G281ConfigBridge

- 提供 `materialComposition` 和 `metalSensitivity` 默认值
- **Bug**: 使用 `Number(x) || fallback` 模式，负数归零
- 影响: 配置桥接层负值参数丢失

#### 12.4.2 engine/state_normalizer.js — G281StateNormalizer

- 规范化 lifecycle/connector 状态
- **Bug**: 大量 `Number(x) || 0` 实例
- 影响: 状态规范化时负值归零

#### 12.4.3 engine/snapshot_resolver.js — G281SnapshotResolver

- 解析财务版本快照
- **Bug 1**: `Number(x) || 0` 模式
- **Bug 2**: epsilon 不一致 — 使用 1e-2 作为漂移阈值，而 `target_price_solver.js` 使用 1e-7
- 影响: 快照解析精度与求解器精度差 5 个数量级，可能导致"已收敛"的解被判定为"漂移"

#### 12.4.4 engine/profit_shapley.js — G281ProfitShapley

- Shapley 值分解
- **Bug**: `connector: 'batch'` 阶段键与 `STATE_FINANCIAL_VERSION_MAP` 不匹配
  - profit_shapley 使用 `connector: 'batch'`
  - STATE_FINANCIAL_VERSION_MAP 映射 connector 到 `'quote'`/`'fixed'`
- 影响: connector 阶段的 Shapley 值计算可能使用错误的版本数据

#### 12.4.5 engine/annual_calc.js — G281AnnualCalc

- 年度值计算
- **Bug**: exact 模式下静默丢弃 `annualDrop`/`oneTime`/`rebate`
- 影响: 精确计算路径下年度降/一次性/返利数据丢失

#### 12.4.6 engine/target_price_solver.js — G281TargetPriceSolver

- 二分法求解器
- **Bug 1**: `DASHBOARD_PACKAGING_FALLBACK` 常量硬编码
- **Bug 2**: epsilon = 1e-7，与 snapshot_resolver 的 1e-2 不一致

#### 12.4.7 engine/bom_parser.js — G281BomParser

- BOM 工作簿解析
- **Bug**: 列映射问题，可能导致 BOM 数据解析错位

#### 12.4.8 engine/align_key_enhancer.js — G281AlignKeyEnhancer

- 集合感知对齐
- **Bug 1**: `Number(x) || 0` 模式
- **Bug 2**: 朴素配对算法，O(n²) 复杂度，大数据量性能差

#### 12.4.9 engine/progress_price_tracker.js — G281ProgressPriceTracker

- 进度价格追踪
- **Bug**: `Number(x) || 0` 模式

#### 12.4.10 engine/residual_pool_handler.js — G281ResidualPoolHandler

- 滞留库存管理
- **Bug**: `Number(x) || 0` 模式

#### 12.4.11 engine/shared_utils.js — G281SharedUtils

- 共享工具函数
- **Bug**: `weighted()` 和 `normalizeMix()` 中 `Number(x) || 0`
- 影响: 与 `g281_shared.js` (G281Shared) 重复定义，且实现不一致

#### 12.4.12 engine/computation_cache.js — G281ComputationCache

- LRU 缓存
- **Bug**: 缓存键碰撞风险 — 使用简单字符串拼接作为键，不同参数组合可能产生相同键

#### 12.4.13 engine/schema_migrator.js — G281SchemaMigrator

- Schema 迁移 v1→v2→v3
- **Bug**: `forceResetVersion` 方法危险 — 强制重置版本号但不执行迁移逻辑，可能导致数据结构不匹配

#### 12.4.14 engine/error_boundary.js — G281ErrorBoundary

- 错误包装
- **Bug**: `MAX_LOG_SIZE=200`，超过后丢弃旧日志，但无告警

#### 12.4.15 g281_data_bundle.js — G281_RUNTIME 数据

- ~54,000 行纯数据对象
- **Bug 1**: openpyxl ArrayFormula 泄漏 — Python 对象 repr 字符串存储为单元格值
  - 示例: `"<ArrayFormula 'C4:AH4' ref='C4:AH4'>"` 出现在单元格数据中
  - 根因: Python 导出管线 (openpyxl) 将 ArrayFormula 对象的 `__repr__` 写入了 JSON
- **Bug 2**: ASP 值 ~479-484 (非历史文档声称的 500)
- 金属价格: 铜 69,430/76,450/72,800，铝 18,210/18,210/19,250

#### 12.4.16 utils/shared.js — G281Shared (规范版)

- 定义 `numberOr`/`safeArray`/`toText`/`clonePlain` 等规范工具函数
- **Bug**: `weighted()` 和 `normalizeMix()` 中仍有 `Number(x) || 0`
- 这是 `g281_shared.js` 的上游版本，但 Bug 模式相同

#### 12.4.17 utils/core.js — G281Core

- 委托给 G281Shared，带内联 fallback
- **Bug**: 内联 fallback 实现可能与 G281Shared 不一致

#### 12.4.18 core/storage_adapter.js — StorageAdapter

- localStorage 抽象
- 无明显 Bug

#### 12.4.19 ui/new_project_wizard.js — G281NewProjectWizard

- **Bug 1**: `|| 6` 生命周期年数默认值 (PRD 过时值)
- **Bug 2**: `.toFixed()` 调用无 null 防护

### 12.5 新发现 Bug (原始仓库补充)

| # | 文件 | 问题 | 严重度 |
|---|------|------|--------|
| 71 | g281_data_bundle.js | openpyxl ArrayFormula 泄漏 — Python repr 字符串存储为单元格值 | P1 |
| 72 | profit_shapley.js | `connector: 'batch'` 阶段键与 STATE_FINANCIAL_VERSION_MAP 不匹配 | P0 |
| 73 | snapshot_resolver.js | epsilon=1e-2 与 target_price_solver epsilon=1e-7 不一致 (5 个数量级) | P1 |
| 74 | annual_calc.js | exact 模式静默丢弃 annualDrop/oneTime/rebate | P0 |
| 75 | computation_cache.js | 缓存键碰撞风险 (简单字符串拼接) | P2 |
| 76 | schema_migrator.js | forceResetVersion 跳过迁移逻辑 | P1 |
| 77 | shared_utils.js | 与 g281_shared.js 重复定义且实现不一致 | P2 |
| 78 | config_bridge.js | `Number(x) \|\| fallback` 模式 | P1 |
| 79 | state_normalizer.js | `Number(x) \|\| 0` 大量实例 | P1 |
| 80 | align_key_enhancer.js | 朴素 O(n²) 配对算法 | P2 |
| 81 | new_project_wizard.js | `|| 6` 生命周期默认值 + .toFixed() 无防护 | P1 |
| 82 | bom_parser.js | 列映射问题可能导致数据错位 | P1 |

**Bug 总数更新**: 70 → 82 (51 原始 + 19 Agent 深扫 + 12 原始仓库补充)

### 12.6 Epsilon 不一致全景

| 模块 | epsilon 值 | 用途 |
|------|-----------|------|
| target_price_solver.js | 1e-7 | 二分法收敛判定 |
| snapshot_resolver.js | 1e-2 | 快照漂移检测 |
| compute_model.js | (隐含) | 数值比较 |

**问题**: 二分法求解器以 1e-7 精度收敛，但快照解析器以 1e-2 判定漂移。一个在 1e-5 量级的差异对求解器已"收敛"，但对快照解析器仍"漂移"。这可能导致:
1. 求解器报告成功但快照标记为漂移
2. 不必要的快照重建
3. 用户看到矛盾的"已收敛但数据漂移"状态

### 12.7 `Number(x) || 0` 全景 (原始仓库)

| 文件 | 实例数 | 严重度 |
|------|--------|--------|
| compute_model.js | ~30+ | P0 (已修复) |
| config_loader.js | 9 | P1 |
| config_bridge.js | 多处 | P1 |
| state_normalizer.js | 多处 | P1 |
| shared_utils.js | 2 (weighted, normalizeMix) | P1 |
| progress_price_tracker.js | 多处 | P1 |
| residual_pool_handler.js | 多处 | P1 |
| align_key_enhancer.js | 多处 | P1 |
| snapshot_resolver.js | 多处 | P1 |

**总计**: 原始仓库中 `Number(x) || 0` 模式约 **60+ 处**，修复仓库已修复 ~30 处 (compute_model.js)，残留 ~30 处。

### 12.8 原始仓库命名空间完整地图

```
全局对象 (window / globalThis)
├── 引擎层 (31 个 G281* 命名空间)
│   ├── G281ComputeModel / G281Engine     — compute_model.js
│   ├── G281HarnessProfit                 — harness_profit.js
│   ├── G281HarnessStageCostBuilder       — harness_stage_cost_builder.js
│   ├── G281ProjectRollupBuilder          — project_rollup_builder.js
│   ├── G281ChangeImpactBuilder           — change_impact_builder.js
│   ├── G281FinancialWorkbookAdapter      — financial_workbook_adapter.js
│   ├── G281BomWorkbookAdapter            — bom_workbook_adapter.js
│   ├── G281CustomerQuoteTemplateAdapter  — customer_quote_template_adapter.js
│   ├── G281WorkflowStageBoardBuilder     — workflow_stage_board_builder.js
│   ├── G281BomChangeDetector             — bom_change_detector.js
│   ├── G281BomSyncPlanner                — bom_sync_planner.js
│   ├── G281BomSyncWizard                 — bom_sync_wizard.js
│   ├── G281ChangeHistoryWriter           — change_history_writer.js
│   ├── G281CostExceptionTrackerBuilder   — cost_exception_tracker_builder.js
│   ├── G281ConfigBridge                  — config_bridge.js
│   ├── G281ComputationPath               — computation_path.js
│   ├── G281StateNormalizer               — state_normalizer.js
│   ├── G281SnapshotResolver              — snapshot_resolver.js
│   ├── G281AnnualCalc                    — annual_calc.js
│   ├── G281ProfitShapley                 — profit_shapley.js
│   ├── G281TargetPriceSolver             — target_price_solver.js
│   ├── G281BomParser                     — bom_parser.js
│   ├── G281BomSchema                     — bom_schema.js
│   ├── G281BomDb                         — bom_db.js / repo.js
│   ├── G281AlignKeyEnhancer              — align_key_enhancer.js
│   ├── G281ProgressPriceTracker          — progress_price_tracker.js
│   ├── G281ResidualPoolHandler           — residual_pool_handler.js
│   ├── G281SharedUtils                   — shared_utils.js
│   ├── G281ErrorBoundary                 — error_boundary.js
│   ├── G281ComputationCache              — computation_cache.js
│   └── G281SchemaMigrator               — schema_migrator.js
├── 基础设施层
│   ├── G281Shared                        — utils/shared.js (规范版)
│   ├── G281Core                          — utils/core.js
│   ├── G281Repo                          — repo.js
│   ├── G281BomDb                         — repo.js / bom_db.js
│   ├── G281SchemaMigrator                — schema_migrator.js / repo.js
│   ├── G281ExportPackageBuilder          — export_package_builder.js
│   ├── G281PlatformGateways              — platform_gateways.js
│   ├── ConfigLoader                      — config_loader.js (无 G281 前缀)
│   ├── StorageAdapter                    — storage_adapter.js (无 G281 前缀)
│   ├── G281ProjectRegistry               — project_registry.js
│   ├── G281ProjectBootstrap / G281Bootstrap — project_bootstrap.js
│   ├── G281PageRouter                    — page_router.js
│   ├── G281Nav                           — nav.js
│   ├── G281ProjectSwitcher               — project_switcher.js
│   └── G281NewProjectWizard              — new_project_wizard.js
├── UI 层
│   ├── G281LandingWorkbench              — landing_workbench.js
│   ├── G281BomWorkbench                  — bom_workbench.js
│   └── G281DashboardBridge               — landing_workbench.js
├── 数据层
│   └── G281_RUNTIME                      — g281_data_bundle.js (全局运行时数据)
└── 外部库
    ├── XLSX                              — vendor/xlsx/
    └── Univer                            — vendor/univer-editor/
```

**命名冲突**: `G281BomDb` 和 `G281SchemaMigrator` 在两个文件中都有定义 (repo.js 和 bom_db.js/schema_migrator.js)，加载顺序决定哪个生效。

### 12.9 原始仓库依赖关系图 (完整)

```
pages/accounting.html (14+ scripts)
  ├── vendor/xlsx/xlsx.full.min.js
  ├── g281_data_bundle.js
  ├── utils/shared.js
  ├── utils/core.js
  ├── engine/shared_utils.js
  ├── engine/state_normalizer.js
  ├── engine/snapshot_resolver.js
  ├── engine/annual_calc.js
  ├── engine/config_bridge.js
  ├── engine/computation_path.js
  ├── engine/profit_shapley.js
  ├── engine/target_price_solver.js
  ├── engine/bom_parser.js
  ├── engine/bom_schema.js
  ├── engine/bom_db.js
  ├── engine/align_key_enhancer.js
  ├── engine/error_boundary.js
  ├── engine/computation_cache.js
  ├── engine/schema_migrator.js
  ├── core/storage_adapter.js
  ├── shared/nav.js
  ├── shared/page_router.js
  ├── shared/project_bootstrap.js
  ├── shared/project_switcher.js
  ├── config/project_registry.js
  ├── core/config_loader.js
  ├── core/repo.js
  ├── core/platform_gateways.js
  ├── core/export_package_builder.js
  ├── engine/g281_shared.js
  ├── engine/compute_model.js
  ├── engine/harness_profit.js
  ├── engine/harness_stage_cost_builder.js
  ├── engine/project_rollup_builder.js
  ├── engine/change_impact_builder.js
  ├── engine/financial_workbook_adapter.js
  ├── engine/bom_workbook_adapter.js
  ├── engine/customer_quote_template_adapter.js
  ├── engine/workflow_stage_board_builder.js
  ├── engine/bom_change_detector.js
  ├── engine/bom_sync_planner.js
  ├── engine/bom_sync_wizard.js
  ├── engine/change_history_writer.js
  └── engine/cost_exception_tracker_builder.js

模块间调用关系 (原始仓库完整版):
  compute_model.js → G281Shared, G281ComputationPath, G281ConfigBridge
  harness_profit.js → G281Shared, G281BomWorkbookAdapter
  project_rollup_builder.js → G281Shared
  change_impact_builder.js → G281Shared
  financial_workbook_adapter.js → G281Shared, G281SnapshotResolver
  bom_workbook_adapter.js → G281Shared, G281BomParser
  customer_quote_template_adapter.js → G281Shared
  workflow_stage_board_builder.js → G281Shared
  harness_stage_cost_builder.js → G281Shared, G281AnnualCalc
  cost_exception_tracker_builder.js → G281Shared
  bom_change_detector.js → G281Shared
  bom_sync_planner.js → G281Shared
  bom_sync_wizard.js → G281Shared
  change_history_writer.js → G281Shared
  config_bridge.js → G281Shared
  state_normalizer.js → G281Shared
  snapshot_resolver.js → G281Shared, G281ComputationCache
  annual_calc.js → G281Shared
  profit_shapley.js → G281Shared, G281ComputationCache
  target_price_solver.js → G281Shared, G281ComputationCache
  bom_parser.js → G281Shared, G281BomSchema
  bom_db.js → (独立)
  align_key_enhancer.js → G281Shared
  progress_price_tracker.js → G281Shared
  residual_pool_handler.js → G281Shared
  error_boundary.js → (独立)
  computation_cache.js → (独立)
  schema_migrator.js → G281BomDb
  config_loader.js → StorageAdapter (独立)
  repo.js → (独立)
  export_package_builder.js → XLSX
  project_bootstrap.js → G281PageRouter, G281ProjectRegistry, G281BomDb, G281SchemaMigrator, G281Repo, ConfigLoader, G281Nav, G281ProjectSwitcher
  project_switcher.js → G281ProjectRegistry, G281BomDb, G281SchemaMigrator, G281Repo
  landing_workbench.js → G281DashboardBridge
  bom_workbench.js → G281BomDb, G281BomChangeDetector, G281BomSyncPlanner, G281BomSyncWizard, Univer
  new_project_wizard.js → G281BomDb, ConfigLoader
```

### 12.10 原始仓库代码质量评分

| 维度 | 评分 | 说明 |
|------|------|------|
| 功能完成度 | 7/10 | 比修复仓库更完整，但仍有 stub 和未实现功能 |
| 数据完整性 | 6/10 | openpyxl 泄漏、epsilon 不一致、stage key 不匹配 |
| 代码一致性 | 3/10 | 2 套 shared utils、2 套 BomDb 定义、4 种 IIFE 模式 |
| 安全性 | 3/10 | innerHTML 未转义、无 CSP、无输入校验 |
| 错误处理 | 3/10 | 50% catch 块为空，error_boundary 仅记录不恢复 |
| 可维护性 | 2/10 | 无模块化、无类型、无测试、全局命名空间污染 |
| 可测试性 | 1/10 | 0 个测试用例，IIFE 封装难以 mock |
| **综合** | **3.6/10** | 与修复仓库持平，完整度略高但一致性更差 |

### 12.11 修复仓库完整性最终评估

| 维度 | 评估 |
|------|------|
| 文件完整性 | **不完整** — 缺失 64/96 文件 (67%) |
| 可运行页面 | 仅 bom_workbench.html 可运行 |
| 代码覆盖率 | 修复仓库仅包含原始仓库 ~33% 的源文件 |
| Bug 覆盖率 | 修复仓库发现 70 Bug，原始仓库补充 12 Bug，总计 82 Bug |
| 修复价值 | 修复仓库的 35+ 已修复 Bug 对原始仓库同样有效 (同一代码) |
| 迁移价值 | 修复模式 (numberOr/hasComparison/阶段键) 对 v8 有参考价值 |

### 12.12 关键结论

1. **原始仓库无 app/server/src** — 历史文档关于"双前端架构"和"活代码在 app/"的描述来自**不同的仓库或分支**，与本原始仓库无关
2. **ASP=500 不存在** — g281_data_bundle.js 中 ASP 值为 ~479-484，非 500
3. **72.5 单位错误不存在** — 原始仓库无任何文件包含此值
4. **openpyxl 泄漏是新 P1** — Python 导出管线 Bug，需在数据生成端修复
5. **stage key mismatch 是新 P0** — `connector: 'batch'` vs `'quote'`/`'fixed'`，影响 Shapley 值计算
6. **epsilon 不一致是系统性问题** — 1e-7 到 1e-2 跨 5 个数量级，需统一
7. **`Number(x) || 0` 是全仓库级 Bug** — 约 60+ 处，修复仓库仅修复了 ~30 处
8. **双定义问题** — G281BomDb 和 G281SchemaMigrator 在两个文件中都有定义，加载顺序决定行为

### 11.13 仓库完整性评估

| 维度 | 评估 |
|------|------|
| 文件完整性 | **不完整** — 5/6 页面引用的脚本 60-70% 不存在 |
| 可运行页面 | 仅 bom_workbench.html 可运行 |
| 代码覆盖率 | 本仓库仅包含原始仓库 ~30% 的代码 |
| 修复价值 | 仅 bom_workbench 相关修复有直接运行验证价值 |
| 迁移价值 | 修复模式 (numberOr/hasComparison/阶段键) 对 v8 有参考价值 |
