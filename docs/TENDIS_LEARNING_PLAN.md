# Tendis 2.8 源码学习计划

> 目标：从“能编译、能运行、能调试”开始，逐步理解一条 Redis 命令在 Tendis 中的完整执行链路，最后能够独立定位问题、修改命令或存储逻辑，并理解复制与集群机制。

## 项目介绍

### Tendis 是什么

Tendis 是腾讯开源的一套高性能分布式存储系统，对客户端暴露 Redis 协议，并使用 RocksDB 持久化数据。应用可以继续使用常见的 Redis 客户端访问 Tendis，但数据主要保存在磁盘而不是完全驻留在内存中。因此，它适合数据规模明显大于内存、希望降低单位存储成本，同时仍需要 Redis 数据结构和访问方式的场景。

本仓库中的主体程序叫 `tendisplus`。它不是简单地在 RocksDB 外面套一层 Redis 协议，而是实现了一个较完整的服务端系统，其中包括：

- Redis RESP 协议解析与大量 Redis 命令。
- String、Hash、List、Set、ZSet 等数据结构的磁盘编码。
- TTL、事务、锁、慢日志、统计与配置管理。
- 基于 binlog/repllog 的主从复制。
- 类似 Redis Cluster 的去中心化集群、Gossip、slot 路由和故障转移。
- 在线数据迁移、垃圾清理、备份与恢复相关能力。
- Lua 脚本、发布订阅、HyperLogLog 等扩展功能。

### 它要解决什么问题

Redis 的优势是低延迟和丰富的数据结构，但传统 Redis 的主要数据集位于内存中，容量增长时内存成本较高。Tendis 的设计重点是把 Redis 兼容接口与 RocksDB 的磁盘存储能力结合起来：

| 问题 | Tendis 的思路 |
| --- | --- |
| 数据量超过单机内存 | 使用 RocksDB/LSM Tree 将数据持久化到磁盘 |
| 应用已经使用 Redis SDK | 保持 Redis 协议和常用命令兼容 |
| 单机容量或吞吐不足 | 通过 Cluster slot 将数据分散到多个节点 |
| 节点故障影响可用性 | 使用主从复制、心跳检测和故障转移 |
| 集群扩缩容需要搬数据 | 提供在线 slot/chunk 数据迁移 |
| 复杂 Redis 数据结构难以直接落盘 | 将逻辑对象拆成 meta record 和 element record |

需要注意：协议兼容并不代表内部实现与 Redis 相同。Redis 主要围绕内存对象、事件循环和持久化文件设计；Tendis 主要围绕网络线程、命令执行线程、事务、Record 编码、RocksDB 和分布式管理设计。学习时应该经常比较两者的差异。

### 适合通过本项目学习什么

这个项目很适合作为大型 C++ 服务端源码练习，可以同时学习：

- C++17 工程组织、CMake、第三方依赖和单元测试。
- ASIO 异步网络编程、连接生命周期与线程池调度。
- RESP 协议和 Redis 命令执行框架。
- 逻辑数据结构到有序 KV 的编码方法。
- RocksDB 的事务、迭代器、快照、Compaction 和性能配置。
- 多粒度锁、并发控制、错误传播和资源生命周期。
- 日志复制、全量同步、增量同步和复制状态机。
- Gossip、数据分片、故障检测、主从切换和在线迁移。
- 单元测试、集成测试、故障注入、性能分析和线上问题定位。

### 项目的外部边界

理解系统边界可以避免把所有代码混在一起：

```text
                           +----------------------+
Redis 客户端 --RESP/TCP--> |                      |
                           |      tendisplus      | <--配置文件/信号/管理命令
集群其他节点 <--Gossip---> |                      |
主节点/从节点 <--复制流---> |                      |
                           +----------+-----------+
                                      |
                              KVStore / Transaction
                                      |
                                   RocksDB
                                      |
                              WAL / SST / 数据目录
```

客户端只感知 Redis 命令和响应；Tendis 内部负责路由、锁、事务、编码、复制与落盘。集群节点之间除了普通客户端端口外，还会产生集群管理、心跳、复制和迁移相关交互。

