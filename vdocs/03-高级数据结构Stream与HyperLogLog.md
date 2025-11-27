# 高级数据结构：Stream 与 HyperLogLog

## 目录
- [1. Stream 流数据结构](#1-stream-流数据结构)
- [2. HyperLogLog 基数统计](#2-hyperloglog-基数统计)
- [3. 其他高级数据结构](#3-其他高级数据结构)
- [4. 使用场景对比](#4-使用场景对比)

---

## 1. Stream 流数据结构

### 1.1 概述

Stream 是 Redis 5.0 引入的数据结构，专为**消息队列和日志存储**设计。它吸收了 Kafka 等消息队列的优点，提供了强大的流处理能力。

**核心特性**：
- 📋 **有序消息流**：每条消息有唯一 ID，自动排序
- 🔄 **消费者组**：支持多个消费者协同消费
- ✅ **ACK 机制**：确认消息已处理
- 🔁 **重复消费**：未确认的消息可重新投递
- 📊 **持久化**：消息持久化到磁盘
- ⚡ **高性能**：基于 Radix Tree + ListPack 实现

### 1.2 数据结构

#### **Stream ID 格式**

```c
typedef struct streamID {
    uint64_t ms;   // 毫秒时间戳
    uint64_t seq;  // 序列号（同一毫秒内递增）
} streamID;

// ID 格式: <milliseconds>-<sequence>
// 示例: 1609459200000-0, 1609459200000-1
```

#### **Stream 核心结构**

```c
typedef struct stream {
    rax *rax;                    // 基数树，存储消息
    uint64_t length;             // 消息数量
    streamID first_id;           // 第一条消息 ID
    streamID last_id;            // 最后一条消息 ID
    streamID max_deleted_entry_id; // 最大已删除消息 ID
    uint64_t entries_added;      // 累计添加的消息数
    rax *cgroups;                // 消费者组（按需创建）
    // ...
} stream;
```

### 1.3 底层实现：Radix Tree + ListPack

```mermaid
graph TB
    subgraph "**Stream 结构**"
        style Stream结构 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
        S["**stream**<br/>基数树 rax<br/>length=6<br/>first_id / last_id"]
    end
    
    subgraph "**Radix Tree 索引**"
        style RadixTree索引 fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
        R["**Radix Tree**<br/>按消息ID前缀索引"]
        N1["**Node 1**<br/>1609459200xxx"]
        N2["**Node 2**<br/>1609459201xxx"]
        N3["**Node 3**<br/>1609459202xxx"]
    end
    
    subgraph "**ListPack 存储消息**"
        style ListPack存储消息 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
        LP1["**ListPack 1**<br/>消息 0-1"]
        LP2["**ListPack 2**<br/>消息 2-4"]
        LP3["**ListPack 3**<br/>消息 5"]
    end
    
    subgraph "**消息内容**"
        style 消息内容 fill:#fff3e0,stroke:#e65100,stroke-width:2px
        M1["**Message**<br/>ID: 1609459200000-0<br/>field1: value1<br/>field2: value2"]
        M2["**Message**<br/>ID: 1609459200000-1<br/>field1: value3<br/>field2: value4"]
    end
    
    S --> R
    R --> N1
    R --> N2
    R --> N3
    
    N1 --> LP1
    N2 --> LP2
    N3 --> LP3
    
    LP1 --> M1
    LP1 --> M2
    
    style S fill:#1976d2,stroke:#0d47a1,stroke-width:3px,color:#fff
    style R fill:#9c27b0,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style N1 fill:#ab47bc,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style N2 fill:#ab47bc,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style N3 fill:#ab47bc,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style LP1 fill:#66bb6a,stroke:#2e7d32,stroke-width:2px,color:#fff
    style LP2 fill:#66bb6a,stroke:#2e7d32,stroke-width:2px,color:#fff
    style LP3 fill:#66bb6a,stroke:#2e7d32,stroke-width:2px,color:#fff
    style M1 fill:#ffb74d,stroke:#e65100,stroke-width:2px
    style M2 fill:#ffb74d,stroke:#e65100,stroke-width:2px
```

**设计优势**：
- **Radix Tree**：高效范围查询和前缀匹配
- **ListPack**：紧凑存储，减少内存碎片
- **分批存储**：多条消息存在一个 ListPack 中，减少节点数量

### 1.4 消费者组机制

```mermaid
graph TB
    subgraph "**Stream 流**"
        style Stream流 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
        ST["**stream**<br/>消息队列"]
        M1["**msg-1**"]
        M2["**msg-2**"]
        M3["**msg-3**"]
        M4["**msg-4**"]
        M5["**msg-5**"]
    end
    
    subgraph "**Consumer Group A**"
        style ConsumerGroupA fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
        CGA["**Group A**<br/>last_id: msg-3"]
        CA1["**Consumer A1**<br/>处理 msg-1"]
        CA2["**Consumer A2**<br/>处理 msg-2"]
        PELA["**PEL A**<br/>待确认列表<br/>msg-1, msg-2"]
    end
    
    subgraph "**Consumer Group B**"
        style ConsumerGroupB fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
        CGB["**Group B**<br/>last_id: msg-5"]
        CB1["**Consumer B1**<br/>处理 msg-4"]
        PELB["**PEL B**<br/>待确认列表<br/>msg-4"]
    end
    
    ST --> M1
    ST --> M2
    ST --> M3
    ST --> M4
    ST --> M5
    
    ST -.->|消费| CGA
    ST -.->|消费| CGB
    
    CGA --> CA1
    CGA --> CA2
    CGA --> PELA
    
    CGB --> CB1
    CGB --> PELB
    
    M1 -.->|分配| CA1
    M2 -.->|分配| CA2
    M4 -.->|分配| CB1
    
    style ST fill:#1976d2,stroke:#0d47a1,stroke-width:3px,color:#fff
    style M1 fill:#64b5f6,stroke:#1976d2,stroke-width:2px
    style M2 fill:#64b5f6,stroke:#1976d2,stroke-width:2px
    style M3 fill:#64b5f6,stroke:#1976d2,stroke-width:2px
    style M4 fill:#64b5f6,stroke:#1976d2,stroke-width:2px
    style M5 fill:#64b5f6,stroke:#1976d2,stroke-width:2px
    style CGA fill:#9c27b0,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style CGB fill:#66bb6a,stroke:#2e7d32,stroke-width:2px,color:#fff
    style CA1 fill:#ba68c8,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style CA2 fill:#ba68c8,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style CB1 fill:#81c784,stroke:#2e7d32,stroke-width:2px,color:#fff
    style PELA fill:#ce93d8,stroke:#6a1b9a,stroke-width:2px
    style PELB fill:#a5d6a7,stroke:#2e7d32,stroke-width:2px
```

**消费者组特性**：
1. **独立消费**：不同组独立消费，互不影响
2. **负载均衡**：同组内多个消费者分担消息
3. **PEL 机制**：Pending Entries List，跟踪未确认消息
4. **消息重投递**：超时未确认的消息可重新分配
5. **消费进度**：每个组维护自己的 last_id

### 1.5 Stream 命令

#### **基本操作**

```bash
# 添加消息（自动生成 ID）
XADD mystream * field1 value1 field2 value2
# 返回：1609459200000-0

# 添加消息（指定 ID）
XADD mystream 1609459200000-1 name "Alice" age 30

# 读取消息（从头开始）
XREAD COUNT 2 STREAMS mystream 0-0

# 读取消息（从指定 ID 开始）
XREAD COUNT 2 STREAMS mystream 1609459200000-0

# 阻塞读取（等待新消息）
XREAD BLOCK 5000 STREAMS mystream $

# 获取流长度
XLEN mystream

# 范围查询
XRANGE mystream - + COUNT 10

# 删除消息
XDEL mystream 1609459200000-0
```

#### **消费者组操作**

```bash
# 创建消费者组
XGROUP CREATE mystream mygroup 0-0

# 消费者读取消息
XREADGROUP GROUP mygroup consumer1 COUNT 1 STREAMS mystream >

# 确认消息
XACK mystream mygroup 1609459200000-0

# 查看待确认消息
XPENDING mystream mygroup

# 认领超时消息
XCLAIM mystream mygroup consumer2 60000 1609459200000-0

# 查看消费者信息
XINFO CONSUMERS mystream mygroup
```

### 1.6 使用场景

| 场景 | 说明 | 优势 |
|------|------|------|
| **消息队列** | 异步任务处理 | 持久化、消费者组、ACK 机制 |
| **日志收集** | 应用日志聚合 | 有序存储、范围查询 |
| **事件溯源** | 事件驱动架构 | 消息不可变、完整历史 |
| **实时数据流** | 传感器数据、监控数据 | 高性能写入、实时读取 |
| **聊天系统** | 消息记录和分发 | 多消费者、历史消息查询 |

---

## 2. HyperLogLog 基数统计

### 2.1 概述

HyperLogLog (HLL) 是一种**概率性数据结构**，用于统计集合的**基数**（不重复元素个数），具有以下特点：

- 📏 **极小内存**：每个 HLL 只需 12KB，可统计 2^64 个元素
- 🎯 **误差可控**：标准误差 0.81%
- ⚡ **高性能**：添加和统计都是 O(1)
- 💾 **不存储元素**：只记录统计信息，无法取出元素

### 2.2 算法原理

#### **核心思想**

基于以下观察：
- 如果一个随机二进制数首次出现 1 的位置是第 k 位，说明该数的概率是 1/2^k
- 如果观察到最大的 k 值，可以估计总共有 2^k 个不同的数

#### **HyperLogLog 改进**

```mermaid
graph TB
    Start["**输入元素**"] --> Hash["**1. 哈希函数**<br/>64位哈希值"]
    Hash --> Split["**2. 分桶**<br/>前14位确定桶号<br/>16384个桶"]
    Split --> Count["**3. 计数前导零**<br/>后50位统计<br/>首个1的位置"]
    Count --> Update["**4. 更新桶值**<br/>取当前桶的最大值"]
    Update --> Estimate["**5. 基数估算**<br/>调和平均数<br/>修正公式"]
    
    style Start fill:#ff9800,stroke:#e65100,stroke-width:3px,color:#fff
    style Hash fill:#2196f3,stroke:#0d47a1,stroke-width:2px,color:#fff
    style Split fill:#4caf50,stroke:#2e7d32,stroke-width:2px,color:#fff
    style Count fill:#9c27b0,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style Update fill:#f44336,stroke:#b71c1c,stroke-width:2px,color:#fff
    style Estimate fill:#ff5722,stroke:#bf360c,stroke-width:2px,color:#fff
```

**示例**：
```
元素 "hello" 
-> 哈希: 10110011...01010011... (64位)
-> 前14位: 10110011000100 -> 桶 #11652
-> 后50位: 01010011... -> 前导零数=1 (第2位是1)
-> 更新桶 #11652 的值为 max(旧值, 2)
```

### 2.3 数据结构

Redis HLL 使用两种表示：

#### **稀疏表示 (Sparse)**

用于基数较小时，使用游程编码压缩：

```c
// 三种操作码
ZERO:   00xxxxxx        // 1-64个连续的0
XZERO:  01xxxxxx yyyyyyyy // 0-16384个连续的0  
VAL:    1vvvvvxx        // 1-32的值，重复1-4次
```

**优点**：小基数时内存占用极小（几百字节）

#### **密集表示 (Dense)**

用于基数较大时：

```c
// 16384 个 6位寄存器
// 每个寄存器存储 0-63 的值
// 总共 16384 * 6 / 8 = 12KB
```

**自动转换**：当稀疏表示不再高效时，自动转为密集表示

### 2.4 内存布局

```mermaid
graph TB
    subgraph "**HLL 头部 16字节**"
        style HLL头部16字节 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
        H1["**'HYLL'**<br/>魔数 4字节"]
        H2["**encoding**<br/>编码类型 1字节<br/>DENSE/SPARSE"]
        H3["**N/U**<br/>未使用 3字节"]
        H4["**cardinality**<br/>缓存的基数 8字节"]
    end
    
    subgraph "**密集表示 12KB**"
        style 密集表示12KB fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
        D["**16384 个寄存器**<br/>每个6位<br/>连续存储"]
        R1["**reg[0]=3**"]
        R2["**reg[1]=5**"]
        R3["**...**"]
        R4["**reg[16383]=2**"]
    end
    
    subgraph "**稀疏表示 可变长**"
        style 稀疏表示可变长 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
        S["**游程编码**"]
        S1["**XZERO:1000**<br/>1000个零"]
        S2["**VAL:2,1**<br/>1个寄存器值为2"]
        S3["**ZERO:19**<br/>19个零"]
        S4["**XZERO:15362**<br/>15362个零"]
    end
    
    H1 --> H2
    H2 --> H3
    H3 --> H4
    
    H4 -.->|DENSE| D
    H4 -.->|SPARSE| S
    
    D --> R1
    D --> R2
    D --> R3
    D --> R4
    
    S --> S1
    S --> S2
    S --> S3
    S --> S4
    
    style H1 fill:#42a5f5,stroke:#0d47a1,stroke-width:2px,color:#fff
    style H2 fill:#42a5f5,stroke:#0d47a1,stroke-width:2px,color:#fff
    style H3 fill:#42a5f5,stroke:#0d47a1,stroke-width:2px,color:#fff
    style H4 fill:#42a5f5,stroke:#0d47a1,stroke-width:2px,color:#fff
    style D fill:#ab47bc,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style S fill:#66bb6a,stroke:#2e7d32,stroke-width:2px,color:#fff
```

### 2.5 HyperLogLog 命令

```bash
# 添加元素
PFADD unique_users user1 user2 user3
# 返回 1（有新元素）或 0（元素都已存在）

# 获取基数估算值
PFCOUNT unique_users
# 返回：3

# 批量添加
PFADD unique_users user4 user5 user6

# 获取多个 HLL 的并集基数
PFCOUNT unique_users1 unique_users2

# 合并多个 HLL
PFMERGE result_users source1 source2 source3
```

### 2.6 精度分析

| 寄存器数量 (m) | 内存占用 | 标准误差 |
|---------------|---------|----------|
| 16 | 12 bytes | 26% |
| 256 | 192 bytes | 6.5% |
| 2048 | 1.5 KB | 1.6% |
| **16384** | **12 KB** | **0.81%** |

Redis 选择 16384 个寄存器，平衡了精度和内存。

**误差示例**：
- 真实基数：1,000,000
- 估算范围：992,000 ~ 1,008,000
- 相对误差：< 1%

### 2.7 使用场景

| 场景 | 说明 | 为什么用 HLL |
|------|------|-------------|
| **UV 统计** | 网站独立访客 | 内存小，不需要存储具体用户 |
| **去重计数** | 搜索关键词数量 | 海量数据去重，内存固定 |
| **用户活跃度** | DAU/MAU 统计 | 多个时间段数据可合并 |
| **IP 去重** | 唯一 IP 统计 | 不关心具体 IP，只要数量 |
| **库存去重** | 商品 SKU 统计 | 大规模商品去重 |

**不适合的场景**：
- ❌ 需要准确数字（误差不可接受）
- ❌ 需要取出元素（HLL 不存储元素）
- ❌ 数据量很小（直接用 Set 更好）

---

## 3. 其他高级数据结构

### 3.1 Geo 地理位置

基于 ZSet 实现，使用 GeoHash 编码。

```bash
# 添加地理位置
GEOADD locations 116.407395 39.904211 "beijing"
GEOADD locations 121.473701 31.230416 "shanghai"

# 获取坐标
GEOPOS locations beijing

# 计算距离
GEODIST locations beijing shanghai km

# 范围查询（半径）
GEORADIUS locations 116.4 39.9 100 km WITHDIST

# 按成员范围查询
GEORADIUSBYMEMBER locations beijing 1000 km
```

**底层实现**：
- 经纬度 -> GeoHash -> ZSet score
- 利用 ZSet 的范围查询能力

### 3.2 Bitmap 位图

基于 String 实现，支持位操作。

```bash
# 设置位
SETBIT user:sign:2024:1 0 1  # 第0天签到
SETBIT user:sign:2024:1 5 1  # 第5天签到

# 获取位
GETBIT user:sign:2024:1 0

# 统计位为1的数量
BITCOUNT user:sign:2024:1

# 位运算
BITOP AND result key1 key2
BITOP OR result key1 key2
```

**使用场景**：
- 用户签到
- 在线状态
- 权限标记
- 布隆过滤器

### 3.3 BitField 位域

更灵活的位操作，支持自定义位宽。

```bash
# 设置有符号8位整数
BITFIELD mykey SET i8 0 100

# 设置无符号16位整数
BITFIELD mykey SET u16 8 500

# 自增
BITFIELD mykey INCRBY u8 0 1 OVERFLOW WRAP

# 一次执行多个操作
BITFIELD mykey SET u8 0 10 GET u8 0 INCRBY u8 0 5
```

---

## 4. 使用场景对比

### 4.1 高级数据结构对比

```mermaid
graph TB
    subgraph "**Stream 消息流**"
        style Stream消息流 fill:#e3f2fd,stroke:#1565c0,stroke-width:2px
        S1["**特点**<br/>有序、持久化、消费者组"]
        S2["**场景**<br/>消息队列、日志、事件流"]
        S3["**内存**<br/>与消息数成正比"]
    end
    
    subgraph "**HyperLogLog 基数统计**"
        style HyperLogLog基数统计 fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px
        H1["**特点**<br/>概率统计、固定内存"]
        H2["**场景**<br/>UV统计、去重计数"]
        H3["**内存**<br/>12KB固定"]
    end
    
    subgraph "**Geo 地理位置**"
        style Geo地理位置 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
        G1["**特点**<br/>基于ZSet、GeoHash编码"]
        G2["**场景**<br/>LBS服务、范围查询"]
        G3["**内存**<br/>与位置数成正比"]
    end
    
    subgraph "**Bitmap 位图**"
        style Bitmap位图 fill:#fff3e0,stroke:#e65100,stroke-width:2px
        B1["**特点**<br/>位操作、极致压缩"]
        B2["**场景**<br/>签到、在线状态"]
        B3["**内存**<br/>位数 / 8"]
    end
    
    style S1 fill:#42a5f5,stroke:#0d47a1,stroke-width:2px,color:#fff
    style S2 fill:#42a5f5,stroke:#0d47a1,stroke-width:2px,color:#fff
    style S3 fill:#42a5f5,stroke:#0d47a1,stroke-width:2px,color:#fff
    style H1 fill:#ab47bc,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style H2 fill:#ab47bc,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style H3 fill:#ab47bc,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style G1 fill:#66bb6a,stroke:#2e7d32,stroke-width:2px,color:#fff
    style G2 fill:#66bb6a,stroke:#2e7d32,stroke-width:2px,color:#fff
    style G3 fill:#66bb6a,stroke:#2e7d32,stroke-width:2px,color:#fff
    style B1 fill:#ffb74d,stroke:#e65100,stroke-width:2px,color:#fff
    style B2 fill:#ffb74d,stroke:#e65100,stroke-width:2px,color:#fff
    style B3 fill:#ffb74d,stroke:#e65100,stroke-width:2px,color:#fff
```

### 4.2 数据结构选型决策树

```mermaid
graph TD
    Start["**需要什么功能？**"] --> Q1{"**消息队列？**"}
    
    Q1 -->|是| Q2{"**需要消费者组？**"}
    Q2 -->|是| Stream["**使用 Stream**<br/>完整消息队列功能"]
    Q2 -->|否| List["**使用 List**<br/>简单队列足够"]
    
    Q1 -->|否| Q3{"**统计去重数量？**"}
    Q3 -->|是| Q4{"**需要精确？**"}
    Q4 -->|是| Set["**使用 Set**<br/>精确去重"]
    Q4 -->|否| HLL["**使用 HyperLogLog**<br/>海量数据统计"]
    
    Q3 -->|否| Q5{"**地理位置？**"}
    Q5 -->|是| Geo["**使用 Geo**<br/>LBS 服务"]
    
    Q5 -->|否| Q6{"**位操作？**"}
    Q6 -->|是| Q7{"**需要灵活位宽？**"}
    Q7 -->|是| BitField["**使用 BitField**<br/>自定义位操作"]
    Q7 -->|否| Bitmap["**使用 Bitmap**<br/>简单位标记"]
    
    Q6 -->|否| Basic["**使用基础类型**<br/>String/List/Hash/Set/ZSet"]
    
    style Start fill:#ff9800,stroke:#e65100,stroke-width:3px,color:#fff
    style Stream fill:#2196f3,stroke:#0d47a1,stroke-width:2px,color:#fff
    style List fill:#42a5f5,stroke:#1565c0,stroke-width:2px,color:#fff
    style HLL fill:#9c27b0,stroke:#6a1b9a,stroke-width:2px,color:#fff
    style Set fill:#4caf50,stroke:#2e7d32,stroke-width:2px,color:#fff
    style Geo fill:#66bb6a,stroke:#388e3c,stroke-width:2px,color:#fff
    style Bitmap fill:#ff9800,stroke:#e65100,stroke-width:2px,color:#fff
    style BitField fill:#ffa726,stroke:#ef6c00,stroke-width:2px,color:#fff
    style Basic fill:#78909c,stroke:#455a64,stroke-width:2px,color:#fff
```

### 4.3 性能特性对比

| 数据结构 | 插入 | 查询 | 删除 | 内存 | 适合规模 |
|----------|------|------|------|------|----------|
| **Stream** | O(1) | O(log n) 范围 | O(1) | 大 | 百万级消息 |
| **HyperLogLog** | O(1) | O(1) | 不支持 | 12KB | 无限 |
| **Geo** | O(log n) | O(log n + m) | O(log n) | 中 | 百万级位置 |
| **Bitmap** | O(1) | O(1) | O(1) | 极小 | 数十亿位 |
| **BitField** | O(1) | O(1) | O(1) | 极小 | 自定义 |

---

## 5. 总结

### Stream 核心要点

1. **消息队列首选**：生产级消息队列功能
2. **消费者组**：支持负载均衡和容错
3. **持久化**：消息不丢失
4. **高性能**：Radix Tree + ListPack 优化

### HyperLogLog 核心要点

1. **空间换精度**：12KB 统计海量数据
2. **误差可控**：0.81% 标准误差
3. **不可逆**：无法取出元素
4. **可合并**：多个 HLL 可并集

### 最佳实践

1. **Stream**：
   - 用于替代 List 实现消息队列
   - 合理设置消息保留策略（MAXLEN）
   - 及时 ACK 消息，避免 PEL 过大

2. **HyperLogLog**：
   - UV > 10万时使用 HLL
   - 定期合并日/周/月统计
   - 不用于需要精确计数的场景

3. **Geo**：
   - 坐标变化不频繁时使用
   - 配合 ZSet 范围查询优化
   - 大范围查询考虑分片

4. **Bitmap**：
   - 适合稀疏位图用 String
   - 密集位图考虑压缩
   - 位操作替代部分 Set 操作

---

**上一篇**: [02-数据结构实现详解](./02-数据结构实现详解.md)  
**下一篇**: [04-事件驱动网络模型](./04-事件驱动网络模型.md)

