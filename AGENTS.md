# AGENTS.md — OMS Website

[旧静态官网](README.md)已于 2026-10-08 交接给 [OMS Web](../oms-web/AGENTS.md)。当前功能、[新闻](../oms-web/doc_md/production-maintenance.md#新闻与内容维护)与[真人验收](../oms-web/doc_md/production-maintenance.md#真人验收)由现站维护，不在旧站重复开发。

- **旧设计保全** 按[交接状态](doc_md/mainline/dev-progress.md#当前状态)和[原约束](doc_md/mainline/constraints.md)核对所需版本。保留真实资源、Git 历史与原工作区差异。旧源码变更按[静态检查](doc_md/mainline/verification.md#旧设计检查范围与可复跑方法)验收，纯文档修改只查受影响的入口与链接。
- **回退** 先查[现站同库回退](../oms-web/doc_md/production-maintenance.md#保留当前库的设计与源码回退)，核对当前数据、权限与路由兼容性。不得回灌旧库或执行本仓 `deploy` 钩子。
- **共享设施** 对照[运维边界](doc_md/other/constraints.md#共享运维边界)和[主页镜像](../homepage-website/doc_md/other/README.md)，变更前后双站核验并同步记录。跨仓修改从[网站工作区](../AGENTS.md)接续。

从[文档索引](doc_md/README.md)按需查历史，保留原日期和适用版本。修改前核对 HEAD、工作树状态与相关差异，按文件分工。只提交本次改动，按授权推送 `origin`。历史验证、当前兼容性和生产状态分别说明。