## 总体架构

### 分层结构

可以把代码理解为七层：

| 层次 | 核心代码 | 职责 |
| --- | --- | --- |
| 进程与配置层 | `server/main.cpp`、`server_params.*` | 读取配置、初始化日志、处理信号、启动和关闭服务 |
| 服务编排层 | `server/server_entry.*` | 持有并组织网络、存储、复制、集群、迁移等管理器 |
| 网络与会话层 | `network/*`、`server/session.*` | 接收连接、解析 RESP、维护 Session、调度请求、发送响应 |
| 命令层 | `commands/*` | 注册命令、校验参数和权限、路由、加锁、执行具体语义 |
| 逻辑存储层 | `storage/record.*`、`kvstore.*` | 定义 Record 格式、事务接口和存储抽象 |
| 物理存储层 | `storage/rocks/*` | 将 KVStore/Transaction 映射到 RocksDB |
| 分布式层 | `replication/*`、`cluster/*` | 复制、Gossip、slot、故障转移、迁移和清理 |

`ServerEntry` 是理解整体架构的中心。它不是所有业务逻辑的实现者，而更像服务容器和协调者：启动子模块、保存共享状态、管理 Session，并把请求交给对应组件。

### 一条 SET 请求的概念流程

第一次阅读时先记住下面的简化版本，之后再通过断点补齐真实函数：

```text
1. 客户端发送：*3\r\n$3\r\nSET\r\n...
2. NetworkAsio/NetSession 从 socket 读取字节。
3. NetSession 将 RESP 数据解析为 ["set", "key", "value"]。
4. 请求被调度到执行线程。
5. Command::precheck() 查找 SET 命令并执行通用检查。
6. Command::runSessionCmd() 进入具体 SET Command::run()。
7. 根据 key 计算 slot/chunk 和所属 KVStore，并检查集群路由。
8. 获取必要的锁，创建存储 Transaction。
9. 构造 RecordKey 和 RecordValue。
10. 通过 KVStore/RocksKVStore 写入 RocksDB，并记录复制日志。
11. 提交事务、释放锁，生成 +OK RESP。
12. NetSession 将响应写回客户端。
```

这只是学习地图。真实路径还会受到 TTL、集群模式、版本、内存限制、命令 flags、重试、复制角色和错误处理影响。

### 核心数据路径

Tendis 将 Redis 的逻辑 key 转换成可排序的二进制 Record。一个简单 String 通常可以用一条主记录表达；Hash、List、Set、ZSet 等复合类型通常需要一条 meta 记录描述类型、长度、版本等信息，再用多条 element 记录保存成员。

```text
Redis 逻辑对象
  Hash: user:1 = {name: "Alice", age: "20"}
             |
             +--> HASH_META：保存类型、元素数量、TTL 等
             +--> HASH_ELE(name)：保存 "Alice"
             +--> HASH_ELE(age)：保存 "20"
```

这种设计利用 RocksDB 的有序 key 和前缀扫描，但也意味着一个 Redis 命令可能对应多次底层读写，所以事务、锁和编码格式非常关键。

### 分片、slot、chunk 与 KVStore

阅读集群代码前先区分几个概念：

- **Redis key**：客户端看到的业务 key。
- **slot**：兼容 Redis Cluster 的逻辑分片单位，通常由 key 的哈希结果决定。
- **chunk**：Tendis Record 中用于组织和迁移数据的逻辑标识。
- **KVStore**：一个 Tendis 实例内部的存储分片，最终由一个 RocksDB 存储实现承载。
- **节点**：运行一个 `tendisplus` 进程的集群成员，可承担主或从角色。

学习目标不是死记映射公式，而是沿 `getKvStoreID()`、`SegmentMgr`、集群路由和 RecordKey 编码，确认当前版本里 key 如何依次映射到 slot/chunk/KVStore。

### 复制和集群的关系

这两个模块职责不同：

- **复制**解决同一份数据如何从主节点同步到从节点，重点是全量同步、增量日志、进度和断线恢复。
- **集群**解决整个数据集如何分片到多个主节点，重点是 slot 所属关系、节点状态、请求路由和故障转移。

