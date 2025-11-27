# Redis 架构概览

## 目录
- [1. Redis 简介](#1-redis-简介)
- [2. 整体架构](#2-整体架构)
- [3. 核心模块组成](#3-核心模块组成)
- [4. 启动流程](#4-启动流程)
- [5. 架构图解](#5-架构图解)

---

## 1. Redis 简介

Redis (Remote Dictionary Server) 是一个开源的、基于内存的高性能键值存储系统。它支持多种数据结构，可以用作数据库、缓存和消息中间件。

### 核心特性
- **内存存储**: 数据主要存储在内存中，提供亚毫秒级响应
- **多种数据结构**: String、List、Hash、Set、Sorted Set、Stream、HyperLogLog 等
- **持久化**: 支持 RDB 快照和 AOF 日志两种持久化方式
- **高可用**: 支持主从复制、哨兵模式和集群模式
- **单线程模型**: 核心处理采用单线程 + IO多路复用
- **原子操作**: 所有操作都是原子性的

---

## 2. 整体架构

Redis 采用经典的 C/S (客户端/服务器) 架构，服务器端使用事件驱动模型处理客户端请求。

### 架构层次

```mermaid
graph TB
    subgraph "**客户端层**"
        style 客户端层 fill:#e1f5fe,stroke:#01579b,stroke-width:2px
        A["**redis-cli**"]
        B["**应用程序客户端**"]
        C["**其他客户端**"]
    end
    
    subgraph "**网络通信层**"
        style 网络通信层 fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
        D["**Socket 监听**"]
        E["**协议解析 RESP**"]
        F["**连接管理**"]
    end
    
    subgraph "**事件处理层**"
        style 事件处理层 fill:#fff3e0,stroke:#e65100,stroke-width:2px
        G["**事件循环 ae.c**"]
        H["**文件事件**"]
        I["**时间事件**"]
    end
    
    subgraph "**命令处理层**"
        style 命令处理层 fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px
        J["**命令查找**"]
        K["**命令执行**"]
        L["**返回结果**"]
    end
    
    subgraph "**存储引擎层**"
        style 存储引擎层 fill:#fce4ec,stroke:#880e4f,stroke-width:2px
        M["**内存数据库**"]
        N["**数据结构实现**"]
        O["**键空间管理**"]
    end
    
    subgraph "**持久化层**"
        style 持久化层 fill:#e0f2f1,stroke:#004d40,stroke-width:2px
        P["**RDB 快照**"]
        Q["**AOF 日志**"]
    end
    
    subgraph "**高可用层**"
        style 高可用层 fill:#fff9c4,stroke:#f57f17,stroke-width:2px
        R["**主从复制**"]
        S["**哨兵 Sentinel**"]
        T["**集群 Cluster**"]
    end
    
    A --> D
    B --> D
    C --> D
    
    D --> E
    E --> F
    F --> G
    
    G --> H
    G --> I
    
    H --> J
    J --> K
    K --> L
    
    K --> M
    M --> N
    N --> O
    
    M --> P
    M --> Q
    
    M --> R
    R --> S
    R --> T
    
    style A fill:#b3e5fc,stroke:#01579b,stroke-width:2px
    style B fill:#b3e5fc,stroke:#01579b,stroke-width:2px
    style C fill:#b3e5fc,stroke:#01579b,stroke-width:2px
    style D fill:#ce93d8,stroke:#4a148c,stroke-width:2px
    style E fill:#ce93d8,stroke:#4a148c,stroke-width:2px
    style F fill:#ce93d8,stroke:#4a148c,stroke-width:2px
    style G fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style H fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style I fill:#ffcc80,stroke:#e65100,stroke-width:2px
    style J fill:#a5d6a7,stroke:#1b5e20,stroke-width:2px
    style K fill:#a5d6a7,stroke:#1b5e20,stroke-width:2px
    style L fill:#a5d6a7,stroke:#1b5e20,stroke-width:2px
    style M fill:#f48fb1,stroke:#880e4f,stroke-width:2px
    style N fill:#f48fb1,stroke:#880e4f,stroke-width:2px
    style O fill:#f48fb1,stroke:#880e4f,stroke-width:2px
    style P fill:#80cbc4,stroke:#004d40,stroke-width:2px
    style Q fill:#80cbc4,stroke:#004d40,stroke-width:2px
    style R fill:#fff59d,stroke:#f57f17,stroke-width:2px
    style S fill:#fff59d,stroke:#f57f17,stroke-width:2px
    style T fill:#fff59d,stroke:#f57f17,stroke-width:2px
```

---

## 3. 核心模块组成

### 3.1 服务器核心模块

| 模块 | 源文件 | 功能描述 |
|------|--------|---------|
| **服务器主体** | `server.c/h` | 服务器初始化、全局状态管理、主循环 |
| **网络层** | `networking.c` | 客户端连接管理、协议解析、数据发送 |
| **事件驱动** | `ae.c/h` | 事件循环、文件事件、时间事件处理 |
| **命令处理** | `commands.c` | 命令注册、查找、执行 |
| **数据库** | `db.c` | 数据库操作、键空间管理、过期处理 |

### 3.2 数据结构模块

| 数据结构 | 源文件 | 说明 |
|----------|--------|------|
| **动态字符串** | `sds.c/h` | Simple Dynamic String，Redis 基础字符串 |
| **双端链表** | `adlist.c/h` | 通用双端链表实现 |
| **字典** | `dict.c/h` | 哈希表实现，用于数据库和 Hash 类型 |
| **跳表** | `t_zset.c` | 有序集合的底层实现 |
| **整数集合** | `intset.c/h` | 整数集合，小集合优化 |
| **压缩列表** | `ziplist.c/h` | 紧凑存储的列表结构 |
| **快速列表** | `quicklist.c/h` | List 类型的底层实现 |
| **基数树** | `rax.c/h` | Stream 和集群使用的基数树 |
| **listpack** | `listpack.c/h` | 新的紧凑列表实现 |

### 3.3 持久化模块

| 模块 | 源文件 | 功能 |
|------|--------|------|
| **RDB** | `rdb.c/h` | 快照持久化，全量数据保存 |
| **AOF** | `aof.c` | 追加式日志，增量命令记录 |
| **RIO** | `rio.c/h` | Redis I/O 抽象层 |

### 3.4 高可用模块

| 模块 | 源文件 | 功能 |
|------|--------|------|
| **复制** | `replication.c` | 主从复制实现 |
| **哨兵** | `sentinel.c` | 高可用监控和故障转移 |
| **集群** | `cluster.c/h` | 分布式实现和 Gossip 协议 |

### 3.5 其他重要模块

| 模块 | 源文件 | 功能 |
|------|--------|------|
| **内存管理** | `zmalloc.c/h` | 内存分配统计和管理 |
| **对象系统** | `object.c` | Redis 对象封装和类型系统 |
| **过期删除** | `expire.c` | 键过期策略和删除 |
| **淘汰策略** | `evict.c` | 内存淘汰算法（LRU/LFU） |
| **发布订阅** | `pubsub.c` | 消息发布订阅 |
| **事务** | `multi.c` | MULTI/EXEC 事务实现 |
| **脚本** | `script.c/eval.c` | Lua 脚本支持 |
| **模块系统** | `module.c` | Redis 模块 API |

---

## 4. 启动流程

### 4.1 启动流程图

```mermaid
flowchart TD
    Start["**程序启动 main**"] --> Init1["**初始化配置 initServerConfig**"]
    
    Init1 --> Parse["**解析命令行参数**"]
    Parse --> LoadConf["**加载配置文件**"]
    LoadConf --> CheckMode{"**检查运行模式**"}
    
    CheckMode -->|Sentinel模式| InitSentinel["**初始化哨兵 initSentinel**"]
    CheckMode -->|普通模式| InitServer["**初始化服务器 initServer**"]
    
    InitSentinel --> CreateEL
    InitServer --> CreateEL["**创建事件循环 aeCreateEventLoop**"]
    
    CreateEL --> CreateDB["**创建数据库 db**"]
    CreateDB --> InitNet["**初始化网络 initListeners**"]
    InitNet --> LoadData["**加载持久化数据 loadDataFromDisk**"]
    
    LoadData --> CheckCluster{"**集群模式？**"}
    CheckCluster -->|是| InitCluster["**初始化集群 clusterInit**"]
    CheckCluster -->|否| StartListen
    InitCluster --> StartListen["**开始监听连接**"]
    
    StartListen --> EventLoop["**进入事件循环 aeMain**"]
    EventLoop --> ProcessEvents["**处理事件 aeProcessEvents**"]
    
    ProcessEvents --> FileEvents["**处理文件事件**"]
    ProcessEvents --> TimeEvents["**处理时间事件**"]
    
    FileEvents --> AcceptConn["**接受连接**"]
    FileEvents --> ReadQuery["**读取命令**"]
    FileEvents --> SendReply["**发送响应**"]
    
    TimeEvents --> ServerCron["**服务器定时任务 serverCron**"]
    ServerCron --> CheckExpire["**检查过期键**"]
    ServerCron --> CheckRehash["**渐进式rehash**"]
    ServerCron --> CheckBgsave["**后台保存检查**"]
    
    ProcessEvents --> CheckStop{"**是否停止？**"}
    CheckStop -->|否| ProcessEvents
    CheckStop -->|是| Cleanup["**清理资源**"]
    Cleanup --> End["**程序退出**"]
    
    style Start fill:#ff9800,stroke:#e65100,stroke-width:3px,color:#fff
    style Init1 fill:#2196f3,stroke:#0d47a1,stroke-width:2px,color:#fff
    style InitServer fill:#2196f3,stroke:#0d47a1,stroke-width:2px,color:#fff
    style CreateEL fill:#4caf50,stroke:#1b5e20,stroke-width:2px,color:#fff
    style EventLoop fill:#9c27b0,stroke:#4a148c,stroke-width:3px,color:#fff
    style ProcessEvents fill:#9c27b0,stroke:#4a148c,stroke-width:2px,color:#fff
    style ServerCron fill:#ff5722,stroke:#bf360c,stroke-width:2px,color:#fff
    style End fill:#f44336,stroke:#b71c1c,stroke-width:3px,color:#fff
```

### 4.2 详细启动步骤

#### **第一阶段：初始化准备**

```c
int main(int argc, char **argv) {
    // 1. 初始化库和配置
    zmalloc_set_oom_handler(redisOutOfMemoryHandler);
    srand(time(NULL)^getpid()^tv.tv_usec);
    crc64_init();
    
    // 2. 设置哈希种子
    uint8_t hashseed[16];
    getRandomBytes(hashseed,sizeof(hashseed));
    dictSetHashFunctionSeed(hashseed);
    
    // 3. 检查是否为哨兵模式
    server.sentinel_mode = checkForSentinelMode(argc,argv, exec_name);
    
    // 4. 初始化服务器配置
    initServerConfig();
    
    // 5. 初始化ACL系统
    ACLInit();
    
    // 6. 初始化模块系统
    moduleInitModulesSystem();
}
```

#### **第二阶段：服务器初始化** (`initServer()`)

```c
void initServer(void) {
    // 1. 创建事件循环
    server.el = aeCreateEventLoop(server.maxclients+CONFIG_FDSET_INCR);
    
    // 2. 创建数据库
    server.db = zmalloc(sizeof(redisDb)*server.dbnum);
    for (j = 0; j < server.dbnum; j++) {
        server.db[j].dict = kvstoreCreate(...);
        server.db[j].expires = kvstoreCreate(...);
    }
    
    // 3. 创建监听Socket
    if (server.port != 0 && listenToPort(...) == C_ERR)
        exit(1);
    
    // 4. 注册时间事件（serverCron）
    aeCreateTimeEvent(server.el, 1, serverCron, NULL, NULL);
    
    // 5. 初始化其他子系统
    initPubsub();          // 发布订阅
    replicationScriptCacheInit();  // 复制脚本缓存
    scriptingInit(...);    // 脚本引擎
}
```

#### **第三阶段：加载数据**

```c
void loadDataFromDisk(void) {
    long long start = ustime();
    
    // 优先加载AOF，否则加载RDB
    if (server.aof_state == AOF_ON) {
        if (loadAppendOnlyFiles(...) == C_OK)
            serverLog(LL_NOTICE,"DB loaded from append only file");
    } else {
        rdbSaveInfo rsi = RDB_SAVE_INFO_INIT;
        if (rdbLoad(..., &rsi, RDBFLAGS_NONE) == C_OK) {
            serverLog(LL_NOTICE,"DB loaded from disk");
        }
    }
}
```

#### **第四阶段：进入事件循环**

```c
void aeMain(aeEventLoop *eventLoop) {
    eventLoop->stop = 0;
    while (!eventLoop->stop) {
        // 执行beforesleep回调
        if (eventLoop->beforesleep != NULL)
            eventLoop->beforesleep(eventLoop);
        
        // 处理事件
        aeProcessEvents(eventLoop, AE_ALL_EVENTS|AE_CALL_AFTER_SLEEP);
    }
}
```

---

## 5. 架构图解

### 5.1 Redis 核心数据结构关系图

```mermaid
graph TB
    subgraph "**redisServer 全局结构**"
        style redisServer全局结构 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
        Server["**server (redisServer)**<br/>全局唯一服务器状态"]
    end
    
    subgraph "**数据库层**"
        style 数据库层 fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
        DB["**db[] 数据库数组**<br/>默认16个数据库"]
        Dict["**dict 键空间**<br/>存储所有键值对"]
        Expires["**expires 过期字典**<br/>存储过期时间"]
    end
    
    subgraph "**对象系统**"
        style 对象系统 fill:#fff3e0,stroke:#e65100,stroke-width:2px
        RObj["**redisObject**<br/>类型 | 编码 | 引用计数"]
        String["**String 字符串**"]
        List["**List 列表**"]
        Hash["**Hash 哈希**"]
        Set["**Set 集合**"]
        ZSet["**ZSet 有序集合**"]
    end
    
    subgraph "**底层数据结构**"
        style 底层数据结构 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
        SDS["**SDS 动态字符串**"]
        DictDS["**Dict 哈希表**"]
        QL["**QuickList 快速列表**"]
        IntSet["**IntSet 整数集合**"]
        ZSkipList["**ZSkipList 跳表**"]
        ListPack["**ListPack 紧凑列表**"]
    end
    
    Server --> DB
    DB --> Dict
    DB --> Expires
    
    Dict --> RObj
    RObj --> String
    RObj --> List
    RObj --> Hash
    RObj --> Set
    RObj --> ZSet
    
    String --> SDS
    List --> QL
    Hash --> DictDS
    Hash --> ListPack
    Set --> DictDS
    Set --> IntSet
    ZSet --> ZSkipList
    ZSet --> DictDS
    
    style Server fill:#1976d2,stroke:#0d47a1,stroke-width:3px,color:#fff
    style DB fill:#9c27b0,stroke:#4a148c,stroke-width:2px,color:#fff
    style Dict fill:#7b1fa2,stroke:#4a148c,stroke-width:2px,color:#fff
    style Expires fill:#7b1fa2,stroke:#4a148c,stroke-width:2px,color:#fff
    style RObj fill:#f57c00,stroke:#e65100,stroke-width:2px,color:#fff
    style String fill:#ffa726,stroke:#e65100,stroke-width:2px
    style List fill:#ffa726,stroke:#e65100,stroke-width:2px
    style Hash fill:#ffa726,stroke:#e65100,stroke-width:2px
    style Set fill:#ffa726,stroke:#e65100,stroke-width:2px
    style ZSet fill:#ffa726,stroke:#e65100,stroke-width:2px
```

### 5.2 事件驱动模型

```mermaid
sequenceDiagram
    participant Client as **客户端**
    participant EventLoop as **事件循环 ae**
    participant Network as **网络层**
    participant Command as **命令处理**
    participant DB as **数据库**
    
    Note over EventLoop: **主循环开始**
    
    EventLoop->>EventLoop: **调用 aeApiPoll<br/>等待事件就绪**
    
    Client->>Network: **发送命令<br/>SET key value**
    
    Network->>EventLoop: **Socket 可读事件触发**
    
    EventLoop->>Network: **调用读事件处理器<br/>readQueryFromClient**
    
    Network->>Network: **读取数据到缓冲区**
    Network->>Network: **解析 RESP 协议**
    
    Network->>Command: **processInputBuffer<br/>处理命令**
    
    Command->>Command: **查找命令<br/>lookupCommand**
    Command->>Command: **执行命令<br/>call**
    
    Command->>DB: **setKey(key, value)**
    DB->>DB: **更新字典**
    DB-->>Command: **返回结果**
    
    Command->>Network: **addReply<br/>添加响应到输出缓冲**
    
    Network->>EventLoop: **注册写事件**
    
    EventLoop->>Network: **Socket 可写事件触发<br/>sendReplyToClient**
    
    Network->>Client: **发送响应 +OK**
    
    Note over EventLoop: **继续下一轮循环**
    
    rect rgba(255, 152, 0, 0.1)
        Note right of EventLoop: **时间事件：serverCron**
        EventLoop->>EventLoop: **执行定时任务**
        EventLoop->>DB: **删除过期键**
        EventLoop->>EventLoop: **渐进式 rehash**
        EventLoop->>EventLoop: **后台任务检查**
    end
```

---

## 6. 总结

### 核心设计思想

1. **单线程 + IO 多路复用**: 避免线程切换开销，简化并发控制
2. **事件驱动**: 高效处理大量并发连接
3. **纯内存操作**: 提供极致性能
4. **丰富的数据结构**: 不同场景使用最优数据结构
5. **渐进式操作**: rehash、过期删除都采用渐进式避免阻塞

### 性能优化要点

- **减少内存分配**: SDS 预分配、对象共享
- **减少系统调用**: 批量读写、sendfile
- **减少数据拷贝**: 零拷贝技术
- **高效数据结构**: 跳表、字典、listpack
- **渐进式操作**: 避免长时间阻塞

---

**下一篇**: [02-数据结构实现详解](./02-数据结构实现详解.md)

