# Redis 源码分析完整指南

> **Redis 深度剖析**：从架构到实战的完整技术文档
>
> 本系列文档深入分析 Redis 源码，涵盖架构设计、数据结构、网络模型、持久化、高可用等核心内容。

---

## 📚 文档导航

### 第一部分：基础架构（01-04）

#### [01 - Redis 架构概览](./01-Redis架构概览.md) ⭐⭐⭐⭐⭐
**关键词**：整体架构、核心模块、启动流程、事件循环

```mermaid
graph LR
    A["**01.架构概览**<br/>必读基础"] --> B["**核心概念**<br/>单线程模型<br/>事件驱动<br/>IO多路复用"]
    A --> C["**启动流程**<br/>初始化<br/>加载数据<br/>事件循环"]
    A --> D["**模块组成**<br/>网络层<br/>命令处理<br/>数据存储"]
    
    style A fill:#f44336,stroke:#b71c1c,stroke-width:3px,color:#fff
    style B fill:#ff9800,stroke:#e65100,stroke-width:2px,color:#fff
    style C fill:#ff9800,stroke:#e65100,stroke-width:2px,color:#fff
    style D fill:#ff9800,stroke:#e65100,stroke-width:2px,color:#fff
```

**主要内容**：
- Redis 整体架构设计
- 服务器启动完整流程
- 核心模块功能划分
- redisServer 全局状态
- 架构图与流程图详解

**适合读者**：Redis 初学者、需要了解整体架构的开发者

---

#### [02 - 数据结构实现详解](./02-数据结构实现详解.md) ⭐⭐⭐⭐⭐
**关键词**：SDS、Dict、String、List、Hash、Set、ZSet、底层实现

```mermaid
graph TB
    A["**02.数据结构**<br/>核心基础"] --> B["**基础结构**<br/>SDS动态字符串<br/>Dict哈希表"]
    A --> C["**5种基本类型**<br/>String/List<br/>Hash/Set/ZSet"]
    A --> D["**编码优化**<br/>EMBSTR/INT<br/>ListPack/SkipList"]
    
    B --> E["**渐进式Rehash**"]
    C --> F["**数据结构选型**"]
    
    style A fill:#4caf50,stroke:#2e7d32,stroke-width:3px,color:#fff
    style B fill:#66bb6a,stroke:#388e3c,stroke-width:2px,color:#fff
    style C fill:#66bb6a,stroke:#388e3c,stroke-width:2px,color:#fff
    style D fill:#66bb6a,stroke:#388e3c,stroke-width:2px,color:#fff
    style E fill:#81c784,stroke:#43a047,stroke-width:2px
    style F fill:#81c784,stroke:#43a047,stroke-width:2px
```

**主要内容**：
- SDS 动态字符串原理与优化
- Dict 字典与渐进式 rehash
- String/List/Hash/Set/ZSet 实现
- 多态编码与内存优化
- 跳表 (Skip List) 详解

**适合读者**：需要深入理解数据结构的开发者

---

#### [03 - 高级数据结构：Stream 与 HyperLogLog](./03-高级数据结构Stream与HyperLogLog.md) ⭐⭐⭐⭐
**关键词**：Stream、消费者组、HyperLogLog、Geo、Bitmap

```mermaid
graph LR
    A["**03.高级结构**"] --> B["**Stream**<br/>消息队列<br/>消费者组<br/>Radix Tree"]
    A --> C["**HyperLogLog**<br/>基数统计<br/>概率算法<br/>12KB内存"]
    A --> D["**其他**<br/>Geo地理位置<br/>Bitmap位图<br/>BitField位域"]
    
    B --> E["**PEL机制**"]
    C --> F["**稀疏/密集编码**"]
    
    style A fill:#2196f3,stroke:#0d47a1,stroke-width:3px,color:#fff
    style B fill:#42a5f5,stroke:#1565c0,stroke-width:2px,color:#fff
    style C fill:#42a5f5,stroke:#1565c0,stroke-width:2px,color:#fff
    style D fill:#42a5f5,stroke:#1565c0,stroke-width:2px,color:#fff
```

**主要内容**：
- Stream 流数据结构与应用
- 消费者组与 ACK 机制
- HyperLogLog 基数统计原理
- Geo 地理位置实现
- Bitmap 与 BitField 应用

**适合读者**：需要使用高级特性的开发者

---