正常情况下，每个数据分片由主节点提供写入，并由从节点复制；主节点失效时，集群模块根据节点状态推动从节点晋升。扩缩容时，迁移模块把一部分 slot/chunk 的数据从一个节点搬到另一个节点。

## 关键术语表

| 术语 | 在本项目中的含义 |
| --- | --- |
| RESP | Redis Serialization Protocol，客户端请求和服务端响应的线协议 |
| Session | 一次连接及其命令上下文、认证状态、事务状态和响应状态 |
| Command | 一种 Redis 命令的元数据与执行实现 |
| RecordKey | Tendis 写入底层 KV 引擎的编码 key，包含 chunk、DB、类型、主/次 key 等 |
| RecordValue | 编码后的 value，包含类型、TTL、版本、CAS 和用户数据等 |
| KVStore | Tendis 定义的存储抽象接口 |
| Transaction | 一组需要原子提交或回滚的存储操作 |
| RocksKVStore | 基于 RocksDB 实现的 KVStore |
| binlog/repllog | 供增量复制与恢复使用的操作日志 |
| meta record | 描述一个逻辑复合对象的记录，例如类型、长度、TTL |
| element record | 保存 Hash field、Set member、List element 等子元素的记录 |
| Gossip | 集群节点之间传播成员和状态信息的协议机制 |
| Failover | 主节点不可用后，从节点晋升并接管服务的过程 |
| Migration | 集群扩缩容或重平衡时移动 slot/chunk 数据的过程 |
| Compaction | RocksDB 合并和整理 SST 文件、清理失效版本的后台过程 |

## 各模块详细说明

### `server`：进程核心与模块编排

`main.cpp` 完成参数检查、配置读取、日志初始化、信号注册、创建 `ServerEntry` 以及等待退出。`server_params.*` 定义大量运行参数；`server_entry.*` 负责启动网络、KVStore、复制、集群、迁移、脚本等组件；`session.*` 保存每个请求所需的上下文；`segment_manager.*` 参与 key 到存储分片的定位。

阅读这个模块的目标，是能回答“服务有哪些成员、它们何时创建、谁拥有它们、如何安全退出”。特别注意 `shared_ptr` 的所有权、后台线程的生命周期和 startup/stop 的对称关系。

### `network`：连接、协议与线程调度

该模块以 ASIO 为基础。`NetworkAsio` 负责监听端口、accept 和 IO context；`NetSession` 表示客户端网络连接，并在读取、解析、执行和回包等状态间切换；`worker_pool.*` 提供工作线程调度；`blocking_tcp_client.*` 被复制、迁移等内部网络操作使用。

阅读时要区分三个动作：socket IO、协议解析、命令执行。它们不一定始终发生在同一线程。任何性能或并发问题都需要先确定当前代码在哪类线程执行。

### `commands`：Redis 语义实现

`command.*` 定义命令基类、命令表、通用检查、统计和 RESP 格式化方法。其余文件按功能组织命令，例如 `kv.cpp`、`hash.cpp`、`list.cpp`、`set.cpp`、`zset.cpp`、`expire.cpp` 和 `cluster.cpp`。

具体命令通常需要完成参数解析、权限与状态检查、key 定位、锁与事务、Record 读写、TTL 处理、提交以及响应构造。建议每次只追踪一条命令，不要一次通读整个目录。

### `storage` 与 `storage/rocks`：逻辑存储和物理存储

`record.*` 是逻辑数据模型的核心；`kvstore.*` 定义存储和事务抽象；`catalog.*` 保存系统元数据；`pessimistic.*` 实现相关事务逻辑；`storage/rocks` 将这些抽象落到 RocksDB。

阅读时保持两层视角：上层关心 Redis 对象和 Record，下层关心 RocksDB key/value、iterator、snapshot、WAL 和 SST。看到一次数据库操作时，要继续追踪它是在事务中暂存、立即写 WAL，还是提交后才可见。

### `lock`：并发控制

