# OMS Website Other Progress

现官网运行与回退取 [OMS Web 维护](../../../oms-web/doc_md/production-maintenance.md#当前来源与运行位置)，Shiro 当前来源和功能取 [Shiro 生产记录](../../../../Shiro-Agent/doc_md/mainline/production.md)。Homepage 内容和发布独立，线上身份见本页版本记录。

## 最新共享设施变更

12 月 16 日 21:45 CST，个人站为失效的网页链接接入[站内 404 页](changelog.md#2026-12-16-个人站改版与失效链接)。站点配置已备份，双站 HTTPS、HTTP 跳转和续期路径已复查。

12 月 15 日 20:59，个人站升级 [Llama 网页聊天](changelog.md#2026-12-15-llama-网页聊天)，增加本机加密记录、附件文字提取与模型参数设置。路径和登录方式沿用 [Llama 独立页面](changelog.md#2026-12-15-llama-独立页面)。备份、密钥保留和双站复查见本次发布记录。

共享主机、SSH 别名、运行位置和备份链沿 [11 月 12 日迁移镜像](shared-server-migration-20261112.md)。OMS 当前路由取现官网维护，新版 Shiro 的 Homepage 精确回调与私人 HTTPS 取 [11 月 1 日入口镜像](shiro-qq-webhook-20261101.md#2156-新版共享入口)。各版本如何切换按 [日期化运维索引](README.md) 追溯。

## 最新安全维护

最新已登记的共享主机安全维护为 [11 月 19 日镜像](shared-server-security-20261119.md)，覆盖 Nginx、OMS Web、Shiro 运行时和重启后 glibc。更早的内核与 MPTCP 措施取 [11 月 12 日镜像](shared-server-security-20261112.md)，现用 Python 与 PHP 来源分别沿 [11 月 1 日](shared-agent-security-20261101.md)和 [10 月 22 日](shared-security-maintenance-20261022.md)记录。

## 最新存储维护

OMS 发布前后的主机备份和 F 盘受限副本、切换后盘量以[当前运行包的切换收据](../../../oms-web/doc_md/production-maintenance.md#当前来源与运行位置)为准。定时备份与云端密文回读取[备份记录](../../../oms-web/doc_md/production-maintenance.md#日备份与-f-盘外取)。日志预算、冷迁出与历史对象定位见[存储镜像](shared-storage-offload-20261102.md)与[分层归档](../../../../oms-server/oms-backend/doc_md/other/netdisk-layout-20261017.md)。

[ECS CDT 升级](aliyun-backup-cost-20261017.md)已登记，实际抵扣仍待出账核对；新 Linux 整机启动及云端新范围解密也各有独立未完成门。上传 / 密文回读或 timer waiting 不能关闭这些门，Shiro 认知不进入追加式全备。

## 双站观察与证据日期

12 月 15 日 00:47 和 01:58 CST，OMS 目录与官网切换服务、网页缓存路径和 Nginx include。已备份配置，核过双站 HTTPS、证书指纹、HTTP 跳转、续期入口、业务服务与备份定时器。Homepage 正文摘要未变，本次未发布主页。见[来源修正](../../../oms-web/doc_md/production-maintenance.md#2026-12-15-谱面来源故障与身份核对)和[导航更新](../../../oms-web/doc_md/production-maintenance.md#2026-12-15-全站导航与脚本体积)。

当日 06:08 完成[加密全备](../../../oms-web/doc_md/production-maintenance.md#2026-12-15-自动备份复核)。07:50 [Shiro 查谱增量](../../../../Shiro-Agent/doc_md/mainline/production.md#2026-12-15-查谱增量发布)切换后，双站首页与配置台登录页仍为 200，Nginx 和 OMS 的进程未换。该次增量晚于当天备份。

12 月 15 日 19:49 CST，个人站与 OMS 官网首页均返回 HTTPS 200。OMS 仍运行 `1012fd3e12f8-946d6edce522`，Shiro 仍运行 `b243ebb`。四个域名与 OMS 健康地址的检查范围见[11 月 19 日镜像](shared-server-security-20261119.md)。历史公开文件见[11 月 22 日记录](changelog.md#2026-11-22-双站只读复核)，续期与回调见[维护计划](dev-plan.md#后续维护)。

## 本地与生产版本

个人站的现行版、直接回退点和本机保留包从[个人站运行版本](../../../homepage-website/doc_md/other/dev-progress.md#本地与生产版本)查询。12 月 16 日 21:43 CST 发布的 `8318542` 是 12 月 22 日六次发布前的版本，当时未发布 OMS 官网。

12 月 15 日 20:59 CST 核到 Homepage 部署裸仓 `main` 为 `38ca8a7`。页面和转发服务见[个人站运行版本](../../../homepage-website/doc_md/other/dev-progress.md#本地与生产版本)。Llama 的 Nginx 片段只属于个人站。OMS 网站的运行和同库回退仍按[现站维护](../../../oms-web/doc_md/production-maintenance.md#当前来源与运行位置)执行。

## 运行约定与历史

部署、SSH、Nginx 与续期边界见 [constraints](constraints.md)。设施证据按日期从 [other 索引](README.md)读取，旧状态取[运维历史](changelog.md)，总工作区文档同步沿 [Dev Bridge 历史](../../../../oms-server/dev_bridge_md/doc_md/mainline/changelog.md)。
