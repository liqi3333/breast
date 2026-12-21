# Breast-TNM-Tool 更新日志 / Changelog

# v1.5.0 更新日志

更新日期：2026-12-21

对应文件：`Breast-TNM-Tool-1.5.0.html`

## 更新摘要

本版本为界面全面重构与 2026 指南同步版本：视觉系统重新设计（设计令牌、卡片、徽章、分节样式），治疗与随访内容同步 NCCN v4.2026、CSCO 2026（DESTINY-Breast05、INAVO120、TORCHLIGHT）及 ASCO 2026 风险分层随访指南（JCO 2026 年 7 月），并新增 AJCC 第 9 版预览提示。

## 主要改动

1. 界面重构
   - 全新设计系统：CSS 设计令牌（`:root` 变量）、卡片阴影、徽章与分节样式统一。
   - 新增预设场景（preset scenario chips），一键加载常见临床病例。
   - 输入区一键折叠/展开、Toast 操作提示、更整洁的打印与导出设置弹窗。

2. 2026 指南同步
   - IV 期/转移性核心方案与周期表格（2026 同步），覆盖脑转移、内脏危象路径。
   - 新辅助后 non-pCR/残余病灶强化方案（2026 更新）。
   - 抗 HER2 / CDK4/6i 靶向强化方案，严格遵循 monarchE/NATALEE 适用标准（阿贝西利 2 年、瑞波西利 3 年）。
   - TNBC 免疫治疗按 PD-L1 CPS 分层（≥10 与 1-9，依据 CSCO 2026/NMPA）及 gBRCA 状态。
   - ESR1 突变（内分泌/CDK4/6 经治）与 PIK3CA/AKT1/PTEN 改变经治后线选择（口服 SERD、elacestrant 等）。
   - 内分泌方案与疗程更新：基础 5 年，高危讨论延长至 7-10 年；骨保护（唑来膦酸/地舒单抗）提示。

3. 分期与规则改进
   - 新增 AJCC 乳腺癌 Version 9（2027 年 1 月 1 日生效）预览横幅。
   - c/p/yc/yp TNM 前缀双向自动联动，杜绝非法前后缀混搭。
   - ER 低表达（1%-10%）提醒：获益有限，仍可讨论。
   - DCIS（0 期）管理指引：不常规系统化疗，HR+ DCIS 内分泌治疗提示。
   - 手选 Luminal/TNBC 分型与 ER/PR/HER2 输入不一致时的警告。
   - 随访强度按 ASCO 2026 风险分层（低/中/高强度分档），含随访频率说明。

4. 导出与交互
   - Word/Excel/PDF 导出保留模块勾选；新增复制输出、重置默认。
   - 中英双语同步更新。

## 验证记录

- HTML 内 JavaScript 语法检查通过。
- 抽测核心分期逻辑（沿用 v1.4.x 验证用例）。

## 历史版本

# Breast-TNM-Tool 1.4.1-reviewed 更新日志

更新日期：2026-06-01

对应文件：`Breast-TNM-Tool-1.4.1-reviewed.html`

## 更新摘要

本版本基于 `Breast-TNM-Tool-1.4.0.html` 审查后另存，保留原 AJCC8 解剖分期和预后分期核心逻辑，重点补充事实审查说明、指南适用边界和 2024-2026 年乳腺癌治疗相关新适应证提示。

## 主要改动

1. 版本与审查标识
   - 页面标题和版本标签更新为 `v1.4.1 审查更新·双语解释版`。
   - 新增事实审查日期：`2026-06-01`。
   - 新增页面内“代码/事实审查摘要”，提示临床使用前需核对机构可访问的 NCCN/CSCO/ASCO 最新原文。

2. HER2-low / HER2-ultralow 边界修订
   - 明确 HER2-low / ultralow 是治疗选择标志物，不是 AJCC 分期变量。
   - 明确其不能替代 ASCO/CAP HER2 阳性/阴性判读。
   - 当 HER2 阳性同时选择 HER2-low / ultralow / 0 时，新增不一致警告。
   - 对转移性 HER2 阴性病例，提示记录 HER2-low / ultralow / 0 状态以辅助 ADC 选择。

3. 治疗事实更新
   - HR+/HER2-：保留 CDK4/6 抑制剂基础路径，补充 ribociclib 辅助强化相关提示。
   - ESR1 突变：补充 vepdegestrant 等新型 ER 降解剂方向。
   - HER2+：补充 T-DXd 在部分一线转移性、新辅助或残余病灶场景中的新版适应证提示，并强调 ILD/肺炎监测。
   - HER2-low / ultralow：补充 T-DXd 在 HR+/HER2-low 或 ultralow 经治晚期场景的提示。
   - HR+/HER2- 经治晚期：补充 dato-DXd 作为新 ADC 选择方向。
   - TNBC：补充 dato-DXd 在不适合/不符合 PD-1 或 PD-L1 治疗的转移性 TNBC 场景提示；PD-L1 未知时改为提示先补检测，而不是直接等同为免疫治疗不适用。

4. 药物池更新
   - 中文和英文药物池均新增 `datopotamab deruxtecan (dato-DXd)`。
   - 内分泌/ER 通路药物池新增 `vepdegestrant`。
   - 保留原有 T-DM1、T-DXd、sacituzumab govitecan、CDK4/6、PARP、PI3K/AKT 等药物提示。

5. 双语同步
   - 中文治疗建议和英文治疗建议同步更新关键新适应证提示。
   - 英文脚注同步更新事实审查日期和临床边界说明。

## 代码审查意见

1. 结构
   - 当前仍是单文件 HTML，CSS、分期核心、治疗规则、双语文案和导出逻辑集中在一个文件中。
   - 后续建议拆分为：`staging core`、`treatment rules`、`i18n text`、`export/print` 四个模块，降低维护成本。

2. 重复度
   - 中文和英文治疗推荐目前是两套相似逻辑，存在未来更新遗漏风险。
   - 后续建议用同一份结构化规则数据生成中英文输出。

3. 医学数据维护
   - AJCC 分期表逻辑较稳定，但治疗建议变化快，应持续记录“事实审查日期”。
   - NCCN、CSCO、ASCO、FDA 适应证更新应作为定期维护项。

4. 临床安全边界
   - 工具仍应定位为决策支持，不应输出剂量级处方。
   - 所有治疗建议需结合当地获批适应证、医保/可及性、患者合并症、器官功能、ECOG 和 MDT 讨论。

## 验证记录

已完成：

- 新文件已保存到原 HTML 同目录。
- HTML 内 JavaScript 语法检查通过。
- 抽测核心分期逻辑：
  - `T1a cN0 M0` 返回解剖分期 `IA`。
  - 同组合 HR+/HER2-/G1 返回 AJCC 临床预后分期 `IA`。
  - `M1` 返回 `IV`。

未完成：

- 未进行完整浏览器 UI 自动化截图回归。
- 未逐项人工核对 AJCC Table 8/9/10 全量组合。
- NCCN/CSCO 原文因访问权限限制，仍需由临床用户用机构账号复核最新版。

## 文件

- 原文件：`Breast-TNM-Tool-1.4.0.html`
- 新文件：`Breast-TNM-Tool-1.4.1-reviewed.html`
- 更新日志：`Breast-TNM-Tool-1.4.1-reviewed-CHANGELOG.md`