该模块提供普通锁以及 `mgl` 多粒度锁相关实现。锁用于协调并发命令、复合对象的多记录操作、迁移和管理操作。阅读时记录锁的层级、模式、获得顺序和持有时长，特别留意跨多个 key 或多个 store 的命令，以理解项目如何降低死锁风险。

### `replication`：主从数据同步

`ReplManager` 负责组织复制任务和状态，`repl_util.*` 提供辅助逻辑，`mpov.cpp`、`spov.cpp` 涉及不同复制视角或流程，`binlog_tool.cpp` 用于日志分析。复制建立在存储层生成的日志和位置之上。

学习时把复制拆成四个问题：从节点如何建立关系、如何获得基础数据、如何持续消费新日志、异常后从哪里恢复。再结合 `repl_test.cpp` 验证理解。

### `cluster`：成员、路由、故障转移与迁移

`ClusterManager` 维护集群状态和节点关系；`commands/cluster.cpp` 暴露集群管理命令；`MigrateManager` 组织迁移任务；sender/receiver/batch 文件负责传输过程；`GCManager` 处理迁移或版本变化后的清理。

这个模块状态多、并发多、异常分支多，应最后学习。先读稳定状态下的路由，再读节点发现和心跳，之后读 failover，最后才读在线迁移和垃圾清理。

### `script`、`utils` 与工具程序

`script` 集成 Lua，处理脚本缓存和执行环境；`utils` 包含 `Status`、字符串、文件、时间、限速、同步点等基础设施；`tools`、`misc` 和 `perftools` 中有数据查看、恢复、比较和性能统计工具。

这些目录不建议从头阅读。主线代码调用到它们时，再带着具体问题进入；例如看到 `Expected<T>` 和 `Status` 时，就集中理解错误传播约定。

## 推荐学习周期

如果每天学习 2 小时，可以按 8～10 周安排：

| 周期 | 主题 | 关键成果 |
| --- | --- | --- |
| 第 1 周 | 编译、运行、启动流程 | 能调试启动，画出组件图 |
| 第 2 周 | 网络、Session、RESP | 跟完 PING 请求 |
| 第 3 周 | Command、SET/GET、TTL | 跟完一读一写命令 |
| 第 4 周 | Record、KVStore、RocksDB | 看懂数据落盘格式 |
| 第 5 周 | 复杂数据结构、锁、事务 | 看懂 Hash/ZSet 与并发控制 |
| 第 6 周 | 主从复制 | 完成主从实验和复制时序图 |
| 第 7～8 周 | Cluster、Failover、迁移 | 搭建集群并完成故障/迁移实验 |
| 第 9～10 周 | 测试、性能、源码修改 | 完成一个带测试的小改动 |

如果时间较少，先完成前四周。理解单机读写主链路后，再学复制与集群，否则容易只记住大量状态和函数名。

## 1. 先建立整体认识

Tendis 是一个兼容 Redis 协议、以 RocksDB 为存储引擎的分布式 KV 存储系统。阅读源码时不要从头逐文件阅读，建议始终围绕一条主线展开：

```text
客户端请求
  -> ASIO 网络层接收与 RESP 协议解析
  -> Session 与线程池调度
  -> Command 查找、校验和执行
  -> 锁与事务
  -> RecordKey / RecordValue 编解码
  -> KVStore / RocksKVStore
  -> RocksDB 落盘
  -> 返回 RESP 响应
```

核心目录如下：

| 目录 | 作用 | 建议顺序 |
| --- | --- | --- |
| `src/tendisplus/server` | 程序入口、配置、ServerEntry、Session、分片管理 | 1 |
| `src/tendisplus/network` | TCP、ASIO、请求解析、网络会话、工作线程 | 2 |
| `src/tendisplus/commands` | Redis 命令注册、校验与具体实现 | 3 |
| `src/tendisplus/storage` | Record 格式、事务、KVStore 抽象 | 4 |
| `src/tendisplus/storage/rocks` | RocksDB 存储实现 | 5 |
| `src/tendisplus/lock` | 锁与并发控制 | 6 |
| `src/tendisplus/replication` | 主从复制、全量和增量同步 | 7 |
| `src/tendisplus/cluster` | Gossip、槽管理、故障转移和数据迁移 | 8 |
| `src/tendisplus/script` | Lua 脚本支持 | 选读 |
| `src/tendisplus/utils` | Status、字符串、时间、文件等基础工具 | 遇到再读 |
| `src/tendisplus/integrate_test` | Go 集成测试 | 实践时阅读 |
| `src/thirdparty` | 第三方依赖 | 不要一开始深入 |

