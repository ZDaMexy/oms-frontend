# Frontend Other Changelog

## 2026-12-16 个人站改版与失效链接

上海时间 21:43，Homepage 部署钩子发布 `8318542`。原版本 `38ca8a7` 的 210 个静态文件已在本机逐个比对 SHA-256。新版 236 个文件与本地构建一致。示范文章已删除，RSS 无条目，站点地图只含首页、博客和关于。

21:45，旧链接已返回 404，但只显示 Nginx 默认页。备份个人站配置到服务器 root 专用目录 `/var/backups/zdamexy-homepage/pages-before-20261216-2146/zdamexy.work.conf`，在本站普通网页和原有 HTML 等文档规则内接入 `error_page 404 /404.html`。BT Nginx 检查通过后重载。旧文章目录及其 `index.html` 均返回 404，正文与本站 `404.html` 一致。改配置前后双站 HTTPS 首页均为 200，各自的正文摘要与证书指纹未变。HTTP 首页均 301 到 HTTPS，缺失的 HTTP 续期文件均返回 404，未执行续期。OMS 站点配置、个人站转发片段和 Nginx 主进程未变。

回退页面时按[个人站发布与回退约定](../../../homepage-website/doc_md/other/constraints.md#homepage-发布与回退)恢复受影响的源码与依赖，保留已清空的文章目录。旧版没有定制 404 页，若恢复该版，同时对照上述备份撤销本站新增的两处错误页映射，检查配置、重载并复核双站。已在本地用旧版源码与当前空文章目录完成独立安装和验证，未执行线上回退。

## 2026-12-15 Llama 网页聊天

上海时间 20:57 在 root 专用目录 `/var/backups/zdamexy-homepage/llama-webchat-before-20261215-2057/` 保全 `687807a` 静态文件、站点配置、转发程序、服务单元及原凭据。20:59 通过个人站部署钩子发布 `38ca8a7`，入口和登录方式沿用 [Llama 独立页面](#2026-12-15-llama-独立页面)。更新 Windows 连接程序和 `zdamexy-qwen`，接入限定的生成参数和本机加密记录。个人站 Nginx 专属片段仅放行同源 PDF 解析 worker，通过 BT Nginx 配置检查后重载。

密码校验与设备配对未变。服务器增加独立的浏览器历史密钥，凭据文件限 root 0600，含新密钥的副本为上述受限目录的 `digests-preserve-history.json`。浏览器保存加密记录，服务不保存聊天内容。转发服务重启使原网页会话失效。按[维护说明](../../../homepage-website/scripts/qwen/README.md#修改和恢复)回退，保留现行登录、设备和历史密钥，直接恢复升级前的凭据会导致浏览器旧记录无法解密。

20:57 与 20:59 双站 HTTPS 首页均返回 200，首页内容摘要、证书指纹和两个站点主配置均未变。HTTP 首页均跳转到 HTTPS，缺失的 HTTP 续期文件均为 404，未执行续期。Nginx、OMS IR、目录、OMS Web、Shiro 主进程保持不变。个人站静态页、脚本、RSS 和两份站点地图与本地构建相同。旧页面及旧接口仍为 404，匿名会话无法读取历史密钥或发起对话。

## 2026-12-15 Llama 独立页面

上海时间 20:22，个人站原版本 `243431c` 的静态文件、站点配置、转发脚本和配对校验资料已保全在 root 专用的 `/var/backups/zdamexy-homepage/llama-before-20261215-2022/`。20:26 通过部署钩子发布 `687807a`。只更新个人站专用 Nginx 片段，通过 BT Nginx 配置检查后重载。转发服务 `zdamexy-qwen` 已随新密码校验配置重启，旧登录会话失效。

个人站取消首页入口，独立页面为 `/llama/`，接口和设备连接统一使用 `/llama/api/`。旧页面 `/chat/` 和旧状态接口已返回 404。浏览器只需输入个人密码，会话 Cookie 限定新接口路径。电脑继续凭独立设备密钥主动连接，服务仍只监听回环。恢复时保留新密码和设备配对，并同步页面、Nginx、转发程序及 Windows 连接程序的路径，见[维护说明](../../../homepage-website/scripts/qwen/README.md#修改和恢复)。

20:21 和 20:28 核对两站，首页均为 HTTPS 200、证书指纹未变，HTTP 首页均跳转至 HTTPS。缺失的 HTTP 续期文件均为 404，未执行续期。两个站点的主配置文件、OMS 首页摘要及 Nginx、OMS IR、目录、OMS Web、Shiro 主进程保持不变。个人站主要页面、RSS、两份站点地图与本地构建一致，独立页设置 `noindex, nofollow`，站点地图未列出。

## 2026-12-15 个人站私人对话

上海时间 19:43，在 `/var/backups/zdamexy-homepage/qwen-before-20261215-1943/` 保全个人站原版本 `7d71c1f`、静态文件和站点配置。19:46 经 Homepage 部署钩子发布 `243431c`，19:47 通过 BT Nginx 配置检查并重载。个人站站点配置只增加 `/etc/zdamexy-qwen/qwen.nginx.conf` 引用。`/chat/` 提供验证页面，`/api/qwen/` 交给只监听 `127.0.0.1:18841` 的独立服务 `zdamexy-qwen`。电脑主动连接网站，公网无法直连模型管理接口。

变更前与 19:54 复查时，两个首页均为 HTTPS 200，证书校验通过且指纹未变。HTTP 首页均跳转到 HTTPS，两个域名下不存在的 HTTP 续期文件均返回 404，未执行续期。个人站首页和对话页与发布文件一致。OMS 首页和站点配置摘要未变。Nginx、OMS IR、目录、OMS Web 与 Shiro 的主进程均未更换。

停用或回退先核对后续差异，只撤本站新增引用，按[运维边界](constraints.md#共享运维边界)检查、重载并验证双站。静态页、独立服务和电脑连接程序分别按[个人站维护说明](../../../homepage-website/scripts/qwen/README.md#修改和恢复)处理。此次变更晚于当日 06:08 全备，恢复时需另行核对这部分配置和配对状态。

## 2026-11-22 双站只读复核

上海时间 18:48 左右，通过既有 SSH 别名读取 Homepage 部署裸仓 `main` 为 `7d71c1f`，OMS current 为 `909f8ff7d4de-c26b894f9f53`，Shiro current 为 `0d7d8dd`，与各自已登记的发布记录一致。BT Nginx 为 1.30.7，Nginx、OMS IR、目录、OMS Web 和 Shiro 服务均为 active。Homepage、OMS 两首页及 Shiro 登录页 HTTPS GET 均为 200，TLS 校验正常；Homepage 公网首页与实际网站根 `index.html` 的 SHA-256 比对一致。

这次只读核对不执行部署、重载或续期。登录后、真实玩家路径、协议专项、备份和恢复继续按各自原证据。11 月 19 日安全维护及其完整范围取 [原镜像](shared-server-security-20261119.md)。

## 2026-11-12 共享主机安全体检与补丁

体检确认应用层关键组件已在近期安全修复版（PHP 8.5.12、Nginx 1.30.6、系统 OpenSSL/OpenSSH backport、Laravel 13.35.0）。实施内核 6.8.0-147→149（修 CVE-2026-98432 CVSS 9.8）、关闭并持久化 MPTCP、Node 22.23.5 及 glib/krb5/sqlite/snapd 等 apt 安全更新，重启约 15 秒恢复并全面验证；修复迁移遗留的 shiro-agent 自启。intel-microcode/cloud-init 沿用既有 hold，BT 面板未动。当前状态与待办（Shiro 内置 Node 24.22.3、BT 面板评估）取[本次镜像](shared-server-security-20261112.md)；应用身份与真人门不变。

## 2026-11-12 共享主机整机迁移

共享主机从旧 ECS `39.105.55.78`（2026-11-21 到期）整机迁移到新 ECS `47.95.29.3`（99 计划 1 年，2027-11-12 到期），同 VPC 内网同步。镜像克隆 + 安静窗口最终 rsync + SSH 端口隧道过渡 + DNS 四记录切换，写入冻结约 70 秒，用户真人验收（三站 + QQ）通过，旧机停止、数据零丢失。当前 IP / SSH 别名 / 运行位置 / 备份链与数据安全取[迁移镜像](shared-server-migration-20261112.md)；应用身份、网站内容与真人门不变，未改应用代码或 TLS 续期配置。

## 2026-11-05 共享设施文档现状复核

修正页首已记 11 月 4 日发布、正文却仍称最近应用为 10 月 11 日 / 双站检查为 11 月 1 日的冲突；当前备份与盘账指向 11 月 4 日收据，早期停点退出现状。两边镜像同次同步，Homepage 内容 / 页面未发布，旧 OMS Website 仍只保全 / 回退。上轮完整正文保留于[固定提交](https://github.com/ZDaMexy/oms-frontend/blob/d6e52ef0c718a8c36dd805a28b62ff671998cd25/doc_md/other/dev-progress.md)，不删除原历史证据。

本轮仅文档，没有 SSH、Nginx / TLS 修改、网站构建或部署；既有双站 HTTP 不记作本轮重跑。基线和实际检查取[统一审查](../../../../oms-server/dev_bridge_md/doc_md/mainline/changelog.md#2026-11-05-全工作区进度与文档记忆审查)。

## 2026-11-02 存储清理与百度冷归档

历史发布、旧运行时和维护原件在完整云端校验后迁出，阿里云本机客户端与旧工具退役；用户确认暂停云端计划并保留已有恢复点。系统 / OMS journal 预算接续为 128 / 32 MiB、14 天，网站发布链与应用版本保持。盘账、当前目录及恢复边界通过[本轮镜像](shared-storage-offload-20261102.md)指向 OMS Web 权威，不刷新旧业务或异机恢复验收。

## 2026-11-01 Shiro 新版入口与私人配置 TLS

21:56～22:05 CST，新 Shiro 服务与 Homepage exact 回调已激活，新增 `shiro.zdamexy.work` 私人配置 vhost、Let’s Encrypt 证书及既有 ACME 续期安装记录。变更前保全、BT 检查/reload、双站 200、原服务和公网协议健康取[共享镜像](shiro-qq-webhook-20261101.md#2156-新版共享入口)。旧服务/旧 snapshot timer 保持停用；未发布网站内容、修改 OMS 数据或提升真人门。开发及资源专项留本机，服务器只接生产产物；当前 Bot 来源和人工绑定修复只归 Shiro。

## 2026-11-01 共享运行时与安全增量

续记 06:35～06:37 CST：新全备同一 worker 成功完成，42 roots 实际展开 49 对象及 catalog；新增 / 变化密文完整下载核 SHA，未变化对象 metadata probe 复用。维护重启用新 boot ID 与业务 / 双站 / health / 隔离有限检查确认，四 timer waiting，短 startup 资源样本不签长期性能。本地 Web npm 修复已提交 `7000b90625` 未部署、484 assets SHA 不变；主源触发条件与剩余云端 age 解密 / 异机、真人、两 CVE 范围沿 [设施镜像](shared-agent-security-20261101.md)只取 OMS Web。下段保留此前各时点的未完成范围。

续记 06:29 CST：旧面板历史目录在 F 逐普通文件及完整归档成员核验后退役，自有 transport archive 同步删除，受限 F 保全件保持。进程 / FD 无引用、现行 full plan 无该路径，双站 / health / Nginx / 面板和服务 PID 基线保持；磁盘净观察含并行全备影响，准确指纹及边界沿 [镜像](shared-agent-security-20261101.md)只取 OMS Web。新全备与整机重启仍待最终收据，未发布网站资产。

续记 05:43～05:57 CST：Shiro v0.2 `4dc8422` 已切换，独立快照与同机新目录恢复通过，准确业务范围只取 Shiro。Backend `1de5eab` 已推送，真实 age 组合回归 108 passed / 1 条既有提示；备份工具 `d9a42ff093e1799d` 与新 plan 已上线，旧 `f7b8b9b0a39b7971` 保留。42 roots 预期展开 49 对象，真实全备 MainPID 146489 仍运行、timer 已恢复；全备完成、age 解密 / 异机启动、旧面板清理及重启尚未签收。权威收据沿 [设施镜像](shared-agent-security-20261101.md#current-release-backup)引用 OMS Web；下段保留 05:07～05:25 及 04:57 原时段范围。

续记 05:07～05:25 CST：SSH / UFW 已取得独立新会话及精确规则收据，特定 bwrap profile 保持全局限制；真实服务用户 Linux 定向验证通过，BT 两包补修与正常协议 / 双站检查通过，首次 TLS-only 面板 HTTP 探错保留。源码 guard 误判 OpenSSL tuple 的失败与修正另有证据；这些设施事实统一沿 [镜像](shared-agent-security-20261101.md)引用 OMS Web。正式 Bot 切换、独立状态备份、全备恢复和维护重启尚待，未把定向缓解写成内核已修复。下段保留 04:57 阶段原范围。

OMS / 固定 helper 切换 Python 3.12.16，BT 切换 Python 3.13.18，并修复源模板覆盖已加固 init 的根因；新鲜备份 F 验证、同库和包版本保持、三 timer 恢复及双站有限检查取 [设施镜像](shared-agent-security-20261101.md)。已停用空 Docker / containerd / multipath 服务，主机包更新和 Nginx 源树完整保全后退役有独立收据。新 full plan roots 尚未新全备 / 恢复签收，系统上游项、后续 SSH / UFW、Bot 与重启待实际结果；原网站内容、TLS 续期和 OMS 真人门不提升。下方 03:18 首期 QQ 回调保留原证据。

## 2026-11-01 Shiro 官方 QQ 独立回调

新增独立 `shiro-bot.service` 与 Homepage exact `/shiro-qq/webhook`，经 BT Nginx 检查和重载后完成公网受控回调验证；首轮旧 worker 404 与后续通过结果均保留于 [设施镜像](shiro-qq-webhook-20261101.md)。两站根页变更前后均 200，既有 Nginx / OMS 服务保持 active，原恢复预留保持；未发布网站内容、变更 TLS / OMS 阶段或扩展现有备份任务。机器人控制台、真人收发和后续恢复只归 Shiro，不将本次 HTTPS 读取记为续期重验。

## 2026-10-22 安全维护后的文档一致性复核

双站共享设施当前入口接续 10 月 22 日安全维护，旧 PHP / Python、10 月 17 日备份数量和盘账保留原日期；Homepage 安全部署 `7d71c1f` 与后续本地源码分开。镜像与全仓审查 / 检查范围取[统一收据](../../../../oms-server/dev_bridge_md/doc_md/mainline/changelog.md#2026-10-22-全工作区进度与文档记忆同步)，本次没有新生产连接、共享配置修改或部署，不刷新 CDT 抵扣、完整容量或 Linux 整机恢复门。

## 2026-10-17 备份文档与清理收尾同步

同步当前完整恢复材料与分层归档入口，旧工具和首版数据库范围转入历史；用户已删除F失败解包副本，`False`反馈及本地只读确认使该待办关闭。CDT暂无计量数据只保留首次观察含义，实际抵扣及Linux整机启动仍待；双站镜像 / 秘密加密边界一致。本次只改文档，没有生产连接、配置变更或Homepage内容发布，检查范围及原有工作保全取[统一收据](../../../../oms-server/dev_bridge_md/doc_md/mainline/changelog.md#2026-10-17-备份专项进度与文档记忆同步)。

## 2026-10-17 网盘目录归档

完成[网盘分层归档](../../../../oms-server/oms-backend/doc_md/other/netdisk-layout-20261017.md)，旧文件46个保留名称/ID及指纹归位，新备份按日期/类别/版本保存并提供可读说明。旧目录实际下载解密与33引用probe、新数据库恢复、新完整目录变化对象取回通过；413项软件通过。三PID、HTTP、本地备份指纹与双站保持；旧维护工具及暂存定向清理，F失败副本按用户要求仅提供pwsh由本人执行。

## 2026-10-17 CDT与全量恢复材料

用户授权后完成[ECS CDT升级](aliyun-backup-cost-20261017.md)和[全量恢复材料备份](../../../../oms-server/oms-backend/doc_md/other/full-backup-20261017.md)。33个数据对象及总目录真实云端/F盘逐文件验证通过，每日full timer启用；第二轮复用28对象、变化对象另存并取回，14份业务快照新空恢复及BT配置数据库检查通过。当前HTTP、三PID、原本地备份指纹与Homepage内容保持，双站/API/health正常；清理服务器旧工具及临时密文。Windows专用恢复父目录启用NTFS大小写敏感；F盘失败解包清理被自动审批拦截后保留，未绕过。北京计量仍暂无数据，实际抵扣待出账，不提升原真人、完整容量或新Linux启动恢复门。

## 2026-10-17 OMS独立加密备份维护

完成[独立工具、本人授权与真实云端验证](oms-netdisk-backup-20261017.md)。原HTTP、本地备份、Nginx/TLS和Homepage内容保持；首次API批量12/-9修复后上传/下载及本机解密数据库验证通过，timer已启用。最新36项、初次失败及实际边界只取Backend唯一记录，整机灾备与原真人门不提升。

## 2026-10-16 OMS闲置材料清理

用户授权后完成[存储退役与双站镜像](oms-storage-cleanup-20261016.md)，完整保全后清理历史工作区/旧定义，正式服务、业务库和恢复预留保持；没有Homepage内容发布或Nginx/TLS改动。回放及百度网盘只有候选评估，不提升现有能力或真人/发行门。

## 2026-10-13 文档记忆一致性复核

双站运维计划的版本链接改为当前边界与 2026-09-09 历史入口，避免将已更新章节误称仅保存旧观察。12 对日期化设施镜像的共同事实一致，原证据日期保持；没有修改共享配置、核对生产或重验 TLS 续期。工作区范围与验收取 [统一收据](../../../../oms-server/dev_bridge_md/doc_md/mainline/changelog.md#2026-10-13-专项进度与文档记忆一致性复核)。

## 2026-10-12

- 本地核对两站 12 对日期化共享设施镜像：9 对在 LF 归一后完全一致，另 3 对只含产品视角或相对链接差异，共同设施事实一致。当前运维进展归一所属主线链接后正文一致；未访问服务器或请求公开站点。
- 运维索引先列约束、状态与现行 OMS 维护，再列日期证据；共享运维约束与 2026-10-04 历史社区边界分开，现官网采纳结论归 OMS Web。当前进展将“本轮 / 此次”明确为 2026-10-11 发布，本次文档审查不刷新生产、证书或续期日期。
- 保留 Homepage 独立发布链与未复核生产水位，所有日期化发布记录及既有历史原文继续保全；没有改共享配置、网站内容或生产状态。全局文档验收由 Dev Bridge 统一记录。

## 2026-10-11：OMS原生服务共享配套

2026-10-11 16:34:47 CST五件OMS绑定 / 新内容exact位置已实际上线，三服务同库往返、双站 / 完整公开资源、90秒有限共载与固定helper两新鲜备份通过；准确清理与空间只取[镜像](oms-native-services-20261011.md)。Homepage内容 / TLS / ACME保留，OMS真人、P-C与客户端发行门未提升；前一网络轮 / 旧运行恢复保持原证据日期。本轮只选择OMS仓增量，Homepage镜像保留本地、不提交其原改动。

## 2026-10-11（网络应用发布与清理）

用户明确要求部署 / 清理后，OMS三服务新→直接上一版→新同库往返、90秒有限访问、公开字节与准确固定helper前后备份通过；共享gzip保持、Homepage产品内容保持，必要runtime / 回退 / 日备份保留，仅清核验F完整副本的incoming重复上传包。完整事实与失败只取[镜像](oms-network-readonly-20261011.md)，原文档 / 本地镜像治理与生产证据区分，旧持续 / 恢复 / 真人日期不提升。

## 2026-10-11

- 只读核对两站 10 对带日期的共享设施镜像：8 对字节一致，另 2 对仅产品视角与相对链接不同，共同设施结论一致；没有访问服务器或重新请求公开站点。
- 将已记录的最近双站 HTTP / 资源与 TLS 日期纠正为 2026-10-09 成绩页发布，静态 ACME 路径仍保留 2026-10-08、服务器 / 权属 / 证书元信息仍保留 2026-09-09，均不提升为本轮生产或续期验收。
- 2026-10-08～09 发布摘要按原日期归入下方历史，当前计划不再硬写旧 B879/B0 运行身份；当前来源和回退统一引用 OMS Web 维护。没有修改 Nginx、TLS、日志配置或发布 Homepage 本地内容。
- 两仓 `git diff --check` 通过；迁移摘要除标题层次外与开工原文一致，既有 changelog 原文完整保留，两站当前进展正文在对应主线入口路径归一后完全一致。全局文档验收统一由 Dev Bridge 记录。

## 2026-10-09 OMS 发布摘要（历史）

以下摘要于 2026-10-11 从运维进展迁入，证据仍属 2026-10-08～09；其中“当前”“本轮”均指原发布时点。仅调整标题层次，原日期、版本、失败与真人限制保留；现行来源和维护只取 [OMS Web](../../../oms-web/doc_md/production-maintenance.md)。

### 2026-10-09 成绩页发布记录（22:17）

OMSIR已发布实际客户端并列 /旧库标记与EX /ACC /判定 /Mod。当前主IR /网页绑定、模板路由、两对备份、双站与有限预算取[本轮镜像](oms-score-display-20261009.md)，准确来源 /同库回退与未完成真人取[现行维护](../../../oms-web/doc_md/production-maintenance.md)。本地实际桌面 /390窄屏已核，生产取景单次25秒超时；Homepage本地内容没有发布。旧同日普通LR2IR来源方案及原证据取[早先镜像](oms-lr2ir-source-20261009.md)。

### 2026-10-09 排行榜展示发布记录（17:24）

OMS成绩来源、谱面 / 玩家榜和个人成绩页已发布审改。当前共享绑定、双站 / 完整备份、历史运行包F保全和新增预算取[本轮镜像](oms-ranking-layout-20261009.md)，准确版本 / 回退只取[现行维护](../../../oms-web/doc_md/production-maintenance.md)。公开成绩前后一致，本地桌面与此前有效窄屏图片已取得；线上取景20秒超时，真人门继续待验收。Homepage本地内容没有随本轮发布。

### 2026-10-09 表内等级发布记录（15:03）

OMS谱面榜已发布表内等级选择，当前共享配置、双站 / 完整备份及预算取[本轮镜像](oms-table-levels-20261009.md)，准确版本 / 回退只取[现行维护](../../../oms-web/doc_md/production-maintenance.md)。本地桌面与公网检查通过，窄屏工具未生效、线上浏览器仍超时，真人门继续待验收；Homepage本地内容没有随本轮发布。

### 2026-10-09 难度表浏览记录（14:07）

OMS 难度表浏览已发布，新增共享配置绑定、双站 / 完整备份、有限读取与当前盘账取[共享镜像](oms-bms-tables-20261009.md)。准确当前来源和回退只取[现行维护](../../../oms-web/doc_md/production-maintenance.md)；网页元数据来源不提升客户端事实，Homepage本地内容没有随本轮上线。下方文案轮和2026-10-08接续保留各自日期，真人门继续待验收。

### 2026-10-09 文案审改记录

OMS 文案与阅读体验审改已发布，本轮双站 HTTPS、资源与完整备份核对取[共享镜像](oms-web-copy-review-20261009.md)。准确运行身份、回退和待验收范围只取[现行维护](../../../oms-web/doc_md/production-maintenance.md)；下方2026-10-08接续与更早观察保持历史日期，Homepage本地内容没有随本轮发布。

### 2026-10-08 原版接续记录

原版OMS官网已由 [OMS Web](../../../oms-web/OMS.md) 接管，HTTP / 页面运行包为 `b879e4233818-b0feceae22e4` / schema3，状态“已部署待验收”。固定维护来源为D1/22b，旧设计同库回退目标为D1/e6；完整身份与现行步骤只取[原版站维护](../../../oms-web/doc_md/production-maintenance.md)，共享接续取[镜像记录](shared-journal-budget-20261008.md)。

Homepage内容发布仍独立；原版上线不代表个人主页工作区改动已发布。系统日志原件完整F保全及合计512 MiB配置已有实际记录，线上真人浏览器、下载 / 账号 / OMS与P/C未因此关闭。下方旧观察保留原日期，不代表当前源码或刷新TLS实际续期验收。

## 2026-10-09（进度与历史观察职责复核）

- 与 Homepage 镜像整理证据日期；九月服务器 / 证书和旧部署差异原文归入下方历史，当前页只摘要并引用，保留原版本入口。
- 双站公开核验引用 2026-10-08 正式发布，未重新请求生产、查询证书或执行续期；旧设计继续保全 / 回退，旧观察不作为现站发布依据。治理结果统一见[七项目复核](../../../../oms-server/dev_bridge_md/doc_md/mainline/changelog.md#2026-10-09-七项目进度与记忆复核)。

## 2026-10-04（社区门户与共享设施）

- OMS 门户和社区已按不可变 release 上线；原 Homepage 内容与 TLS 正常，未触发个人主页部署。
- 记录两次激活、原 include 备份、schema 2、最终公网页面 / 手机只读验收及一致备份外取，详细事实见 [发布记录](community-infrastructure-20261004.md)。
- 保留首轮旧锚点和隔离探针失败及有效修复；没有公开测试帖、Windows 客户端发行包或证书续期重验。

## 2026-10-03（只读容量观察）

- 后续将用户截图确认的实例型号、2 vCPU / 2 GiB 与公网峰值 100 Mbps / 按流量计费镜像补存；不刷新实测日期或部署验收。
- 在两站 other 镜像保存 [共享主机容量观察](README.md#2026-10-03-共享主机容量观察) 与测量来源；没有配置、部署或网站代码变化，不提升历史网站验收。

## 2026-09-09（文档健康度整理）

- 将线上观察固定到原核验时点，当前进展只保留最近证据和版本差异，部署边界引用 constraints，历史完成项不再重复驻留进展。双站镜像事实未改变，没有重新执行生产验证。

## 2026-09-09 双站观察与版本差异

以下原文于 2026-10-09 从运维进展迁入；其中“当前”“本地”“生产”均指 2026-09-09 的观察，不代表迁移后版本、当前证书或续期任务已重验。原日期、差异及限制保留。

### 双站核验原文

2026-09-09 01:10（UTC+8）通过公网请求和 `ssh zdamexy-srv` 只读核对，未修改服务器或触发部署。以下为两站共同的观察记录，另一站 other 保持镜像。

| 项目 | 该次证据 |
| --- | --- |
| DNS 与访问 | 2026-09-09 01:10（UTC+8），两域名 A 记录均为 `39.105.55.78`；HTTP 均 301 跳同域 HTTPS，HTTPS 首页均 200，系统 TLS 证书校验通过。 |
| 服务器 | `/etc/os-release` 为 Ubuntu 24.04.4 LTS；`/www/server/nginx/sbin/nginx -v` 为 Nginx 1.28.3。 |
| 网站根权属 | `/www/wwwroot/zdamexy.work` 与 `/www/wwwroot/oms` 均为 `www:www`。 |
| 当前证书文件 | 两个站点 `fullchain.pem` 均由 ZeroSSL ECC DV SSL CA 2 签发，有效期为 2026-08-18 00:00:00 至 2026-11-16 23:59:59（UTC）。仅读取公开证书元信息，未读取私钥。 |
| 复核范围 | 已查当前可达性、已安装证书、部署裸仓 main 与公开资源；该次未执行 post-receive、续期任务、Nginx reload 或生产浏览器矩阵，不能据此宣称完整发布/续期链路已重新验收。 |

### 本地与生产版本原文

本节仅保存2026-09-09的本地 / 部署观察；其中“本地”“生产”和未发布差异都指当次，不能用旧HEAD或裸仓水位判断当前原版站或Homepage发布。

- 本地 main 为 `5215e3b9d180a5572aaa631a58a38a2af852c0c4`；生产部署裸仓 `/www/wwwroot/oms.git` 的 main 为 `e8b764bcbbc9a7c25c330f5a6b144692bb374dd5`。本地 HEAD 比部署提交多 2 个文档/协作基线提交，另有尚未提交的页面与脚本修改。
- 生产 `index.html`、`assets/scripts/site.js`、`assets/scripts/i18n.js`、`assets/styles/site.css` 与部署 main 的工作树比较无差异；当前本地工作区没有同步到生产。
- 公网资源标记仍为 `20260602-19`，本地为 `20260909-1`。线上 HTML、i18n 与 site.js 不同于本地；`chart-lost.js` 和 site.css 字节一致。此前 Hero/社区状态口径和 2026-09-09 本地协作优化的播放修复不能记为已上线。
- 生产 `index.html` 文件最后修改时间为 2026-06-03 13:24:20（UTC+8），与公网 Last-Modified 对应；资源标记及文件时间均不替代发布日志。
- 该次只读审查不触发提交、push 或部署。后续发布安排见 [计划](dev-plan.md)；直接 push 当前 HEAD 不会包含未提交修复。

## 2026-09-09（实际项目进度审查）

- 只读核对双站 DNS、HTTP 跳转、HTTPS、公开资源、服务器版本、站点权属、公开证书有效期及部署裸仓 main。
- 将本地工作区、已提交 HEAD 与生产发布拆开记录；确认本轮前的本地修改尚未上线，该次证据见 [当次观察](#2026-09-09-双站观察与版本差异)。
- 同步两站共享设施观察记录，保留历史部署和续期结论；本轮未变更生产配置、触发发布或续期。

## 2026-08-09

- OMS 官网本地仓库迁入 `F:\zdamexy.work\oms-website`；Git 远端与生产部署目标不变。
- 网站工作区进一步并入 `F:\zdamexy-workspace\websites`，OMS Website 最终本地路径为 `F:\zdamexy-workspace\websites\oms-website`；线上部署链路不变。
- 将生产部署、SSH、BT Nginx 和双站回归约束从协作入口下沉到 `other/` 五文档。
- 公网复核：`https://oms.zdamexy.work` 与 `https://zdamexy.work` 均返回 HTTP 200，解析到 `39.105.55.78`。
- 与 Homepage `doc_md/other/` 建立双向索引，明确共享服务器事实采用两项目镜像记录并要求同步更新。

## 2026-06-03

- 部署服务器启用 HTTPS（oms.zdamexy.work + zdamexy.work/www 两站）：装 `acme.sh`（`/root/.acme.sh`，cron 每天 6:30 自动续期），签 **ZeroSSL ECC DV** 证书。当时 Let's Encrypt 生产环境异常（newAccount/newOrder 后立即 `accountDoesNotExist` / authz 404，staging 正常），默认 CA 虽设 LE 但实际 fallback 到 ZeroSSL 才签出。
- 证书装于 `/www/server/panel/vhost/cert/{oms.zdamexy.work,zdamexy.work}/{fullchain.pem,privkey.pem}`，`--install-cert --reloadcmd "/etc/init.d/nginx reload"`；下次续期约 2026-08-19，已 `--renew --force` 端到端实测通过。
- 两站 vhost（`39.105.55.78.conf` / `zdamexy.work.conf`）改为同 server 块 `listen 80; listen 443 ssl; http2 on;` + 证书；**域名 HTTP 301→HTTPS，裸 IP 与 `/.well-known/` 保持 HTTP**（IP 供 Host 测试、well-known 供续期 HTTP-01）。改前已备份 `*.conf.bak-pre-https-<时间戳>`。
- 备案/公网：截至本日两域名走公网 HTTP/HTTPS 均正常返回真实站点，未再观察到阿里云未备案 403 注入（5-26 时仍打不开）。
- 外部验证：`https://oms.zdamexy.work`、`https://zdamexy.work`、`https://www.zdamexy.work` 均 200 且证书浏览器信任；`http://` 域名 301 跳 HTTPS；裸 IP 仍 HTTP 200。

---

## 2026-04-21

- 初始化前端调研与杂项文档，占位记录后续参考资料、运维信息和开放问题