#### [04 - 事件驱动网络模型](./04-事件驱动网络模型.md) ⭐⭐⭐⭐⭐
**关键词**：事件循环、IO多路复用、epoll/kqueue、IO线程

```mermaid
graph TB
    A["**04.网络模型**<br/>核心机制"] --> B["**事件循环**<br/>aeMain<br/>文件事件<br/>时间事件"]
    A --> C["**IO多路复用**<br/>epoll/kqueue<br/>select"]
    A --> D["**网络通信**<br/>接受连接<br/>读取命令<br/>发送响应"]
    A --> E["**IO线程**<br/>Redis 6.0+<br/>多线程IO"]
    
    style A fill:#9c27b0,stroke:#6a1b9a,stroke-width:3px,color:#fff
    style B fill:#ab47bc,stroke:#7b1fa2,stroke-width:2px,color:#fff
    style C fill:#ab47bc,stroke:#7b1fa2,stroke-width:2px,color:#fff
    style D fill:#ab47bc,stroke:#7b1fa2,stroke-width:2px,color:#fff
    style E fill:#ab47bc,stroke:#7b1fa2,stroke-width:2px,color:#fff
```

**主要内容**：
- Reactor 事件驱动模型
- ae 事件循环实现
- IO 多路复用原理与选择
- 完整网络通信流程
- Redis 6.0 多线程 IO

**适合读者**：关注高性能网络编程的开发者

---

### 第二部分：持久化与高可用（05-06）

#### [05 - 持久化机制：RDB 与 AOF](./05-持久化机制RDB与AOF.md) ⭐⭐⭐⭐⭐
**关键词**：RDB快照、AOF日志、混合持久化、数据安全

```mermaid
graph LR
    A["**05.持久化**<br/>数据保障"] --> B["**RDB快照**<br/>全量二进制<br/>fork子进程<br/>COW机制"]
    A --> C["**AOF日志**<br/>增量命令<br/>fsync策略<br/>AOF重写"]
    A --> D["**混合持久化**<br/>RDB+AOF<br/>Redis 4.0+<br/>生产推荐"]
    
    B --> E["**备份恢复**"]
    C --> F["**数据安全**"]
    
    style A fill:#ff5722,stroke:#bf360c,stroke-width:3px,color:#fff
    style B fill:#ff7043,stroke:#d84315,stroke-width:2px,color:#fff
    style C fill:#ff7043,stroke:#d84315,stroke-width:2px,color:#fff
    style D fill:#ff7043,stroke:#d84315,stroke-width:2px,color:#fff
```

**主要内容**：
- RDB 快照原理与触发机制
- AOF 日志与同步策略
- AOF 重写压缩原理
- 混合持久化最佳实践
- 灾难恢复方案

**适合读者**：关注数据安全的运维人员和架构师

---

#### [06 - 高可用：复制、集群与哨兵](./06-高可用：复制集群与哨兵.md) ⭐⭐⭐⭐⭐
**关键词**：主从复制、哨兵Sentinel、集群Cluster、Gossip协议

```mermaid
graph TB
    A["**06.高可用**<br/>分布式方案"] --> B["**主从复制**<br/>数据冗余<br/>读写分离<br/>全量/增量同步"]
    A --> C["**哨兵模式**<br/>故障检测<br/>自动故障转移<br/>中小规模"]
    A --> D["**集群模式**<br/>数据分片<br/>横向扩展<br/>去中心化"]
    
    B --> E["**repl_backlog**"]
    C --> F["**Raft选举**"]
    D --> G["**Gossip协议**<br/>16384槽位"]
    
    style A fill:#00bcd4,stroke:#006064,stroke-width:3px,color:#fff
    style B fill:#26c6da,stroke:#00838f,stroke-width:2px,color:#fff
    style C fill:#26c6da,stroke:#00838f,stroke-width:2px,color:#fff
    style D fill:#26c6da,stroke:#00838f,stroke-width:2px,color:#fff
```

**主要内容**：
- 主从复制完整流程
- 哨兵模式故障转移机制
- Redis Cluster 分片原理
- Gossip 协议通信机制
- 高可用方案选型建议

**适合读者**：架构师、运维工程师

---

### 第三部分：内存与优化（07-09）

#### [07 - 内存管理与淘汰策略](./07-内存管理与淘汰策略.md) ⭐⭐⭐⭐
**关键词**：内存管理、过期删除、LRU/LFU、内存优化