## 2. 学习前需要的基础

开始前建议具备以下知识；不需要全部学完再看项目，可以边读边补：

- C++：智能指针、RAII、继承、多态、模板、lambda、线程、互斥锁、原子变量。
- Linux：进程、线程、文件描述符、TCP、信号、基本性能分析命令。
- Redis：RESP 协议、String/Hash/List/Set/ZSet、TTL、事务、主从复制、Cluster slot。
- 存储：WAL、LSM Tree、MemTable、SST、Compaction、Snapshot。
- 分布式系统：复制偏移量、心跳、Gossip、一致性、故障转移。

建议先用 1～2 天快速了解 Redis 和 RocksDB 的基本概念，不要在理论阶段停留太久。

## 3. 第 0 阶段：编译、运行和建立调试环境（1～2 天）

### 3.1 编译项目

项目要求 Linux、CMake 3.13+ 和支持 C++17 的编译器。当前 `CMakeLists.txt` 在 GNU 工具链下要求 GCC 8 或更高版本。仓库已经包含较多第三方代码，首次编译会比较慢。

```bash
git submodule update --init --recursive
mkdir -p build
cd build
cmake -DCMAKE_BUILD_TYPE=Debug ..
make -j"$(nproc)"
```

如果机器内存较小，把并行数改成 `make -j2` 或 `make -j4`。

### 3.2 启动并验证

在项目根目录执行：

```bash
./build/bin/tendisplus ./tendisplus.conf
```

另开终端连接：

```bash
redis-cli -p 51002
PING
SET learning:tendis hello
GET learning:tendis
```

具体端口以 `tendisplus.conf` 中的配置为准。

### 3.3 调试第一个断点

```bash
gdb --args ./build/bin/tendisplus ./tendisplus.conf
```

先在以下位置设置断点：

```gdb
break main
break tendisplus::ServerEntry::startup
run
```

### 阶段产出

- 能独立编译和启动 Tendis。
- 能用 `redis-cli` 执行基本命令。
- 能用 GDB 命中 `main()` 和 `ServerEntry::startup()`。
- 画一张“启动过程”草图，记录创建了哪些核心组件和线程。

## 4. 第 1 阶段：读懂启动过程（2～3 天）

按以下顺序阅读：

1. `src/tendisplus/server/main.cpp`
2. `src/tendisplus/server/server_params.h/.cpp`
3. `src/tendisplus/server/server_entry.h/.cpp`
4. `src/tendisplus/server/segment_manager.h/.cpp`
5. `src/tendisplus/server/index_manager.h/.cpp`

重点回答这些问题：

- 配置文件在哪里解析，配置项如何保存？
- `ServerEntry` 拥有哪些子系统？
- 网络、存储、复制和集群组件以什么顺序启动？
- 一个实例包含多少个 KVStore，key 如何映射到 KVStore？
- 服务收到 `SIGTERM` 或 `SIGINT` 后如何停止？

### 动手任务

- 给 `ServerEntry::startup()` 的关键阶段加临时日志，观察启动顺序。
- 修改一个无风险配置项，例如日志级别，确认配置解析结果。
- 使用 `ps -T -p <pid>` 或 GDB 查看进程中的线程。

### 阶段产出

写一页启动笔记，至少包含：入口、配置加载、组件初始化、监听端口和退出流程。

## 5. 第 2 阶段：跟踪一条请求的网络链路（3～4 天）

按以下顺序阅读：

1. `src/tendisplus/network/network.h/.cpp`
2. `src/tendisplus/server/session.h/.cpp`
3. `src/tendisplus/network/session_ctx.h/.cpp`
4. `src/tendisplus/network/worker_pool.h/.cpp`
5. `src/tendisplus/commands/command.h/.cpp`

