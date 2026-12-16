# 运维与调研计划

## 当前OMS维护入口

2026-10-08 起由 OMS Web 发布官网、维护新闻和接收反馈。发布前核对[当前运行包、固定维护包与直接回退目标](../../../oms-web/doc_md/production-maintenance.md#当前来源与运行位置)。旧设计需要重新启用时，按[同库回退](../../../oms-web/doc_md/production-maintenance.md#保留当前库的设计与源码回退)核验兼容性，保留当前业务库。网页选谱交给桌面、账号与实机交分的剩余验证见[真人验收](../../../oms-web/doc_md/production-maintenance.md#真人验收)。

## 2026-10-04 社区发布后维护

[当时的静态社区](community-infrastructure-20261004.md)使用 schema2。保留旧源码和操作记录。维护现站时不执行旧整站发布钩子及 schema2、b520 回退步骤。

## 下一次发布

Homepage 独立发布，按[个人站发布与回退约定](../../../homepage-website/doc_md/other/constraints.md#homepage-发布与回退)执行。查 2026-09-09 的差异用[双站历史观察](changelog.md#2026-09-09-双站观察与版本差异)。共享设施操作按[运维约束](constraints.md#共享运维边界)执行。

## 后续维护

- 按[备份维护](../../../oms-web/doc_md/production-maintenance.md#日备份与-f-盘外取)核对数据库备份和全备的实际运行结果，每周外取并验证恢复材料。Linux 整机启动和 CDT 费用抵扣分别以启动记录、实际账单为准。
- 核对个人站 Llama 的恢复点时，先看全备清单是否包含转发服务、站点片段和历史密钥。比如 [12 月 15 日 06:08 的全备](../../../oms-web/doc_md/production-maintenance.md#2026-12-15-自动备份复核)早于当天的独立页和加密记录功能。恢复该版需另查[当晚的受限备份](changelog.md#2026-12-15-llama-网页聊天)，按[个人站说明](../../../homepage-website/scripts/qwen/README.md#修改和恢复)保留设备配对和浏览器历史密钥。聊天记录由各浏览器保存。
- 下次运维时核对 TLS 续期任务、证书安装和 BT Nginx 重载回调。[11 月 12 日迁移](shared-server-migration-20261112.md)核过续期配置，后续首页 HTTPS 可达只说明访问当时证书可用。
- 缓存、统计、素材或下载说明有具体需求时再做调研，采纳的结论写回所属项目。
