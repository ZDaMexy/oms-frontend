# Frontend Mainline Progress

## 当前状态

2026-10-08 正式官网已由 [OMS Web](../../../oms-web/OMS.md) 接管，状态“已部署待验收”。本仓只保留旧静态设计、历史、原工作区差异与已验证兼容范围内的同库源码回退来源，退出当前功能开发。

当前运行、固定维护 / 回退与未完成真人路径只取 [原版站维护](../../../oms-web/doc_md/production-maintenance.md)，实际生产、恢复和失败证据取 [正式收尾](../../../oms-web/doc_md/production-deployment-20261007.md#正式发布与收尾)。本地视觉认可不关闭线上浏览器、下载入库、真实账号 / 密钥、OMS 对照或 P/C 门。

保全源码和协作文档推送到 `origin`；旧整站部署 hook 只保留历史。最近源码保全整理取 [2026-10-22](changelog.md#2026-10-22)，正式运行身份由 OMS Web 维护。

## 多来源 IR 实施

当前成绩与多来源证据维护于 [Dev Bridge IR 矩阵](../../../../oms-server/dev_bridge_md/doc_md/subline/oms-ir/dev-progress.md#多来源-ir-实施)，网页由 OMS Web 承载。旧页面的来源查询、密钥、浏览器和八资产结果仅适用于原日期 / 版本，完整记录见 [旧静态历史](changelog.md#旧静态站进展与计划归档)。

## 验证结论

2026-11-22 `node scripts/verify.mjs` 复核 16 页、524 个引用、4 份脚本及 4 份样式，导航、语法和 CSP 检查通过。依赖、生成下载和历史浏览器 / 恢复的适用证据分别取[本次记录](changelog.md#2026-11-22)及对应历史；生产可达性取[双站观察](../other/dev-progress.md#双站观察与证据日期)。

## 保留事项

- 保全本仓真实资源、Git 历史与原未提交差异，不执行旧整站部署 hook。
- 设计回退保留当前库；兼容性、配对路由与固定 helper 按现行 OMS Web 维护核对。
- 旧页面仅用于回退。回退文案如需陈述客户端能力，先核对[来源的适用版本](../../../../oms-server/oms_client_bridge_md/doc_md/mainline/dev-progress.md#风险与待确认)，再核对相应的发行包。

下一步见 [计划](dev-plan.md#当前最近任务)，历史见 [changelog](changelog.md)。