重点关注 `NetSession` 的状态变化：

```text
Created -> DrainReqNet -> DrainReqBuf -> Process -> 返回响应
```

需要弄清楚：

- ASIO 如何 accept 新连接？
- RESP 请求在哪里解析成参数数组？
- 网络线程和命令执行线程是什么关系？
- 请求如何进入 `Command::precheck()` 和 `Command::runSessionCmd()`？
- 响应如何编码并写回 socket？

### 动手任务：跟踪 `PING`

在网络读取、协议解析、命令查找、命令执行和响应发送处设置断点，然后执行：

```bash
redis-cli -p 51002 PING
```

记录完整调用栈。读大型 C++ 项目时，“断点 + 调用栈”通常比静态猜测更有效。

### 阶段产出

画出 `PING` 从 socket 到响应返回的时序图，并标注每一步所在的文件和函数。

## 6. 第 3 阶段：学习命令框架（3～5 天）

先读命令框架，再读最简单的命令：

1. `src/tendisplus/commands/command.h/.cpp`
2. `src/tendisplus/commands/kv.cpp`
3. `src/tendisplus/commands/del.cpp`
4. `src/tendisplus/commands/expire.cpp`
5. `src/tendisplus/commands/hash.cpp`
6. `src/tendisplus/commands/list.cpp`
7. `src/tendisplus/commands/set.cpp`
8. `src/tendisplus/commands/zset.cpp`

先完整跟踪 `SET key value` 和 `GET key`，再看复杂数据结构。重点理解：

- 命令怎样注册到 `commandMap()`？
- `arity`、`firstkey`、`lastkey`、`keystep` 和命令 flags 有什么作用？
- 参数、权限、集群 slot 和事务检查在哪里完成？
- 命令如何获得锁、KVStore 和 Transaction？
- TTL 如何保存，过期 key 在读取时如何处理？
- Hash/List/Set/ZSet 为什么需要 meta record 和 element record？

### 动手任务

- 在 `SET` 和 `GET` 的 `run()` 中设置断点，记录关键对象的值。
- 找一个简单只读命令，给它增加调试统计或日志。
- 阅读对应的 `*_test.cpp`，从测试反推接口契约和边界条件。

### 阶段产出

- 一张 `SET`/`GET` 调用链图。
- 一张 Redis 五种数据类型到 Tendis Record 类型的映射表。
- 能解释命令返回值如何变成 RESP 格式。

## 7. 第 4 阶段：理解存储模型和 RocksDB（5～7 天）

这是理解 Tendis 与 Redis 差异的核心阶段。

阅读顺序：

1. `src/tendisplus/storage/record.h/.cpp`
2. `src/tendisplus/storage/kvstore.h/.cpp`
3. `src/tendisplus/storage/pessimistic.h/.cpp`
4. `src/tendisplus/storage/catalog.h/.cpp`
5. `src/tendisplus/storage/rocks/rocks_kvstore.h/.cpp`
6. `src/tendisplus/storage/repllog.h/.cpp`（如仓库中对应实现文件所示）

`record.h` 顶部已经描述了 key/value 的编码格式，要亲手拆解它：

```text
RecordKey:
ChunkId + DBID + Type + PrimaryKey + Version + SecondaryKey + ...

RecordValue:
Type + TTL + Version + VersionEP + CAS + PieceSize + TotalSize + UserValue
```

重点回答：

- `RecordKey` 为什么需要 ChunkId、DBID、Type、PK 和 SK？
- String 与 Hash/List/Set/ZSet 分别如何编码？
- `KVStore`、`Transaction` 和 `RocksKVStore` 如何分层？
- 写操作何时提交，失败时怎样回滚？
- RocksDB 的 column family、snapshot、iterator 和 write batch 如何使用？
- binlog/repllog 与普通数据是否在同一存储引擎中？

### 动手任务