```mermaid
graph LR
    A["**07.内存管理**"] --> B["**内存分配**<br/>jemalloc<br/>内存统计<br/>碎片整理"]
    A --> C["**过期删除**<br/>惰性删除<br/>定期删除<br/>混合策略"]
    A --> D["**淘汰策略**<br/>8种策略<br/>LRU/LFU<br/>内存优化"]
    
    C --> E["**serverCron**"]
    D --> F["**maxmemory-policy**"]
    
    style A fill:#ffc107,stroke:#f57c00,stroke-width:3px,color:#fff
    style B fill:#ffca28,stroke:#f57f17,stroke-width:2px,color:#fff
    style C fill:#ffca28,stroke:#f57f17,stroke-width:2px,color:#fff
    style D fill:#ffca28,stroke:#f57f17,stroke-width:2px,color:#fff
```

**主要内容**：
- Redis 内存分配器
- 过期键删除机制
- 8 种内存淘汰策略
- LRU 与 LFU 算法
- 内存优化最佳实践

**适合读者**：性能调优工程师

---

#### [08 - 使用场景与最佳实践](./08-使用场景与最佳实践.md) ⭐⭐⭐⭐⭐
**关键词**：实战案例、性能优化、安全运维、生产经验

```mermaid
graph TB
    A["**08.实战指南**<br/>生产经验"] --> B["**核心场景**<br/>缓存/Session<br/>计数器/排行榜<br/>消息队列/分布式锁"]
    A --> C["**实战案例**<br/>秒杀系统<br/>Feed流<br/>在线统计"]
    A --> D["**性能优化**<br/>Pipeline<br/>连接池<br/>Lua脚本"]
    A --> E["**安全运维**<br/>监控告警<br/>备份恢复<br/>故障排查"]
    
    style A fill:#8bc34a,stroke:#558b2f,stroke-width:3px,color:#fff
    style B fill:#9ccc65,stroke:#689f38,stroke-width:2px,color:#fff
    style C fill:#9ccc65,stroke:#689f38,stroke-width:2px,color:#fff
    style D fill:#9ccc65,stroke:#689f38,stroke-width:2px,color:#fff
    style E fill:#9ccc65,stroke:#689f38,stroke-width:2px,color:#fff
```

**主要内容**：
- 核心使用场景详解
- 电商秒杀系统实战
- 社交媒体 Feed 流
- 性能优化技巧
- 安全配置与运维监控

**适合读者**：全栈开发者、架构师

---

#### [09 - 数据物理存储详解](./09-数据物理存储详解.md) ⭐⭐⭐⭐
**关键词**：RDB格式、AOF格式、字节级存储、混合持久化、文件结构

```mermaid
graph LR
    A["**09.物理存储**<br/>字节级分析"] --> B["**RDB格式**<br/>二进制结构<br/>长度编码<br/>压缩算法"]
    A --> C["**AOF格式**<br/>RESP协议<br/>命令编码<br/>混合持久化"]
    A --> D["**对象编码**<br/>String/List/Hash<br/>ZSet存储格式<br/>优化技术"]
    
    B --> E["**LZF压缩**"]
    C --> F["**文件分析工具**"]
    
    style A fill:#795548,stroke:#4e342e,stroke-width:3px,color:#fff
    style B fill:#a1887f,stroke:#5d4037,stroke-width:2px,color:#fff
    style C fill:#a1887f,stroke:#5d4037,stroke-width:2px,color:#fff
    style D fill:#a1887f,stroke:#5d4037,stroke-width:2px,color:#fff
```

**主要内容**：
- RDB 文件字节级结构详解
- AOF RESP 协议编码格式
- 各种数据类型的物理存储
- LZF 压缩与整数优化
- 混合持久化文件格式
- redis-check-rdb/aof 工具使用

**适合读者**：需要深入了解存储原理的开发者、数据恢复工程师

---

## 🎯 学习路线图

### 初学者路线

```mermaid
graph LR
    Start["**开始学习**"] --> A1["**01.架构概览**<br/>了解整体"]
    A1 --> A2["**02.数据结构**<br/>掌握基础"]
    A2 --> A3["**08.使用场景**<br/>实战应用"]
    A3 --> A4["**05.持久化**<br/>数据安全"]
    
    style Start fill:#4caf50,stroke:#2e7d32,stroke-width:3px,color:#fff
    style A1 fill:#ff9800,stroke:#e65100,stroke-width:2px,color:#fff
    style A2 fill:#2196f3,stroke:#0d47a1,stroke-width:2px,color:#fff
    style A3 fill:#9c27b0,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style A4 fill:#f44336,stroke:#b71c1c,stroke-width:2px,color:#fff
```

