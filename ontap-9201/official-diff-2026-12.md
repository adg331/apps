# Bay 11 与 ONTAP 9.20.1 正式发布说明的差异（2026-12-07 核对）

- 官方依据：
  - What's new in ONTAP 9.20.1（docs.netapp.com，页面日期 2026-11-04）
  - What's new in ONTAP 9.20.1 for AFX（2026-11-25）
  - Changes to ONTAP limits and defaults（2026-11-11）
  - Configure backend replication over FC（2026-10-20）
  - FlexGroup supported / unsupported configurations（2026-11-12）
  - SnapMirror active sync interoperability（2026-12-05）
  - SVM administrator dashboard（2026-03-30）
- 页面依据：INSIGHT 2026 场次 BKO3018、BKO1003（2026-09），讲解视频按同一批材料制作
- 上一次对照：2026-11-07，见 apps 项目记忆 `bay11-official-notes-gap`

## 一、和官方冲突，必须改

| # | 页面现在的说法 | 官方说法 | 出现位置 |
|---|---|---|---|
| 1 | SnapMirror over FC 支持主动同步、异步与 LockVault | 只支持 **SnapMirror 异步** 和 **SnapLock for SnapVault**，没有主动同步 | 第 2、12、15 幕，视频 smfc 段 |
| 2 | FC 复制「去掉了复制对 IP / 以太网的前提，纯 FC 站点也能做容灾复制」 | FC 只承载复制数据，**intercluster IP 网络仍须在线**（集群通信与复制管理）。另有门槛：每侧至少 2 个节点，每节点 2 个专用 FC initiator 端口；不支持直连 FC，也不支持自动 fabric 分区 | 第 12 幕、视频 smfc 段 |
| 3 | FlexGroup 支持 SnapMirror 同步与主动同步（零 RPO）；SM-S 防篡改快照 | FlexGroup 支持矩阵（11-12）仍把 **SnapMirror 同步列为不支持**。9.20.1 新增的防篡改快照是给 **SM active sync NAS 的 FlexVol 卷**（SVM 级关系） | 第 2、12、15、16 幕，视频 smfc 段 |
| 4 | 加密密钥韧性：口令可经加密文件或 USB 找回、启动时读缓存密钥、S3 密钥轮换借助冗余 | 官方条目是「数据 SVM 启用外部密钥管理器时，**自动把卷加密密钥从管理员范围迁到数据 SVM 的密钥管理器**」 | 第 11、15 幕 |
| 5 | 集成 SSSD：「ONTAP 原生支持 SSSD，与 AD 无缝集成，无需额外配置」 | 「LDAP 连接的 SVM 支持 **SID → UNIX ID 自动转换**」，与基于 SSSD 的 NAS 保持映射一致；**默认关闭，按 SVM 配置** | 第 2、9、15 幕，视频 svm 段 |
| 6 | SVM Migrate：ASA r2 → AFF | 官方是 **2 节点 ASA r2 集群 → 2 节点 ASA 或 AFF 集群**（目标也可以是 ASA，且限 2 节点） | 第 7、15 幕，视频 blk 段 |

## 二、页面有、官方 9.20.1 说明没列

| 条目 | 现状 |
|---|---|
| 单卷 / 单文件性能最高 2 倍、读延迟降低 4 倍 | 官方未列这一项 |
| 并行异步删除「最高 192 倍」 | 官方只写「增强异步删除性能，详情联系 NetApp」，没给倍数 |
| FlexGroup 重命名风暴限流、跨文件预读扩展到 AFF | 官方未列 |
| 目标驱动 FC 分区（TDZ） | 官方未列（FC 复制文档反而写明不支持自动 fabric 分区） |
| System Manager 中 SVM 自助管理（SAN、S3、网络视图） | 官方文档：**9.19.1 起**已有 SVM 管理员仪表板与卷页面；9.20.1 说明没列扩展部分 |
| AFX 磁盘框弹性（第 13 幕整幕） | AFX 9.20.1 说明与 AFX RAID 技术文档（12-03）都未提 |
| 分布式 FlexClone（第 14 幕整幕） | AFX 说明与 AFX FAQ 都未提 |
| 云上 NFS over TLS | 属各云服务的发布范畴，ONTAP 说明不列，页面已写「以各云发布为准」 |

**已核实一致**（只需补细节）：
- 均衡放置（官方称 SPR，建议或自动两种模式）
- 效率视图（DRR 只算可缩减数据）
- QAT 迁移
- FlexGroup 按存储配置文件创建
- FlexGroup 快照可回收空间
- ACB 下的 SMB 多通道
- 持久预留 182 → 256
- ARP/AI 三种快照策略
- MAV 审批组：除 Entra 外还支持 ADFS、AD、LDAP
- FPolicy 支持 NFSv4.2 与 S3
- 管理面防洪泛：官方为可选，默认关闭
- FC-SP-3：官方为 Broadcom 安全 HBA，AFF / FAS
- S3 校验和、默认桶大小、可删除含对象的桶
- REST 镜像安装

## 三、官方新增、页面没覆盖（按对客户的价值排）

| 条目 | 建议 |
|---|---|
| **升级后 ARP/AI 默认值变化**：周期快照上限 6 → 2，保留 12 → 7 小时（之前改过的不受影响） | 必加，放进第 11 幕和升级清单 |
| SM active sync 每 HA 对 400 → 600 卷（SAN 与 NAS）；SM-as NAS FlexVol 防篡改快照 | 可替代第 12 幕原来的 FlexGroup 段 |
| 单目录最大 4 GB（约 2500 万文件），AI 训练、EDA 受益 | 加到性能一章 |
| 一致性组每组 80 → 256 卷、子组 5 → 64（SM-as 卷不适用） | 速查表 |
| FlexCache 每节点 2500 / 每 HA 对 5000，每源 200 个缓存、写回 50；FlexCache 支持 NVFAIL；FlexCache 流量指标 | 速查表 |
| VMware NFS 数据存储自动 UNMAP（ESXi 9.0+，VAAI 插件） | 速查表 |
| MetroCluster 支持 SnapMirror S3 与 S3 生命周期 | 速查表 |
| SnapMirror cloud 原地恢复到源卷；SVM-DR 增强（目标卷可改属性、FlexGroup 快速重同步） | 速查表 |
| 非 SnapLock 一致性组 → SnapLock for SnapVault 一致性组 | 速查表 |
| SMB 规范化名称查询（Win 11 24H2+）、SAN copy offload 提速、SNMPv3 SHA-512、证书与口令到期提醒 | 速查表 |
| **AFX：32 节点完整企业特性；FabricPool 正式支持（9.19.1P3 起）** | 加到 AFX 一章（Bay 12 已写过 FabricPool） |