- 运行 `record_test`，逐个阅读 Record 编解码测试。
- 构造一个 `RecordKey`，打印编码后的十六进制，再 decode 并验证字段。
- 使用项目中的 `ldb_tendis` 或 RocksDB 工具观察实际落盘 key。
- 分别写入 String、Hash、List、Set、ZSet，比较底层记录数量和格式。

### 阶段产出

- 能在纸上解释一个 Hash field 是如何落入 RocksDB 的。
- 能说明 TTL index 的用途。
- 能解释为什么磁盘型 Redis 兼容系统需要自己的 Record 编码层。

## 8. 第 5 阶段：锁、事务与并发（3～5 天）

阅读：

- `src/tendisplus/lock/lock.h/.cpp`
- `src/tendisplus/lock/mgl/`
- `src/tendisplus/storage/pessimistic.h/.cpp`
- `src/tendisplus/network/worker_pool.h/.cpp`
- 命令实现中与锁和 Transaction 相关的代码

重点理解：

- 锁的粒度是实例、store、chunk、key 还是多级组合？
- 单 key 与多 key 命令如何避免并发冲突？
- 悲观事务怎样开始、提交和回滚？
- `MULTI/EXEC` 与存储事务是什么关系？
- 命令重试的条件是什么？

### 动手任务

- 两个客户端并发修改同一个 key，观察锁和事务调用。
- 给事务提交处设置断点，比较单 key 与多 key 命令。
- 运行 `lock_test` 和相关命令测试，阅读失败用例。

## 9. 第 6 阶段：主从复制（5～7 天）

阅读：

1. `src/tendisplus/replication/repl_manager.h/.cpp`
2. `src/tendisplus/replication/repl_util.h/.cpp`
3. `src/tendisplus/replication/mpov.cpp`
4. `src/tendisplus/replication/spov.cpp`
5. `src/tendisplus/replication/binlog_tool.cpp`
6. `src/tendisplus/storage/repllog*`
7. `src/tendisplus/server/repl_test.cpp`

重点回答：

- 每次写入如何生成 binlog/repllog？
- 从节点怎样进行全量同步和增量同步？
- 如何判断增量同步起点？
- 网络中断和重连后如何恢复？
- 多 KVStore 的复制进度如何管理？
- binlog 如何清理，清理过早有什么后果？

### 动手任务

- 在本机启动主从两个实例，使用不同端口和数据目录。
- 写入数据并观察复制状态、日志和 RocksDB 文件变化。
- 暂停从节点，主节点继续写入，再恢复并观察追赶过程。
- 运行 `repl_test`，给全量和增量同步入口设置断点。

### 阶段产出

画出全量同步、增量同步和断线重连三张时序图。

## 10. 第 7 阶段：Cluster、Gossip 与迁移（7～10 天）

阅读顺序：

1. `src/tendisplus/cluster/cluster_manager.h/.cpp`
2. `src/tendisplus/commands/cluster.cpp`
3. `src/tendisplus/cluster/migrate_manager.h/.cpp`
4. `src/tendisplus/cluster/migrate_sender.h/.cpp`
5. `src/tendisplus/cluster/migrate_receiver.h/.cpp`
6. `src/tendisplus/cluster/migrate_batch.h/.cpp`
7. `src/tendisplus/cluster/gc_manager.h/.cpp`
8. `src/tendisplus/cluster/*_test.cpp`

重点理解：

- 节点如何发现彼此并交换集群状态？
- Redis Cluster 的 16384 个 slot 如何映射到 Tendis 的 chunk 和 KVStore？
- 请求到达错误节点时如何返回 `MOVED` 或进行处理？
- 主节点故障如何检测，从节点如何晋升？
- 在线迁移如何保证迁移期间写入不丢失？
- 迁移失败后如何重试、回滚或清理？

### 动手任务

- 使用 `utils/create-cluster` 阅读并创建一个最小测试集群。
- 观察 `CLUSTER NODES`、slot 分配和节点握手过程。
- 执行一次 slot 迁移，同时持续读写迁移中的 key。
- 停掉一个主节点，观察故障检测和 failover。
- 运行 `cluster_test` 和迁移相关测试。

### 阶段产出

能完整解释：“客户端向错误节点发送一次 SET，直到数据最终写入正确节点”的过程。