**建议顺序**：01 → 02 → 08 → 05 → 06 → 07 → 04 → 03

---

### 进阶开发者路线

```mermaid
graph LR
    Start["**已有基础**"] --> B1["**04.网络模型**<br/>理解性能"]
    B1 --> B2["**03.高级结构**<br/>扩展能力"]
    B2 --> B3["**06.高可用**<br/>架构设计"]
    B3 --> B4["**07.内存管理**<br/>性能调优"]
    
    style Start fill:#4caf50,stroke:#2e7d32,stroke-width:3px,color:#fff
    style B1 fill:#ff5722,stroke:#bf360c,stroke-width:2px,color:#fff
    style B2 fill:#00bcd4,stroke:#006064,stroke-width:2px,color:#fff
    style B3 fill:#9c27b0,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style B4 fill:#ff9800,stroke:#e65100,stroke-width:2px,color:#fff
```

**建议顺序**：04 → 03 → 06 → 07 → 深入源码分析

---

## 📊 Redis 技术全景图

```mermaid
mindmap
  root((**Redis 技术体系**))
    **基础架构**
      单线程模型
      事件驱动
      IO多路复用
      命令处理流程
    **数据结构**
      5种基本类型
      底层编码优化
      Stream流
      HyperLogLog
      Geo/Bitmap
    **持久化**
      RDB快照
      AOF日志
      混合持久化
      数据恢复
    **高可用**
      主从复制
      哨兵模式
      集群模式
      Gossip协议
    **内存管理**
      内存分配
      过期删除
      淘汰策略
      碎片整理
    **性能优化**
      Pipeline批量
      Lua脚本
      读写分离
      IO线程
    **实战应用**
      缓存系统
      计数器
      排行榜
      消息队列
      分布式锁
```

---

## 📈 Redis 核心指标速查

### 性能指标

| 指标 | 命令 | 正常值 | 说明 |
|------|------|--------|------|
| **QPS** | INFO stats | 10万+ | 每秒查询数 |
| **延迟** | --latency | < 1ms | 命令响应时间 |
| **内存使用** | INFO memory | < maxmemory | 已用内存 |
| **碎片率** | INFO memory | 1.0-1.5 | mem_fragmentation_ratio |
| **连接数** | INFO clients | < 10000 | connected_clients |

### 持久化指标

| 指标 | 说明 | 关注点 |
|------|------|--------|
| **rdb_last_save_time** | 上次RDB时间 | 是否过久 |
| **rdb_changes_since_save** | 未保存的修改 | 数据丢失风险 |
| **aof_current_size** | AOF文件大小 | 是否需要重写 |
| **aof_last_rewrite_time_sec** | 重写耗时 | 性能影响 |

### 高可用指标

| 指标 | 说明 | 告警阈值 |
|------|------|----------|
| **connected_slaves** | 从节点数量 | < 预期值 |
| **master_repl_offset** | 复制偏移量 | 与从节点差距大 |
| **cluster_state** | 集群状态 | != ok |
| **cluster_slots_ok** | 正常槽位数 | < 16384 |

---

## 🛠️ 常用命令速查

### 监控诊断

```bash
# 实时统计
redis-cli --stat

# 延迟分析
redis-cli --latency

# 大key分析
redis-cli --bigkeys

# 内存分析
redis-cli --memkeys

# 慢查询
SLOWLOG GET 10

# 客户端列表
CLIENT LIST

# 实时监控
MONITOR
```

### 持久化管理

```bash
# 触发RDB
BGSAVE

# 触发AOF重写
BGREWRITEAOF

# 查看最后保存时间
LASTSAVE

# 查看持久化状态
INFO persistence
```

### 集群管理

```bash
# 查看集群信息
CLUSTER INFO

# 查看节点信息
CLUSTER NODES

# 查看槽位分配
CLUSTER SLOTS

# 检查集群健康
redis-cli --cluster check
```

---

## 🔥 生产环境推荐配置

### 单机/主从配置

