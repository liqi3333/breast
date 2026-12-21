# Breast TNM Tool v1.5.0 | 2026 指南同步 · 界面重构

**Release date / 发布日期:** 2026-12-21

This release redesigns the **desktop web interface** and synchronizes all treatment and follow-up content with **NCCN v4.2026, CSCO 2026, and ASCO 2026 risk-stratified surveillance** (JCO July 2026), plus an AJCC Version 9 preview notice.

本次版本对**桌面网页界面**进行全面重构，治疗与随访内容同步 **NCCN v4.2026、CSCO 2026 与 ASCO 2026 风险分层随访指南**（JCO 2026 年 7 月），并新增 AJCC 第 9 版预览提示。

## Highlights | 本版亮点

### Interface Redesign | 界面重构
- New design system: design tokens, refined cards, badges, and section styling
- One-click preset scenario chips for common clinical cases
- Collapse/expand all inputs, toast notifications, cleaner export settings modal

### 2026 Guideline Sync | 2026 指南同步
- Stage IV / metastatic regimen tables with cycles, incl. brain-mets and visceral-crisis pathways
- Post-neoadjuvant non-pCR / residual-disease escalation regimens (2026 update)
- Anti-HER2 / CDK4/6i intensification with strict monarchE/NATALEE eligibility (abemaciclib 2y, ribociclib 3y)
- TNBC immunotherapy stratified by PD-L1 CPS (≥10 vs 1-9, CSCO 2026/NMPA) and gBRCA status
- ESR1-mutant and PIK3CA/AKT1/PTEN-altered later-line options (oral SERD, elacestrant, etc.)

### Staging & Follow-up | 分期与随访
- AJCC Version 9 preview banner (effective Jan 1, 2027)
- Bidirectional c/p/yc/yp TNM prefix sync; invalid mixed prefixes prevented
- ER-low (1%-10%) alert; DCIS (Stage 0) management guidance
- ASCO 2026 risk-stratified surveillance intensity bands

## Download and Usage | 下载与使用

1. Download the EXE, desktop HTML, or mobile HTML assets from this release page
2. Open the desktop HTML directly in a browser, or visit the GitHub Pages desktop web version
3. Use the mobile HTML when a phone-friendly layout is preferred

1. 下载本页附件中的 EXE、桌面 HTML 或手机版 HTML
2. 桌面 HTML 可直接用浏览器打开，也可直接访问 GitHub Pages 在线桌面版
3. 需要手机友好布局时可使用手机版 HTML

## Notes | 注意事项

- The desktop web interface is the primary content update in this release; the mobile HTML is unchanged
- Windows EXE and mobile HTML are produced by the same automated release pipeline
- Medical content is for informational use only and does not replace diagnosis, pathology review, or formal clinical decision-making

- 本次以桌面网页界面更新为主，手机版 HTML 保持不变
- Windows EXE 与手机版 HTML 仍通过同一套自动发布流程提供
- 本项目内容仅供医学信息参考，不替代临床诊断、病理判断或正式治疗决策