## 11. 第 8 阶段：测试、性能与一次真实修改（持续进行）

### 测试入口

```bash
# 项目提供的总测试入口
sh ./testall.sh

# 可按需阅读和单独执行
sh ./unittest.sh
sh ./redistest.sh
./build/bin/repl_test
./build/bin/restore_test
./build/bin/cluster_test
```

总测试可能启动多个后台任务，执行前先阅读脚本，确保端口和数据目录不会冲突。

### 推荐的三个练手项目

由易到难选择：

1. **增加可观测性**：给一个命令或存储操作增加耗时统计，并补单元测试。
2. **实现简单命令**：选择当前未实现且逻辑简单的 Redis 命令，完成注册、参数检查、执行和测试。
3. **定位性能瓶颈**：使用 `perf` 分析 SET/GET 压测，区分网络、锁、编码和 RocksDB 耗时。

每次修改都遵循：先补或找到测试 → 做最小修改 → 运行目标测试 → 再运行相关测试。

## 12. 推荐的每日学习方法

每天安排 1.5～3 小时，可以采用以下循环：

1. **15 分钟：确定一个问题**，例如“SET 在哪里创建事务？”
2. **30 分钟：静态阅读**，只沿调用关系读相关函数。
3. **30 分钟：动态验证**，用断点、日志或测试观察真实执行。
4. **30 分钟：画图或记笔记**，记录对象关系、线程切换和关键数据。
5. **15 分钟：写结论和新问题**，第二天继续。

阅读一个函数时固定回答五个问题：

- 谁调用它？
- 输入从哪里来？
- 它修改了什么状态？
- 它在哪个线程执行？
- 失败怎样返回或恢复？

## 13. 工具建议

```bash
# 搜索符号
rg "ServerEntry::startup" src/tendisplus

# 查看某个符号被谁使用
rg "runSessionCmd" src/tendisplus

# 查看提交历史和某行来源
git log --oneline -- src/tendisplus/storage/record.cpp
git blame src/tendisplus/storage/record.cpp

# 调试
gdb --args ./build/bin/tendisplus ./tendisplus.conf

# 查看线程
ps -T -p <pid>

# 性能分析（需要系统已安装 perf）
perf top -p <pid>
perf record -g -p <pid> -- sleep 30
perf report
```

推荐在 IDE 中开启：跳转到定义、查找引用、调用层次、断点、线程视图。生成 `compile_commands.json` 可以改善 C++ 索引：

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

## 14. 最终验收清单

完成本计划后，尝试不看答案解释以下问题：

- [ ] Tendis 启动时创建了哪些核心组件？
- [ ] 一个 RESP 请求如何从 socket 到达具体命令的 `run()`？
- [ ] `SET` 如何经过事务、Record 编码并写入 RocksDB？
- [ ] Hash/List/Set/ZSet 在底层分别怎样组织记录？
- [ ] TTL 如何保存、查询和清理？
- [ ] 锁和事务如何保证并发写入安全？
- [ ] 主从全量同步和增量同步分别如何工作？
- [ ] slot、chunk 与 KVStore 之间是什么关系？
- [ ] Gossip 如何传播节点状态，故障转移如何触发？
- [ ] 在线迁移期间如何处理并发读写？
- [ ] 如何为一个新命令编写实现和测试？
- [ ] 如何使用 GDB 和 perf 定位功能或性能问题？

## 15. 建议的阅读顺序速查

如果只记住一条路线，就按下面的顺序：

```text
main.cpp
 -> server_params.cpp
 -> server_entry.cpp
 -> network.cpp / session.cpp
 -> command.cpp
 -> kv.cpp（跟踪 SET/GET）
 -> record.cpp
 -> kvstore.cpp
 -> rocks_kvstore.cpp
 -> lock / pessimistic
 -> repl_manager.cpp
 -> cluster_manager.cpp
 -> migrate_manager.cpp
```

不要以“读完多少文件”衡量进度。真正有效的标准是：能否通过一次实际请求讲清调用链、线程、数据结构、错误处理和持久化结果。