```bash
# ========== 基础配置 ==========
bind 0.0.0.0
port 6379
protected-mode yes
requirepass your-strong-password
maxclients 10000

# ========== 内存配置 ==========
maxmemory 4gb
maxmemory-policy allkeys-lru
maxmemory-samples 5

# ========== 持久化配置 ==========
# RDB
save 900 1
save 300 10
save 60 10000
rdbcompression yes

# AOF
appendonly yes
appendfsync everysec
no-appendfsync-on-rewrite no
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb

# 混合持久化
aof-use-rdb-preamble yes

# ========== 复制配置 ==========
repl-backlog-size 64mb
repl-timeout 60

# ========== 性能优化 ==========
hz 10
tcp-backlog 511
tcp-keepalive 300

# IO线程（Redis 6.0+）
io-threads 4
io-threads-do-reads yes

# 碎片整理
activedefrag yes
active-defrag-threshold-lower 10

# ========== 安全配置 ==========
rename-command FLUSHALL ""
rename-command FLUSHDB ""
rename-command CONFIG "CONFIG-ADMIN-ONLY"
rename-command KEYS ""
```

### 哨兵配置

```bash
# sentinel.conf
sentinel monitor mymaster 192.168.1.100 6379 2
sentinel auth-pass mymaster your-password
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 60000
sentinel parallel-syncs mymaster 1
```

### 集群配置

```bash
# redis.conf
cluster-enabled yes
cluster-config-file nodes.conf
cluster-node-timeout 5000
cluster-require-full-coverage no
```

---

## 📚 扩展阅读

### 官方资源

- [Redis 官方文档](https://redis.io/docs/)
- [Redis 命令参考](https://redis.io/commands/)
- [Redis GitHub](https://github.com/redis/redis)

### 推荐书籍

- 《Redis 设计与实现》 - 黄健宏
- 《Redis 深度历险》 - 钱文品
- 《Redis 实战》 - Josiah L. Carlson

### 学习资源

- Redis University (免费在线课程)
- Redis Labs 技术博客
- Redis Weekly (每周资讯)

---

## 🎓 文档使用说明

### 图表说明

本系列文档使用 Mermaid 绘制图表，图表特点：
- **字体加粗**：关键节点和文字
- **背景颜色淡**：不遮挡文字
- **颜色编码**：
  - 🔴 红色：关键流程、主节点
  - 🔵 蓝色：从节点、普通流程
  - 🟢 绿色：成功状态、推荐选项
  - 🟠 橙色：警告、注意事项
  - 🟣 紫色：高级特性

### 代码示例

- ✅ 标记：推荐的做法
- ❌ 标记：不推荐的做法
- 💡 提示：重要提示
- ⚠️ 警告：需要特别注意

---

## 💬 反馈与贡献

如有问题或建议，欢迎通过以下方式反馈：
- 提交 Issue
- 发起 Pull Request
- 邮件联系

---

## 📄 版权声明

本文档基于 Redis 源码分析编写，内容仅供学习参考。

Redis 源码遵循以下许可证：
- Redis 7.4.x - 8.x：RSALv2/SSPLv1/AGPLv3 三重许可
- Redis 7.2.x 及更早：BSD 3-Clause

---

## 🏁 快速开始

**推荐阅读顺序**（约需 9-11 小时）：

1. ⏱️ 30分钟 - [01.架构概览](./01-Redis架构概览.md) - 建立整体认知
2. ⏱️ 90分钟 - [02.数据结构](./02-数据结构实现详解.md) - 掌握核心基础
3. ⏱️ 60分钟 - [08.使用场景](./08-使用场景与最佳实践.md) - 实战应用
4. ⏱️ 45分钟 - [09.数据物理存储](./09-数据物理存储详解.md) - 深入存储原理
4. ⏱️ 60分钟 - [05.持久化](./05-持久化机制RDB与AOF.md) - 数据安全
5. ⏱️ 90分钟 - [06.高可用](./06-高可用：复制集群与哨兵.md) - 架构设计
6. ⏱️ 60分钟 - [04.网络模型](./04-事件驱动网络模型.md) - 性能原理
7. ⏱️ 45分钟 - [07.内存管理](./07-内存管理与淘汰策略.md) - 优化调优
8. ⏱️ 45分钟 - [03.高级结构](./03-高级数据结构Stream与HyperLogLog.md) - 扩展能力

**立即开始** → [01.Redis架构概览](./01-Redis架构概览.md)

---

**最后更新**: 2025-11-24  
**文档版本**: v1.0  
**Redis 版本**: 8.0+

---

<div align="center">

**⭐ 如果觉得有帮助，请 Star 支持 ⭐**

[返回顶部](#redis-源码分析完整指南)

</div>

