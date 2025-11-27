# Redis 持久化机制：RDB 与 AOF

## 目录
- [1. 概述](#1-概述)
- [2. RDB 快照](#2-rdb-快照)
- [3. AOF 日志](#3-aof-日志)
- [4. 混合持久化](#4-混合持久化)
- [5. 对比与选择](#5-对比与选择)

---

## 1. 概述

Redis 提供两种持久化方式：**RDB (快照)** 和 **AOF (日志)**，确保数据不丢失。

### 1.1 持久化对比

| 特性 | RDB | AOF |
|------|-----|-----|
| **持久化方式** | 全量数据快照 | 增量命令日志 |
| **文件大小** | 紧凑，压缩 | 较大 |
| **恢复速度** | 快 | 慢 |
| **数据完整性** | 可能丢失部分数据 | 更少丢失 |
| **性能影响** | fork阻塞 | 每次写入 |
| **适用场景** | 备份、容灾 | 数据安全要求高 |

### 1.2 整体架构

```mermaid
graph TB
    subgraph "**Redis 内存数据**"
        style Redis内存数据 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
        MEM["**内存数据库**<br/>dict字典"]
    end
    
    subgraph "**RDB 持久化**"
        style RDB持久化 fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
        SAVE["**SAVE 阻塞保存**"]
        BGSAVE["**BGSAVE 后台保存**"]
        RDB["**dump.rdb**<br/>二进制快照"]
    end
    
    subgraph "**AOF 持久化**"
        style AOF持久化 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
        APPEND["**追加命令**"]
        REWRITE["**AOF重写**"]
        AOF["**appendonly.aof**<br/>命令日志"]
    end
    
    subgraph "**混合持久化 Redis 4.0+**"
        style 混合持久化Redis4.0 fill:#fff3e0,stroke:#e65100,stroke-width:2px
        HYBRID["**RDB快照 + AOF增量**<br/>最佳实践"]
    end
    
    MEM --> SAVE
    MEM --> BGSAVE
    SAVE --> RDB
    BGSAVE --> RDB
    
    MEM --> APPEND
    APPEND --> AOF
    AOF --> REWRITE
    REWRITE --> AOF
    
    MEM --> HYBRID
    
    RDB -.->|恢复| MEM
    AOF -.->|恢复| MEM
    HYBRID -.->|恢复| MEM
    
    style MEM fill:#1976d2,stroke:#0d47a1,stroke-width:3px,color:#fff
    style SAVE fill:#ab47bc,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style BGSAVE fill:#ab47bc,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style RDB fill:#9c27b0,stroke:#6a1b9a,stroke-width:3px,color:#fff
    style APPEND fill:#66bb6a,stroke:#2e7d32,stroke-width:2px,color:#fff
    style REWRITE fill:#66bb6a,stroke:#2e7d32,stroke-width:2px,color:#fff
    style AOF fill:#4caf50,stroke:#2e7d32,stroke-width:3px,color:#fff
    style HYBRID fill:#ff9800,stroke:#e65100,stroke-width:3px,color:#fff
```

---

## 2. RDB 快照

### 2.1 工作原理

RDB 将某个时间点的**全量数据**保存到磁盘，生成二进制文件 `dump.rdb`。

```mermaid
sequenceDiagram
    participant Client as **客户端**
    participant Main as **主进程**
    participant Child as **子进程**
    participant Disk as **磁盘**
    
    Client->>Main: **BGSAVE 命令**
    Main->>Main: **fork() 创建子进程**
    
    Note over Main,Child: **Copy-On-Write 机制**
    Main-->>Client: **返回 Background saving started**
    
    Main->>Main: **继续处理命令**
    
    par 主进程继续服务
        Client->>Main: **SET key1 value1**
        Main->>Main: **修改数据<br/>触发COW复制页**
    and 子进程保存数据
        Child->>Child: **遍历所有数据库**
        Child->>Child: **序列化对象**
        Child->>Disk: **写入 temp-xxx.rdb**
    end
    
    Child->>Child: **写入完成**
    Child->>Disk: **rename temp.rdb -> dump.rdb<br/>原子替换**
    Child->>Main: **发送信号通知完成**
    Main->>Main: **更新统计信息**
    
    rect rgba(76, 175, 80, 0.1)
        Note over Main,Disk: **恢复时加载RDB**
        Main->>Disk: **读取 dump.rdb**
        Disk->>Main: **返回数据**
        Main->>Main: **反序列化到内存**
    end
```

### 2.2 触发方式

#### **1. 手动触发**

```bash
# SAVE - 阻塞式保存（生产环境禁用）
SAVE

# BGSAVE - 后台保存（推荐）
BGSAVE
```

#### **2. 自动触发**

配置文件设置：

```bash
# redis.conf

# 900秒内至少1个key改变
save 900 1

# 300秒内至少10个key改变
save 300 10

# 60秒内至少10000个key改变
save 60 10000

# 关闭自动RDB
save ""
```

#### **3. 其他触发场景**

- `SHUTDOWN` 命令
- 主从复制时，主节点自动 BGSAVE
- `FLUSHALL` 命令（如果开启RDB）

### 2.3 RDB 文件格式

```mermaid
graph LR
    subgraph "**RDB 文件结构**"
        style RDB文件结构 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
        MAGIC["**REDIS<br/>魔数 5字节**"]
        VER["**0009<br/>版本 4字节**"]
        AUX["**辅助信息<br/>redis-ver等**"]
        DB["**数据库数据<br/>DB 0**"]
        DB1["**数据库数据<br/>DB 1**"]
        EOF["**EOF标志<br/>1字节**"]
        CRC["**CRC64校验<br/>8字节**"]
    end
    
    MAGIC --> VER
    VER --> AUX
    AUX --> DB
    DB --> DB1
    DB1 --> EOF
    EOF --> CRC
    
    style MAGIC fill:#42a5f5,stroke:#0d47a1,stroke-width:2px,color:#fff
    style VER fill:#42a5f5,stroke:#0d47a1,stroke-width:2px,color:#fff
    style AUX fill:#66bb6a,stroke:#2e7d32,stroke-width:2px,color:#fff
    style DB fill:#ffa726,stroke:#ef6c00,stroke-width:2px,color:#fff
    style DB1 fill:#ffa726,stroke:#ef6c00,stroke-width:2px,color:#fff
    style EOF fill:#ef5350,stroke:#c62828,stroke-width:2px,color:#fff
    style CRC fill:#ab47bc,stroke:#6a1b9a,stroke-width:2px,color:#fff
```

**数据库部分结构**：

```
+--------------+
| SELECTDB     | 1字节，标识数据库开始
+--------------+
| db_number    | 数据库编号
+--------------+
| RESIZEDB     | 哈希表大小信息
+--------------+
| db_size      | 键值对数量
| expires_size | 过期键数量
+--------------+
| key-value对  |
| 类型 | key | value | expire |
+--------------+
| ...          | 更多键值对
+--------------+
```

### 2.4 优缺点

**优点**：
- ✅ 紧凑的二进制文件，适合备份
- ✅ 恢复速度快
- ✅ 对性能影响小（fork后主进程继续服务）
- ✅ 适合大数据集的定时备份

**缺点**：
- ❌ 可能丢失最后一次快照后的数据
- ❌ fork 子进程时会阻塞（数据量大时）
- ❌ 大数据集 fork 内存占用高（COW）

---

## 3. AOF 日志

### 3.1 工作原理

AOF (Append Only File) 记录每个**写命令**，以日志形式追加到文件。

```mermaid
flowchart TD
    Start["**客户端写命令**<br/>SET key value"] --> Exec["**执行命令**<br/>更新内存"]
    
    Exec --> Append["**追加到 AOF缓冲区**<br/>server.aof_buf"]
    
    Append --> BeforeS["**beforeSleep 回调**"]
    
    BeforeS --> Sync{"**fsync策略**"}
    
    Sync -->|always| F1["**每次都 fsync**<br/>最安全，最慢"]
    Sync -->|everysec| F2["**每秒 fsync**<br/>默认，平衡"]
    Sync -->|no| F3["**不主动 fsync**<br/>OS决定，最快"]
    
    F1 --> Write["**写入AOF文件**"]
    F2 --> Write
    F3 --> Write
    
    Write --> Done["**持久化完成**"]
    
    Done -.-> Trigger{"**触发重写条件？**"}
    Trigger -->|是| Rewrite["**AOF文件过大**"]
    Rewrite --> BgRewrite["**BGREWRITEAOF**"]
    BgRewrite --> Fork["**fork子进程**"]
    Fork --> Scan["**扫描内存数据**"]
    Scan --> NewAOF["**生成新AOF文件**<br/>只包含当前数据的命令"]
    NewAOF --> Replace["**原子替换旧AOF**"]
    
    style Start fill:#4caf50,stroke:#2e7d32,stroke-width:3px,color:#fff
    style Exec fill:#2196f3,stroke:#0d47a1,stroke-width:2px,color:#fff
    style Append fill:#ff9800,stroke:#e65100,stroke-width:2px,color:#fff
    style Sync fill:#9c27b0,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style F1 fill:#ef5350,stroke:#c62828,stroke-width:2px,color:#fff
    style F2 fill:#ffa726,stroke:#ef6c00,stroke-width:2px,color:#fff
    style F3 fill:#66bb6a,stroke:#388e3c,stroke-width:2px,color:#fff
    style Write fill:#42a5f5,stroke:#0d47a1,stroke-width:3px,color:#fff
```

### 3.2 同步策略

```bash
# redis.conf

# 每次写入都 fsync（最安全，性能最差）
appendfsync always

# 每秒 fsync 一次（默认，推荐）
appendfsync everysec

# 不主动 fsync，由操作系统决定（性能最好，可能丢失较多数据）
appendfsync no
```

**性能对比**：

| 策略 | 性能 | 数据安全性 | 最多丢失 |
|------|------|-----------|----------|
| **always** | ⭐⭐ | ⭐⭐⭐⭐⭐ | 0条命令 |
| **everysec** | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ | 1秒数据 |
| **no** | ⭐⭐⭐⭐⭐ | ⭐⭐ | OS缓冲区数据 |

### 3.3 AOF 重写

随着时间推移，AOF 文件会越来越大，需要**重写**压缩。

**重写原理**：
- 不读取旧 AOF 文件
- 直接从内存数据生成命令
- 多条命令合并为一条（如 LPUSH）

```mermaid
sequenceDiagram
    participant Main as **主进程**
    participant Child as **子进程**
    participant OldAOF as **旧AOF**
    participant NewAOF as **新AOF**
    participant RewriteBuf as **重写缓冲区**
    
    Main->>Main: **触发AOF重写**
    Main->>Child: **fork() 子进程**
    
    Note over Main,RewriteBuf: **重写期间，命令写两处**
    
    par 主进程继续服务
        Main->>Main: **SET key1 value1**
        Main->>OldAOF: **追加到旧AOF**
        Main->>RewriteBuf: **追加到重写缓冲区**
    and 子进程重写AOF
        Child->>Child: **遍历所有数据库**
        Child->>Child: **生成最新命令**
        Child->>NewAOF: **写入新AOF文件**
    end
    
    Child->>Main: **通知重写完成**
    
    rect rgba(244, 67, 54, 0.1)
        Note over Main: **短暂阻塞，完成切换**
        Main->>Main: **阻塞主进程**
        Main->>NewAOF: **追加重写缓冲区命令**
        Main->>NewAOF: **rename 原子替换**
        Main->>Main: **恢复服务**
    end
```

**触发条件**：

```bash
# redis.conf

# AOF文件增长超过上次重写后大小的100%
auto-aof-rewrite-percentage 100

# AOF文件最小64MB才触发重写
auto-aof-rewrite-min-size 64mb
```

**手动触发**：

```bash
BGREWRITEAOF
```

### 3.4 AOF 文件格式

AOF 使用 **RESP 协议**格式存储命令：

```
# 示例：SET key value EX 100
*4
$3
SET
$3
key
$5
value
$2
EX
$3
100
```

### 3.5 优缺点

**优点**：
- ✅ 数据更安全（everysec 最多丢失1秒）
- ✅ 以日志形式追加，不易损坏
- ✅ 可读的文本格式，可手动修复
- ✅ AOF重写可压缩文件

**缺点**：
- ❌ 文件体积大于RDB
- ❌ 恢复速度慢于RDB
- ❌ 性能开销较大（每次写入）
- ❌ 某些bug可能导致数据不一致

---

## 4. 混合持久化

### 4.1 概述

Redis 4.0+ 支持**混合持久化**，结合 RDB 和 AOF 优点。

```mermaid
graph LR
    subgraph "**混合AOF文件结构**"
        style 混合AOF文件结构 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
        START["**文件开始**"]
        RDB_PART["**RDB格式**<br/>全量数据快照"]
        AOF_PART["**AOF格式**<br/>增量命令日志**"]
        END["**文件结束**"]
    end
    
    START --> RDB_PART
    RDB_PART --> AOF_PART
    AOF_PART --> END
    
    style START fill:#4caf50,stroke:#2e7d32,stroke-width:2px,color:#fff
    style RDB_PART fill:#9c27b0,stroke:#6a1b9a,stroke-width:3px,color:#fff
    style AOF_PART fill:#ff9800,stroke:#e65100,stroke-width:3px,color:#fff
    style END fill:#f44336,stroke:#b71c1c,stroke-width:2px,color:#fff
```

### 4.2 工作原理

**AOF重写时**：
1. 子进程以 RDB 格式写入全量数据
2. 主进程的增量命令以 AOF 格式追加
3. 最终得到：**RDB + AOF** 的混合文件

**恢复时**：
1. 先加载 RDB 部分（快速）
2. 再重放 AOF 部分（补充增量）

### 4.3 配置

```bash
# redis.conf

# 开启混合持久化（Redis 5.0+ 默认开启）
aof-use-rdb-preamble yes
```

### 4.4 优势

- ✅ 恢复速度快（RDB部分）
- ✅ 数据更完整（AOF增量部分）
- ✅ 文件体积适中
- ✅ **生产环境推荐配置**

---

## 5. 对比与选择

### 5.1 完整对比

| 维度 | RDB | AOF | 混合持久化 |
|------|-----|-----|-----------|
| **文件大小** | 小 | 大 | 中 |
| **恢复速度** | 快 | 慢 | 较快 |
| **数据完整性** | 丢失间隔数据 | 最多丢失1秒 | 最多丢失1秒 |
| **资源消耗** | fork时较高 | 持续写入 | 综合 |
| **兼容性** | 跨版本较好 | 格式可能变化 | 需4.0+ |

### 5.2 选择建议

```mermaid
graph TD
    Start["**选择持久化方案**"] --> Q1{"**数据重要性？**"}
    
    Q1 -->|非常重要| Q2{"**性能要求？**"}
    Q2 -->|高| Hybrid["**混合持久化**<br/>aof-use-rdb-preamble yes<br/>appendfsync everysec"]
    Q2 -->|低| AOF_Always["**AOF always**<br/>appendfsync always<br/>最安全"]
    
    Q1 -->|一般| Q3{"**恢复速度要求？**"}
    Q3 -->|快| Both["**RDB + AOF everysec**<br/>双重保障"]
    Q3 -->|一般| AOF_Sec["**AOF everysec**<br/>默认推荐"]
    
    Q1 -->|不重要| Q4{"**备份需求？**"}
    Q4 -->|需要| RDB_Only["**RDB定时**<br/>save 900 1<br/>定时备份"]
    Q4 -->|不需要| None["**关闭持久化**<br/>纯缓存使用"]
    
    style Start fill:#ff9800,stroke:#e65100,stroke-width:3px,color:#fff
    style Hybrid fill:#4caf50,stroke:#2e7d32,stroke-width:3px,color:#fff
    style AOF_Always fill:#2196f3,stroke:#0d47a1,stroke-width:2px,color:#fff
    style Both fill:#9c27b0,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style AOF_Sec fill:#66bb6a,stroke:#388e3c,stroke-width:2px,color:#fff
    style RDB_Only fill:#ffa726,stroke:#ef6c00,stroke-width:2px,color:#fff
    style None fill:#78909c,stroke:#455a64,stroke-width:2px,color:#fff
```

### 5.3 生产环境最佳实践

#### **推荐配置**

```bash
# redis.conf

# ==========  RDB配置  ==========
save 900 1
save 300 10
save 60 10000
stop-writes-on-bgsave-error yes
rdbcompression yes
rdbchecksum yes
dbfilename dump.rdb
dir /var/lib/redis

# ==========  AOF配置  ==========
appendonly yes
appendfilename "appendonly.aof"
appendfsync everysec
no-appendfsync-on-rewrite no
auto-aof-rewrite-percentage 100
auto-aof-rewrite-min-size 64mb

# ==========  混合持久化  ==========
aof-use-rdb-preamble yes
```

#### **监控指标**

```bash
# 查看持久化状态
INFO persistence

# 关键指标
rdb_last_save_time       # 最后一次RDB时间
rdb_changes_since_save   # 自上次RDB后的改变
aof_enabled              # AOF是否启用
aof_current_size         # AOF当前大小
aof_base_size            # AOF上次重写后大小
aof_last_rewrite_time_sec # 上次重写耗时
```

#### **优化建议**

1. **RDB优化**：
   - 避免所有实例同时BGSAVE
   - 大内存实例增大 `hz` 值
   - 考虑使用 `rdb-save-incremental-fsync`

2. **AOF优化**：
   - 使用 `everysec` 策略
   - 定期手动触发 AOF 重写
   - 避免大命令（使用 pipeline）

3. **混合持久化优化**：
   - 确保 Redis 版本 >= 4.0
   - 监控 AOF 文件大小
   - 定期备份到远程

---

## 6. 总结

### 核心要点

1. **RDB**：全量快照，适合备份和快速恢复
2. **AOF**：增量日志，数据更安全
3. **混合持久化**：综合优势，生产环境首选
4. **双开**：RDB + AOF 同时开启，双重保障

### 灾难恢复

1. **优先级**：AOF > RDB（如果两者都存在）
2. **备份策略**：定期备份RDB到远程
3. **恢复流程**：
   - 停止 Redis
   - 替换 AOF/RDB 文件
   - 启动 Redis
   - 验证数据完整性

---

**上一篇**: [04-事件驱动网络模型](./04-事件驱动网络模型.md)  
**下一篇**: [06-高可用：复制集群与哨兵](./06-高可用：复制集群与哨兵.md)

