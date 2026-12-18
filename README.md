<!-- 本文件由 scripts/build.ts 从 data/ 自动生成，请勿直接编辑；修改 data/ 后运行 `npm run build`。 -->

# Magpie Storage

> 从介质、文件到数据库与湖仓，按存储场景整理。

**[在线浏览](https://ai-magpie.github.io/magpie-storage/)**

文件、对象、块、数据库、缓存、消息、湖仓与云存储服务，按场景整理；每个项目一句话说清定位；官方链接定期巡检。

收录 467 个项目 · 数据更新 2026-12-18

## 目录

- [存储基础](#存储基础)
- [文件系统与块存储](#文件系统与块存储)
- [对象存储](#对象存储)
- [文件同步与网盘](#文件同步与网盘)
- [关系型数据库](#关系型数据库)
- [分布式数据库](#分布式数据库)
- [键值存储](#键值存储)
- [文档数据库](#文档数据库)
- [宽列存储](#宽列存储)
- [图数据库](#图数据库)
- [时序数据库](#时序数据库)
- [搜索引擎](#搜索引擎)
- [向量数据库](#向量数据库)
- [数据仓库与 OLAP](#数据仓库与-olap)
- [湖仓与表格式](#湖仓与表格式)
- [缓存](#缓存)
- [消息与流存储](#消息与流存储)
- [嵌入式存储](#嵌入式存储)
- [备份与容灾](#备份与容灾)
- [数据集成与迁移](#数据集成与迁移)
- [云厂商存储](#云厂商存储)
- [数据治理与安全](#数据治理与安全)
- [性能与运维](#性能与运维)
- [学习资源](#学习资源)

## 存储基础

介质、协议、格式与标准，选型前先建立坐标系。

- [SNIA](https://www.snia.org/) — 存储行业的标准化组织，规范、白皮书与教程的主要来源。
- [SNIA Dictionary](https://www.snia.org/education/dictionary) — 存储术语的权威定义，遇到名词歧义先查这里。
- [NVM Express](https://nvmexpress.org/) — NVMe 系列规范的官方站点，理解现代 SSD 与远程存储的基础。
- [SPDK](https://spdk.io/) — 用户态存储开发套件，高性能 NVMe 与 IO 栈的参考实现。
- [io_uring](https://github.com/axboe/liburing) — Linux 现代异步 IO 接口的参考实现与文档。
- [POSIX 标准](https://pubs.opengroup.org/onlinepubs/9699919799/) — 文件与 IO 语义的权威定义，判断 POSIX 兼容性的依据。
- [Amazon S3 API](https://docs.aws.amazon.com/AmazonS3/latest/API/) — 对象存储事实上的接口标准，做兼容性对照的基准。
- [s3-tests](https://github.com/ceph/s3-tests) — Ceph 维护的 S3 兼容性测试套件，用来验证实现覆盖程度。
- [CNCF 存储全景](https://landscape.cncf.io/?group=storage) — 云原生存储项目的分类地图，找方向比搜文章快。
- [Linux 内核文件系统文档](https://docs.kernel.org/filesystems/) — 各文件系统的实现与挂载参数说明，排障时最可靠。
- [SNIA Swordfish](https://www.snia.org/tech_activities/standards/curr_standards/swordfish) — 存储管理的 RESTful 标准，作用类似存储版的 Redfish。
- [Apache Parquet](https://parquet.apache.org/) — 列式文件格式规范，分析型存储的通用交换格式。
- [Apache Arrow](https://arrow.apache.org/) — 列式内存格式，跨语言零拷贝与分析引擎的底座。
- [Jerasure](https://github.com/ceph/jerasure) — 纠删码编解码库，理解 EC 与副本取舍的入口。
- [WebDAV RFC 4918](https://www.rfc-editor.org/rfc/rfc4918) — 基于 HTTP 的文件协作协议，网盘与挂载工具的通用接口。

## 文件系统与块存储

本地与分布式文件系统、块设备与云盘，提供 POSIX 或裸块语义。

- [ext4](https://docs.kernel.org/filesystems/ext4/) — Linux 默认文件系统，稳定、工具链成熟。
- [XFS](https://docs.kernel.org/filesystems/xfs/index.html) — 大文件与高并发写入表现好，RHEL 系默认选择。
- [Btrfs](https://btrfs.readthedocs.io/) — 内置快照、校验和与子卷，适合自建 NAS。
- [OpenZFS](https://openzfs.org/) — 写时复制文件系统，端到端校验和与快照能力最强。
- [bcachefs](https://bcachefs.org/) — 新一代写时复制文件系统，已进入 Linux 主线。
- [NFS](https://docs.kernel.org/filesystems/nfs/) — 网络文件系统协议与内核实现，跨主机共享的基础。
- [Samba](https://www.samba.org/) — SMB/CIFS 的开源实现，与 Windows 互操作的首选。
- [HDFS](https://hadoop.apache.org/) — Hadoop 分布式文件系统，大数据批处理的存储底座。
- [Apache Ozone](https://ozone.apache.org/) — HDFS 的对象化替代，解决小文件与海量命名空间问题。
- [Ceph](https://ceph.io/) — 统一分布式存储，同时提供块、文件与对象三种接口。
- [CephFS](https://docs.ceph.com/en/latest/cephfs/) — Ceph 的 POSIX 文件系统接口，适合共享目录场景。
- [JuiceFS](https://juicefs.com/) — 基于对象存储的 POSIX 文件系统，元数据可放 Redis 或 PostgreSQL。
- [SeaweedFS](https://github.com/seaweedfs/seaweedfs) — 轻量分布式文件与对象存储，擅长海量小文件。
- [GlusterFS](https://www.gluster.org/) — 无中心架构的分布式文件系统，部署简单。
- [Lustre](https://www.lustre.org/) — HPC 领域的主流并行文件系统，聚合带宽极高。
- [CubeFS](https://cubefs.io/) — 京东开源的分布式文件系统，兼容 S3 与 HDFS 接口。
- [Curve](https://github.com/opencurve/curve) — 网易开源的分布式块与文件存储，面向云原生场景。
- [Alluxio](https://www.alluxio.io/) — 数据编排层，为计算框架缓存远端存储的数据。
- [Longhorn](https://longhorn.io/) — Kubernetes 原生块存储，副本与快照开箱可用。
- [OpenEBS](https://openebs.io/) — 容器化块存储，提供多种本地与复制引擎。
- [Rook](https://rook.io/) — Ceph 的 Kubernetes Operator，把分布式存储带进集群。
- [LINSTOR](https://linbit.com/linstor/) — 软件定义块存储，基于 DRBD 做跨节点复制。
- [TrueNAS](https://www.truenas.com/) — 开源自建 NAS 系统，ZFS 能力完整。
- [OpenMediaVault](https://www.openmediavault.org/) — 轻量 NAS 系统，适合家用与小团队。

## 对象存储

S3 兼容服务与云对象存储，存海量非结构化文件。

- [Amazon S3](https://aws.amazon.com/s3/) — 对象存储的行业基准，接口与语义被广泛兼容。
- [MinIO](https://min.io/) — S3 兼容的对象存储，单机即可起步，也可组集群。
- [Ceph RADOS Gateway](https://docs.ceph.com/en/latest/radosgw/) — Ceph 的对象网关，把统一存储集群暴露为 S3/Swift 接口。
- [Versity Gateway](https://github.com/versity/versitygw) — 把 POSIX 文件系统暴露为 S3 接口，迁移老存储的捷径。
- [Zenko](https://www.zenko.io/) — 跨云 S3 数据编排层，把多云对象存储统一成一个命名空间。
- [Garage](https://garagehq.deuxfleurs.fr/) — 面向自建的轻量 S3 实现，节点要求低、易运维。
- [OpenStack Swift](https://docs.openstack.org/swift/latest/) — OpenStack 的对象存储组件，私有云场景常见。
- [Aliyun OSS](https://www.aliyun.com/product/oss) — 阿里云对象存储，国内生态与工具链最完整。
- [Tencent COS](https://cloud.tencent.com/product/cos) — 腾讯云对象存储，与 CDN、图片处理服务联动紧。
- [Huawei OBS](https://www.huaweicloud.com/product/obs.html) — 华为云对象存储，政企与混合云场景较多。
- [Google Cloud Storage](https://cloud.google.com/storage) — GCP 对象存储，与 BigQuery、Dataflow 集成顺畅。
- [Azure Blob Storage](https://azure.microsoft.com/products/storage/blobs/) — Azure 对象存储，与企业 AD 和 Microsoft 生态结合紧。
- [Cloudflare R2](https://www.cloudflare.com/developer-platform/r2/) — S3 兼容且不收出口流量的对象存储。
- [Backblaze B2](https://www.backblaze.com/cloud-storage) — 低价对象存储，常与 CDN 组合做冷热分层。
- [Wasabi](https://wasabi.com/) — 无出口费用的热存储，定位 S3 的廉价替代。
- [Tigris](https://www.tigrisdata.com/) — 全球分布的对象存储，主打低延迟与免运维。
- [rclone](https://rclone.org/) — 多云对象存储同步与迁移工具，几乎支持所有厂商。
- [s5cmd](https://github.com/peak/s5cmd) — 高并发的 S3 命令行客户端，批量传输比 aws cli 快。
- [AWS CLI](https://aws.amazon.com/cli/) — 官方命令行工具，S3 兼容服务的通用验证手段。
- [Cyberduck](https://cyberduck.io/) — 图形化对象存储客户端，支持 S3、WebDAV 与多种云。
- [Apache Libcloud](https://libcloud.apache.org/) — 多云存储统一 API 库，用于屏蔽厂商差异。

## 文件同步与网盘

自建网盘、同步盘与文件传输工具，面向协作与分发。

- [Nextcloud](https://nextcloud.com/) — 自建协作网盘，文件、日历、在线文档一体。
- [ownCloud](https://owncloud.com/) — 老牌自建网盘，企业版提供合规与集成能力。
- [Seafile](https://www.seafile.com/) — 以块级同步见长的自建网盘，大文件与多端同步稳。
- [Syncthing](https://syncthing.net/) — 点对点文件同步，无需中心服务器。
- [Resilio Sync](https://www.resilio.com/) — 商业 P2P 同步工具，弱网与大目录场景表现好。
- [Filebrowser](https://filebrowser.org/) — 单二进制 Web 文件管理器，给目录加个网页界面。
- [AList](https://alist.nn.ci/) — 多网盘聚合挂载，把各家云盘统一成一个入口。
- [Cloudreve](https://cloudreve.org/) — 自建网盘系统，支持多家对象存储作为后端。
- [Filestash](https://www.filestash.app/) — 给任意存储加 Web 界面的文件管理器，支持 S3、FTP、Git。
- [Dufs](https://github.com/sigoden/dufs) — 轻量静态文件服务器，支持 WebDAV 与上传。
- [Croc](https://github.com/schollz/croc) — 端到端加密的临时文件传输，跨设备一条命令。
- [Magic Wormhole](https://github.com/magic-wormhole/magic-wormhole) — 用口令短语建立安全传输通道，适合一次性发文件。
- [LocalSend](https://localsend.org/) — 局域网内跨平台传文件，不经过服务器。
- [Joplin](https://joplinapp.org/) — 端到端加密的笔记同步，可对接自建 WebDAV 或 S3。
- [Rclone Mount](https://rclone.org/commands/rclone_mount/) — 把对象存储挂成本地目录，兼容性最好的通用方案。

## 关系型数据库

以 SQL 与事务为核心，业务系统的主存储。

- [PostgreSQL](https://www.postgresql.org/) — 功能最完整的开源关系库，扩展生态极强。
- [MySQL](https://www.mysql.com/) — 应用最广的开源关系库，运维资料与人才储备最多。
- [MariaDB](https://mariadb.org/) — MySQL 的开源分支，兼容协议并补充了新引擎。
- [Oracle Database](https://www.oracle.com/database/) — 商业关系库的标杆，金融与大型企业核心系统常见。
- [SQL Server](https://www.microsoft.com/sql-server) — 微软的关系库，与 Windows 及 .NET 生态深度集成。
- [IBM Db2](https://www.ibm.com/products/db2) — 老牌商业关系库，主机与大型机环境仍在用。
- [Firebird](https://firebirdsql.org/) — 轻量关系库，部署简单，中小型系统常用。
- [Amazon RDS](https://aws.amazon.com/rds/) — AWS 托管关系库，覆盖 MySQL、PostgreSQL 与商业库。
- [Amazon Aurora](https://aws.amazon.com/rds/aurora/) — AWS 云原生关系库，存储自动扩展、副本延迟低。
- [Google Cloud SQL](https://cloud.google.com/sql) — GCP 托管 MySQL、PostgreSQL 与 SQL Server。
- [Google AlloyDB](https://cloud.google.com/alloydb) — 兼容 PostgreSQL 的托管库，分析与事务混合负载优化。
- [Azure SQL Database](https://azure.microsoft.com/products/azure-sql/database/) — Azure 托管 SQL Server，弹性与无服务器档位齐全。
- [Aliyun RDS](https://www.aliyun.com/product/rds) — 阿里云托管关系库，国内合规与运维配套完整。
- [TencentDB for MySQL](https://cloud.tencent.com/product/cdb) — 腾讯云托管 MySQL，与云上监控备份打通。
- [Supabase](https://supabase.com/) — 基于 PostgreSQL 的后端平台，附带鉴权与实时订阅。
- [Neon](https://neon.com/) — Serverless PostgreSQL，支持分支与按需伸缩。
- [PgBouncer](https://www.pgbouncer.org/) — PostgreSQL 连接池，解决连接数瓶颈的标配。
- [Pgpool-II](https://www.pgpool.net/) — PostgreSQL 中间件，提供连接池、读写分离与故障切换。
- [Percona](https://www.percona.com/) — MySQL 与 MongoDB 的增强发行版与运维工具集。
- [MariaDB Galera Cluster](https://mariadb.com/kb/en/galera-cluster/) — 多主同步复制集群，给 MariaDB 加高可用。
- [MySQL HeatWave](https://www.oracle.com/mysql/heatwave/) — MySQL 内置的列式分析引擎，混合负载不必另建数仓。

## 分布式数据库

分库分表、NewSQL 与 HTAP，解决单机容量与写入上限。

- [TiDB](https://github.com/pingcap/tidb) — 计算存储分离的 HTAP 数据库，MySQL 生态兼容好。
- [OceanBase](https://github.com/oceanbase/oceanbase) — 原生分布式数据库，单机部署也可用，压缩率高。
- [CockroachDB](https://github.com/cockroachdb/cockroach) — 兼容 PostgreSQL 协议的分布式 SQL，跨区强一致、存活免人工。
- [Apache ShardingSphere](https://shardingsphere.apache.org/) — 分库分表与数据加密中间件，不改应用即可横向扩展。
- [Vitess](https://vitess.io/) — MySQL 集群编排层，YouTube 大规模分片方案。
- [MyCat](https://github.com/MyCATApache/Mycat2) — 国产 MySQL 分片中间件，配置驱动、上手快。
- [ProxySQL](https://github.com/sysown/proxysql) — 高性能 MySQL 代理，承担路由、读写分离与故障切换。
- [Citus](https://www.citusdata.com/) — PostgreSQL 分布式扩展，按分片键水平扩展。
- [PolarDB-X](https://www.alibabacloud.com/product/polardb-x) — 阿里云分布式关系库，兼容 MySQL 并支持自动分片。
- [TDSQL](https://cloud.tencent.com/product/tdsql) — 腾讯分布式数据库，金融核心系统落地案例多。
- [GoldenDB](https://www.goldendb.com/) — 中兴的分布式数据库，银行核心场景常用。
- [Spanner](https://cloud.google.com/spanner) — 全球强一致的托管数据库，TrueTime 的代表实现。
- [MariaDB MaxScale](https://mariadb.com/kb/en/maxscale/) — MySQL 与 MariaDB 的数据库代理，做路由、分片与读写分离。
- [Apache Geode](https://geode.apache.org/) — 低延迟分布式数据网格，源自 GemFire。
- [VoltDB](https://voltactivedata.com/) — 内存式流处理数据库，主打极高事务吞吐。
- [YugabyteDB](https://github.com/yugabyte/yugabyte-db) — 开源分布式 SQL，支持跨云多区域部署。
- [TiFlash](https://docs.pingcap.com/tidb/stable/tiflash-overview) — TiDB 的列存副本，让 HTAP 的 AP 侧独立扩展。
- [Apache Ignite 集群](https://ignite.apache.org/docs/latest/) — Ignite 的集群部署与分布式 SQL 文档入口。

## 键值存储

按 key 定位的分布式 KV、协调服务与配置存储。

- [etcd](https://etcd.io/) — 强一致的分布式 KV，Kubernetes 的元数据底座。
- [Consul](https://www.consul.io/) — 服务发现与配置存储，内置 KV、健康检查与多数据中心。
- [Apache ZooKeeper](https://zookeeper.apache.org/) — 分布式协调服务，配置、选主与锁的老牌选择。
- [Nacos](https://nacos.io/) — 阿里开源的配置与注册中心，KV 配置与动态推送。
- [Apache Apollo](https://www.apolloconfig.com/) — 携程开源的配置中心，灰度发布与环境隔离。
- [Aerospike](https://aerospike.com/) — 面向广告与风控的 KV 数据库，混合内存架构、延迟稳定。
- [Amazon DynamoDB](https://aws.amazon.com/dynamodb/) — 全托管 KV 与文档库，按请求计费、自动扩缩。
- [Azure Cosmos DB](https://azure.microsoft.com/products/cosmos-db/) — 多模型全球分布数据库，提供多种一致性档位。
- [TiKV](https://tikv.org/) — 分布式事务 KV，TiDB 的存储层，也可独立使用。
- [FoundationDB](https://www.foundationdb.org/) — 有序 KV 事务层，常作为上层数据库的底座。
- [Riak KV](https://riak.com/products/riak-kv/) — 高可用的去中心化 KV，读写可用性优先。
- [Oracle NoSQL Database](https://www.oracle.com/database/nosql/) — Oracle 的分布式 KV，与商业支持体系配套。
- [Project Voldemort](https://www.project-voldemort.com/) — LinkedIn 开源的分布式 KV，Dynamo 风格的早期实现。
- [Redka](https://github.com/nalgeon/redka) — 用 SQLite 实现 Redis 协议，小项目免运维的选择。
- [阿里云 Tablestore](https://www.aliyun.com/product/ots) — 阿里云的多模型 KV 服务，宽表与二级索引齐备。
- [腾讯云 TcaplusDB](https://cloud.tencent.com/product/tcaplusdb) — 腾讯的分布式 KV，游戏与泛互联网场景常用。

## 文档数据库

以 JSON/BSON 文档为单位存取，schema 灵活。

- [MongoDB](https://www.mongodb.com/) — 最主流的文档数据库，查询与聚合能力完整。
- [Couchbase](https://www.couchbase.com/) — 文档库兼缓存，内存优先架构、支持 N1QL。
- [Apache CouchDB](https://couchdb.apache.org/) — 以 HTTP 与复制见长的文档库，离线同步场景好用。
- [FerretDB](https://github.com/FerretDB/FerretDB) — 把 PostgreSQL 包装成 MongoDB 协议，规避许可风险。
- [Amazon DocumentDB](https://aws.amazon.com/documentdb/) — AWS 的托管文档库，兼容 MongoDB 驱动。
- [Azure Cosmos DB for MongoDB](https://learn.microsoft.com/azure/cosmos-db/mongodb/) — Cosmos DB 的 MongoDB 兼容接口，全球分布。
- [RethinkDB](https://rethinkdb.com/) — 支持实时订阅推送的文档库，社区仍在维护。
- [PouchDB](https://pouchdb.com/) — 浏览器端文档库，与 CouchDB 双向同步。
- [LokiJS](https://github.com/techfort/LokiJS) — 纯 JavaScript 的内存文档库，可持久化为 JSON。
- [Firestore](https://firebase.google.com/docs/firestore) — Google 的托管文档库，实时同步与离线缓存内置。
- [SurrealDB](https://surrealdb.com/) — 融合文档、图与关系模型的多模型数据库。
- [EdgeDB](https://www.geldata.com/) — 基于 PostgreSQL 的对象型数据库，schema 与查询语言更现代。
- [MongoDB Atlas](https://www.mongodb.com/atlas) — MongoDB 官方托管服务，多区域与搜索能力开箱可用。
- [RxDB](https://rxdb.info/) — 前端离线优先数据库，支持多端复制。

## 宽列存储

按行键分布的海量稀疏列，写入吞吐优先。

- [Apache Cassandra](https://cassandra.apache.org/) — 去中心化宽列库，多活部署与写入扩展的经典方案。
- [ScyllaDB](https://www.scylladb.com/) — 用 C++ 重写的 Cassandra 兼容库，延迟与密度更优。
- [Apache HBase](https://hbase.apache.org/) — Hadoop 生态的宽列存储，支持海量随机读写。
- [Google Cloud Bigtable](https://cloud.google.com/bigtable) — 托管宽列存储，HBase 客户端可直接对接。
- [Azure Table Storage](https://azure.microsoft.com/products/storage/tables/) — Azure 的低成本 KV/宽列服务，适合海量简单实体。
- [Amazon Keyspaces](https://aws.amazon.com/keyspaces/) — 兼容 Cassandra 协议的托管服务，免运维迁移。
- [阿里云 Lindorm](https://www.aliyun.com/product/lindorm) — 多模型托管存储，宽表、时序、搜索与文件能力合一。
- [Huawei Cloud CloudTable](https://www.huaweicloud.com/product/cloudtable.html) — 华为云托管 HBase 与 OpenTSDB 服务。
- [Apache Kudu](https://kudu.apache.org/) — 兼顾随机读写与批量扫描的列式存储，常与 Impala 搭配。
- [Apache Accumulo](https://accumulo.apache.org/) — 带单元级安全标签的宽列库，源自 NSA。
- [Bigtable HBase 客户端](https://cloud.google.com/bigtable/docs/hbase-client) — 用 HBase API 访问 Bigtable 的兼容层说明。

## 图数据库

以点边为一等公民，擅长多跳关系遍历与图分析。

- [Neo4j](https://neo4j.com/) — 最主流的图数据库，Cypher 查询语言与生态完善。
- [NebulaGraph](https://nebula-graph.io/) — 国产分布式图库，支撑千亿级点边，nGQL 兼容 openCypher。
- [JanusGraph](https://janusgraph.org/) — 可插拔后端的分布式图库，常与 Cassandra、HBase 组合。
- [Apache TinkerPop](https://tinkerpop.apache.org/) — 图计算框架与 Gremlin 语言，图库互操作的通用层。
- [TigerGraph](https://www.tigergraph.com/) — 主打深度链接分析与并行遍历的图平台。
- [Memgraph](https://memgraph.com/) — 内存优先的图库，兼容 openCypher，适合实时场景。
- [Dgraph](https://dgraph.io/) — 原生分布式图库，GraphQL 风格查询。
- [Apache AGE](https://age.apache.org/) — PostgreSQL 的图扩展，用 SQL 做主、Cypher 做图查询。
- [Amazon Neptune](https://aws.amazon.com/neptune/) — AWS 托管图库，同时支持属性图与 RDF。
- [Azure Cosmos DB for Gremlin](https://learn.microsoft.com/azure/cosmos-db/gremlin/) — Cosmos DB 的图接口，全球分布、按需扩展。
- [HugeGraph](https://hugegraph.apache.org/) — Apache 图库，支持 Gremlin 与多种后端存储。
- [TuGraph](https://tugraph.tech/) — 蚂蚁开源的高性能图库，金融风控场景落地多。
- [ArangoDB](https://arango.ai/) — 文档、图与 KV 一体的多模型数据库，AQL 统一查询。
- [NetworkX](https://networkx.org/) — Python 图算法库，离线分析与原型验证的常用工具。
- [Apache Giraph](https://giraph.apache.org/) — 基于 Hadoop 的大规模图计算框架，BSP 模型。
- [GraphScope](https://graphscope.io/) — 阿里的一站式图计算平台，集成存储、计算与算法。

## 时序数据库

高频写入、按时间聚合与降采样，监控与 IoT 的存储层。

- [InfluxDB](https://www.influxdata.com/) — 最广为人知的时序库，生态与采集工具链完整。
- [TimescaleDB](https://www.timescale.com/) — PostgreSQL 的时序扩展，SQL 与生态零学习成本。
- [QuestDB](https://questdb.io/) — 列式时序库，写入吞吐高，支持 SQL 与时间序列函数。
- [TDengine](https://tdengine.com/) — 国产时序库，一等公民的超级表模型，压缩率高。
- [VictoriaMetrics](https://victoriametrics.com/) — 兼容 Prometheus 的时序库，资源占用低、查询快。
- [Prometheus](https://prometheus.io/) — 云原生监控的事实标准，内置 TSDB 与查询语言。
- [Thanos](https://thanos.io/) — 给 Prometheus 加长期存储与跨集群全局查询。
- [Grafana Mimir](https://grafana.com/oss/mimir/) — 水平扩展的 Prometheus 兼容长期存储。
- [Grafana Loki](https://grafana.com/oss/loki/) — 只索引标签的日志存储，成本远低于全文索引方案。
- [Apache IoTDB](https://iotdb.apache.org/) — 面向工业物联网的时序库，端边云一体。
- [GreptimeDB](https://greptimedb.com/) — 统一指标、日志与事件的时序库，存算分离。
- [OpenTSDB](https://opentsdb.net/) — 基于 HBase 的老牌时序库，大规模部署经验多。
- [Graphite](https://graphiteapp.org/) — 经典指标采集与绘图栈，Carbon 加 Whisper 存储。
- [InfluxDB 3 Core](https://www.influxdata.com/products/influxdb3-core/) — 基于列式引擎重写的下一代 InfluxDB，开源可自建。
- [Timescale Cloud](https://www.timescale.com/cloud) — 托管版 TimescaleDB，附带压缩与连续聚合。
- [Amazon Timestream](https://aws.amazon.com/timestream/) — AWS 托管时序库，按写入与查询计费。
- [Azure Data Explorer](https://azure.microsoft.com/products/data-explorer/) — 微软的时序与日志分析服务，KQL 查询性能强。
- [CnosDB](https://www.cnosdb.com/) — 国产开源时序库，主打易用与高压缩。
- [KairosDB](https://kairosdb.github.io/) — 基于 Cassandra 的时序库，写入扩展性好。
- [M3](https://github.com/m3db/m3) — Uber 开源的分布式时序库，指标采集与查询一体。

## 搜索引擎

全文检索、日志检索与站内搜索，倒排索引为核心。

- [Elasticsearch](https://www.elastic.co/elasticsearch/) — 最主流的搜索与分析引擎，生态与插件最丰富。
- [OpenSearch](https://opensearch.org/) — AWS 主导的 Elasticsearch 分支，许可更宽松。
- [Apache Solr](https://solr.apache.org/) — 老牌搜索平台，配置驱动、查询能力成熟。
- [Apache Lucene](https://lucene.apache.org/) — Java 搜索库，ES 与 Solr 共同的底层引擎。
- [Meilisearch](https://www.meilisearch.com/) — 开箱即用的站内搜索，拼写容错与中文支持友好。
- [Typesense](https://typesense.org/) — 轻量搜索服务，配置简单、延迟低。
- [Quickwit](https://quickwit.io/) — 基于对象存储的日志搜索引擎，成本低、可弹性伸缩。
- [Vespa](https://vespa.ai/) — 搜索与推荐一体的引擎，支持向量与结构化混检。
- [Manticore Search](https://manticoresearch.com/) — Sphinx 的继任者，单机即可支撑较高检索 QPS。
- [ZincSearch](https://zincsearch.com/) — 轻量 ES 替代品，单二进制、资源占用低。
- [Tantivy](https://github.com/quickwit-oss/tantivy) — Rust 实现的全文索引库，嵌入式搜索的常用底座。
- [Apache Doris 倒排索引](https://doris.apache.org/docs/table-design/index/inverted-index) — 在 OLAP 表上直接做全文检索，省去独立搜索引擎。
- [Algolia](https://www.algolia.com/) — 托管搜索服务，前端集成与相关性调优体验好。
- [Amazon OpenSearch Service](https://aws.amazon.com/opensearch-service/) — AWS 托管 OpenSearch，免去集群运维。
- [Azure AI Search](https://azure.microsoft.com/products/ai-services/ai-search/) — Azure 托管检索服务，内置语义排序与向量检索。
- [阿里云 Elasticsearch](https://www.aliyun.com/product/bigdata/elasticsearch) — 阿里云托管 ES，附带中文分词与日志场景模板。
- [Sonic](https://github.com/valeriansaliou/sonic) — 极轻量的搜索后端，只做索引与补全，不做存储。
- [Bleve](https://blevesearch.com/) — Go 的全文索引库，适合嵌入到服务里。

## 向量数据库

按相似度检索嵌入向量，RAG 与语义搜索的存储层。

- [Milvus](https://milvus.io/) — 最主流的开源向量库，分布式架构、索引类型齐全。
- [Qdrant](https://qdrant.tech/) — Rust 实现的向量库，过滤检索与部署体验好。
- [Weaviate](https://weaviate.io/) — 带内置向量化模块的向量库，支持混合检索。
- [Chroma](https://www.trychroma.com/) — 面向原型的轻量向量库，几行代码即可接入。
- [pgvector](https://github.com/pgvector/pgvector) — PostgreSQL 的向量扩展，不引入新组件就能做语义检索。
- [Pinecone](https://www.pinecone.io/) — 全托管向量库，免运维、按用量计费。
- [LanceDB](https://lancedb.com/) — 嵌入式向量库，数据落在对象存储或本地文件。
- [FAISS](https://github.com/facebookresearch/faiss) — 向量检索算法库，研究与非服务化场景的标准实现。
- [Elasticsearch 向量检索](https://www.elastic.co/what-is/vector-search) — 复用现有 ES 做 kNN 检索，省去新增存储组件。
- [OpenSearch k-NN](https://opensearch.org/docs/latest/search-plugins/knn/) — OpenSearch 的向量检索插件，支持多种近似算法。
- [Zilliz Cloud](https://zilliz.com/) — Milvus 的商业托管版，免去集群调优。
- [VikingDB](https://www.volcengine.com/product/VikingDB) — 火山引擎的向量库，与国内大模型服务配套。
- [DashVector](https://www.alibabacloud.com/product/dashvector) — 阿里云向量检索服务，与百炼平台集成。
- [Tencent VectorDB](https://cloud.tencent.com/product/vdb) — 腾讯云向量数据库，支持亿级规模检索。
- [Azure AI Search 向量](https://learn.microsoft.com/azure/search/vector-search-overview) — Azure 托管检索的向量能力，与 OpenAI 服务打通。
- [Vertex AI Vector Search](https://cloud.google.com/vertex-ai/docs/vector-search/overview) — GCP 的托管向量检索，面向大规模低延迟场景。
- [Marqo](https://www.marqo.ai/) — 端到端的多模态向量搜索引擎，内嵌模型。
- [Vald](https://vald.vdaas.org/) — 云原生分布式向量检索，基于 NGT 算法。
- [USearch](https://github.com/unum-cloud/usearch) — 轻量向量索引库，跨语言绑定，适合嵌入部署。
- [Oracle AI Vector Search](https://www.oracle.com/database/ai-vector-search/) — 在 Oracle 数据库内做向量检索，省去独立向量库。

## 数据仓库与 OLAP

列式存储与 MPP 引擎，支撑报表、BI 与即席分析。

- [ClickHouse](https://clickhouse.com/) — 单表聚合性能极强的列式库，日志与指标分析常用。
- [Apache Doris](https://doris.apache.org/) — MPP 分析库，支持实时写入与联邦查询。
- [StarRocks](https://www.starrocks.io/) — 向量化 MPP 引擎，多表关联与湖上查询表现突出。
- [Apache Druid](https://druid.apache.org/) — 面向实时分析的列式存储，时序与事件数据首选之一。
- [Apache Pinot](https://pinot.apache.org/) — LinkedIn 开源的实时 OLAP，支撑高并发低延迟查询。
- [Apache Kylin](https://kylin.apache.org/) — 预计算立方体方案，把大表查询压到亚秒级。
- [Greenplum](https://greenplum.org/) — 基于 PostgreSQL 的 MPP 数据库，分析生态成熟。
- [Apache Hive](https://hive.apache.org/) — Hadoop 上的 SQL 数仓，仍是离线批处理的通用入口。
- [Apache Spark SQL](https://spark.apache.org/sql/) — 通用分布式计算引擎的 SQL 层，ETL 与分析主力。
- [Trino](https://trino.io/) — 联邦查询引擎，一个 SQL 打通多种数据源。
- [PrestoDB](https://prestodb.io/) — Trino 的分叉，社区与商业发行版仍在演进。
- [Apache Calcite](https://calcite.apache.org/) — SQL 解析与优化框架，自研查询引擎的常用底座。
- [Snowflake](https://www.snowflake.com/) — 存算分离的云数仓，跨云与数据共享能力突出。
- [Google BigQuery](https://cloud.google.com/bigquery) — Serverless 云数仓，按扫描量计费、无需运维。
- [Amazon Redshift](https://aws.amazon.com/redshift/) — AWS 云数仓，与 S3、Glue 集成紧密。
- [Azure Synapse Analytics](https://azure.microsoft.com/products/synapse-analytics/) — 微软的一体化分析平台，数仓与 Spark 池并行。
- [Databricks SQL](https://www.databricks.com/product/databricks-sql) — 基于湖仓的 SQL 分析服务，与 Spark 生态一体。
- [阿里云 MaxCompute](https://www.aliyun.com/product/odps) — 阿里云的 Serverless 大数据计算与数仓服务。
- [腾讯云 TCHouse](https://cloud.tencent.com/product/tchouse) — 腾讯云托管 ClickHouse 与 Doris，免去集群运维。
- [Apache Impala](https://impala.apache.org/) — Hadoop 上的交互式 SQL 引擎，查询延迟低。
- [Apache Phoenix](https://phoenix.apache.org/) — HBase 之上的 SQL 层，让宽列存储支持标准 SQL。

## 湖仓与表格式

对象存储上的表格式与元数据层，让数据湖具备事务与演进能力。

- [Apache Iceberg](https://iceberg.apache.org/) — 事实上的开放表格式标准，多引擎兼容、隐藏分区与时间旅行。
- [Delta Lake](https://delta.io/) — Databricks 主导的表格式，事务日志成熟、Spark 支持最顺。
- [Apache Hudi](https://hudi.apache.org/) — 强调增量写入与近实时更新的湖仓表格式。
- [Apache Paimon](https://paimon.apache.org/) — 流批一体的湖仓格式，Flink 生态的实时入湖首选。
- [Apache Gravitino](https://gravitino.apache.org/) — 多源元数据联邦层，统一管理异构 catalog。
- [Nessie](https://projectnessie.org/) — 给数据湖加 Git 式分支与提交语义。
- [Lance](https://lance.org/) — 面向多模态与向量数据的列式格式，随机读性能好。
- [Apache ORC](https://orc.apache.org/) — Hive 生态的列式文件格式，压缩与谓词下推成熟。
- [Project Nessie 文档](https://docs.projectnessie.org/) — Nessie 的部署与版本化语义说明。
- [DuckLake](https://ducklake.select/) — 用关系库做元数据、用对象存储放数据的轻量湖仓格式。
- [Apache Amoro](https://amoro.apache.org/) — 湖仓管理平台，做表格式的小文件合并与自优化。
- [Open Table Formats 对比](https://iceberg.apache.org/docs/latest/) — Iceberg 官方规范文档，对照其他格式差异的基准。
- [Apache Polaris](https://polaris.apache.org/) — Iceberg 的开放 catalog 实现，跨引擎共享表元数据。
- [Apache Hive 兼容层](https://iceberg.apache.org/docs/latest/hive/) — Iceberg 对 Hive 元数据与查询的兼容说明。

## 缓存

本地、分布式与多级缓存，用更贵的介质换延迟。

- [Redis](https://redis.io/) — 分布式缓存的默认选择，数据结构与生态最完整。
- [Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/) — Redis 官方分片方案，解决单机容量与吞吐上限。
- [Valkey](https://valkey.io/) — Redis 的开源分支，由 Linux 基金会托管，协议兼容。
- [KeyDB](https://docs.keydb.dev/) — 多线程 Redis 分支，单机吞吐更高。
- [Dragonfly](https://www.dragonflydb.io/) — 多线程 Redis 兼容存储，单机可跑满硬件。
- [Garnet](https://microsoft.github.io/garnet/) — 微软开源的远程缓存，兼容 Redis 协议、延迟低。
- [Memcached](https://memcached.org/) — 纯内存 KV 缓存，多线程、部署简单。
- [Twemproxy](https://github.com/twitter/twemproxy) — Memcached 与 Redis 的代理分片层，轻量稳定。
- [Codis](https://github.com/CodisLabs/codis) — Redis 集群代理方案，国内大规模落地经验多。
- [Tendis](https://github.com/Tencent/Tendis) — 腾讯的持久化 Redis 兼容存储，兼顾缓存与落盘。
- [Caffeine](https://github.com/ben-manes/caffeine) — 高性能本地缓存库，W-TinyLFU 淘汰策略命中率高。
- [Guava Cache](https://github.com/google/guava) — Guava 自带的本地缓存，API 简单、够用。
- [Ehcache](https://www.ehcache.org/) — 老牌 Java 缓存，支持堆内堆外与磁盘多级。
- [OHC](https://github.com/snazy/ohc) — 堆外缓存库，适合大容量低延迟的本地缓存。
- [JetCache](https://github.com/alibaba/jetcache) — 阿里开源的多级缓存框架，注解式接入、支持本地加远程。
- [J2Cache](https://gitee.com/ld/J2Cache) — 两级缓存框架，本地缓存与 Redis 组合，带广播失效。
- [Spring Cache](https://docs.spring.io/spring-framework/reference/integration/cache.html) — Spring 的缓存抽象，注解切换底层实现。
- [Apache Ignite](https://ignite.apache.org/) — 内存数据网格，可作分布式缓存与计算层。
- [Hazelcast](https://hazelcast.com/) — 分布式内存网格，提供近缓存与多集群复制。
- [Infinispan](https://infinispan.org/) — Red Hat 的分布式缓存与数据网格，支持持久化。
- [Varnish](https://varnish-cache.org/) — HTTP 反向代理缓存，动态内容加速的经典方案。
- [Nginx Proxy Cache](https://nginx.org/en/docs/http/ngx_http_proxy_module.html) — Nginx 内置的响应缓存，静态与半静态内容够用。
- [Squid](https://www.squid-cache.org/) — 正向与反向代理缓存，企业出口缓存常用。
- [Apache Traffic Server](https://trafficserver.apache.org/) — 高性能 CDN 缓存服务器，支撑大规模边缘分发。
- [Cloudflare CDN](https://www.cloudflare.com/cdn/) — 全球边缘缓存与加速，配置项少、上手快。
- [Amazon CloudFront](https://aws.amazon.com/cloudfront/) — AWS 的 CDN，与 S3、Lambda@Edge 深度集成。
- [阿里云 CDN](https://www.aliyun.com/product/cdn) — 国内节点覆盖广，与 OSS 回源配置简单。

## 消息与流存储

消息队列与事件日志，削峰、解耦与可回溯消费。

- [Apache Kafka](https://kafka.apache.org/) — 分布式事件日志的事实标准，高吞吐且支持回溯重放。
- [Redpanda](https://redpanda.com/) — Kafka 协议兼容的单二进制实现，去掉了 JVM 与 ZooKeeper。
- [Apache Pulsar](https://pulsar.apache.org/) — 存算分离的消息与流平台，支持多租户与分层存储。
- [Apache RocketMQ](https://rocketmq.apache.org/) — 阿里开源的消息中间件，事务消息与顺序消息成熟。
- [RabbitMQ](https://www.rabbitmq.com/) — AMQP 消息队列，路由灵活、管理界面完善。
- [NATS JetStream](https://nats.io/) — 轻量消息系统，带持久化与流式语义，运维极简。
- [Apache ActiveMQ Artemis](https://activemq.apache.org/components/artemis/) — JMS 兼容的消息中间件，企业集成场景常见。
- [Amazon MSK](https://aws.amazon.com/msk/) — AWS 托管 Kafka，保留完整 API 与生态工具。
- [Amazon Kinesis](https://aws.amazon.com/kinesis/) — AWS 的流式数据服务，按分片扩展、无需自建。
- [Amazon SQS](https://aws.amazon.com/sqs/) — 全托管队列，简单可靠，适合任务分发。
- [Google Pub/Sub](https://cloud.google.com/pubsub) — GCP 的托管消息服务，全球分布、自动扩缩。
- [Azure Event Hubs](https://azure.microsoft.com/products/event-hubs/) — Azure 的事件流服务，Kafka 协议可直接接入。
- [Azure Service Bus](https://azure.microsoft.com/products/service-bus/) — Azure 的企业消息服务，支持事务与会话。
- [阿里云 Kafka](https://www.aliyun.com/product/kafka) — 阿里云托管 Kafka，与云上数据链路打通。
- [腾讯云 CKafka](https://cloud.tencent.com/product/ckafka) — 腾讯云托管 Kafka，兼容开源协议。
- [Apache Flink](https://flink.apache.org/) — 流批一体的计算引擎，与各类消息存储对接。
- [Apache Pulsar 分层存储](https://pulsar.apache.org/docs/tiered-storage-overview/) — 把冷数据卸载到对象存储，用低成本保留长历史。
- [Debezium](https://debezium.io/) — CDC 采集并写入 Kafka，变更事件的标准入口。
- [Apache BookKeeper](https://bookkeeper.apache.org/) — 低延迟持久化日志存储，Pulsar 的底层。
- [ZeroMQ](https://zeromq.org/) — 轻量消息库，无 broker 的通信模式，适合内部组件。
- [NSQ](https://nsq.io/) — Go 实现的分布式消息平台，部署与运维都很轻。

## 嵌入式存储

进程内、免运维的本地引擎，单机与端侧场景。

- [RocksDB](https://rocksdb.org/) — LSM 引擎，写放大可控、生态广，多数分布式库的底座。
- [LevelDB](https://github.com/google/leveldb) — RocksDB 的前身，代码精简、适合学习 LSM 实现。
- [SQLite](https://sqlite.org/) — 单文件关系库，零配置、跨平台，端侧与测试首选。
- [DuckDB](https://duckdb.org/) — 进程内列式分析库，直接查 Parquet、CSV 与 Arrow。
- [LMDB](https://www.symas.com/lmdb) — 内存映射 B+ 树，读性能极高、支持多进程并发读。
- [Berkeley DB](https://www.oracle.com/database/technologies/related/berkeleydb.html) — 嵌入式 KV 的元老，大量传统软件仍依赖它。
- [H2 Database](https://h2database.com/) — 纯 Java 嵌入式数据库，测试与本地开发常用。
- [Apache Derby](https://db.apache.org/derby/) — JDK 曾内置的嵌入式关系库，标准兼容性好。
- [HSQLDB](https://hsqldb.org/) — 轻量 Java 嵌入式库，内存模式启动快。
- [MapDB](https://github.com/jankotek/mapdb) — Java 的磁盘与堆外并发集合，像用 Map 一样持久化。
- [Chronicle Map](https://github.com/OpenHFT/Chronicle-Map) — 堆外可持久化 KV，进程间共享、延迟极低。
- [Xodus](https://github.com/JetBrains/xodus) — JetBrains 的嵌入式 KV，支持事务与快照。
- [Apache Lucene](https://lucene.apache.org/core/) — 嵌入式全文索引库，可独立用于本地搜索。
- [BadgerDB](https://github.com/dgraph-io/badger) — Go 的嵌入式 KV，针对 SSD 优化。
- [Pebble](https://github.com/cockroachdb/pebble) — CockroachDB 的 RocksDB 替代实现，纯 Go、可控性强。
- [sled](https://github.com/spacejam/sled) — Rust 的嵌入式 KV，API 简洁、无异步负担。
- [Realm](https://realm.io/) — 移动端对象数据库，跨平台同步能力好。
- [ObjectBox](https://objectbox.io/) — 面向移动与 IoT 的高性能嵌入式库。
- [UnQLite](https://unqlite.org/) — 嵌入式文档库，单文件、可嵌入 C 程序。
- [ForestDB](https://github.com/couchbase/forestdb) — Couchbase 的 KV 存储引擎，基于 HB+Trie 索引。

## 备份与容灾

备份、快照、归档与多活，保证数据可恢复、业务不中断。

- [restic](https://restic.net/) — 去重加密的备份工具，后端可接 S3、SFTP 等多种存储。
- [BorgBackup](https://www.borgbackup.org/) — 去重压缩的备份工具，本地与远端仓库都支持。
- [Kopia](https://kopia.io/) — 跨平台快照备份，加密去重、带图形界面。
- [Velero](https://velero.io/) — Kubernetes 集群备份与迁移，对象存储作为仓库。
- [Kasten K10](https://kasten.io/) — 面向 Kubernetes 的数据保护平台，策略化备份与恢复。
- [Bacula](https://www.bacula.org/) — 企业级开源备份系统，支持磁带与异地容灾。
- [Amanda](https://www.amanda.org/) — 老牌网络备份工具，配置简单、长期验证过。
- [Duplicity](https://duplicity.gitlab.io/) — 增量加密备份，常与云存储配合做异地副本。
- [Rclone Sync](https://rclone.org/commands/rclone_sync/) — 用对象存储做异地副本，跨云备份的通用手段。
- [pgBackRest](https://pgbackrest.org/) — PostgreSQL 备份恢复工具，支持增量与并行。
- [XtraBackup](https://docs.percona.com/percona-xtrabackup/) — MySQL 热备份工具，不停机做全量与增量。
- [mysqldump](https://dev.mysql.com/doc/refman/8.0/en/mysqldump.html) — MySQL 逻辑备份的官方工具，小库与结构导出足够。
- [Veeam Backup & Replication](https://www.veeam.com/) — 商业备份平台，虚拟化与云工作负载覆盖广。
- [Commvault](https://www.commvault.com/) — 企业级数据保护套件，合规与磁带归档能力强。
- [AWS Backup](https://aws.amazon.com/backup/) — AWS 的统一备份服务，策略化覆盖多种资源。
- [Azure Backup](https://azure.microsoft.com/products/backup/) — Azure 的备份服务，与虚拟机、文件服务集成。
- [Amazon S3 Glacier](https://aws.amazon.com/s3/storage-classes/glacier/) — 极低成本归档存储，适合合规留存与冷数据。
- [Ceph 快照与镜像](https://docs.ceph.com/en/latest/rbd/rbd-snapshot/) — 块设备的快照与跨集群镜像，自建容灾的基础能力。
- [DRBD](https://linbit.com/drbd/) — 块级同步复制，双机高可用的经典方案。
- [Keepalived](https://www.keepalived.org/) — VIP 漂移与健康检查，配合复制实现自动切换。
- [Kubernetes VolumeSnapshot](https://kubernetes.io/docs/concepts/storage/volume-snapshots/) — CSI 快照的标准接口，集群级数据保护的基础。
- [Azure Site Recovery](https://azure.microsoft.com/products/site-recovery/) — Azure 的整机复制与容灾编排服务。

## 数据集成与迁移

CDC、批量同步与迁移工具，让数据在系统间可靠流动。

- [Flink CDC](https://nightlies.apache.org/flink/flink-cdc-docs-stable/) — Flink 的 CDC 连接器，流式入湖与整库同步。
- [Canal](https://github.com/alibaba/canal) — 阿里开源的 MySQL binlog 订阅，国内落地案例多。
- [DataX](https://github.com/alibaba/DataX) — 离线数据同步框架，异构数据源之间的批量搬运。
- [Apache SeaTunnel](https://seatunnel.apache.org/) — 高性能数据集成平台，批流统一、连接器丰富。
- [Airbyte](https://airbyte.com/) — 开源 ELT 平台，连接器生态庞大，适合接 SaaS 数据源。
- [Fivetran](https://www.fivetran.com/) — 托管 ELT 服务，连接器免维护、按用量计费。
- [Apache NiFi](https://nifi.apache.org/) — 可视化数据流编排，适合复杂路由与协议转换。
- [Apache Sqoop](https://sqoop.apache.org/) — 关系库与 Hadoop 之间的批量传输工具，已进维护期。
- [Kafka Connect](https://kafka.apache.org/documentation/#connect) — Kafka 的标准化连接器框架，源与汇的插件生态大。
- [Apache Spark](https://spark.apache.org/) — 通用分布式计算引擎，大规模数据迁移与重分布的主力。
- [dbt](https://www.getdbt.com/) — 在数仓内做 SQL 转换与建模，把 ETL 的 T 标准化。
- [Apache Hop](https://hop.apache.org/) — 可视化的数据编排工具，Kettle 的继任者。
- [AWS DMS](https://aws.amazon.com/dms/) — AWS 的数据库迁移服务，支持持续复制与异构转换。
- [Google Datastream](https://cloud.google.com/datastream) — GCP 的 Serverless CDC 服务，直接写入 BigQuery 等目标。
- [Azure Data Factory](https://azure.microsoft.com/products/data-factory/) — Azure 的数据集成服务，编排与连接器覆盖广。
- [阿里云 DataWorks](https://www.aliyun.com/product/bigdata/ide) — 阿里云的数据开发与调度平台，含同步与治理能力。
- [Kettle (Pentaho)](https://pentaho.com/) — 经典 ETL 工具，图形化流程、老系统集成仍在用。
- [Embulk](https://www.embulk.org/) — 插件式批量导入工具，适合把文件灌进数据库。
- [pgloader](https://pgloader.io/) — 把 MySQL、SQLite 等数据迁到 PostgreSQL 的专用工具。
- [MongoDB Relational Migrator](https://www.mongodb.com/products/tools/relational-migrator) — 关系模型到文档模型的迁移工具，含 schema 映射建议。
- [Apache InLong](https://inlong.apache.org/) — 腾讯开源的一站式数据集成平台，含采集、同步与治理。
- [Maxwell](https://github.com/zendesk/maxwell) — 轻量的 MySQL binlog 订阅工具，输出 JSON 到消息队列。

## 云厂商存储

各云厂商的托管存储服务，按块、文件、对象与边缘对照。

- [AWS Storage](https://aws.amazon.com/products/storage/) — S3、EBS、EFS、FSx 等存储产品总览，品类最全。
- [Azure Storage](https://azure.microsoft.com/products/category/storage/) — Blob、Disk、Files、Queue 等托管存储的服务入口。
- [Google Cloud 存储总览](https://cloud.google.com/products/storage) — GCS、Persistent Disk、Filestore 的产品索引。
- [阿里云 NAS](https://www.aliyun.com/product/nas) — 阿里云托管文件存储，多计算节点共享同一目录。
- [腾讯云 CFS](https://cloud.tencent.com/product/cfs) — 腾讯云托管文件存储，支持 NFS 与 CIFS 协议。
- [华为云 SFS](https://www.huaweicloud.com/product/sfs.html) — 华为云弹性文件服务，按需扩容的共享存储。
- [Oracle Cloud Storage](https://www.oracle.com/cloud/storage/) — OCI 的对象、块与文件存储，价格常低于头部云。
- [IBM Cloud Object Storage](https://www.ibm.com/products/cloud-object-storage) — IBM 的对象存储，金融与合规场景使用较多。
- [Amazon EFS](https://aws.amazon.com/efs/) — 托管 NFS 文件系统，多实例共享目录。
- [Azure Files](https://azure.microsoft.com/products/storage/files/) — 托管 SMB/NFS 文件共享，与 AD 鉴权集成。
- [Google Filestore](https://cloud.google.com/filestore) — 托管 NFS 服务，适合迁移传统文件型应用。
- [DigitalOcean Spaces](https://www.digitalocean.com/products/spaces) — S3 兼容的简单对象存储，定价透明。
- [Linode Object Storage](https://www.linode.com/products/object-storage/) — Akamai 旗下的 S3 兼容对象存储，小团队友好。
- [Vultr Object Storage](https://www.vultr.com/products/object-storage/) — S3 兼容对象存储，按区域可选、接入简单。
- [Scaleway Object Storage](https://www.scaleway.com/en/object-storage/) — 欧洲区域的对象存储，数据驻留合规友好。
- [Cloudflare D1](https://developers.cloudflare.com/d1/) — 边缘 SQLite 数据库，配合 Workers 做就近读写。
- [Cloudflare KV](https://developers.cloudflare.com/kv/) — 边缘键值存储，适合配置与低频写的会话数据。
- [Cloudflare Durable Objects](https://developers.cloudflare.com/durable-objects/) — 带强一致存储的边缘有状态对象，做协同与计数。
- [PlanetScale](https://planetscale.com/) — 基于 Vitess 的托管 MySQL，支持无阻塞 schema 变更。
- [Upstash](https://upstash.com/) — Serverless Redis 与 Kafka，按请求计费。
- [Turso](https://turso.tech/) — 基于 libSQL 的边缘 SQLite，支持多副本就近读。
- [Fly.io LiteFS](https://fly.io/docs/litefs/) — SQLite 的跨节点复制方案，边缘部署常用。

## 数据治理与安全

元数据、血缘、权限、加密与生命周期，让数据可控可审计。

- [DataHub](https://datahubproject.io/) — LinkedIn 开源的元数据平台，血缘与检索能力完整。
- [Apache Atlas](https://atlas.apache.org/) — Hadoop 生态的元数据与血缘治理框架。
- [OpenMetadata](https://open-metadata.org/) — 一体化元数据平台，含数据质量与治理工作流。
- [Apache Ranger](https://ranger.apache.org/) — Hadoop 生态的细粒度权限与审计组件。
- [Apache Knox](https://knox.apache.org/) — Hadoop 集群的统一访问网关，做认证与代理。
- [Open Policy Agent](https://www.openpolicyagent.org/) — 通用策略引擎，为存储访问控制提供统一策略语言。
- [HashiCorp Vault](https://www.vaultproject.io/) — 密钥与凭据管理，数据库动态凭据与加密即服务。
- [AWS KMS](https://aws.amazon.com/kms/) — AWS 的托管密钥服务，与各存储服务的加密集成。
- [Vault Transit](https://developer.hashicorp.com/vault/docs/secrets/transit) — 应用侧字段级加密服务，密钥不出 Vault。
- [Apache ShardingSphere 加密](https://shardingsphere.apache.org/document/current/en/features/encrypt/) — 在代理层做字段加密与脱敏，应用无感。
- [Great Expectations](https://greatexpectations.io/) — 数据质量校验框架，把约束写成可执行断言。
- [Soda](https://www.soda.io/) — 数据质量监控平台，支持 SQL 与 SodaCL 检查。
- [dbt tests](https://docs.getdbt.com/docs/build/tests) — 在建模流程里内置数据测试，最早发现异常。
- [Apache Griffin](https://griffin.apache.org/) — 大数据场景的数据质量与一致性校验平台。
- [Marquez](https://marquezproject.ai/) — OpenLineage 参考实现，采集作业级血缘。
- [OpenLineage](https://openlineage.io/) — 血缘采集的开放标准，跨工具统一事件格式。
- [Amundsen](https://www.amundsen.io/) — Lyft 开源的数据目录，搜索与表详情体验好。
- [Apache Gravitino 治理](https://gravitino.apache.org/docs/latest/) — 多源元数据联邦层的权限与治理说明。
- [Alation](https://www.alation.com/) — 商业数据目录，面向大型组织的治理协作。
- [Collibra](https://www.collibra.com/) — 商业数据治理平台，偏制度与流程管理。
- [MinIO 对象锁定](https://min.io/docs/minio/linux/administration/object-management/object-retention.html) — WORM 保留策略，满足合规留存的不可篡改要求。
- [Ceph 桶策略](https://docs.ceph.com/en/latest/radosgw/bucketpolicy/) — S3 风格的桶级访问策略，细粒度授权。

## 性能与运维

压测、监控、容量与成本，验证存储真的达标。

- [fio](https://fio.readthedocs.io/) — 块设备与文件系统压测的标准工具，能复现各种 IO 模式。
- [YCSB](https://github.com/brianfrankcooper/YCSB) — KV 与数据库的基准测试套件，可横向对比多种引擎。
- [sysbench](https://github.com/akopytov/sysbench) — 通用基准工具，含 OLTP 与文件 IO 测试模式。
- [TPC-C 规范](https://www.tpc.org/tpcc/) — 事务型数据库的权威基准定义，评估 OLTP 能力的依据。
- [TPC-H 规范](https://www.tpc.org/tpch/) — 决策支持系统的基准，衡量 OLAP 查询能力。
- [HammerDB](https://www.hammerdb.com/) — 开源数据库压测工具，图形化跑 TPC-C 与 TPC-H。
- [pgbench](https://www.postgresql.org/docs/current/pgbench.html) — PostgreSQL 自带的压测工具，快速定位性能基线。
- [mysqlslap](https://dev.mysql.com/doc/refman/8.0/en/mysqlslap.html) — MySQL 官方基准工具，适合做并发与语句对比。
- [Prometheus Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) — 指标告警的分组、抑制与路由组件。
- [Grafana](https://grafana.com/oss/grafana/) — 可视化与仪表盘平台，对接几乎所有存储指标源。
- [Node Exporter](https://github.com/prometheus/node_exporter) — 主机层指标采集，磁盘、文件系统与网络的必备。
- [Percona Monitoring and Management](https://www.percona.com/software/database-tools/percona-monitoring-and-management) — MySQL 与 MongoDB 的开箱监控方案。
- [pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html) — PostgreSQL 的语句级统计扩展，找慢查询先看它。
- [MySQL Performance Schema](https://dev.mysql.com/doc/refman/8.0/en/performance-schema.html) — MySQL 内置的性能诊断表，定位锁与 IO 热点。
- [explain.depesz.com](https://explain.depesz.com/) — PostgreSQL 执行计划可视化，快速看懂代价分布。
- [Jaeger](https://www.jaegertracing.io/) — 分布式追踪系统，定位跨存储调用的延迟来源。
- [OpenTelemetry](https://opentelemetry.io/) — 可观测数据的统一采集标准，指标日志追踪一套协议。
- [Chaos Mesh](https://chaos-mesh.org/) — Kubernetes 混沌工程，验证存储故障时的行为。
- [LitmusChaos](https://litmuschaos.io/) — 云原生混沌平台，内置存储与网络故障实验。
- [OpenCost](https://opencost.io/) — Kubernetes 成本拆分工具，把存储开销算到工作负载。
- [Infracost](https://www.infracost.io/) — 在 PR 阶段估算基础设施成本变化，含存储资源。
- [S3bench](https://github.com/igneous-systems/s3bench) — 对象存储的并发压测工具，验证吞吐与延迟曲线。
- [Warp](https://github.com/minio/warp) — MinIO 出品的高并发 S3 基准工具，报告维度细。

## 学习资源

系统学习存储原理与工程实践的书、课、论文与基准报告。

- [Designing Data-Intensive Applications](https://dataintensive.net/) — 分布式数据系统的经典教材，存储与一致性章节必读。
- [Database Internals](https://www.databass.dev/) — 从 B-Tree 到 LSM 与分布式共识，讲透存储引擎实现。
- [Readings in Database Systems](https://redbook.io/) — 数据库领域的经典论文选集，俗称红皮书。
- [Systems Performance](https://www.brendangregg.com/systems-performance-2nd-edition-book.html) — Brendan Gregg 的性能分析方法论，含大量存储 IO 工具。
- [The Art of Unix Programming](https://catb.org/esr/writings/taoup/html/) — 文件与抽象设计的经典论述，理解 POSIX 语义的来由。
- [MIT 6.824 Distributed Systems](https://pdos.csail.mit.edu/6.824/) — 分布式系统课程，实验涵盖复制、分片与一致性。
- [CMU 15-445 Database Systems](https://15445.courses.cs.cmu.edu/) — 数据库系统实现课程，从缓冲池讲到并发控制。
- [CMU 15-721 Advanced Database Systems](https://15721.courses.cs.cmu.edu/) — 进阶课程，覆盖列存、编译执行与云原生数据库。
- [USENIX FAST](https://www.usenix.org/conference/fast25) — 文件与存储技术会议，工业界与学术界的一手成果。
- [SIGMOD](https://sigmod.org/) — 数据管理顶级会议，数据库系统研究的风向标。
- [VLDB](https://www.vldb.org/) — 超大规模数据库会议，工程落地论文集中。
- [OSDI](https://www.usenix.org/conference/osdi25) — 操作系统设计与实现会议，存储系统论文的重要来源。
- [arXiv cs.DB](https://arxiv.org/list/cs.DB/recent) — 数据库方向预印本，跟进新系统与新架构最快。
- [The Morning Paper](https://blog.acolyer.org/) — 经典系统论文的解读博客，适合补基础。
- [Marc Brooker's Blog](https://brooker.co.za/blog/) — AWS 工程师的博客，讲透队列、缓存与一致性权衡。
- [Aphyr Jepsen](https://jepsen.io/analyses) — 分布式数据库一致性测试报告，选型前值得先看结论。
- [DB-Engines Ranking](https://db-engines.com/en/ranking) — 数据库流行度排行，判断生态活跃度的参考。
- [ClickBench](https://benchmark.clickhouse.com/) — 分析型数据库的公开基准，横向对比查询性能。
- [VectorDBBench](https://github.com/zilliztech/VectorDBBench) — 向量数据库基准工具与榜单，比较召回与延迟。
- [StorageReview](https://www.storagereview.com/) — 存储硬件评测站点，选盘与阵列时的实测参考。
- [SNIA 教程与网络研讨会](https://www.snia.org/education) — 厂商中立的存储技术课程与录制回放。
- [PostgreSQL 官方文档](https://www.postgresql.org/docs/) — 公认质量最高的数据库文档，索引与事务章节值得通读。
- [Redis 官方文档](https://redis.io/docs/latest/) — 数据结构、持久化与集群的权威说明。
- [The Log](https://www.linkedin.com/blog/engineering/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying) — Jay Kreps 的经典长文，讲清日志式存储为什么能统一数据架构。

## 贡献

发现遗漏或失效的项目，欢迎提交 PR。请按分类收录，每个项目附一句话说明它解决什么问题；提交前运行 `npm run format` 统一格式。

编辑 `data/sections/` 下的 JSON 文件后运行 `npm run build` 重新生成 README，不要直接修改本文件。

提交前可运行 `npm run check:links` 抽查外链，失效链接请替换或移除。

## 许可

[MIT](LICENSE) © ai-magpie
