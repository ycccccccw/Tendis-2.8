# Tendis 2.8 学习记录

> 本文档记录实际学习过程、执行命令、实验结果和阶段结论。后续每完成一个阶段，就继续在本文档末尾追加，不覆盖之前的记录。
>
> 学习路线参见：[TENDIS_LEARNING_PLAN.md](./TENDIS_LEARNING_PLAN.md)

## 学习进度

| 阶段 | 内容 | 状态 | 完成日期 |
| --- | --- | --- | --- |
| 第 0 阶段 | 环境、编译、运行与调试 | 已完成 | 2026-08-02 |
| 第 1 阶段 | 启动过程 | 已完成 | 2026-08-03 |
| 第 2 阶段 | 网络与请求链路 | 已完成 | 2026-08-04 |
| 第 3 阶段 | 命令框架 | 已完成 | 2026-08-04 |
| 第 4 阶段 | 存储模型与 RocksDB | 已完成 | 2026-08-04 |
| 第 5 阶段 | 锁、事务与并发 | 已完成 | 2026-08-04 |
| 第 6 阶段 | 主从复制 | 已完成 | 2026-08-04 |
| 第 7 阶段 | Cluster、Gossip 与迁移 | 已完成 | 2026-08-04 |
| 第 8 阶段 | 测试、性能与源码修改 | 已完成 | 2026-08-04 |

---

## 第 0 阶段：环境、编译、运行与调试

### 0.1 本阶段目标

- 准备 Tendis 的构建和调试环境。
- 初始化仓库的所有 Git 子模块。
- 编译带完整调试信息的 `tendisplus`。
- 在 2 核 4 GB 的服务器上以低资源配置运行实例。
- 使用 `redis-cli` 验证基本读写。
- 使用 GDB 命中 `main()` 和 `ServerEntry::startup()`。
- 初步观察启动流程和线程组成。

### 0.2 实验环境

本次实验环境：

| 项目 | 实际值 |
| --- | --- |
| 项目目录 | `/root/Tendis-2.8` |
| Git 分支 | `2.8.tx` |
| CPU | 2 核 |
| 内存 | 约 4 GB，未配置 Swap |
| 操作系统 | Ubuntu 24.04 环境 |
| GCC / G++ | 13.3.0 |
| CMake | 3.26.4 |
| Make | 4.3 |
| GDB | 15.1 |
| redis-cli | Redis tools 7.0.15 |
| Tendis 版本 | `2.8.4-rocksdb-v8.5.3` |

仓库的 `CMakeLists.txt` 要求 CMake 3.13+、C++17，并在 GNU 工具链下要求 GCC 8+。当前环境满足要求。

### 0.3 安装缺少的工具

初次检查发现 GDB 和 `redis-cli` 尚未安装，因此执行：

```bash
apt-get update
apt-get install -y gdb redis-tools
```

验证版本：

```bash
gdb --version
redis-cli --version
```

这两个工具的用途：

- `gdb`：设置源码断点、查看调用栈、变量和线程。
- `redis-cli`：作为标准 Redis 客户端向 Tendis 发送 RESP 请求。

### 0.4 初始化第三方子模块

执行前，`git submodule status` 中每行以 `-` 开头，表示子模块尚未检出。执行：

```bash
git submodule update --init --recursive
```

初始化的主要依赖包括：

- ASIO：异步网络库。
- gflags：命令行参数处理。
- glog：日志库。
- GoogleTest：单元测试框架。
- jemalloc：内存分配器。
- RocksDB：底层存储引擎。
- snappy、lz4：压缩算法。
- RapidJSON：JSON 处理。

注意：项目的 CMake 配置过程会自动向 RocksDB 子模块应用 Tendis 自己的补丁，也会配置和构建 jemalloc。因此构建后这两个子模块在 `git status` 中可能显示为已修改。这是构建系统造成的本地变化，不是本阶段编写的业务代码，提交文档时不应把它们一起暂存。

### 0.5 配置 Debug 构建

执行：

```bash
cmake -S . -B build \
  -DCMAKE_BUILD_TYPE=Debug \
  -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```

参数说明：

- `-S .`：源码根目录是当前目录。
- `-B build`：构建产物放入 `build/`，避免污染源码目录。
- `CMAKE_BUILD_TYPE=Debug`：使用 `-O0` 并保留完整调试信息。
- `CMAKE_EXPORT_COMPILE_COMMANDS=ON`：生成 `build/compile_commands.json`，方便 IDE 和 clangd 正确索引源码。

配置成功后确认：

```bash
rg '^CMAKE_BUILD_TYPE:' build/CMakeCache.txt
test -f build/compile_commands.json
```

实际结果：构建类型为 `Debug`，`compile_commands.json` 已生成。

### 0.6 适合 2 核 4 GB 服务器的编译方式

一开始使用 `-j4` 并行编译。RocksDB 源文件多，Debug 信息又会显著增加编译器内存占用，这种方式不适合当前 2 核 4 GB、无 Swap 的服务器，连接也在编译期间中断。

调整为以下低资源命令：

```bash
env CMAKE_BUILD_PARALLEL_LEVEL=1 \
    MALLOC_ARENA_MAX=2 \
    nice -n 10 \
    ionice -c 2 -n 7 \
    cmake --build build --parallel 1
```

各项作用：

- `--parallel 1`：同一时间只编译一个源文件，是降低内存峰值最关键的参数。
- `CMAKE_BUILD_PARALLEL_LEVEL=1`：再次限制 CMake 的默认并行度。
- `MALLOC_ARENA_MAX=2`：限制 glibc malloc arena 数量，避免不必要的内存扩张。
- `nice -n 10`：降低 CPU 调度优先级，减少对服务器其他任务的影响。
- `ionice -c 2 -n 7`：降低磁盘 IO 优先级。

该命令会复用已生成的 `.o` 文件，所以中断后可以直接再次执行，不需要删除 `build/` 或重新编译已经完成的文件。

实际结果：串行编译从已有进度继续，最终成功到达 `100%`，生成 `build/bin/tendisplus` 和相关测试、工具程序。

### 0.7 验证构建产物

执行：

```bash
./build/bin/tendisplus -v
file build/bin/tendisplus
```

实际版本输出：

```text
Tendisplus v=2.8.4-rocksdb-v8.5.3
```

`file` 的关键结果：

```text
ELF 64-bit LSB pie executable, x86-64, with debug_info, not stripped
```

其中：

- `with debug_info` 表示二进制包含源码级调试信息。
- `not stripped` 表示函数名和符号没有被剥离。
- 这两个条件让 GDB 能显示函数、源码文件和行号。

### 0.8 创建低资源学习配置

仓库默认 `tendisplus.conf` 设置了：

```text
rocks.blockcachemb 4096
executorThreadNum 48
```

这不适合 4 GB 开发服务器。为了避免运行实例占满内存，本阶段新增配置：

```text
docs/examples/tendisplus-stage0.conf
```

关键调整：

```text
daemon off
rocks.blockcachemb 128
executorThreadNum 2
executorWorkPoolSize 1
```

含义：

- `daemon off`：前台运行，方便直接观察输出和使用 GDB。
- `rocks.blockcachemb 128`：将 RocksDB block cache 限制为 128 MB。
- `executorThreadNum 2`：只创建两个命令执行线程。
- `executorWorkPoolSize 1`：每个 worker pool 一个线程。

数据、日志、dump 和 PID 文件都写到 `build/stage0/home/`，属于本地构建区域，不会进入 Git 提交。

### 0.9 第一次启动失败及原因分析

首次精简配置只设置了：

```text
executorThreadNum 2
```

启动在 `server_entry.cpp` 中失败，输出：

```text
need executorThreadNum % executorWorkPoolSize == 0
```

对应代码逻辑：

```cpp
if (_cfg->executorThreadNum % _cfg->executorWorkPoolSize) {
  LOG(FATAL) << "need executorThreadNum % executorWorkPoolSize == 0";
}
```

配置解析阶段允许 `executorWorkPoolSize` 为 0，表示稍后根据 CPU 自动选择。进入 `ServerEntry::startup()` 后，2 核机器把它补成默认值 4；此时显式设置的 `executorThreadNum=2` 不能被 4 整除，所以触发保护检查。补充：

```text
executorWorkPoolSize 1
```

之后启动成功。这说明配置项之间存在约束，调整线程数时不能只改一个参数；还要考虑值为 0 时启动流程是否会自动补全。

### 0.10 启动服务

先创建运行目录：

```bash
mkdir -p build/stage0/home/log \
         build/stage0/home/dump \
         build/stage0/home/db
```

再从项目根目录启动：

```bash
./build/bin/tendisplus docs/examples/tendisplus-stage0.conf
```

服务成功监听：

```text
127.0.0.1:51002
```

检查命令：

```bash
ss -ltnp 'sport = :51002'
```

### 0.11 使用 redis-cli 验证读写

执行：

```bash
redis-cli -h 127.0.0.1 -p 51002 PING
redis-cli -h 127.0.0.1 -p 51002 SET learning:tendis hello
redis-cli -h 127.0.0.1 -p 51002 GET learning:tendis
redis-cli -h 127.0.0.1 -p 51002 DEL learning:tendis
redis-cli -h 127.0.0.1 -p 51002 GET learning:tendis
```

实际结果：

```text
PONG
OK
hello
1
(nil)
```

结论：

- 网络监听正常。
- RESP 请求和响应正常。
- 命令查找与执行正常。
- RocksDB 基本写入、读取和删除路径正常。

最后使用以下命令优雅关闭：

```bash
redis-cli -h 127.0.0.1 -p 51002 SHUTDOWN NOSAVE
```

服务返回 `OK`，端口关闭，说明退出流程可用。

### 0.12 观察进程和线程

运行期间使用：

```bash
server_pid=$(cat build/stage0/home/tendisplus.pid)
ps -o pid,ppid,%cpu,%mem,rss,vsz,stat,cmd -p "$server_pid"
ps -T -p "$server_pid" -o pid,tid,comm
```

观测时进程 RSS 约 38 MB。RSS 只是当时已经驻留的物理内存，不等于 128 MB block cache 的上限；随着数据访问增多，缓存会逐步使用更多内存。

观察到的代表性线程：

| 线程名 | 初步作用 |
| --- | --- |
| `rocksdb:low` | RocksDB 低优先级后台任务，常用于 compaction |
| `rocksdb:high` | RocksDB 高优先级后台任务，常用于 flush |
| `tx-worker-0_0`、`tx-worker-1_0` | Tendis 命令执行线程 |
| `tx-io-accept` | 接收客户端连接 |
| `tx-io-rw-0/1` | 网络读写线程 |
| `tx-repl-*` | 主从复制相关线程 |
| `tx-log-recyc-*` | binlog/repllog 回收线程 |
| `tx-idx-*` | 索引扫描、删除与管理线程 |
| `tx-svr-cron` | 服务周期任务线程 |
| `tx-bgcom-cron` | 后台 compact 调度线程 |
| `jemalloc_bg_thd` | jemalloc 后台线程 |

当前只确认了线程存在和名称，线程的创建位置、职责和交互将在第 1、2、6 阶段继续验证。

### 0.13 GDB 断点验证

使用批处理方式设置两个断点：

```bash
gdb -q -batch ./build/bin/tendisplus \
  -ex 'set pagination off' \
  -ex 'break main' \
  -ex 'break tendisplus::ServerEntry::startup' \
  -ex 'run docs/examples/tendisplus-stage0.conf' \
  -ex 'bt 3' \
  -ex 'continue' \
  -ex 'bt 5' \
  -ex 'quit'
```

第一个断点成功命中：

```text
Breakpoint 1, main (...) at src/tendisplus/server/main.cpp:57
```

第二个断点成功命中：

```text
Breakpoint 2, tendisplus::ServerEntry::startup (...)
    at src/tendisplus/server/server_entry.cpp:624
```

第二个断点的调用栈：

```text
#0 tendisplus::ServerEntry::startup(...)
   at src/tendisplus/server/server_entry.cpp:624
#1 main(...)
   at src/tendisplus/server/main.cpp:136
```

这证明：

- Debug 二进制和源码行号匹配。
- `main()` 在解析配置、初始化日志后创建 `ServerEntry`。
- `main()` 第 136 行调用 `ServerEntry::startup()` 进入核心启动流程。

日常交互式调试可使用：

```bash
gdb --args ./build/bin/tendisplus docs/examples/tendisplus-stage0.conf
```

进入 GDB 后：

```gdb
break main
break tendisplus::ServerEntry::startup
run
bt
next
step
info threads
```

### 0.14 初步启动流程

通过阅读 `main.cpp` 和 `ServerEntry::startup()`，本阶段得到以下初步流程：

```text
main()
  -> 检查参数或输出版本
  -> ServerParams::parseFile() 读取配置
  -> 初始化 glog 和信号处理
  -> 创建 ServerEntry
  -> ServerEntry::startup()
       -> 根据 CPU 调整部分线程参数
       -> 初始化命令配置
       -> 创建 Catalog
       -> 创建共享 RocksDB cache
       -> 创建多个 RocksKVStore
       -> 创建 SegmentMgr
       -> 创建悲观事务和多粒度锁管理器
       -> 创建命令 WorkerPool
       -> NetworkAsio::prepare() 准备监听
       -> 启动 ReplManager
       -> 集群模式下启动 Cluster/Migrate/GC Manager
       -> 启动 ScriptManager
       -> 启动 IndexManager
       -> NetworkAsio::run() 最后开始接受连接
  -> 写入 PID 文件
  -> waitStopComplete() 等待退出
  -> 删除 PID 文件并退出
```

一个重要设计点是：监听被有意放在启动过程最后。只有存储、线程池、复制、脚本和索引等依赖已经就绪，服务才接受客户端连接，避免请求进入半初始化状态。

### 0.15 本阶段遇到的问题

| 问题 | 原因 | 解决办法 |
| --- | --- | --- |
| GDB 和 redis-cli 不存在 | 开发工具未安装 | 安装 `gdb` 和 `redis-tools` |
| 子模块目录为空 | clone 后未递归初始化 | 执行 `git submodule update --init --recursive` |
| `-j4` 编译影响小规格服务器 | RocksDB + Debug 并行编译内存峰值高 | 改为 `--parallel 1`，降低 CPU/IO 优先级 |
| 默认运行配置不适合 4 GB 内存 | block cache 设为 4096 MB，执行线程为 48 | 使用 128 MB cache、2 个执行线程的学习配置 |
| 精简配置首次启动失败 | pool size 为 0 时被 CPU 自适应逻辑补成 4，与 executor 数量 2 不整除 | 显式配置为 1，使线程参数满足约束 |

### 0.16 本阶段结论

- [x] 构建工具满足项目要求。
- [x] Git 子模块已经递归初始化。
- [x] Debug 配置生成成功。
- [x] 单任务低资源编译成功完成到 100%。
- [x] `tendisplus` 包含调试符号且未 strip。
- [x] 服务能够使用低资源配置启动和优雅停止。
- [x] `PING`、`SET`、`GET`、`DEL` 验证通过。
- [x] 已观察服务进程和主要线程。
- [x] GDB 成功命中 `main()`。
- [x] GDB 成功命中 `ServerEntry::startup()`。
- [x] 已画出第一版启动流程。

第 0 阶段完成。下一阶段将深入 `ServerEntry::startup()`，逐个确认组件的所有权、初始化顺序、失败清理与关闭顺序，并把本阶段的“初步启动流程”扩展为经过源码和动态调试验证的完整启动图。

---

## 第 1 阶段：彻底理解 Tendis 的启动、运行与关闭流程

### 1.1 本阶段要解决的问题

第 0 阶段已经知道程序从 `main()` 进入 `ServerEntry::startup()`。本阶段不再满足于“知道调用了哪些函数”，而要理解这些函数为什么以当前顺序出现，以及它们共同建立了一个怎样的服务。

本阶段重点回答：

1. 配置文件如何变成程序中的强类型配置对象？
2. `ServerEntry` 在整个项目中扮演什么角色？
3. Catalog、KVStore、SegmentMgr、锁、网络、复制等模块为什么按当前顺序启动？
4. 配置中的 `kvStoreCount`、`chunkSize` 和线程数最后变成了什么运行对象？
5. Tendis 什么时候才算真正可以接收请求？
6. 信号和 `SHUTDOWN` 命令如何让主线程退出等待？
7. 关闭顺序为什么不是简单地把启动顺序倒过来？
8. 当前启动和失败清理设计有哪些值得借鉴或警惕的地方？

### 1.2 本阶段阅读范围

按主次阅读了以下文件：

| 文件 | 本阶段关注点 |
| --- | --- |
| `src/tendisplus/server/main.cpp` | 进程入口、配置、日志、信号、PID 和等待退出 |
| `src/tendisplus/server/server_params.h/.cpp` | 配置注册、类型转换、校验、动态修改 |
| `src/tendisplus/server/server_entry.h/.cpp` | 核心组件所有权、启动编排、状态机和关闭编排 |
| `src/tendisplus/server/segment_manager.h/.cpp` | key/chunk 到 KVStore 的定位入口 |
| `src/tendisplus/server/index_manager.h/.cpp` | TTL 索引扫描与删除后台任务 |
| `src/tendisplus/network/network.h/.cpp` | 网络 prepare/run 的区别、线程创建与停止 |
| `src/tendisplus/storage/catalog.h/.cpp` | 系统元数据入口 |
| `src/tendisplus/storage/kvstore.h` | `PStore` 和存储抽象 |
| `src/tendisplus/storage/rocks/rocks_kvstore.*` | RocksDB 打开、恢复和停止 |
| `src/tendisplus/replication/repl_manager.*` | 复制模块的启动依赖和停止过程 |
| `src/tendisplus/script/script_manager.*` | Lua 管理器与执行线程的依赖 |

本阶段没有深入每个模块的内部算法。目标是先建立“系统装配图”；命令、存储、复制和集群的内部机制将在后续阶段分别展开。

### 1.3 先把 Tendis 看成一个长期运行的服务

Tendis 不是一个读完配置、做一次计算就退出的程序。它是一个长期运行的多线程服务，生命周期可以简化为：

```text
进程创建
  -> 读取并校验配置
  -> 建立日志和信号处理
  -> 创建服务容器 ServerEntry
  -> 打开持久化数据
  -> 创建各后台管理器和工作线程
  -> 开始接受连接
  -> 主线程等待关闭事件
  -> 停止新工作并排空已有工作
  -> 关闭线程、网络和存储
  -> 进程退出
```

这里最重要的不是函数名，而是三个边界：

- **启动边界**：依赖没有准备好之前，客户端请求不能进来。
- **运行边界**：服务已对外可见，后台模块必须能并发协作。
- **关闭边界**：先阻止产生新工作，再处理或停止已有工作，最后关闭数据。

以后阅读任何服务器项目，都可以先用这三个边界建立整体认识。

### 1.4 `main()` 的职责：只管理进程级生命周期

`main.cpp` 很短，因为它只负责进程级事务，不负责具体 Redis 命令或存储逻辑。

完整职责可以分成八步：

#### 第一步：检查启动参数

程序要求一个配置文件参数：

```text
./tendisplus <config-file>
```

如果参数是 `-v`，程序只输出版本、Git SHA、工作区状态和构建 ID，然后直接退出。这条路径不会创建数据库或网络线程。

这种设计把“查看版本”和“启动服务”分开，适合部署脚本在不触碰数据目录的情况下检查二进制。

#### 第二步：创建并解析全局配置对象

`main()` 创建 `ServerParams`，保存在全局共享指针 `gParams` 中，再调用 `parseFile()`。

配置对象之所以是共享对象，而不是启动后立即销毁，是因为运行期间很多模块仍然需要读取配置，并且部分参数允许通过管理命令动态修改。

#### 第三步：根据配置决定是否后台运行

如果 `daemon` 开启，程序调用系统的 daemon 化逻辑。调试配置使用 `daemon off`，这样进程保持在前台，终端、GDB 和日志更容易观察。

#### 第四步：初始化 glog

日志级别、日志目录、单文件大小等都来自刚解析的配置。先有配置，才能正确初始化日志，因此配置解析发生在 glog 完整初始化之前。

程序还安装了崩溃信号处理器，使异常退出时尽量记录错误栈。

#### 第五步：创建唯一的 `ServerEntry`

`getGlobalServer()` 返回函数内静态的 `shared_ptr<ServerEntry>`。`main()` 将新建的 `ServerEntry` 放进去。

这相当于进程级服务实例。信号处理函数、配置动态更新回调等没有方便的普通参数传递路径，因此通过这个全局入口找到当前服务。

#### 第六步：启动服务

调用 `ServerEntry::startup(params)`。只有该函数返回成功，存储、工作线程、网络、复制等组件才算完成装配。

启动失败使用 `LOG(FATAL)`，进程不会带着一个半初始化的服务继续运行。

#### 第七步：安装退出信号并写 PID

程序处理 `SIGTERM` 和 `SIGINT`，忽略容易影响服务进程的 `SIGHUP`、`SIGUSR2` 和 `SIGPIPE`。随后将进程号写入配置指定的 PID 文件。

#### 第八步：主线程等待退出

`main()` 调用 `waitStopComplete()`，此后不再做业务工作。真正的网络、命令和后台任务都由其他线程执行。主线程的核心任务变成“保持进程存在，并等待关闭完成”。

关闭后，`main()` 删除 PID 文件并返回。

### 1.5 配置系统不是字符串字典，而是带规则的注册表

配置解析位于 `ServerParams`。理解它的关键是：配置项在构造函数里被注册为不同的 `BaseVar` 子类，每个配置项都可以携带以下元数据：

- 配置文件中的名称。
- 对应 C++ 成员变量地址。
- 数据类型，例如整数、布尔、浮点或字符串。
- 最小值与最大值。
- 自定义校验函数。
- 写入前的转换函数，例如转小写、去引号。
- 是否允许运行时动态修改。
- 修改后的回调函数。

因此，一行配置并不是简单保存成两个字符串，而是经历：

```text
文本行
  -> 去除首尾空格
  -> 跳过空行和注释
  -> 拆出配置名和配置值
  -> 配置名统一转小写
  -> 在注册表中查找参数
  -> 类型转换
  -> 范围/自定义规则检查
  -> 写入对应的 C++ 成员
  -> 全文件级关联校验
```

这种设计有三个价值：

1. 模块读取配置时拿到的是强类型数据，不需要每次重新解析字符串。
2. 参数范围集中管理，错误尽量在启动阶段暴露。
3. 同一套配置描述可以支持启动读取、运行时修改、展示和重写配置文件。

### 1.6 配置解析的特殊规则

#### 普通配置

普通配置要求一行两个 token，例如：

```text
port 51002
daemon off
```

未知的普通参数如果以 `rocks.` 开头，会被当作 RocksDB option 保存；其他未知参数会导致解析失败。

#### include

配置支持 `include` 递归加载其他文件，并使用 `_setConfFile` 检测循环包含。这样可以把基础配置、机器配置和环境配置拆开。

#### 命令改名和映射

`rename-command` 与 `mapping-command` 使用三个 token，先累积到全局字符串，之后由 `ServerEntry::startup()` 调用命令模块统一应用。

这说明配置解析阶段只收集规则，命令表真正存在后才执行修改。

#### 参数关联校验

单项范围正确并不代表组合正确。`checkParams()` 会检查或调整参数之间的关系，例如：

- `executorThreadNum` 必须能被 `executorWorkPoolSize` 整除。
- 某些复制模式要求 AOF 能力开启。
- 扫描、删除、复制和日志回收线程数不能超过 KVStore 数量，超过时会自动下调。

第 0 阶段遇到的线程池配置错误，正是“组合约束”问题。

### 1.7 启动期配置和动态配置的区别

`ServerParams::setVar()` 有启动期与运行期两条路径：

- **启动期**：读取全部配置，包括不能在线改变的端口、数据目录、KVStore 数量等。
- **运行期**：只允许修改标记为 dynamic 的参数，并触发必要的更新回调。

例如，动态调整执行线程数时，不只是修改一个整数。`ServerEntry` 在构造时给该参数注册回调，把新值写到 `_newExecutorThreadNum`；之后请求调度路径在安全位置完成线程池 resize。

这体现了一个通用原则：

> 配置值改变只是“控制意图”，真正的运行对象还必须执行相应的状态变更。

如果只改内存中的数字，却没有通知线程池、缓存或 RocksDB，配置表面上变了，系统行为不会改变。

### 1.8 `ServerEntry` 的真正角色：服务容器与总编排器

`ServerEntry` 是理解 Tendis 单进程架构的中心。它不是某个具体业务模块，而是一个组合根（composition root）：

- 创建并持有核心组件。
- 决定组件启动顺序。
- 给组件提供彼此访问的入口。
- 保存全局运行状态与统计。
- 管理客户端 Session。
- 管理服务关闭顺序。

对象关系可以简化为：

```text
全局 shared_ptr
└── ServerEntry
    ├── ServerParams
    ├── Catalog
    ├── 10 × shared_ptr<KVStore>
    ├── SegmentMgr
    ├── PessimisticMgr + MGLockMgr
    ├── N × WorkerPool
    ├── NetworkAsio
    ├── ReplManager
    ├── [ClusterManager + MigrateManager + GCManager]
    ├── ScriptManager
    ├── IndexManager
    ├── cron/background-compaction threads
    └── Session、统计、慢日志、cache 等运行状态
```

方括号中的集群组件只在 `cluster-enabled yes` 时创建。

### 1.9 为什么有的成员用 `unique_ptr`，有的用 `shared_ptr`

`ServerEntry` 中大量管理器使用 `unique_ptr`，表达“只有 ServerEntry 拥有这个组件”。组件不能被随意复制；当 ServerEntry 重置指针时，组件生命周期结束。

KVStore 使用 `shared_ptr`（项目中别名为 `PStore`），因为同一个存储实例会被多个地方长期引用，例如：

- `ServerEntry::_kvstores` 保存所有 store。
- `SegmentMgr` 保存 store 列表以完成 key 到 store 的定位。
- 命令执行过程中会临时取得 store 引用。
- 复制、迁移和后台任务也可能持有 store。

RocksDB cache、统计矩阵和配置同样使用 `shared_ptr`，因为它们是多个组件共享的资源。

选择智能指针不是语法偏好，而是在表达所有权：

- `unique_ptr`：一个清晰的所有者。
- `shared_ptr`：多个组件需要共同保证对象存活。
- 原始指针 getter：只借用对象，不获得所有权。

### 1.10 `enable_shared_from_this` 为什么必要

`ServerEntry` 继承 `enable_shared_from_this`。创建 Network、Repl、Script、Index 等组件时，它会把 `shared_from_this()` 传给这些组件。

这样子组件可以在后台线程和异步回调中安全访问 ServerEntry，而不只是保存一个可能悬空的裸指针。

但这也可能形成引用环：ServerEntry 拥有子组件，子组件又拥有 ServerEntry。关闭路径中显式 `stop()` 和部分 `reset()`，正是为了结束线程并打破某些长期引用关系。

这也是为什么多线程 C++ 服务的生命周期不能只依赖“进程退出时析构自然会处理”。

### 1.11 `ServerEntry` 的三态生命周期

头文件注释明确给出三种组合状态：

| `_isRunning` | `_isStopped` | 含义 |
| --- | --- | --- |
| `true` | `false` | 正常运行 |
| `false` | `false` | 正在停止 |
| `false` | `true` | 已停止或尚未启动 |

此外 `_isShutdowned` 表示是否收到过关闭命令/信号。它不是“已经停止”，而是“关闭请求已经提出”。

状态变化大致是：

```text
构造完成
running=false, stopped=true, shutdowned=false
        |
startup 成功
        v
running=true, stopped=false, shutdowned=false
        |
SHUTDOWN 或 SIGTERM/SIGINT
        v
running=true, stopped=false, shutdowned=true
        |
主线程调用 stop()
        v
running=false, stopped=false, shutdowned=true
        |
所有组件停止
        v
running=false, stopped=true, shutdowned=true
```

把“收到停止意图”和“停止已经完成”分开，是并发服务常见的状态机设计。

### 1.12 `ServerEntry` 构造阶段做什么、不做什么

构造函数主要做轻量工作：

- 初始化状态位和统计对象。
- 从配置复制密码、协议大小、数据库数量、集群开关等关键值。
- 保存配置共享指针。
- 为可动态修改的配置注册回调。

构造函数没有打开 RocksDB，也没有创建网络监听和大量线程。

这种“轻构造、显式 startup”设计适合可能失败的复杂服务。构造函数无法自然返回 `Status`，而 `startup()` 可以逐步检查错误并告诉调用者失败原因。

代价是对象可能处于“已经构造但尚未启动”的状态，所以调用者必须遵守生命周期约定。

### 1.13 `startup()` 总览：先地基，后工人，最后开门

`ServerEntry::startup()` 的核心思想可以用一句话概括：

> 先恢复不可替代的持久化状态，再建立访问和并发基础设施，再启动依赖这些基础设施的后台服务，最后才允许外部请求进入。

完整阶段图：

```text
1. 适配线程参数、准备命令规则
2. 打开 Catalog，读取系统元数据
3. 创建共享 RocksDB 资源
4. 打开全部 KVStore
5. 建立路由、事务和锁管理器
6. 创建命令执行线程池
7. 准备网络 socket 与 IO 线程
8. 启动复制；集群模式下启动集群/迁移/GC
9. 启动 Lua 与 TTL 索引管理器
10. 最后投递 accept，允许客户端进入
11. 标记 running 并启动 cron、慢日志和内存后台能力
```

下面逐步解释每个阶段。

### 1.14 启动阶段一：根据 CPU 补全线程参数

`adaptSomeThreadNumByCpuNum()` 只为配置值为 0 的参数计算默认值：

- `executorWorkPoolSize` 默认按 CPU 数选择 4 或 8。
- `executorThreadNum` 约为 CPU 数的 1.5 倍，同时限制在 8～56，并向上对齐到 pool size 的倍数。
- `netIoThreadNum` 约为 CPU 数的四分之一，同时限制在 2～12。

学习配置显式指定了 2 个 executor 线程和 pool size 1，所以它们不会被自动放大；`netIoThreadNum` 为 0，因此 2 核机器被调整为最小值 2。

这里要区分两个概念：

- `executorThreadNum`：命令执行线程总数。
- `executorWorkPoolSize`：单个 WorkerPool 中的线程数。

WorkerPool 数量为：

```text
executorThreadNum / executorWorkPoolSize
```

本次实验结果是 `2 / 1 = 2` 个执行池，每个池 1 个线程。

### 1.15 启动阶段二：先打开 Catalog

Catalog 是系统元数据仓库。它同样基于 RocksKVStore，但用途不是保存普通用户 key，而是保存整个实例如何解释磁盘数据所需的信息，例如：

- KVStore 数量。
- chunk 数量。
- binlog 格式版本。
- 每个 store 的模式和元数据。

为什么必须最先打开 Catalog？

因为在打开普通 store 前，程序需要知道磁盘上的数据是按什么版本和布局创建的。配置文件代表“用户这次希望如何启动”，Catalog 代表“磁盘数据过去实际上如何写入”。两者不一致时可能需要兼容、迁移或拒绝启动。

可以把 Catalog 类比为数据库的系统表或文件系统的超级块：用户数据很多，但解释这些用户数据所需的元数据必须先可靠读取。

本次日志显示 Catalog 中记录：

```text
kvStoreCount = 10
chunkSize = 16384
binlogVersion = 2
```

### 1.16 启动阶段三：创建共享 RocksDB 资源

Catalog 确认元数据后，ServerEntry 根据配置创建可由多个 KVStore 共享的资源：

- block cache：缓存 RocksDB 数据块，减少磁盘读取。
- row cache：可选的整行缓存。
- blob cache：可单独创建，也可复用 block cache。
- rate limiter：限制后台或写入相关 IO 速率。
- SST file manager：控制文件删除速率等。

共享 cache 而不是每个 store 各自创建，能让总缓存容量受一个统一上限控制。否则 10 个 store 每个都创建 128 MB cache，实际可能变成 1.28 GB。

学习配置的 `rocks.blockcachemb 128` 表示整个共享 block cache 的容量目标，而不是每个 store 128 MB。

### 1.17 启动阶段四：串行打开 10 个 KVStore

程序遍历 `0 .. kvStoreCount-1`，对每个编号：

1. 从 Catalog 获取该 store 的模式。
2. 如果元数据不存在，则创建默认的 READ_WRITE 元数据。
3. 构造 RocksKVStore。
4. RocksKVStore 打开自己的 RocksDB 目录并恢复 binlog 位置。
5. 将 store 放进临时列表。

全部成功后，临时列表一次性安装到 `_kvstores`。

使用临时列表有一个好处：ServerEntry 不会在循环尚未完成时就向其他逻辑暴露一个“只打开了前几个 store”的集合。

本次数据目录结构验证为：

```text
build/stage0/home/db/
├── catalog
├── 0
├── 1
├── 2
├── ...
└── 9
```

日志显示 Catalog 先打开，随后 store 0 到 9 依次打开。第一次启动的每个 store 都从 binlog 序号 1 开始。

### 1.18 为什么一个进程内部还要有多个 KVStore

一个 Tendis 节点不是只包装一个 RocksDB。默认配置中，一个实例内部有多个 KVStore。

它带来的主要意义：

- 将 key 空间分散到多个独立存储实例，降低单个 RocksDB 内部热点。
- 复制进度、binlog 和 store 状态可以分片管理。
- 后台任务能够按 store 分摊。
- cluster slot 或 chunk 可以通过简单规则定位到本地 store。

当前版本的本地映射核心是：

```text
storeId = chunkId % kvStoreCount
```

默认 `chunkSize = 16384`，与 Redis Cluster slot 数一致。key 先计算 slot/chunk，再通过取模落到本节点某个 KVStore。

需要注意两层分片：

- **集群层**决定一个 slot 属于哪个节点。
- **节点内部层**决定这个 slot 在本节点落到哪个 KVStore。

后续命令和 Cluster 阶段会继续验证这条路径。

### 1.19 启动阶段五：建立访问路径和并发控制

KVStore 全部存在后，程序创建：

- `SegmentMgrFnvHash64`
- `PessimisticMgr`
- `MGLockMgr`

SegmentMgr 是命令访问存储的入口之一。它根据 key 计算 hash slot/chunk，定位 store，并在需要时完成锁获取与集群重定向检查。

之所以不能在 KVStore 之前创建 SegmentMgr，是因为它的构造参数就是完整的 store 列表。

锁与事务管理器也必须在命令执行线程启动前存在，否则工作线程可能拿到请求，却没有并发控制基础设施可用。

这个顺序体现了“先数据资源，再访问资源，最后执行者”。

### 1.20 启动阶段六：创建命令执行 WorkerPool

命令执行线程与网络 IO 线程分离。网络线程主要负责连接、读取和写回；耗时的命令逻辑被调度到 executor WorkerPool。

本次配置创建：

```text
tx-worker-0_0
tx-worker-1_0
```

`ServerEntry::schedule()` 会复用 Session 中保存的执行上下文 ID；没有可用 ID 时，通过递增计数对 `_executorList` 取模选择执行池。

这种安排有两个目的：

- 避免磁盘读写或复杂命令阻塞 ASIO 网络循环。
- 尽量让同一连接后续任务复用执行上下文，减少无序并发。

具体请求如何从 IO 线程切换到 executor，是第 2 阶段的主线。

### 1.21 启动阶段七：`NetworkAsio::prepare()` 不等于开始接客

这是本阶段一个容易误解的点。

`prepare()` 会：

- 保存 IP、端口和 IO 线程数。
- 创建 ASIO `io_context`。
- 创建并绑定 TCP acceptor。
- 设置 backlog、地址复用和 non-blocking。
- 启动 accept context 线程和读写 IO 线程。

因此 `prepare()` 返回时，socket 已经绑定，网络线程也存在。

但是 `prepare()` 还没有调用 `async_accept()`。真正将 accept 操作投递给 ASIO 的是最后的 `NetworkAsio::run()`。

可以这样理解：

```text
prepare = 建好前台、接通电话线、安排接线员
run     = 正式告诉接线员开始接听客户电话
```

为什么要分两步？复制模块需要内部 blocking client 和 IO context，所以网络基础设施必须比复制更早准备；但普通客户端又不能在复制、脚本、索引等模块尚未完成时进入。因此，prepare 和 run 之间形成了一个安全装配窗口。

### 1.22 启动阶段八：复制早于对外 accept

网络准备完成后创建并启动 `ReplManager`。代码注释明确指出，复制依赖 blocking client，所以必须在网络 prepare 之后。

即使当前节点不是任何节点的从库，复制管理器仍然启动：

- 初始化每个 KVStore 的 binlog 有效位置。
- 创建增量推送、全量推送、全量接收、日志回收等工作池。
- 启动复制控制循环。

这解释了为什么单机实验仍看到大量 `tx-repl-*` 线程。功能没有被使用，不代表管理能力没有预先就绪。

这也提醒我们：低资源配置只降低 executor 和 block cache 还不够；如果要做极致轻量开发实例，还需要显式调低复制、日志回收等线程配置。

### 1.23 集群模式的条件分支

如果 `cluster-enabled yes`，启动流程还会创建：

1. `ClusterManager`：节点、slot、Gossip 和故障状态。
2. `MigrateManager`：在线迁移任务。
3. `GCManager`：迁移或版本变化后的垃圾回收。

当前学习配置是单机模式，动态断点确认 `_enableCluster = false`，因此这三个指针没有创建。

顺序上，Cluster 先于 Migrate，Migrate 先于 GC，因为：

- 迁移需要知道集群拓扑与 slot 所属关系。
- GC 需要理解迁移产生的旧数据或待清理状态。

集群流程复杂，本阶段只理解依赖关系，不展开状态机。

### 1.24 启动阶段九：Lua 和 TTL 索引后台服务

`ScriptManager` 使用执行线程相关能力，因此在 executor 创建后启动。它为 Lua 脚本环境和周期维护做准备。

`IndexManager` 负责扫描 TTL 索引并删除过期 key。它创建：

- TTL 索引扫描 WorkerPool。
- 过期 key 删除 WorkerPool。
- 一个管理循环线程。

本次观察到：

```text
tx-idx-scan_0
tx-idx-del_0
tx-idx-loop
```

为什么过期删除不完全放在普通读写命令里？

读 key 时可以惰性发现过期，但如果某些过期 key 永远不再被访问，它们仍会占磁盘。后台索引扫描负责主动发现并清理这些数据。

### 1.25 启动阶段十：最后调用 `NetworkAsio::run()`

源码在这里留下了直接注释：listener 应该最后运行。

`run()` 投递 `async_accept()` 后，新连接才会被转换成 `NetSession` 并加入 ServerEntry 的 Session 集合。

这个“最后开门”原则保证客户端请求到来时：

- KVStore 已打开。
- 路由、事务和锁已就绪。
- executor 能接受任务。
- 复制状态已初始化。
- Lua 和过期清理管理器已存在。

在成熟服务中，“进程存在”不等于“服务 ready”。真正的 ready 点应位于全部关键依赖初始化成功之后。Tendis 的 accept 投递就是实际 readiness 边界。

### 1.26 启动阶段十一：状态位、周期线程与辅助能力

开始 accept 后，ServerEntry 将状态设置为：

```text
running = true
stopped = false
```

随后创建两个周期线程：

- `tx-svr-cron`：每 100 ms 醒来，维护 QPS/网络统计、回收旧线程池、执行 Lua cron、慢日志刷新、可选心跳 binlog 和内存 profile。
- `tx-bgcom-cron`：根据配置的时间窗口和周期触发各 KVStore 后台 compaction。

最后初始化：

- 延迟监控集合。
- 慢日志文件。
- jemalloc 后台线程配置。

然后 `startup()` 返回成功。

一个细节是：accept 在状态位和 cron 创建之前已经投递。两者间隔非常短，但严格来说这里不是完全原子的“全部就绪后一次切换”。理解这种细节有助于以后分析极端启动竞态，不过正常运行中通常不会感知。

### 1.27 动态断点验证结果

在 `ServerEntry::startup()` 返回前设置断点，实际读取对象状态：

| 检查项 | 实际结果 |
| --- | --- |
| `_kvstores.size()` | 10 |
| `_executorList.size()` | 2 |
| `executorThreadNum` | 2 |
| `executorWorkPoolSize` | 1 |
| `netIoThreadNum` | 2（由 CPU 自适应补全） |
| `_enableCluster` | false |
| `_isRunning` | true |
| `_isStopped` | false |
| Catalog | 已创建 |
| NetworkAsio | 已创建 |
| ReplManager | 已创建 |
| ScriptManager | 已创建 |
| IndexManager | 已创建 |

GDB 中还能看到：

- accept 线程阻塞在 `epoll_wait`，等待新连接。
- executor 和复制 WorkerPool 多数阻塞在 futex，等待任务。
- cron/复制控制线程在条件变量或短时间 sleep 中等待下一轮。
- RocksDB 后台线程已存在，等待 flush 或 compaction 工作。

线程处于等待状态是正常现象。线程池的设计目标就是在没有任务时低开销休眠，而不是持续占用 CPU 轮询。

### 1.28 从日志还原真实启动时间线

本次低资源实例的关键时间线：

```text
20:56:06.834  进入 ServerEntry::startup
20:56:06.836  开始打开 Catalog
20:56:06.880  Catalog 打开完成
20:56:06.881  开始打开 store 0
      ...     store 1～8 依次打开
20:56:07.272  store 9 打开完成
20:56:07.273  创建 executor 和网络线程
20:56:07.274  创建复制工作线程
20:56:07.277  启动 ScriptManager 与 IndexManager
20:56:07.277  开始接受 127.0.0.1:51002 的连接
20:56:07.277  启动 serverCron 与 bgCompactCron
20:56:07.278  startup 成功
```

从这段时间线可以看到，启动耗时主要发生在打开 Catalog 和 10 个 RocksDB store。线程与管理器的创建非常快。

这符合存储服务的一般规律：恢复持久化状态通常比创建内存对象更昂贵。数据量增大、WAL 恢复或 RocksDB manifest 更复杂时，启动时间可能进一步增加。

### 1.29 请求运行期间，ServerEntry 还负责什么

启动完成后，ServerEntry 不会退出舞台。它继续承担：

- 保存并查找所有活跃 Session。
- 调度命令任务到 executor。
- 为命令提供 SegmentMgr、锁、复制和集群管理器入口。
- 收集命令、网络、延迟、慢日志和 RocksDB 统计。
- 管理 pub/sub 订阅关系。
- 运行周期任务。
- 处理动态线程数配置。
- 作为关闭流程的总协调者。

所以把 ServerEntry 理解成“启动函数所在类”是不够的。更准确的认识是：它是整个进程的运行时上下文。

### 1.30 关闭请求如何从信号到达主线程

`SIGTERM`、`SIGINT` 和 Redis `SHUTDOWN` 最终都会表达同一个意图：设置 `_isShutdowned = true`。

信号处理路径可以简化为：

```text
操作系统发送 SIGTERM/SIGINT
  -> main.cpp 中的 shutdown(signal)
  -> getGlobalServer()->handleShutdownCmd()
  -> _isShutdowned = true
```

这里没有直接在信号处理函数中执行完整 `stop()`。完整停止会 join 线程、加锁、sleep、关闭文件和 RocksDB，这些操作不适合在信号处理上下文中执行。

信号处理函数只留下关闭意图，主线程的 `waitStopComplete()` 轮询到该标志后，再在普通线程上下文调用 `stop()`。

这是一个重要的系统编程原则：

> 信号处理函数应尽量短，只做安全的状态通知；复杂清理回到正常控制流执行。

### 1.31 `waitStopComplete()` 为什么使用条件变量加轮询

主线程等待时，每次最多等待约 1 秒，同时检查：

- 服务是否已经停止完成。
- 是否收到了 shutdown 标志。

`stop()` 完成后会更新 `_isStopped` 并通知条件变量，使等待者尽快醒来。

当前实现仍带有周期轮询，因此关闭请求最多可能有接近 1 秒的发现延迟。设计更精细时，也可以让 `handleShutdownCmd()` 直接 notify 条件变量，减少轮询延迟。

### 1.32 `stop()` 的核心原则：先停止生产者，再停止消费者，最后关闭数据

真实停止顺序：

```text
1. running=false，通知周期线程
2. join server cron 和 background compaction
3. 停止 ScriptManager
4. 停止命令 executor WorkerPool
5. 停止 IndexManager
6. 等待约 1 秒并清空 Session
7. 停止 GC / Migration / Cluster（如果存在）
8. 停止 Replication
9. 停止 NetworkAsio
10. 关闭 Catalog
11. 关闭所有 KVStore/RocksDB
12. 关闭慢日志，标记 stopped=true
```

为什么先把 `_isRunning` 设为 false？

因为 cron 等循环都以它作为退出条件。先改变全局状态，后台线程才知道不应继续产生新任务。

### 1.33 为什么 ScriptManager 要早于 executor 停止

源码明确注明 ScriptManager 必须更早停止。原因是脚本执行或脚本管理可能依赖 executor。如果先销毁 executor，ScriptManager 仍可能提交任务到不存在的工作池，导致丢任务、悬空引用或死锁。

通用关闭原则是：

```text
依赖方先停，被依赖方后停
```

启动时则相反：

```text
被依赖方先启动，依赖方后启动
```

### 1.34 为什么网络不是第一个停止的组件

直觉上常认为应第一时间关监听端口。当前实现先停止脚本、executor、索引等模块，等待一秒、清理 Session，然后才停止复制和网络。

源码注释认为一秒足以让响应数据发回客户端。这个设计是在尝试给已有响应留出发送窗口。

不过从严格的优雅关闭角度看，更常见的顺序是：

1. 先停止 accept，拒绝新连接。
2. 保留 IO 线程处理已有连接。
3. 停止业务任务生产并等待在途请求完成。
4. 最后关闭连接和 IO 线程。

Tendis 当前实现没有清晰拆分“停止 accept”和“停止全部网络”，而是通过 `_isRunning`、工作池停止、固定 sleep 和清空 Session 协调。这种方法能工作，但固定 1 秒不是严格的在途请求完成证明。

这是阅读源码得到的一个工程观察，不代表本阶段要修改它。后续研究网络和并发时可继续验证边界行为。

### 1.35 为什么存储必须最后关闭

复制、索引、迁移、命令线程都可能访问 KVStore。如果先关闭 RocksDB，仍在运行的线程可能读取已关闭数据库或提交事务。

所以关闭顺序把 Catalog 和普通 KVStore 放在各业务管理器之后。

关闭存储时：

- 先调用 Catalog 的 `stop()`。
- 再逐个调用 KVStore 的 `stop()`。
- 每个失败都记录日志，但继续尝试关闭其他 store。

停止过程不因一个 store 关闭失败就放弃其他 store，这符合清理阶段“尽最大努力释放全部资源”的原则。

### 1.36 从日志还原真实关闭时间线

本次通过 `SHUTDOWN NOSAVE` 触发停止，日志顺序与源码一致：

```text
20:56:34.280  server begins to stop
20:56:34.280  serverCron 退出
20:56:34.296  bgcompact 退出
20:56:34.296  ScriptManager 停止
20:56:34.296  两个命令 WorkerPool 停止
20:56:35.280  IndexManager 停止
20:56:36.280  ReplManager 开始停止
20:56:36.282  ReplManager 停止完成
20:56:36.282  NetworkAsio 停止
20:56:36.287  server stops complete
20:56:36.287  main 退出
```

整个过程约 2 秒。其中包含源码中固定的 1 秒等待，以及 IndexManager 管理循环退出等待。

### 1.37 启动失败时如何传播错误

项目统一使用 `Status` 或 `Expected<T>` 表达可能失败的操作，而不是只依赖异常。

`startup()` 中大部分组件遵循：

```text
调用组件 startup/prepare
  -> 检查 Status
  -> 记录带组件上下文的日志
  -> 立即返回错误
  -> main 收到错误后 FATAL 退出
```

这种方式的优点：

- 错误路径在函数签名中明确可见。
- 日志可以说明是 network、replication 还是 index 初始化失败。
- 不会在依赖失败后继续开放服务。

### 1.38 启动失败清理的局限

虽然错误会向上传播，但 `startup()` 不是一个完整事务。前面步骤成功、后面步骤失败时，没有在每个 return 前显式逆序回滚已经启动的组件。

理论上可以依赖：

- `main()` 的 FATAL 终止进程。
- 进程退出由操作系统回收内存、线程和文件描述符。
- 部分对象析构时调用 stop。

但这里存在一个值得注意的细节：`ServerEntry::stop()` 看到 `_isRunning == false` 会直接返回，而 `_isRunning` 直到启动流程很后面才设置为 true。因此，如果中途失败，析构函数调用 `stop()` 可能不会逐项执行已经创建组件的显式停止逻辑。

进程最终退出通常能回收资源，但如果未来希望支持“启动失败后在同一进程重试”，当前设计就不够完整。更强的设计可以采用：

- 每完成一步就注册逆序清理动作。
- 组件构造/析构严格遵守 RAII。
- 使用明确的 STARTING/RUNNING/STOPPING/STOPPED 状态。
- `stop()` 根据实际非空组件做幂等清理，而不只依赖 running 标志。

这是本阶段的重要拓展：读源码不仅要知道正常路径，还要观察失败路径是否同样闭合。

### 1.39 RAII、显式 stop 和线程 join 的关系

普通内存对象很适合依赖 RAII 自动释放，但后台线程和异步 IO 通常还需要显式停止协议：

1. 设置退出标志。
2. 唤醒正在条件变量或事件循环中等待的线程。
3. `join()` 等待线程真正结束。
4. 线程结束后再销毁它访问的对象。

如果跳过 join，析构底层资源时线程可能仍在使用它；如果只 join 却没有先唤醒，线程可能永远阻塞，导致关闭死锁。

Tendis 的 cron 使用状态位和条件变量，NetworkAsio 使用 `io_context::stop()` 加 join，WorkerPool 则使用自己的停止与唤醒机制。不同组件的等待原语不同，但关闭模式相同。

### 1.40 一个容易混淆的问题：Redis DB 与 Tendis KVStore 不是一回事

配置中同时存在：

- `databases 16`
- `kvStoreCount 10`

Redis DB 是客户端通过 `SELECT` 感知的逻辑数据库编号；KVStore 是节点内部的物理存储分片。它们不是一一对应关系。

RecordKey 中会保存 DBID，而 key 的 slot/chunk 决定它落到哪个 KVStore。因此，同一个 KVStore 可以保存多个 Redis 逻辑 DB 的记录。

这也是为什么 ServerEntry 为逻辑 DB 数量创建 cursor map，而为物理 store 数量创建 RocksKVStore、复制状态和后台任务。

### 1.41 为什么 Catalog 不放进普通 `_kvstores` 列表

Catalog 使用 RocksKVStore 技术实现，但语义特殊：

- 不接收普通用户 key。
- 不参与普通 key 的 slot 路由。
- 需要先于普通 store 打开。
- 持有解释普通 store 所需的系统元数据。
- 关闭时也被单独处理。

所以它由独立的 `_catalog` 指针持有，而不是作为 store 0 或额外编号混入 `_kvstores`。

这是一种常见设计：实现机制可以复用，生命周期和语义边界仍应分离。

### 1.42 为什么启动中要预计算几个 Record 前缀

启动过程中调用：

- TTL index 前缀。
- repllog 前缀。
- version meta 前缀。

这些函数内部存在静态值。启动时主动调用，意图是在单线程初始化阶段提前完成构造，避免第一次并发请求或后台任务到来时才触发静态初始化。

现代 C++ 保证函数局部静态初始化线程安全，但提前初始化仍能：

- 把潜在错误和开销放到启动期。
- 避免首次请求额外延迟。
- 明确这些系统级 Record 类型是服务基础设施的一部分。

### 1.43 周期任务为什么集中在 serverCron

如果每种轻量维护任务都创建一个线程，线程数和同步复杂度会继续增长。serverCron 使用 100 ms 基础 tick，通过不同周期条件执行多种任务：

- 100 ms：瞬时命令与网络统计。
- 1 秒：回收旧执行池、统计矩阵、Lua cron、内存检查、慢日志刷新。
- 自定义周期：心跳 binlog 等。

这类似事件循环中的定时轮。适合耗时短、无需高精度的周期任务。

耗时较长或可能阻塞的任务不应直接塞进 serverCron，否则会延迟同一线程上的其他维护工作。

### 1.44 本阶段形成的组件依赖图

可以把关键依赖记成下面这张图：

```text
ServerParams
    |
    v
Catalog --------> 决定 store 元数据/格式
    |
    v
KVStore[] ------> SegmentMgr ------> 命令定位数据
    |                 |
    |                 +-----------> 锁/事务管理器
    |
    +--> ReplManager（读取 binlog、同步 store）
    +--> IndexManager（扫描 TTL、删除过期数据）
    +--> Cluster/Migrate/GC（集群模式）

WorkerPool <----- ScriptManager / 命令执行

NetworkAsio.prepare
    +--> 为 ReplManager 提供网络基础
    +--> NetworkAsio.run 最后开放客户端入口
```

只要记住依赖箭头，启动顺序就不再需要死记：被箭头指向的基础组件必须先存在。

### 1.45 推荐的启动源码阅读方法

以后自己重新阅读，可以按以下断点逐步推进：

```gdb
break main
break tendisplus::ServerParams::parseFile
break tendisplus::ServerEntry::ServerEntry
break tendisplus::ServerEntry::startup
break tendisplus::NetworkAsio::prepare
break tendisplus::ReplManager::startup
break tendisplus::IndexManager::startup
break tendisplus::NetworkAsio::run
break tendisplus::ServerEntry::stop
```

每到一个断点只回答四个问题：

1. 此时已经有哪些组件？
2. 当前函数依赖谁？
3. 它会创建哪些线程或持久化对象？
4. 失败后返回到哪里？

不要在第一次经过时进入 RocksDB 的所有内部函数。先确认边界，之后在存储阶段再深入。

### 1.46 本阶段关键结论

- [x] 配置系统是带类型、范围、动态属性和回调的注册表。
- [x] `main()` 只负责进程生命周期，`ServerEntry` 负责服务生命周期。
- [x] `ServerEntry` 是组件所有权中心、依赖注入入口和总编排器。
- [x] Catalog 必须先于普通 KVStore 打开，因为它保存解释磁盘数据的系统元数据。
- [x] 本实例包含 10 个 KVStore，而不是一个 Redis DB 对应一个 KVStore。
- [x] key 的 chunk 通过取模定位本地 KVStore。
- [x] 存储和锁准备完成后才创建命令 executor。
- [x] Network `prepare()` 建立 socket/IO 基础，`run()` 最后才正式 accept。
- [x] ReplManager 即使在单机模式也会启动并创建工作池。
- [x] 集群管理器只在 cluster 模式创建。
- [x] Script 和 Index 在开放客户端入口之前完成启动。
- [x] shutdown 信号只设置意图，完整 stop 在普通主线程上下文执行。
- [x] 关闭遵循先停止任务生产和执行，再停止网络与存储的总体原则。
- [x] 日志和 GDB 动态结果与静态源码分析一致。

### 1.47 完成第一阶段后应该能回答

#### 为什么 Tendis 不在 `main()` 中直接创建所有对象？

因为需要一个长期存在的运行时上下文统一管理组件所有权、共享状态、线程、Session 和关闭顺序；`ServerEntry` 承担了这个角色。

#### 为什么 Catalog 第一个打开？

因为普通 store 的数量、模式和 binlog 格式等解释信息来自 Catalog。先理解磁盘布局，才能安全打开用户数据。

#### 为什么网络要分 prepare 和 run？

复制等内部模块需要先使用网络 IO 基础设施，而外部客户端必须等所有模块就绪后才能进入。分两步同时满足两个约束。

#### 为什么停止时先停脚本和 executor，最后停 RocksDB？

脚本和 executor 会产生或执行存储访问。先停止上层使用者，才能保证底层存储关闭时不再有人访问。

#### 为什么收到信号不直接在信号回调里 stop？

stop 包含锁、join、sleep、文件和数据库操作，不适合信号上下文。信号回调只设置原子标志，主线程再安全执行复杂清理。

#### 当前启动设计最值得注意的风险是什么？

中途失败的显式逆序清理不完整；`stop()` 对 `_isRunning == false` 直接返回，使尚未进入 running 状态的部分初始化对象主要依赖进程退出和析构回收。对当前“失败即进程退出”的模式通常可接受，但不适合同进程重试启动。

### 1.48 下一阶段衔接

现在已经知道服务什么时候开始接受连接，也知道网络线程和 executor 为什么已经存在。第 2 阶段将从 `NetworkAsio::doAccept()` 开始，跟踪一个 `PING` 请求：

```text
accept
  -> 创建 NetSession
  -> socket 异步读取
  -> RESP 解析
  -> Session 状态机
  -> 调度到 executor
  -> Command::precheck / runSessionCmd
  -> 生成 RESP
  -> 异步写回 socket
```

重点将从“系统如何组装”转向“一个请求如何在已经组装好的系统中流动”。

## 第 2 阶段：彻底理解一个网络请求的完整链路

### 2.1 本阶段要解决的问题

这一阶段不急着研究 `SET`、`GET` 如何操作 RocksDB，而是先回答一个更基础的问题：客户端发出的字节，到底怎样变成一次命令调用，又怎样变成返回给客户端的字节？

我们选择最简单的 `PING` 作为观察对象。它几乎没有业务逻辑，因此不会让存储、事务和复制细节遮住网络主线。

完成本阶段后，应当能解释：

1. TCP 连接由谁接受，为什么接受连接和执行命令不是同一个线程。
2. `Session`、`NetSession`、`SessionCtx` 分别保存什么。
3. Tendis 如何处理半包、粘包和 pipeline。
4. RESP 字节如何被解析成命令参数。
5. 命令如何查找、校验并通过虚函数分派到 `PingCommand::run()`。
6. 响应为什么使用前后两个缓冲区，以及异步写期间怎样保证内存安全。
7. 客户端断开后，连接对象为什么不会被回调提前销毁或永久泄漏。

### 2.2 本阶段阅读范围

主线文件如下：

- `src/tendisplus/network/network.cpp`：accept、异步读写、协议解析和 Session 状态机。
- `src/tendisplus/network/network.h`：网络对象、状态和缓冲区定义。
- `src/tendisplus/network/worker_pool.cpp`：任务怎样进入 executor。
- `src/tendisplus/server/server_entry.cpp`：Session 管理和请求总入口。
- `src/tendisplus/server/session.h`：一次连接可见的通用会话抽象。
- `src/tendisplus/network/session_ctx.h`：认证、DB、事务等连接上下文。
- `src/tendisplus/commands/command.cpp`：命令注册、预检查和统一执行框架。
- `src/tendisplus/commands/debug.cpp`：`PING` 的实际业务逻辑。

阅读时应始终区分三层：网络层只搬运字节，协议层把字节还原成参数，命令层解释这些参数的业务含义。

### 2.3 先记住完整路线图

一次 `PING` 的主路径是：

```text
客户端 TCP 连接
  -> NetworkAsio::doAccept()
  -> 创建 NetSession，ServerEntry::addSession()
  -> NetSession::start() / drainReqNet()
  -> socket async_read_some
  -> drainReqCallback() 收到字节
  -> schedule() 切换到 executor
  -> parseAndProcessReq()
  -> processMultibulkBuffer() 解析 RESP
  -> processReq()
  -> ServerEntry::processRequest()
  -> Command::precheck()
  -> Command::runSessionCmd()
  -> PingCommand::run()
  -> NetSession::setResponse()
  -> drainRspWithoutLock() / asio::async_write
  -> drainRspCallback()
  -> 客户端收到 +PONG\r\n
```

这条链路跨越三个线程领域：

| 线程领域 | 主要职责 | 不适合承担的工作 |
| --- | --- | --- |
| accept 线程 | 等待并接受新 TCP 连接 | 执行命令、访问存储 |
| IO 线程 | 收取和发送网络字节 | 长时间解析或执行慢命令 |
| executor 线程 | 解析协议、校验并执行命令 | 阻塞整个网络事件循环 |

这种划分的核心目的不是“线程越多越快”，而是隔离不同性质的工作：网络线程保持短小，业务执行可以被独立排队、统计和限流。

### 2.4 先理解 TCP：它只有字节流，没有消息边界

客户端一次发送完整命令，不代表服务端一次读取就能得到完整命令。TCP 只保证字节按顺序、可靠地到达，并不保留应用层每次 `send()` 的边界。

因此一次读取可能出现：

- 半包：只读到一条命令的前半部分。
- 粘包：一次读到两条或更多命令。
- 混合情况：读到上一条命令的结尾、若干完整命令和下一条命令的开头。

“半包”和“粘包”不是 TCP 出错，只是应用不能错误地把“一次 read”等同于“一条命令”。Tendis 的查询缓冲区和带状态 RESP 解析器，就是为了解决这个边界重建问题。

### 2.5 RESP 中的 PING 到底是什么

`redis-cli PING` 发送的不是字符串 `PING`，而是 RESP 数组：

```text
*1\r\n$4\r\nPING\r\n
```

含义是：数组有 1 个元素，这个元素是长度为 4 的字符串 `PING`。总长度为 14 字节。正常响应是：

```text
+PONG\r\n
```

总长度为 7 字节。`*`、`$` 和 `+` 都是协议类型标记，`\r\n` 是字段边界。协议层只负责得到参数数组 `['PING']`，命令层才知道它表示健康检查。

### 2.6 `NetworkAsio::doAccept()`：连接入口

`NetworkAsio::run()` 最终启动 `doAccept<NetSession>()`。`acceptor` 可以理解成“监听 socket”：它绑定服务器端口，等待客户端建立连接；真正与某个客户端通信的是 accept 成功后得到的新 socket。

每次准备 accept 时，代码会按照已创建连接数，在多个读写 `io_context` 之间轮转选择一个。accept 完成后：

1. 用新 socket 创建 `NetSession`。
2. 交给 `ServerEntry::addSession()` 管理。
3. 立即再次投递下一次异步 accept，继续接待新连接。

这里的“异步”表示提交等待后函数立即返回。连接真正到来时，事件循环再调用回调。它不会为每个客户端创建一条长期阻塞的线程。

轮转选择 IO 上下文带来一个重要效果：不同连接可以分散到不同 IO 线程；同一个连接后续仍固定使用自己选中的上下文，避免每次事件都随机跨线程。

### 2.7 `io_context`、事件循环与异步回调

可以把 ASIO 的 `io_context` 理解成“事件队列加调度器”。运行它的线程不断等待操作系统通知：某个 socket 可读、可写或有新连接，然后执行对应回调。

Linux 底层通常借助 epoll 一类多路复用机制。关键思想是：一个线程可以管理很多大部分时间都在等待的连接，而不是让一个线程阻塞在一个客户端上。

Tendis 使用的是接近 Proactor 风格的接口：程序提交异步操作，完成后收到回调。底层仍可能利用 readiness 事件，但业务代码面对的是“操作完成、实际处理了多少字节”。

### 2.8 三个容易混淆的会话对象

#### `Session`

通用会话基类。它提供命令参数、会话编号、服务入口、会话类型和上下文等共同能力。除了外部网络连接，内部本地命令和集群通信也可以使用会话抽象。

#### `NetSession`

`Session` 的网络实现。它额外拥有 socket、输入输出缓冲区、协议解析状态、异步读写逻辑和连接关闭状态。可以把它理解成“一个客户端 TCP 连接在服务端的对象化表示”。

#### `SessionCtx`

连接级业务状态。包括是否认证、选择了哪个逻辑 DB、事务状态、主从标记、锁和性能统计等。它不是 socket，也不是一次命令；同一连接执行多条命令时，这些状态会延续。

三者的关系可以概括为：`NetSession` 负责通信，`Session` 提供统一接口，`SessionCtx` 记住这个客户端当前处于什么业务状态。

### 2.9 新连接如何开始第一次读取

`ServerEntry::addSession()` 先调用 `sess->start()`，这是注释所说的 first driving force，即整个异步状态机的第一次推动；随后把 `shared_ptr` 放入 Session 表中。

`start()` 进入 `stepState()`。新对象从 `Created` 状态转到 `DrainReqNet`，然后调用 `drainReqNet()` 投递第一次异步读。

构造函数还会设置一些 socket 选项：

- non-blocking：当前没有数据时不阻塞执行线程。
- `TCP_NODELAY`：减少小响应等待合并所产生的延迟。
- keepalive：帮助发现长期失联的对端。

这些选项影响传输行为，但不会代替应用层的超时、内存限制和连接清理。

### 2.10 Session 状态机的意义

核心状态可以简化为：

```text
Created
  -> DrainReqNet：等待网络数据
  -> DrainReqBuf：解析已有缓冲区
  -> 执行命令并生成响应
  -> DrainReqNet 或继续 DrainReqBuf
```

状态机不是为了写法漂亮，而是因为异步函数会多次返回。对象必须记住“上次做到哪里”，下一次回调才能继续。

值得注意的是，网络 Session 解析出完整命令后，会在当前 executor 任务中直接调用 `processReq()`；不会再经过 `stepState()` 的 `Process` 分支。`Process` 状态分支主要保留给非网络 Session。阅读状态枚举时不能仅凭名字推测真实控制流。

### 2.11 `drainReqNet()`：投递异步读取

该函数先保证输入缓冲区有可写空间，再调用 socket 的 `async_read_some`。`some` 很重要：它承诺“有一些数据时完成”，不承诺凑齐一条 RESP 命令。

回调捕获 `self = shared_from_this()`。这不是多余写法：异步操作完成之前，局部变量早已离开作用域；捕获 `shared_ptr` 能保证回调仍然访问一个活着的 `NetSession`。

但回调持有只是临时所有权。操作完成、回调释放以后，如果 Session 表也已移除它，对象就会正常析构，不会因为这次捕获永久存活。

### 2.12 `drainReqCallback()`：IO 线程只做短工作

读取完成后，回调主要完成：

1. 处理 EOF 或网络错误。
2. 记录实际读到的字节数和时间。
3. 扩展查询缓冲区的有效长度并补终止符。
4. 检查客户端数和最大输入缓冲区限制。
5. 把状态切到 `DrainReqBuf`。
6. 调用 `schedule()` 把后续处理投递给 executor。

它没有直接执行命令。这样一条慢命令不会占住 IO 事件循环，其他连接仍然可以收发数据。

### 2.13 `schedule()`：从 IO 线程跨到 executor

`schedule()` 同样捕获当前 Session，然后通过 `ServerEntry::schedule()` 把 `stepState()` 投递到 WorkerPool。

WorkerPool 本质上也是任务队列和工作线程集合。网络回调是任务生产者，executor 线程是消费者。跨线程之后，排队等待时间和实际执行时间就可以分别统计。

同一 Session 记录 `_ioCtxId`，后续调度保持相对固定。这种“连接亲和性”可以减少无意义迁移，也让请求顺序更容易推理。但这不等于所有共享对象都无需加锁，响应缓冲区仍可能在不同执行点被访问。

### 2.14 `parseAndProcessReq()`：先判断协议，再循环消费缓冲区

解析入口查看当前命令首字节：`*` 表示 RESP multibulk，否则尝试 inline 协议。解析器会尽可能消费已有字节。

每次解析结果有三种实质含义：

- 命令完整：立即进入请求处理。
- 数据不足：保留解析进度，再回网络读取。
- 格式非法或超过限制：返回协议错误并结束或清理连接。

响应生成后，解析入口还会尝试启动发送。若缓冲区仍有下一条命令，则不必回到 socket 等待，而是继续处理已有数据。

### 2.15 multibulk 解析器怎样处理半包

解析器用 `_multibulklen` 记录还有多少个数组元素，用 `_bulkLen` 记录当前字符串应有多少字节，并把已完成参数积累进 `_args`。

例如只收到 `$4\r\nPI` 时，它已经知道当前参数总长为 4，但数据不够，于是保留 `_bulkLen = 4`，等待下次读取补上 `NG\r\n`。它不会丢掉之前读到的协议头，也不会把 `PI` 当成完整命令。

这个设计说明解析状态属于连接，而不是某次 read 调用。只有完整命令处理结束后，`resetMultiBulkCtx()` 才清理这些字段，为下一条命令重新开始。

解析期间还会校验数组数量、`$` 标记、长度是否合法以及 bulk 是否超过上限。长度限制既是协议正确性检查，也是防止恶意客户端声明巨大对象消耗内存的安全边界。

### 2.16 inline 协议为什么仍然存在

inline 模式类似直接发送 `PING\r\n`。解析器寻找换行并按规则拆分参数。它便于人工调试和兼容旧客户端，但正式 Redis 客户端通常使用边界更明确的 RESP 数组。

两类协议最后都会得到统一的 `_args`，所以下游命令框架不必关心参数最初是哪种编码。这是一种很重要的分层：协议差异在入口收敛，业务命令只面对结构化参数。

### 2.17 粘包、pipeline 和剩余缓冲区

若一次读取包含两条完整命令，第一条执行后，`processReq()` 会检查输入缓冲区是否还有未消费字节。有剩余就切回 `DrainReqBuf`，继续解析，而不是再发起一次无意义的网络读取。

这既能处理 TCP 粘包，也支持 Redis pipeline：客户端可以连续发送多条命令而不逐条等待响应，从而减少网络往返延迟。

`shiftQueryBuf()` 会把尚未消费的数据移动到缓冲区开头。实现直接而可靠，但移动成本是 O(n)。正常命令较小时问题不大；若要优化超大 pipeline，可以研究环形缓冲区或分段缓冲区，不过复杂度和边界风险也会增加。

### 2.18 `ServerEntry::processRequest()`：命令层总入口

解析完成后，`processReq()` 调用 `_server->processRequest(session)`。这一层不再处理 TCP，而是负责统一命令策略：

1. 确认服务仍在运行。
2. 调用 `Command::precheck()` 找命令并做通用校验。
3. 必要时记录 monitor 信息。
4. 处理少数需要特殊 socket 行为的后台命令。
5. 一般命令进入 `Command::runSessionCmd()`。
6. 把成功结果或错误写入 Session 响应缓冲区。

它是网络层和命令框架的边界。未来研究存储命令时，可以从这里向下跟踪，而不用重新分析 socket。

### 2.19 命令对象为什么无需 `if/else` 大分支

每一种命令都是 `Command` 子类，并实现自己的 `run()`。源码中的全局静态命令对象在进程初始化阶段构造，基类构造函数把名称和对象地址注册进 `commandMap`。

收到 `PING` 后，框架把名称转成小写并在表中查找，得到 `PingCommand` 对象，再通过虚函数调用它的 `run()`。

这叫注册表加多态分派：新增命令主要是新增一个对象，而不是持续扩大一个中央 `switch`。代价是注册发生得比较隐蔽，初学者容易疑惑“谁调用了注册函数”；答案是 C++ 静态对象初始化触发了构造函数。

### 2.20 `Command::precheck()` 到底检查什么

预检查集中处理所有命令都需要的规则：

- 命令是否存在；未知命令返回统一错误并计数。
- 参数数量是否符合 arity。
- Server 和 SessionCtx 是否可用。
- 开启密码时是否已经认证。
- 扩展协议或管理命令是否满足约束。

集中校验的价值是命令实现无需重复认证和参数框架代码，错误格式也更一致。

`arity` 的规则容易误解：正数表示参数数必须精确相等，负数表示至少要有其绝对值那么多参数。`PING` 使用 `-1`，因此预检查只保证至少存在命令名；最多两个参数的限制由它自己的 `run()` 再判断。

### 2.21 `PingCommand::run()` 的业务含义

`PING` 的逻辑很小：

- 只有命令名时返回简单字符串 `PONG`。
- 额外带一个参数时，以 bulk string 原样回显。
- 参数更多时返回数量错误。

这正适合学习框架：它让我们看到一次真实虚函数调用和 RESP 返回值，又不会进入 RocksDB、锁、事务或复制。

`PingCommand` 的命令标记中包含 fast 一类属性，表达这是预期快速完成的命令。命令 flags 会被权限、集群、复制或调度逻辑使用，不能简单理解成注释标签。

### 2.22 `runSessionCmd()`：薄业务外面的厚框架

即使 `PingCommand::run()` 很短，统一执行框架仍会做很多事情：设置请求摘要、增加调用次数、记录开始结束时间、清理请求上下文、记录慢日志和延迟指标，并处理特殊错误。

其中 `ScopeGuard` 可以理解成“作用域退出时必定执行的清理器”。无论函数从正常分支还是错误分支返回，析构时都执行清理和统计，避免每个 return 前复制同一段代码。

这体现了常见服务端设计：业务函数只表达业务，稳定性、观测性和资源清理由外层模板统一保证。

### 2.23 `Expected`、`Status` 和响应生成

Tendis 常用 `Status` 表示“成功或错误”，用 `Expected<T>` 表示“要么得到一个 T，要么得到错误”。这比只返回空指针更能保留失败原因，也比到处抛异常更符合当前工程的错误传播方式。

命令返回的结果最终传给 `Session::setResponse()`。此时返回值已经编码成 RESP 字节，但还没有保证立刻写到客户端。生成响应和完成网络发送是两个不同阶段。

### 2.24 为什么响应有前后两个缓冲区

`NetSession::setResponse()` 在互斥锁保护下追加响应：当前没有发送时写入 front；已有异步写正在使用 front 时，新响应写入 back。

原因是 `async_write` 只保存待发送内存的引用，发送完成前这块内存必须保持有效且内容不能被随意重排。如果此时继续向同一个 vector/string 追加，扩容可能改变地址，造成悬空引用或数据错乱。

前后双缓冲的工作方式是：

1. front 交给异步写，发送期间保持稳定。
2. 新产生的响应进入 back。
3. 写完成后清空 front，并交换 front/back。
4. 若新的 front 非空，继续下一次写。

它同时保证了响应顺序，并允许命令生成与一次在途发送短暂重叠。

### 2.25 `drainRspWithoutLock()` 与 scatter/gather

发送函数把多个响应片段组织成 `asio::const_buffer` 列表，再调用 `asio::async_write`。这种方式常称为 scatter/gather IO：无需先把所有小片段复制成一个大字符串，系统可以按顺序发送多块内存。

`async_write` 与 `async_write_some` 不同：前者由 ASIO 持续推进，目标是写完提供的全部缓冲区后再完成回调。完成回调仍会核对实际长度，网络错误则进入 Session 结束流程。

### 2.26 `drainRspCallback()`：一次发送完成以后

写回调会记录发送字节数，在锁内清理已发送的 front，并把 back 交换过来。如果允许在回调中继续写且还有数据，就立即投递下一次异步发送；否则把连接恢复到“当前没有发送”的状态。

如果命令要求“回复后关闭连接”，也必须等响应发完再结束，不能先关闭 socket 再期待数据抵达对端。

### 2.27 输出限制与背压

生产响应可能快于网络发送，慢客户端会让输出缓冲区不断增长。`setResponse()` 会检查输出内存限制，避免单个连接无限占用进程内存。

这就是背压问题：下游消费速度低于上游生产速度时，系统必须限制、暂停或断开，不能假设网络总能及时排空。双缓冲解决“发送中的内存稳定性”，内存上限解决“排队无限增长”，两者用途不同。

大于一定大小的响应还可能更积极地触发发送，减少大量数据长期滞留。具体阈值是实现策略，不应把它误解成 RESP 或 TCP 协议规定。

### 2.28 连接关闭与对象生命周期

连接可能因客户端主动断开、协议错误、读写错误、超限或服务关闭而结束。`endSession()` 使用结束标志保证幂等，即多条错误路径同时触发，也只执行一次实质清理。

关闭接收方向会让挂起的异步读返回，`ServerEntry` 随后从 Session 表移除对象。对象并不一定当场析构，因为尚未结束的回调可能还捕获着 `shared_ptr`；最后一个持有者释放后才真正析构，socket 再由 RAII 自动释放。

这里同时使用了两种机制：显式 `endSession()` 管理业务生命周期，`shared_ptr` 和 RAII 管理内存与系统资源生命周期。只靠其中一种都不够完整。

### 2.29 并发安全应该怎样理解

“一个连接固定在某个 IO context”不代表所有代码永远在一条线程。实际链路明确跨过 IO 和 executor，关闭流程也可能由其他线程发起。

因此代码使用：

- mutex：保护需要成组保持一致的响应缓冲区状态。
- atomic：保护结束标志、计数等简单并发状态。
- executor 排队：让主要命令流程按预期的调度模型执行。
- `shared_ptr`：保证异步回调期间对象存活。

原子变量的 `memory_order_relaxed` 适用于只要求原子计数、不依赖它发布其他内存状态的场景；它并不等于“线程安全万能开关”。需要多个字段共同满足不变量时仍然要锁或串行化。

### 2.30 GDB 动态验证：真实 PING 跨过了哪些线程

本阶段在本机 Debug 构建上设置临时断点，运行一次 `redis-cli PING`。实测 `PING` 返回 `PONG`，关键事件如下：

| 顺序 | 断点/事件 | 线程 | 观察值 |
| --- | --- | --- | --- |
| 1 | `NetSession::NetSession` | `tx-io-accept` | 创建连接，connid 0 |
| 2 | `drainReqCallback` | `tx-io-rw-0` | 实际读取 14 字节 |
| 3 | `processMultibulkBuffer` | `tx-worker-0_0` | 解析 RESP 数组 |
| 4 | `processReq` | `tx-worker-0_0` | 完整命令进入执行 |
| 5 | `ServerEntry::processRequest` | `tx-worker-0_0` | 进入命令总入口 |
| 6 | `Command::precheck` | `tx-worker-0_0` | 查找并校验 PING |
| 7 | `PingCommand::run` | `tx-worker-0_0` | 生成 PONG |
| 8 | `NetSession::setResponse` | `tx-worker-0_0` | 响应进入发送缓冲区 |
| 9 | `drainRspCallback` | `tx-io-rw-0` | 实际写出 7 字节 |

14 字节正好对应 `*1\r\n$4\r\nPING\r\n`，7 字节正好对应 `+PONG\r\n`。这使源码推断形成了字节级证据闭环。

随后 `redis-cli` 结束连接，下一次读回调得到 0 字节并进入断开处理。我们又通过第二个连接发送 `SHUTDOWN NOSAVE`，它落到 `tx-io-rw-1` 和 `tx-worker-1_0`，动态验证了新连接确实会在两组 IO/executor 上轮转。服务最终正常退出。

### 2.31 动态结果说明了什么

这次实验最关键的不是“断点都命中”，而是验证了职责边界：

- accept 线程只负责接入。
- 14 字节读取发生在 IO 线程。
- 协议解析和命令执行都发生在 executor。
- 7 字节写完成重新回到同一个连接的 IO 线程。
- 第二个连接分配到另一组读写和工作线程。

因此第 1 阶段看到的网络池和 executor 不是启动时的摆设，它们在每个真实请求中形成明确的接力关系。

### 2.32 为什么不是“一连接一线程”

一连接一线程容易理解，但连接大部分时间在等待网络。大量线程会占用栈内存，增加上下文切换，并让慢客户端长期占住资源。

事件循环让少量 IO 线程管理大量等待连接，executor 数量再根据 CPU 和业务成本配置。对 2 核 4 GB 学习服务器尤其重要：线程和内存都比高配生产机更宝贵。

这种架构也有代价：控制流被回调切开，对象生命周期复杂，必须认真处理缓冲区、关闭竞态和跨线程调度。

### 2.33 pipeline 为什么仍能保持响应顺序

Redis 协议要求同一连接的响应顺序与请求顺序一致。Tendis 会按输入顺序解析同一 Session 中的命令，并按产生顺序把响应追加到 front/back 缓冲区。异步发送可以分批完成，但缓冲区交换不会改变逻辑顺序。

这和“不同连接可以并行”并不冲突：顺序约束属于单个连接，不同 Session 可以在不同工作线程上独立前进。

### 2.34 延迟应该拆成哪些部分

从客户端视角只有一次总耗时，但服务端至少可以拆成：

```text
网络到达
  + executor 排队等待
  + 协议解析
  + 命令执行
  + 响应排队
  + 网络发送
```

`runSessionCmd()` 和 Session 中的时间戳、统计字段帮助区分排队慢、执行慢还是客户端读取慢。只看命令函数运行时间，可能遗漏线程池拥塞和输出背压。

### 2.35 主要错误路径

理解正常 PING 后，还应沿以下错误路径反向阅读：

- accept 失败：记录错误并继续决定是否接收后续连接。
- read 返回 EOF：客户端正常断开，结束 Session。
- 输入缓冲区超限：拒绝继续积累，防止内存失控。
- RESP 格式错误：返回协议错误，不把错误字节当命令。
- 未认证：在 precheck 阶段拒绝，业务 `run()` 不执行。
- 未知命令或参数错误：生成统一 RESP error。
- 输出缓冲区超限：处理慢客户端，保护服务进程。
- write 失败：结束连接并释放在途资源。

错误处理最重要的共同原则是：只结束受影响连接，保证清理幂等，并让异步回调安全落地。

### 2.36 函数中文速查

| 函数 | 中文解释 | 在链路中的位置 |
| --- | --- | --- |
| `NetworkAsio::run` | 开启网络接入 | 启动首次 accept |
| `doAccept` | 异步等待新连接 | 连接入口 |
| `ServerEntry::addSession` | 启动并登记会话 | 建立所有权 |
| `NetSession::start` | 第一次推动状态机 | 开始读取 |
| `stepState` | 根据当前状态决定下一步 | 状态机调度 |
| `drainReqNet` | 从网络收取请求字节 | 投递异步读 |
| `drainReqCallback` | 处理读完成事件 | IO 回调 |
| `schedule` | 把后续工作投到 executor | 跨线程边界 |
| `parseAndProcessReq` | 选择协议并消费输入缓冲区 | 解析总入口 |
| `processMultibulkBuffer` | 解析 RESP 数组协议 | 重建参数边界 |
| `processInlineBuffer` | 解析行协议 | 兼容入口 |
| `shiftQueryBuf` | 把未消费字节移到开头 | 保留粘包尾部 |
| `resetMultiBulkCtx` | 重置本条 RESP 的解析状态 | 准备下一命令 |
| `processReq` | 统计并提交完整请求 | 协议到命令的桥梁 |
| `ServerEntry::processRequest` | 执行统一请求策略 | 命令总入口 |
| `Command::precheck` | 查找命令并做公共校验 | 执行之前 |
| `Command::runSessionCmd` | 包装统计、清理和实际 run | 统一执行模板 |
| `PingCommand::run` | 实现 PING 语义 | 具体业务 |
| `setResponse` | 将 RESP 响应加入发送缓冲区 | 生成输出 |
| `drainRspWithoutLock` | 投递异步写 | 开始发送 |
| `drainRspCallback` | 处理写完成并切换缓冲区 | 完成发送 |
| `endSession` | 幂等结束连接并撤销登记 | 生命周期终点 |

### 2.37 对象与术语中文速查

| 名称 | 可以先怎样理解 |
| --- | --- |
| ASIO | C++ 异步网络库 |
| `io_context` | 驱动网络事件和回调的事件循环 |
| acceptor | 监听端口、接收新连接的 socket |
| socket | 与一个具体客户端双向通信的端点 |
| callback | 异步操作完成后被调用的函数 |
| executor / WorkerPool | 排队并执行协议和命令任务的工作池 |
| `Session` | 一次交互会话的通用抽象 |
| `NetSession` | 一个外部客户端网络连接 |
| `SessionCtx` | 此连接持续保存的业务上下文 |
| state machine | 用状态记录异步流程进行到哪里 |
| query buffer | 尚待解析或尚未消费的请求字节区 |
| response buffer | 等待写回客户端的响应字节区 |
| RESP | Redis 客户端与服务端的序列化协议 |
| multibulk | RESP 数组形式的命令编码 |
| inline | 以一行文本表示命令的兼容协议 |
| pipeline | 不等待前一响应就连续发送多条命令 |
| half packet | 一条应用消息分多次 read 才收齐 |
| sticky packet | 一次 read 包含多条应用消息 |
| `shared_ptr` | 最后一个持有者释放时销毁对象的共享所有权指针 |
| `shared_from_this` | 从当前对象取得参与同一所有权计数的指针 |
| RAII | 对象析构时自动释放 socket、锁等资源 |
| mutex | 保证一段复合共享状态只能被互斥访问 |
| atomic | 对简单值提供不可撕裂的并发读写 |
| arity | 命令允许的参数数量规则 |
| virtual dispatch | 通过基类接口调用实际子类实现 |
| `ScopeGuard` | 离开当前作用域时自动执行清理 |
| backpressure | 下游过慢时限制上游继续积压数据 |
| scatter/gather | 一次 IO 顺序处理多个不连续内存块 |

### 2.38 推荐的源码复习顺序

不要从 `network.cpp` 第一行顺序读到底。按一条真实 PING 设置阅读锚点：

1. `doAccept`：连接从哪里来。
2. `addSession` 与 `start`：谁持有它、谁第一次驱动它。
3. `drainReqNet` 和回调：字节怎样进入内存。
4. `schedule`：在哪一行跨线程。
5. `processMultibulkBuffer`：半包状态怎样保留。
6. `processRequest` 和 `precheck`：协议怎样进入命令框架。
7. `PingCommand::run`：确认多态分派终点。
8. `setResponse` 和写回调：响应怎样安全离开内存。
9. `endSession`：最后一个所有者何时释放。

每一步只回答“输入是什么、输出是什么、运行在哪类线程、对象由谁持有”，主线稳定后再钻入统计和错误分支。

### 2.39 可以继续做的拓展实验

#### 半包实验

用一个小客户端分两次发送 PING 的 RESP 字节，第一次停在参数中间。观察第一次回调只回到 `DrainReqNet`，第二次才进入 `PingCommand::run()`。

#### pipeline 实验

一次写入多个 PING，观察一次 read 后 `DrainReqBuf` 连续解析，以及响应仍按顺序返回。

#### 慢客户端实验

连续请求较大响应但暂不读取，观察输出缓冲增长和限制行为。只在隔离测试环境进行，避免故意耗尽学习服务器内存。

#### 多连接实验

并发建立若干客户端，通过 GDB 或线程日志观察不同连接怎样轮转到不同 IO 上下文，而同一连接怎样保持自己的调度归属。

### 2.40 本阶段关键结论

- [x] TCP 是字节流，RESP 解析器负责重建命令边界。
- [x] accept、网络 IO、协议与命令执行属于不同线程领域。
- [x] `NetSession` 是连接对象，`SessionCtx` 是跨命令延续的业务状态。
- [x] 新连接由 `start()` 第一次推动，之后靠异步回调和 executor 任务继续。
- [x] RESP 解析状态跨 read 保留，因此能处理半包。
- [x] 缓冲区剩余字节会继续解析，因此能处理粘包和 pipeline。
- [x] 命令通过静态注册表查找，再通过虚函数进入具体 `run()`。
- [x] precheck 集中处理命令存在性、参数数量和认证等公共规则。
- [x] 双输出缓冲区保护异步写使用中的内存，并维持响应顺序。
- [x] 输出上限用于处理慢客户端造成的背压。
- [x] `shared_ptr` 回调捕获、Session 表和 RAII 共同保证连接生命周期安全。
- [x] GDB 实测 PING 收到 14 字节、返回 7 字节，并跨 accept、IO、executor 三类线程。

### 2.41 完成本阶段后应该能回答

#### 为什么 read 一次不能直接执行一次命令？

因为 TCP 不保存消息边界，一次 read 可能是不完整命令，也可能包含多条命令。必须先通过带状态协议解析器确认边界。

#### 为什么 IO 回调不直接调用 `PingCommand::run()`？

命令可能耗时、访问存储或排队等待。切到 executor 能避免阻塞网络事件循环，并提供独立的队列、线程数和延迟统计。

#### 为什么异步回调要捕获 `shared_ptr`？

回调执行时间晚于投递函数返回。捕获共享所有权能保证回调运行时 Session 仍存在，完成后又可正常释放。

#### 为什么需要 front/back 两个响应缓冲区？

异步写期间 front 的地址和内容必须稳定；新响应写入 back，完成后交换，既避免内存失效又维持顺序。

#### Session 被关闭时为什么不会立即强制析构？

Session 表会撤销长期持有，但在途回调仍可能持有对象。等这些安全完成并释放最后一个 `shared_ptr` 后才析构。

#### PING 为什么适合作为这一阶段的入口？

它完整穿过网络、解析、调度、命令注册和响应写回，却不引入存储、锁、事务和复制，能清晰暴露框架骨架。

### 2.42 下一阶段衔接

现在已经知道结构化参数怎样到达 `Command::run()`。第 3 阶段可以选取 `SET` 和 `GET`，从命令框架继续向下追踪：key 怎样确定 chunk 和 KVStore，事务怎样创建，Record 怎样编码，RocksDB 怎样读写，以及结果怎样沿本阶段已经掌握的响应链路返回。

下一阶段不需要重新研究 socket，只需把本阶段的 `PingCommand::run()` 替换成存储命令实现，沿新的业务分支继续向下。

## 第 4 阶段：彻底理解存储模型与 RocksDB

> 说明：本次按要求直接进行第 4 阶段，因此进度表中的第 3 阶段仍保持“未开始”。本阶段会借用少量 `SET`、`HSET` 等命令作为存储入口，但不把它们当作第 3 阶段的命令框架学习成果。

### 4.1 本阶段真正要理解什么

Tendis 与内存版 Redis 最核心的差别，不是“把 value 写进 RocksDB”这么简单。Redis 的一个逻辑对象，必须先被转换成一组可以排序、扫描、事务提交、复制和过期清理的二进制记录。

本阶段围绕五个问题展开：

1. 一个 Redis key 怎样定位到 chunk 和某个 KVStore。
2. `RecordKey`、`RecordValue` 怎样把逻辑对象编码成 RocksDB key/value。
3. String、Hash、List、Set、ZSet 分别需要多少类记录。
4. `KVStore`、`Transaction`、`RocksKVStore`、RocksDB 四层怎样分工。
5. 数据修改、TTL 索引和 binlog 怎样在一次提交中保持一致。

### 4.2 阅读范围

本阶段按计划阅读了：

- `storage/record.h/.cpp`：Record 类型、二进制布局和编解码。
- `storage/kvstore.h/.cpp`：存储、事务、Cursor 的抽象接口。
- `storage/pessimistic.h/.cpp`：大 key 删除相关的悲观占用标记。
- `storage/catalog.h/.cpp`：实例级系统元数据。
- `storage/rocks/rocks_kvstore.h/.cpp`：RocksDB、事务、Column Family 和迭代器实现。
- `storage/repllog.cpp`：复制日志记录。
- `server/segment_manager.cpp`：key 到 chunk、KVStore 的定位。
- `server/index_manager.cpp`：TTL 索引扫描和后台过期删除。
- 五种数据结构命令文件：确认 meta/element 的真实使用方式。

### 4.3 先建立完整存储路线图

以一次普通写入为例，存储链路可以概括为：

```text
Redis key/value
  -> CRC16 计算 slot/chunk
  -> chunkId % kvStoreCount 选择 KVStore
  -> 获取 key 锁
  -> SessionCtx 创建或复用 Transaction
  -> 构造 RecordKey + RecordValue
  -> KVStore::setKV 做抽象层转发
  -> RocksTxn::setKV 编码并加入修改集
  -> 同时积累 repllog entry
  -> Transaction::commit
  -> 数据记录 + binlog 原子写入 RocksDB
  -> WAL / MemTable
  -> 后台 Flush 形成 SST
  -> 后台 Compaction 整理层级
```

前半段解决“数据属于哪里、以什么格式表示”，后半段解决“怎样可靠地提交和持久化”。

### 4.4 Redis DB、chunk、KVStore 和 RocksDB 的区别

这四个概念不在同一层：

| 概念 | 用途 | 当前学习实例中的数量 |
| --- | --- | --- |
| Redis DB | 客户端 `SELECT` 看到的逻辑命名空间 | 配置为 16 个 |
| chunk/slot | key 哈希后的逻辑分片与迁移单位 | 16384 个 |
| KVStore | 单进程内部的物理存储分片 | 10 个 |
| RocksDB | 每个 KVStore 背后的存储引擎实例 | 每个 store 一个，另有 Catalog |

同一个 Redis DB 的 key 会分散到多个 KVStore；不同 Redis DB 中同名 key 也能共存，因为 DBID 被编码进 RecordKey。绝不能把 `SELECT 3` 理解成选择编号 3 的 RocksDB。

### 4.5 key 如何找到自己的 KVStore

`SegmentMgrFnvHash64::getDbWithKeyLock()` 实际执行：

```text
chunkId = keyHashSlot(key) % 16384
storeId = chunkId % kvStoreCount
```

`keyHashSlot()` 使用 Redis Cluster 的 CRC16 规则，并支持 `{...}` hash tag。虽然类名仍叫 `FnvHash64`，当前这条 key 路由路径不是按类名所暗示的 FNV64 计算，而是 Redis slot 算法。阅读旧项目时，函数实现通常比历史命名更可靠。

chunkId 首先服务于集群路由和迁移；再对本机 KVStore 数取模，得到进程内部的 store。这样同一个 chunk 的所有相关记录必然进入同一个 KVStore，迁移时也容易按 chunk 前缀扫描。

### 4.6 实测 key 分布

本阶段使用隔离前缀写入五种对象，再正常关闭服务，用 `ldb_tendis` 检查 10 个 store：

| key | 类型 | chunk/slot | store |
| --- | --- | ---: | ---: |
| `stage4:string` | String | 11042 | 2 |
| `stage4:hash` | Hash | 324 | 4 |
| `stage4:list` | List | 12713 | 3 |
| `stage4:set` | Set | 12136 | 6 |
| `stage4:zset` | ZSet | 8416 | 6 |

每一行都满足 `store = chunk % 10`。Hash 和 ZSet 等复合对象的 meta 与所有 element 也在同一 store 内，否则单 store 事务无法原子更新整个对象。

### 4.7 `Record` 是什么

`Record` 只是 `RecordKey` 与 `RecordValue` 的组合。RocksDB 最终只看见两串二进制字节；类型、DB、TTL 和复合对象结构，都是 Tendis 自己定义的语义。

可以把三者理解成：

- `RecordKey`：这条记录属于谁、在有序空间排在哪里。
- `RecordValue`：这条记录是什么类型、何时过期、携带什么内容。
- `Record`：把二者放在一起，方便 Cursor 和编解码接口传递。

自定义 Record 层使 Tendis 不依赖 RocksDB 理解 Redis。RocksDB 只需要提供有序 KV、事务、快照、迭代和持久化能力。

### 4.8 RecordKey 的真实二进制布局

源码顶部注释写成 `ChunkId + DBID + Type`，但当前 `encodePrefixPk()` 和 offset 常量的真实顺序是：

```text
ChunkId(4B, big-endian)
Type(1B)
DBID(4B, big-endian)
PrimaryKey
0x00 分隔字节
Version(varint)
SecondaryKey
len(PrimaryKey)(反向保存的 varint)
FormatVersion/Reserved(1B)
```

这是本阶段很重要的源码校验结论：文档注释可能滞后，分析磁盘格式必须以编码函数和测试为准。

### 4.9 为什么 ChunkId 放在最前面

RocksDB 的 key 按字节排序。使用大端序保存 chunkId 后，二进制字典序与无符号整数顺序一致，因此：

- 同一个 chunk 的记录聚集在相邻范围。
- slot/chunk 迁移可以用前缀和范围迭代。
- 删除某个范围时可以构造明确的 begin/end。

如果直接用小端序，整数 256 的首字节可能排在整数 1 前面，范围扫描将不再符合数字直觉。

### 4.10 Type 为什么同时出现在 key 和 value

key 中的 Type 决定物理排序和使用哪个扫描前缀；value 中的 Type 表示记录真实的逻辑类型。

所有顶层用户数据，无论 String、Hash、List、Set 还是 ZSet，其 key 类型都会被 `getRealKeyType()` 归一为 `RT_DATA_META`，字符为 `D`。真正的 `RT_KV`、`RT_HASH_META` 等保存在 value 头部。

这样做让所有顶层 key 共享一种物理 key 类型，`TYPE`、全库扫描和跨类型检查可以先读同一类 meta key，再由 value 判断真实数据类型。子元素仍使用各自的小写 element 类型。

### 4.11 PrimaryKey 与 SecondaryKey

PrimaryKey，简称 PK，就是客户端看到的 Redis key。SecondaryKey，简称 SK，用于一个复合对象内部定位元素：

- Hash 的 SK 是 field。
- Set 的 SK 是 member。
- List 的 SK 是内部序号。
- ZSet 根据记录类型保存 member 或跳表节点编号。
- String 没有子元素，SK 为空。

PK 长度放在 key 尾部，使 decode 可以从末端反向找出 PK 长度，进而在可变长 PK、SK 之间恢复边界。Version 和最后的格式版本字段则为未来格式演进或多版本记录预留空间；当前普通记录版本基本为 0。

### 4.12 一个手工 RecordKey 编码示例

构造以下逻辑字段：

```text
chunkId = 0x01020304
dbId    = 5
type    = RT_HASH_ELE，也就是字符 h
PK      = user
SK      = name
version = 0
```

按照真实代码布局，十六进制为：

```text
01 02 03 04 | 68 | 00 00 00 05 | 75 73 65 72 | 00 | 00 |
6e 61 6d 65 | 04 | 00
```

其中 `68` 是字符 `h`，第一个 `00` 是 PK 分隔符，后一个 `00` 是 version 0，`04` 是 PK 长度，最后 `00` 是当前格式版本。`RecordKey::decode()` 会恢复 chunk 0x01020304、DB 5、PK `user`、SK `name`，这与 `record_test` 检查的 encode/decode 往返契约一致。

### 4.13 为什么使用 varint

varint 把小整数压缩成更少字节。TTL、版本、CAS 和长度往往很小或为默认值，用固定 8 字节会让每条小记录都付出较高元数据成本。

编码每 7 位使用一个字节，最高位表示后面是否还有内容。0 只需一个字节；较大时间戳使用更多字节。代价是不能直接按固定 offset 读取后续字段，必须顺序解码。

### 4.14 RecordValue 的布局

对于顶层数据记录，value 格式是：

```text
Type
TTL
Version
VersionEP
CAS
PieceSize
TotalSize
UserValue
```

除 Type 外，其余头字段使用 varint。当前 Version 保留为 0；PieceSize、TotalSize 也主要是大 value 分片的预留能力。编码时对 `-1` 一类默认值加 1，使它变成 0，从而只占一个字节。

对 element、binlog、TTL index 等非顶层值，这些 meta 字段没有业务意义，编码器写入固定最小头，再追加用户内容。

### 4.15 TTL 保存的不是剩余秒数

`RecordValue::_ttl` 保存绝对过期时间戳，单位是毫秒；0 表示永不过期。读取时只需比较当前时间与目标时间，不必每秒修改剩余时长。

绝对时间方便重启恢复和多节点复制，但依赖系统时钟基本可靠。时钟大幅回拨或跳变可能影响过期判断，因此分布式存储部署仍需要时间同步。

### 4.16 五种 Redis 类型到 Record 的映射

| Redis 类型 | meta/data 记录 | element 记录 | N 个元素的大致记录数 |
| --- | --- | --- | ---: |
| String | `RT_DATA_META` key + `RT_KV` value | 无 | 1 |
| Hash | `RT_HASH_META` value | `RT_HASH_ELE`，SK=field，value=field value | 1+N |
| List | `RT_LIST_META` value | `RT_LIST_ELE`，SK=内部序号 | 1+N |
| Set | `RT_SET_META` value | `RT_SET_ELE`，SK=member，value 通常为空 | 1+N |
| ZSet | `RT_ZSET_META` value | `RT_ZSET_H_ELE` 加跳表 `RT_ZSET_S_ELE` | 通常约 2N+2 |

若对象带 TTL，还可能增加一条独立 TTL index。大 key、TBitmap 等扩展类型还有额外记录，表格描述的是本阶段的普通五类对象。

### 4.17 String 为什么只要一条记录

String 没有 field/member 等子结构。PK 是 Redis key，value 用户区直接保存字符串内容，类型为 `RT_KV`，TTL 也在同一 value 头部。

因此 `SET stage4:string hello` 在 `ldb_tendis` 中表现为：

```text
a 0 stage4:string 0 5 0
```

含义依次是 String、DB 0、key、无 TTL、value 长 5、无子元素。

### 4.18 Hash 如何落入 RocksDB

`HSET stage4:hash name Alice age 20` 产生：

1. 一条顶层 meta：PK=`stage4:hash`，value 类型 `RT_HASH_META`，内容保存元素数量等元信息。
2. 一条 field 记录：PK 相同，SK=`name`，value=`Alice`。
3. 一条 field 记录：PK 相同，SK=`age`，value=`20`。

meta 与两个 field 在同一事务内修改。读取单 field 可以直接构造完整 RecordKey 点查；`HGETALL` 则按 Hash element 的 PK 前缀创建 Cursor 顺序扫描。

这也解释了为什么 Hash 元素数量不需要每次扫描计算：meta 中保存 count，但修改元素时必须同时更新 meta，事务原子性因此非常重要。

### 4.19 List 为什么需要内部序号

List element 的 SK 不是用户可见下标，而是一个很大的内部序列号。初始 head 和 tail 位于整数空间中部，向左 push 就减小 head，向右 push 就增大 tail。

这样 LPUSH/RPUSH 不需要重写所有元素下标。RocksDB 按 key 排序，内部序号让元素保持顺序；meta 保存 head、tail，从而得到长度和两端位置。

本次 RPUSH 两个元素的 binlog 显示 SK 为 `4611686018427387903` 和 `4611686018427387904`，正是围绕 `MAXSEQ/2` 分配的内部位置。

### 4.20 Set 为什么把 member 放进 key

Set 只关心成员是否存在，不需要为每个 member 保存业务 value。因此 member 直接作为 SK，RecordValue 用户区为空。

`SISMEMBER` 可以构造 `(chunk, db, SET_ELE, key, member)` 做一次点查；`SMEMBERS` 使用前缀扫描。meta 保存 count 以及帮助跳过删除 tombstone 的扫描起点信息。

这是“用有序 KV 表示集合”的典型方法：存在性由 key 是否存在表达。

### 4.21 ZSet 为什么需要两套 element

ZSet 同时要高效回答两类问题：

- 给定 member，查 score。
- 按 score 排序、范围扫描和求 rank。

单一索引很难同时优化两种访问，所以 Tendis 保存：

- `RT_ZSET_H_ELE`：member -> score，适合按 member 点查。
- `RT_ZSET_S_ELE`：持久化跳表节点，支持按 score 排序和 rank。
- `RT_ZSET_META`：跳表层数、元素数量和尾节点等。

还会有一个跳表 head 节点。因此两个普通成员通常不只是三条记录，而是 meta、head、两个 member-score 映射和两个跳表节点，共约六条。

空间放大是换取查询能力的代价。一次 ZADD 需要原子维护两套索引，否则可能出现 member 查得到但排行榜缺失的损坏状态。

### 4.22 TTL index 为什么必要

如果只把 TTL 放在 value 中，后台过期线程要找出所有已过期 key，就必须扫描全部用户数据。数据量大时成本不可接受。

TTL index 把过期时间放入可排序 key，使用特殊的 chunk/DB 前缀。`IndexManager` 创建 `TTLIndexCursor`，只扫描截止当前时间的索引项，再调用统一的 `expireKeyIfNeeded()` 删除真实对象。

因此 TTL 有两种作用：

- value 内 TTL：点查时立即判断是否过期，保证用户不会读到逻辑过期数据。
- TTL index：后台快速发现候选过期 key并回收磁盘空间。

前者保证正确性，后者提升清理效率。

### 4.23 为什么本次 Hash 出现 TTL index，而普通 String 未必有

`needTTLIndex()` 对复合数据类型返回 true。复合对象可能含大量 element，后台索引能组织完整删除。

普通 String 的 TTL 一般直接放在 RecordValue 中，不总是建立独立索引；在 Blob 等特定配置下可能用 `RT_KV_EXTRA` 保存额外 TTL 信息并建立索引。这是针对小 String 点查简单、Blob 清理复杂所做的策略差异。

### 4.24 `KVStore` 是接口，不等于 RocksDB

`KVStore` 定义 Tendis 需要的存储能力：创建事务、Record 读写、范围删除、Cursor、备份恢复、Compaction、统计和生命周期管理。

上层命令依赖 `KVStore`，而不是直接调用 RocksDB API。这样做的价值是：

- 命令只操作 `RecordKey/RecordValue`。
- 事务模式变化被物理实现隐藏。
- 测试可以围绕稳定接口编写。
- Catalog 与普通 store 可以复用相同抽象。

### 4.25 `Transaction` 的职责

`Transaction` 表示一组需要共同提交或回滚的操作。接口既包含 get/set/del，也包含 Cursor、snapshot、binlog 和 commit/rollback。

SessionCtx 按 KVStore ID 保存事务。同一命令多次请求同一 store 时复用同一个 Transaction；提交成功后从 map 中移除。跨多个 store 的 `commitAll()` 是依次提交，源码也明确记录可能出现 partial success，因此它不是分布式两阶段提交。

单 key 和普通复合对象被路由到同一 store，正好避免大多数常用命令需要跨 RocksDB 原子事务。

### 4.26 三种 RocksDB 事务模式

代码支持：

| 模式 | 类 | 基本思路 |
| --- | --- | --- |
| 0 | `RocksOptTxn` | RocksDB OptimisticTransaction，提交时检测冲突 |
| 1 | `RocksPesTxn` | RocksDB TransactionDB 悲观事务 |
| 2 | `RocksWBTxn` | `WriteBatchWithIndex` 收集修改后一次 Write |

当前配置 `rocks-transaction-mode 2`，因此实际使用 `RocksWBTxn`。命令层已经有 key 锁，WriteBatch 模式可以减少 RocksDB 事务锁开销，但正确性依赖上层锁和路由约束。

### 4.27 `WriteBatchWithIndex` 为什么不只是普通批量写

普通 WriteBatch 能把多个修改原子提交，但读取时看不到尚未提交的 batch 内容。`WriteBatchWithIndex` 额外维护索引，`GetFromBatchAndDB()` 先看本批次修改，再看数据库。

这保证同一事务内“先写后读”能看到自己的修改。Cursor 也通过 `NewIteratorWithBase()` 把 batch 视图与 RocksDB iterator 合并。

`rollback()` 只需 Clear batch；`commit()` 调用 RocksDB `Write()` 一次写入整个 batch。

### 4.28 一次 commit 内发生什么

`RocksTxn::setKV()` 先把数据 Put 加入底层事务/batch，同时把 `REPL_OP_SET` 及 key、value、时间戳追加到内存中的 `_replLogValues`。

commit 时：

1. 如果有数据变更，分配 binlogId。
2. 把本事务全部 repllog entry 编成一个 `ReplLogValueV2`。
3. 将 binlog key/value 加入 binlog Column Family。
4. 调用一次底层 Commit 或 Write。
5. 成功后更新可见的事务/binlog 进度。
6. 失败时返回可重试或内部错误，并完成事务状态清理。

因此数据修改和对应 binlog 位于同一 RocksDB 原子写中。不会出现数据成功但复制日志缺失的正常提交结果。

### 4.29 binlog 与 WAL 不是一回事

这两个名字很容易混淆：

- RocksDB WAL：存储引擎内部崩溃恢复日志，帮助 MemTable 数据在进程重启后恢复。
- Tendis binlog/repllog：应用层复制日志，描述 SET/DEL 等 Record 变更，供从节点和迁移使用。

WAL 面向单机存储恢复；binlog 面向 Tendis 节点之间的数据同步。一次提交可能同时导致 RocksDB 写 WAL，并在 RocksDB 中保存一条 Tendis binlog Record。

### 4.30 Column Family 的真实使用方式

当前 `binlog-using-defaultCF no`，每个普通 store 打开两个 Column Family：

- `default`：用户 Record、TTL index、版本信息等数据。
- `binlog_cf`：`RT_BINLOG` 复制日志。

Column Family 共用一个 RocksDB 实例和 WAL，但拥有独立 MemTable、SST 和部分配置，可以分别扫描、Compaction 和统计。Catalog 没有普通数据复制日志需求，角色不同。

若配置把 binlog 放回 default CF，代码会把 binlog 类型映射到默认 handle。`RT_BINLOG` 的类型字节为 0xFF，使它在同一有序空间靠右；Cursor 的“找最后 binlog”逻辑依赖这一约定，所以源码特别警告不能随意修改该字符。

### 4.31 Snapshot 是什么

Snapshot 固定一个一致的读取视图。创建后，即使其他事务继续提交，使用该 snapshot 的读取和 iterator 仍看到同一时间点的数据。

普通单 key 命令依靠上层 key 锁，未必需要显式 snapshot；全量复制、迁移等长扫描必须使用 snapshot，否则遍历过程中数据不断变化，可能重复、遗漏或得到不一致组合。

WriteBatch 模式的 snapshot 由 DB 获取并在事务析构时释放；事务自己的未提交修改仍通过 batch 索引叠加到基础视图上。

### 4.32 Cursor 和 Iterator 的分层

RocksDB Iterator 只返回原始二进制 key/value。`RocksKVCursor` 把它包装成 Tendis `Cursor`，再由 `BasicDataCursor`、`TTLIndexCursor`、`BinlogCursor`、`SlotCursor` 等限制类型和范围。

上层因此可以表达“只扫某个 Hash 的 element”“只扫已经到期的 TTL”“只扫某个 slot”，不必在每条命令中重复二进制边界判断。

`iterate_upper_bound` 给 RocksDB 一个右边界，能阻止 iterator 越过目标前缀继续扫描无关数据，是正确性和性能共同需要的约束。

### 4.33 LSM Tree：写入为什么先快后慢

RocksDB 使用 LSM Tree。简化流程是：

1. 写入先进入 WAL，获得崩溃恢复能力。
2. 同时进入内存 MemTable。
3. MemTable 满后 Flush 成不可变 SST 文件。
4. 后台 Compaction 把不同层 SST 合并，处理覆盖值和删除标记。

因此一次命令返回成功通常不代表数据已经进入最终层级 SST，而是已满足当前 WriteOptions 和 WAL 的持久化承诺。后续 Flush/Compaction 会继续产生磁盘 IO。

### 4.34 Tombstone 与 Compaction

RocksDB 删除通常先写 tombstone，而不是立即从所有 SST 中擦除旧值。读取时 tombstone 遮住旧版本，Compaction 才逐步回收空间。

这解释了：

- 删除大量 key 后目录大小不一定立刻下降。
- Set 扫描起点会考虑跳过大量旧 tombstone。
- Tendis 提供范围删除、DeleteFilesInRange 和主动 Compaction 等不同工具。

DeleteFilesInRange 可以快速删除完全落在范围内的 SST，但边界和原子性要求更复杂，不能等同于逐 key delete。

### 4.35 Block Cache、Bloom Filter 与读放大

SST 位于磁盘。Block Cache 缓存最近访问的数据块，本学习配置限制为 128 MB，避免 2 核 4 GB 服务器被默认大缓存挤爆。

Bloom Filter 用较少内存快速判断“某个 key 大概率不存在”，减少无意义磁盘读取；它可能误判存在，但不会把真实存在误判为不存在。

复合数据结构的一次命令可能点查 meta、点查或扫描 element，多次底层读取会形成读放大。缓存、Bloom、前缀布局和 iterator 上界都在降低这个成本。

### 4.36 Catalog 存什么，为什么单独存在

Catalog 使用一个独立 KVStore 保存系统元数据，而不是用户 Redis 数据，包括：

- KVStore 数量、chunkSize、binlog 版本。
- 每个 store 的模式和复制来源。
- 复制进度和错误。
- 集群节点、slot 与 epoch。
- 迁移相关状态。

Catalog 仍使用 `RecordKey(RT_META)` 和 JSON 形式的 RecordValue，并通过事务提交。它在普通 store 之前打开，因为这些元数据决定后续磁盘应怎样解释和组织。

### 4.37 `pessimistic.*` 在本阶段的位置

这里的 `PessimisticMgr` 不是 RocksDB 的 `RocksPesTxn`。它按 shard 保存一组正在进行悲观处理的 key，主要协助大 key 删除等流程避免并发冲突。

两者名称相似但层级不同：前者是 Tendis 自己的占用标记管理，后者是 RocksDB TransactionDB 的事务模式。遇到 “pessimistic” 必须先看命名空间、成员类型和调用者。

### 4.38 五种类型实际落盘观察

使用以下逻辑数据进行实验：

```text
String: stage4:string = hello
Hash:   stage4:hash = {name: Alice, age: 20}，并设置 TTL
List:   stage4:list = [first, second]
Set:    stage4:set = {red, blue}
ZSet:   stage4:zset = {alice: 10, bob: 20}
```

服务正常关闭后，`ldb_tendis` 的 data CF 输出为：

```text
a 0 stage4:string 0 5 0
L 0 stage4:list 0 0 2
H 0 stage4:hash <绝对毫秒时间戳> 0 2
Z 0 stage4:zset 0 0 2
S 0 stage4:set 0 0 2
```

工具面向逻辑 meta 输出，所以它显示每个 Redis 对象一行，而不是把所有 element 原始记录逐行打印。元素数来自 meta 解码，不能据此误认为 Hash 在 RocksDB 中只有一条记录。

### 4.39 binlog 实验告诉了我们什么

`ldb_tendis --column_family=binlog_cf tscan --printlog` 显示：

- SET 的一个事务包含一条 data set。
- HSET 两个 field 的事务包含两个 element set 和一个 meta set。
- RPUSH 两个元素包含两个 list element set 和一个 meta set。
- PEXPIRE Hash 同时更新 TTL index 与 meta。
- 每条 binlog 有 txnid、slot/chunk、时间戳和命令摘要。

这动态验证了“一个 Redis 命令对应多条 Record 操作”，也验证这些操作被封装在一条事务级复制日志中。

### 4.40 测试执行结果

本阶段没有重新编译，直接使用已有 Debug 测试产物，避免 2 核 4 GB 机器出现编译内存峰值。

验证结果：

- `Record.MinRec`、`Record.Common` 通过；Common 完成 100 万次随机 Record 编解码往返。
- `ReplRecordV2.Prefix`、`ReplRecordV2.Common` 通过；Common 的 100 万次随机检查耗时约 137 秒。
- `TTLIndex.Prefix`、`VersionMeta.Compare`、`SetMetaValue.encode` 通过。
- `RocksKVStore.BinlogRightMost` 通过，验证 binlog 排在目标有序空间末端的约定。
- `RocksKVStore.WBCursorVisible` 通过，验证 batch 内修改对合并 Cursor 可见。
- `RocksKVStore.WBCommon` 通过，验证当前 WriteBatch 事务基本读写与提交。

完整 `record_test` 设了 180 秒资源保护上限；前述百万次 Record 和 ReplRecord 测试通过后，进入同样包含大量随机循环的 `ZSl.Common` 时达到总时限。我们随后使用已通过的快速 ZSet 元数据测试、RocksDB 测试和真实 ZADD 落盘实验交叉验证，没有为了跑测试提高并发或取消服务器保护。

### 4.41 写操作失败时怎样回滚

命令在 commit 前返回错误时，SessionCtx 最终可以调用 rollback：

- WriteBatch 模式清空尚未提交的 batch。
- RocksDB 事务模式调用底层 Rollback。
- 事务标记为完成并从未提交集合中撤销。

commit 若返回 Busy/TryAgain，会转换成 `ERR_COMMIT_RETRY`，部分命令在有限次数内重新创建事务尝试。其他 RocksDB 错误转成 Tendis Status；Corruption 在非强制恢复模式被视为严重一致性问题。

回滚只能撤销当前 store 内尚未提交的事务。跨 store 逐个 commit 的操作依然可能部分成功，这是架构边界而不是 rollback 能自动解决的问题。

### 4.42 数据可见性、持久性和复制进度不要混为一谈

一次成功提交同时推进多个概念：

- 对后续本地读取可见。
- 按 RocksDB WriteOptions 写入 WAL/内存结构。
- 对应 binlog 已原子保存。
- Tendis 更新 highest visible binlog 进度。

但“从节点已应用”是之后的复制事件；“已进入 SST”是之后的 Flush 事件；“旧版本空间已回收”是之后的 Compaction 事件。成功响应不代表所有后台阶段都已完成。

### 4.43 函数中文速查

| 函数 | 中文解释 |
| --- | --- |
| `keyHashSlot` | 按 Redis Cluster 规则计算 0～16383 slot |
| `getDbWithKeyLock` | 定位 chunk/store 并取得对应 key 锁 |
| `getKvStoreID` | 用 chunk 对 store 数取模 |
| `getRealKeyType` | 把顶层逻辑类型归一为 `RT_DATA_META` key 类型 |
| `RecordKey::encode` | 把路由、类型、PK/SK 编成有序二进制 key |
| `RecordKey::decode` | 从二进制 key 恢复字段 |
| `RecordValue::encode` | 编码类型、TTL、版本字段和用户内容 |
| `RecordValue::decode` | 校验并恢复 value 字段 |
| `prefixPk` | 构造扫描同一 PK 下元素的前缀 |
| `suffixSubKey` | 构造 SK、PK 长度和格式版本后缀 |
| `KVStore::createTransaction` | 创建该 store 的逻辑事务 |
| `SessionCtx::createTransaction` | 按 store 缓存或复用当前会话事务 |
| `RocksTxn::setKV` | 加入数据修改并积累复制日志 entry |
| `RocksTxn::commit` | 写入事务级 binlog 并原子提交 |
| `RocksWBTxn::get` | 合并读取 batch 中修改与数据库旧值 |
| `createDataCursor` | 创建只遍历普通数据的 Cursor |
| `createTTLIndexCursor` | 创建按过期时间扫描的 Cursor |
| `SetSnapshot` | 固定一致读取视图 |
| `updateTTLIndex` | 删除旧过期索引并写入新索引 |
| `expireKeyIfNeeded` | 点查时判断过期，必要时删除对象 |
| `compactRange` | 请求 RocksDB 合并指定范围 SST |

### 4.44 对象和术语中文速查

| 名称 | 中文理解 |
| --- | --- |
| Record | Tendis 自定义的一条逻辑存储记录 |
| PK | PrimaryKey，客户端 Redis key |
| SK | SecondaryKey，复合对象内部 field/member/序号 |
| meta record | 保存对象类型、数量、边界、TTL 等总体信息 |
| element record | 保存一个复合对象的具体元素 |
| KVStore | Tendis 的存储能力接口与一个本地分片 |
| RocksKVStore | 用 RocksDB 实现的 KVStore |
| Transaction | 一组共同提交或回滚的操作 |
| Column Family | 同一 RocksDB 内可独立配置和扫描的逻辑列族 |
| WriteBatch | 一次原子提交的修改集合 |
| WriteBatchWithIndex | 支持读到批内修改的 WriteBatch |
| Snapshot | 固定时间点的一致读取视图 |
| Iterator | RocksDB 原始有序迭代器 |
| Cursor | Tendis 对 Iterator 的类型和范围包装 |
| WAL | RocksDB 用于崩溃恢复的预写日志 |
| binlog/repllog | Tendis 用于节点复制的应用层变更日志 |
| MemTable | RocksDB 接收新写入的内存有序结构 |
| SST | RocksDB 持久化的有序不可变文件 |
| Flush | 把 MemTable 写成 SST |
| Compaction | 合并 SST、整理层级并回收旧版本 |
| tombstone | 表示删除、等待 Compaction 清理旧值的标记 |
| Block Cache | 缓存 SST 数据块以减少磁盘读取 |
| Bloom Filter | 快速判断 key 大概率不存在的概率结构 |
| read amplification | 一次逻辑读取触发多次底层查找 |
| write amplification | 一份逻辑数据因 WAL、Flush、Compaction 被多次写盘 |
| space amplification | 旧版本和多索引让物理占用大于逻辑数据量 |

### 4.45 推荐的源码复习顺序

复习时围绕一个 Hash，而不是顺序通读整个 storage 目录：

1. 从 HSET 中找到 metaRk、subRk 和 RecordValue。
2. 进入 SegmentMgr，算清 chunk 和 store。
3. 对照 `RecordKey::encodePrefixPk()` 手拆 key 字节。
4. 对照 `RecordValue::encode()` 手拆 TTL 和 meta。
5. 进入 `KVStore::setKV`，观察抽象边界。
6. 进入 `RocksTxn::setKV`，确认数据修改和 repllog entry 同时积累。
7. 进入 `RocksTxn::commit`，确认 binlog CF 与数据同批提交。
8. 用 Cursor 反向理解 HGETALL 为什么能前缀扫描。
9. 给 Hash 设置 TTL，跟踪 TTL index 和 IndexManager。

每一层都回答：输入是什么、是否仍是逻辑对象、何时变成字节、修改何时真正提交。

### 4.46 可以继续做的拓展实验

#### Hash 原始字节实验

在 `RecordKey::encode()` 结束处打印 `hexlify()`，分别观察 meta 和 field，确认两者 chunk/DB/PK 相同而 Type/SK 不同。

#### 原子性断点实验

在 `RocksTxn::commit()` 的 binlog Put 前后设置断点，提交前从另一连接读取，验证未提交修改不可见；提交后同时检查 data CF 与 binlog CF。

#### Snapshot 实验

创建 snapshot Cursor，另一连接持续修改数据，比较 snapshot Cursor 与普通新事务看到的集合。

#### Compaction 实验

反复覆盖和删除一批隔离 key，记录逻辑 key 数、SST 大小和 tombstone 指标，再执行指定范围 Compaction，观察空间不会在 delete 后立即释放。

#### Hash tag 实验

写入 `user:{42}:name` 和 `order:{42}:last`，验证不同完整 key 因 hash tag 相同而进入相同 chunk/store。

### 4.47 本阶段关键结论

- [x] Redis DB 是逻辑命名空间，不等于 KVStore。
- [x] key 先通过 CRC16 得到 chunk，再由 chunk 对 store 数取模。
- [x] RecordKey 当前真实布局是 ChunkId、Type、DBID，而不是顶部旧注释的顺序。
- [x] 顶层五种数据的 key 类型统一为 `RT_DATA_META`，真实类型在 RecordValue 中。
- [x] Hash/List/Set 使用一条 meta 加 N 条 element。
- [x] ZSet 为 member 查分数和按分数排序维护两套 element 索引。
- [x] TTL 同时依靠 value 内绝对时间和独立索引完成读时正确性与后台回收。
- [x] KVStore 是抽象，RocksKVStore 是实现，Transaction 是原子修改边界。
- [x] 当前实例使用 WriteBatchWithIndex 事务模式。
- [x] 数据修改与 Tendis binlog 在同一次 RocksDB 写中提交。
- [x] RocksDB WAL 与 Tendis binlog 用途不同。
- [x] data 与 binlog 默认位于同一 RocksDB 的不同 Column Family。
- [x] Snapshot 保证长扫描的一致视图，Cursor 封装类型和范围。
- [x] 五种类型真实写盘、store 路由、TTL 和 binlog 已用 `ldb_tendis` 验证。
- [x] Record 与当前 WriteBatch 核心测试已在低资源模式验证。

### 4.48 完成本阶段后应该能回答

#### 为什么不能直接用 Redis key 作为 RocksDB key？

因为系统还要表达 chunk、DB、记录类型、复合对象子元素和版本，并支持按 chunk/类型/PK 范围扫描。裸 Redis key 无法提供这些结构化排序边界。

#### 一个 Hash field 怎样落入 RocksDB？

先由 Hash key 算出 chunk/store；同一事务写一条 Hash meta，并以 field 为 SK 写一条 `RT_HASH_ELE`。meta 保存总数等状态，element value 保存 field value，提交时还生成对应 binlog entry。

#### 为什么 ZSet 一个成员需要两类 element？

`member -> score` 支持点查，持久化跳表支持按 score 排序和 rank。两种索引优化不同访问模式，必须在同一事务保持一致。

#### TTL index 是否决定读取时 key 过期？

不是。读取以 RecordValue 内绝对 TTL 为准并可同步删除；TTL index 主要帮助后台快速找到过期候选并回收空间。

#### commit 成功是否代表已经完成 Compaction？

不是。成功表示当前事务按 WriteOptions 提交并可见；Flush、Compaction、从节点应用都是之后的独立阶段。

#### binlog 为什么使用独立 Column Family？

它与用户数据具有不同的扫描、保留、删除和 Compaction模式。独立 CF 便于分别管理，同时仍可借助同一 RocksDB WriteBatch 和 WAL 原子提交。

#### 为什么跨多个 KVStore 很难保证整体原子性？

每个 KVStore 是独立 RocksDB 和独立事务边界。`commitAll()` 只能逐个提交，没有两阶段提交协调器；前一个成功、后一个失败时可能部分成功，所以架构尽量让单 key 和复合对象落在同一 store。

### 4.49 下一阶段衔接

存储格式已经清楚后，第 5 阶段应专门研究锁、事务与并发：上层 key 锁怎样与三种 RocksDB 事务模式配合，读锁/写锁如何选择，复杂命令怎样排序获取多把锁，大 key 删除为什么需要额外悲观标记，以及 `ERR_COMMIT_RETRY` 在什么冲突下产生。

届时可以继续复用本阶段的 Hash 写入案例，把关注点从“数据如何表示和落盘”转向“多个请求同时修改时如何保持这些记录一致”。

## 第 3 阶段：命令框架与 SET/GET 完整流程

> 本阶段在第 4 阶段之后补写，是为了把先前跳过的命令层补齐。编号仍按学习计划保留为第 3 阶段。

### 3.1 命令层解决什么问题

第 2 阶段已经把 RESP 字节解析成参数数组。命令层接过的是类似 `['set','name','Alice']` 的结构化参数，它需要完成四类工作：识别命令、执行公共规则、调用具体实现、把业务结果编码成 RESP。

不要把一个命令只理解成 `run()`。完整命令包含元数据、公共框架和业务实现三部分：

```text
命令名与元数据
  -> precheck 公共检查
  -> runSessionCmd 统一执行外壳
  -> 子类 run 业务逻辑
  -> Expected/Status 结果
  -> RESP 格式化
```

### 3.2 命令如何注册

每个命令文件末尾通常定义一个全局静态对象，例如 `setCommand`、`getCommand`。进程启动加载 C++ 静态对象时，先执行 `Command` 基类构造函数，将小写命令名和对象地址放入 `commandMap()`。

这意味着没有一个集中列出所有命令的巨大 switch。查找流程是字符串转小写后查哈希表，再通过虚函数调用实际子类的 `run()`。

优点是扩展命令简单；缺点是注册时机比较隐蔽。第一次找“谁调用 SetCommand 构造函数”时可能找不到普通调用点，因为调用者是 C++ 运行时的静态初始化过程。

### 3.3 一条命令有哪些元数据

| 元数据 | 通俗解释 |
| --- | --- |
| `arity()` | 允许多少个参数，包含命令名本身 |
| `firstkey()` | 第一个 key 在参数数组中的位置 |
| `lastkey()` | 最后一个 key 的位置 |
| `keystep()` | 多个 key 之间间隔几个参数 |
| flags | 读写属性、权限、脚本、内存和集群行为 |

正 arity 表示参数数必须完全相等；负 arity 表示至少达到绝对值。例如 SET 返回 -3，表示至少是 `SET key value`，后面还可以有 NX、XX、EX、PX。

`firstkey/lastkey/keystep` 不是业务参数解析器，而是让框架在不理解每条命令语义的情况下找出 key，用于集群 slot 校验、多 key 判断和工具展示。SET 和 GET 都是 1、1、1，表示参数 1 是唯一 key。

### 3.4 flags 怎么读

flags 用短字符配置，再转换成位标志。常见含义：

- `w`：写命令。
- `r`：只读命令。
- `m`：内存不足时拒绝或参与相关限制。
- `a`：管理命令。
- `s`：脚本中禁止执行。
- `F`：预期快速完成。
- 其他标志还控制 pubsub、loading、stale、monitor、asking 和跨 slot 等行为。

SET 使用 `wm`，GET 使用 `rF`。flags 不是性能注释，它会改变权限、路由和运行条件。

### 3.5 公共检查 `precheck()`

请求进入具体 `run()` 前，框架统一检查：

1. 命令是否存在。
2. 参数数量是否满足 arity。
3. ServerEntry 和 SessionCtx 是否有效。
4. 配置 requirepass 时是否认证。
5. 扩展协议和管理命令是否允许。
6. 命令属性是否满足当前服务状态。

公共规则集中后，SET 不需要自己再查认证，GET 也不用自己构造 unknown command 错误。

### 3.6 `runSessionCmd()` 是执行模板

它记录调用次数和耗时，设置请求摘要，调用虚函数 `run()`，并用 ScopeGuard 保证退出时清理请求上下文、生成慢日志和延迟统计。

“模板”在这里不是 C++ template 语法，而是固定执行步骤。业务命令只填中间的变化部分，观测和清理由外壳统一完成。

### 3.7 SET 参数解析

SET 至少接收 key 和 value，还支持：

- NX：仅当 key 不存在时写入。
- XX：仅当 key 已存在时写入。
- EX 秒数：设置秒级 TTL，内部转毫秒。
- PX 毫秒数：直接设置毫秒 TTL。

解析阶段检查未知选项、缺少时间值、非整数、溢出和非正 TTL。语法错误在触碰存储前返回。

### 3.8 SET 完整调用链

```text
SetCommand::run
  -> parse NX/XX/EX/PX
  -> SegmentMgr::getDbWithKeyLock(LOCK_X)
  -> CRC16 得到 chunk，chunk % storeCount 得到 KVStore
  -> SessionCtx::createTransaction
  -> 构造 RecordKey(RT_KV)
  -> 构造 RecordValue(value, absoluteTTL)
  -> setGeneric
  -> 检查 NX/XX、旧类型和旧值
  -> KVStore::setKV
  -> SessionCtx::commitTransaction
  -> RocksTxn::commit
  -> 返回 +OK 或 null
```

LOCK_X 是排他锁，保证另一个线程不能同时修改同一 key。普通 SET 完全覆盖旧 String，所以不必先调用惰性过期函数；但 NX/XX 和类型检查仍需要读旧状态。

### 3.9 `setGeneric()` 为什么存在

SET、SETEX、PSETEX、SETNX 和部分内部命令共享“检查旧值、决定是否写、更新 TTL、提交”的核心流程。提取 generic 函数能减少重复，又允许调用者传入 flags、成功回复、失败回复和是否立即提交。

它会根据 NX/XX 决定中止或继续；需要时检查旧 key 类型；写入新 Record；按参数决定在函数内提交。提交遇到 `ERR_COMMIT_RETRY` 时，外层做有限次数重试。

### 3.10 TTL 在 SET 中怎样产生

客户端传的是相对时长，SET 在执行时计算：

```text
absoluteTTL = msSinceEpoch() + duration
```

然后把绝对毫秒时间放入 RecordValue。0 表示永久。覆盖 key 而没有 EX/PX 时，新 RecordValue TTL 为 0，因此旧 TTL 被清除，这符合 Redis SET 语义。

### 3.11 GET 完整调用链

```text
GetCommand::run
  -> GetGenericCmd::run
  -> expireKeyIfNeeded(key, RT_KV)
  -> 定位 store 并取得读锁
  -> 创建独立事务
  -> 读取顶层 Record
  -> 比较绝对 TTL
  -> 未过期：返回 UserValue
  -> 已过期：删除 key 后按不存在处理
  -> fmtBulk 或 fmtNull
```

GET 不只是一次 RocksDB Get。它必须把“物理存在但逻辑过期”转换成“客户端看来不存在”。这称为惰性过期：访问 key 时顺便完成正确性判断和清理。

### 3.12 为什么过期检查会自己创建事务

`expireKeyIfNeeded()` 既可能只读，也可能发现过期后删除数据和 TTL index。源码选择在函数内部创建并提交事务，避免调用者必须处理“读操作突然变成写操作”的大量重复代码。

代价是控制流不完全直观，也不能随意把外部事务传进去。读源码看到 GET 时，必须继续进入这个函数才能理解真实 IO 和锁行为。

### 3.13 key 不存在、过期和类型错误的区别

- 不存在：存储返回 `ERR_NOTFOUND`，GET 格式化为 RESP null。
- 已过期：删除后返回 `ERR_EXPIRED`，GET 同样格式化为 null。
- 类型不匹配：返回 `ERR_WRONG_TYPE`，一般成为 RESP error。

GET 对项目扩展 TBitmap 有一个额外兼容分支：普通 String 类型不匹配时尝试读取 bitmap 表示。学习主线时先记住普通错误语义，再看扩展。

### 3.14 结果如何变成 RESP

Command 提供统一格式化函数：

| 函数 | RESP 含义 | 示例 |
| --- | --- | --- |
| `fmtOK()` | simple string | `+OK\r\n` |
| `fmtBulk(s)` | bulk string | `$5\r\nhello\r\n` |
| `fmtNull()` | null bulk | `$-1\r\n` |
| `fmtLongLong(n)` | integer | `:2\r\n` |
| `fmtMultiBulkLen(n)` | array 开头 | `*2\r\n` |

业务层返回的 `Expected<string>` 中，成功字符串通常已经是完整 RESP；错误 Status 由上层转换成统一 error reply，再交给 NetSession 发送。

### 3.15 DEL 与多 key 命令

DEL 先按固定顺序获取所有 key 的锁，再逐 key 定位 store、建立事务和删除 meta/element。最后对 SessionCtx 中涉及的事务执行 `commitAll()`。

同一 store 内修改是一个 RocksDB 原子事务；跨 store 时是顺序提交，源码明确承认失败可能造成 partial success。这是 Tendis 本地多分片架构的重要边界。

### 3.16 复杂数据结构命令的共同骨架

Hash/List/Set/ZSet 的命令大多遵循：

```text
定位 key + 取得锁
  -> expireKeyIfNeeded 读取 meta
  -> 检查真实类型
  -> decode meta
  -> 创建/读取/删除 element Record
  -> 更新 meta count/head/tail/skiplist
  -> 同一 Transaction 提交
```

不同之处主要是 SK 和 meta 内容。掌握这个骨架后，不需要把几千行命令实现逐行背下来。

### 3.17 MULTI/EXEC 的特别之处

本版本源码测试明确说明：它的 MULTI/EXEC 行为与标准 Redis 不完全相同，MULTI 与 EXEC 之间的命令会立即执行，而不是先排进队列到 EXEC 时统一执行。

MULTI 主要设置 Session 标志和扩展版本上下文；EXEC 校验状态并结束。学习或兼容性测试时不能直接套用 Redis “QUEUED” 心智模型，必须以当前实现和测试为准。

### 3.18 函数和对象中文速查

| 名称 | 中文解释 |
| --- | --- |
| `Command` | 所有命令共同接口和公共执行框架 |
| `commandMap` | 命令名到命令对象的注册表 |
| `precheck` | 执行业务前的统一门卫 |
| `runSessionCmd` | 统计、清理、错误处理和 run 的外壳 |
| `arity` | 参数数量规则 |
| `firstkey/lastkey/keystep` | 从参数中识别 key 的位置规则 |
| `SetParams` | SET 解析后的 key/value/选项结构 |
| `setGeneric` | 多种 SET 类命令共享的写入流程 |
| `GetGenericCmd` | GET 类只读命令共享的读取流程 |
| `expireKeyIfNeeded` | 读取并处理逻辑过期 key |
| `fmtBulk/fmtNull` | 把业务结果编码成 RESP |
| `ERR_COMMIT_RETRY` | 提交冲突，允许有限重试 |

### 3.19 本阶段关键结论

- [x] 命令通过静态对象注册表和虚函数分派。
- [x] 元数据让通用框架能识别参数数量、key 和命令属性。
- [x] SET 的 TTL 从相对时长转换成绝对毫秒时间戳。
- [x] SET 取得排他锁，构造 Record，并在有限冲突下重试。
- [x] GET 会执行惰性过期检查，不是简单 RocksDB Get。
- [x] RESP 格式由统一 helper 生成。
- [x] 复合类型遵循 meta + element + transaction 的共同骨架。
- [x] 跨 KVStore 的 commitAll 可能部分成功。
- [x] 当前 MULTI/EXEC 不应直接按标准 Redis 排队模型理解。

### 3.20 完成本阶段后应该能回答

#### SET 为什么需要 firstkey 等信息，run 里不是已经知道 key 吗？

run 确实知道，但集群路由、权限、调试工具和多 key 校验需要在不理解业务代码的通用层提前找到 key。

#### GET 遇到磁盘上仍存在的过期值会怎样？

先比较 RecordValue 中绝对 TTL；若已过期，则在事务中删除记录，最终向客户端返回 null。

#### NX 失败为什么不是错误？

条件不满足属于正常业务结果，因此返回 null/零一类协议值；语法非法、类型错误或存储失败才是 error。

#### 一个命令什么时候真正完成？

业务 Record 修改并不等于完成；事务 commit 成功、结果编码成 RESP 并交给 Session 后，命令层才完成。网络真正发完则是第 2 阶段写回调的责任。

### 3.21 下一阶段衔接

命令流程和存储布局现在已经闭合。第 5 阶段要回答：两个 executor 同时执行这些流程时，为什么不会把同一个 Hash 的 meta 和 element 写乱，以及多 key 命令为什么必须谨慎安排加锁顺序。

## 第 5 阶段：锁、事务与并发

### 5.1 先分清锁和事务

锁回答“现在谁可以操作”，事务回答“一组修改是否共同成功”。两者不能互相替代：只有事务而没有上层 key 锁，两个业务流程可能根据同一旧 meta 各自计算新值；只有锁而没有事务，进程崩溃或底层写失败时可能只写入一半 Record。

Tendis 的普通写路径是：

```text
先取得层级锁
  -> 在锁保护下读取旧状态
  -> 在 Transaction 中积累修改
  -> commit 原子提交
  -> RAII 释放锁
```

### 5.2 多粒度锁的层级

锁层次为：

```text
stores（全部存储）
  -> store_N
      -> chunk_N
          -> key_x
```

日常单 key 命令通常最终锁 key，并自动在父级取得意向锁。Flush、迁移、备份或管理操作可能需要 chunk、store 甚至全部 stores 的更大范围锁。

多粒度锁的目的，是让小操作可以并行，同时允许管理操作安全地封锁大范围。如果系统只有一把全局锁，正确但吞吐很差；如果只有 key 锁，大范围操作无法知道下面是否仍有人工作。

### 5.3 四种主要锁模式

| 模式 | 含义 | 常见用途 |
| --- | --- | --- |
| IS | intention shared，下面准备读 | key 读锁的父级 |
| IX | intention exclusive，下面准备写 | key 写锁的父级 |
| S | shared，当前目标整体共享读 | 扫描/只读管理 |
| X | exclusive，当前目标整体独占 | 写 key、封锁 store/chunk |

意向锁不是“较弱的 key 锁”，而是贴在父节点上的告示。某 key 取得 X 时，chunk 和 store 路径取得 IX；管理线程想给整个 chunk 加 S/X 时，就能在父层发现下面已有写者。

### 5.4 冲突关系

- IS 只与 X 冲突。
- IX 与 S、X 冲突。
- S 与 IX、X 冲突。
- X 与 IS、IX、S、X 全部冲突。

两个不同 key 的写锁目标不同，它们的父级 IX 可以兼容，所以能够并发；同一 key 的两个 X 必须排队。

### 5.5 `KeyLock` 怎样自动取得父锁

构造 KeyLock 时先构造 ChunkLock；ChunkLock 又先构造 StoreLock。目标 key 需要 S 时父级使用 IS，需要 X 时父级使用 IX。任何父级失败，子锁不会继续成功。

锁对象进入 SessionCtx 的 lock 列表，同时记录当前正在等待的 store/chunk/key，便于诊断慢请求。析构时 `ILock` 自动 unlock 并从 SessionCtx 移除，这就是 RAII 在并发控制中的价值。

### 5.6 锁管理器怎样排队

`MGLockMgr` 按目标字符串哈希到多个 shard，每个 shard 有 mutex 和目标到调度上下文的 map。这样不同目标的锁管理操作不必争用一把中央 mutex。

同一目标中，兼容且前面无人等待的锁可立即进入 running；一旦已有等待者，后来的请求也排到 pending。释放时从队首按兼容关系唤醒，遇到第一个冲突就停止，避免新兼容读者不停插队导致写者饿死。

### 5.7 超时不是死循环

锁等待受 `lockWaitTimeOut` 控制。超时返回 `ERR_LOCK_TIMEOUT`，并打印目标、模式、线程和当前锁列表。Session 记录的 waitlock 信息能帮助判断谁在等哪把锁。

超时是保护机制，不是死锁的根本解决方案。真正避免死锁仍依赖统一加锁顺序和不在持锁期间做无边界阻塞操作。

### 5.8 多 key 命令如何避免死锁

假设线程 A 先锁 key1 再等 key2，线程 B 先锁 key2 再等 key1，就形成环路。`getAllKeysLocked()` 在加锁前统一整理：

```text
KVStore ID 从小到大
  -> 同 store 内 chunkId 从小到大
  -> 同 chunk 内 key 名从小到大
```

所有请求遵守同一全序，等待图就很难形成环。重复 key 还能由 SessionCtx 的“已由我持有”检查避免自锁。

### 5.9 为什么路由检查放在锁后再确认

迁移可能在命令计算 slot 所属节点后立即完成。如果先判断归属、再慢慢等锁，得到的节点信息可能过期。因此多 key 流程取得相关锁后再次执行 cluster redirect 检查，锁住数据状态与路由判断之间的窗口。

这是典型 TOCTOU 问题：检查时正确，不代表使用时仍正确。解决方式是让检查与使用共享同一同步边界。

### 5.10 SessionCtx 如何管理事务

SessionCtx 用 KVStore ID 到 `unique_ptr<Transaction>` 的 map 保存当前请求事务。同一 store 再次请求事务时复用；单事务成功 commit 后从 map 删除。

错误路径调用 rollback，Session 清理也会 `rollbackAll()`。这防止早退时遗留未完成 batch。事务对象本身的 `_done` 防止重复 commit/rollback。

### 5.11 单 key 与多 store 的原子性边界

一个逻辑 key 的 meta 和 element 固定在同一 chunk/store，所以 Hash、List、Set、ZSet 的常规单 key操作可以由一个 RocksDB 事务原子提交。

跨 store 的 MSET、DEL、RENAME 类流程只能逐 store `commitAll()`。如果第一个 store 成功、第二个失败，已成功的无法由普通 rollback 撤销。源码会记录 partial success，这不是全局 ACID 事务。

设计层面通过 hash tag、同 slot 限制和尽量单 store 路由减少这种情况，而不是凭空提供分布式事务。

### 5.12 三种事务模式与锁的配合

- OptimisticTransaction：提交时发现冲突，返回 retry。
- Pessimistic TransactionDB：底层也获取事务锁。
- WriteBatchWithIndex：主要依赖 Tendis 上层锁，提交时一次 Write。

当前模式 2 使用 WriteBatch。即使 RocksDB batch 原子，上层 key 锁仍不可少，因为“读旧值、计算新 meta、生成多条修改”整个业务过程需要隔离。

### 5.13 `ERR_COMMIT_RETRY`

底层提交返回 Busy/TryAgain 时映射成 `ERR_COMMIT_RETRY`。支持重试的命令会重新执行有限次数。

正确重试必须重新读取状态、重新计算结果，不能只对旧 batch 重放。例如 INCR 若旧值已变化，必须以新值重新加一。重试次数必须有限，否则持续竞争会让请求永不返回。

### 5.14 大 key 删除为什么特殊

小复合对象可以逐 element delete 后一次事务提交。大 key 若包含几十万元素，把全部 tombstone 和 binlog 塞入一个事务会占用大量内存并产生巨大延迟。

代码根据元素阈值选择范围删除/悲观流程，并用 `PessimisticMgr` 标记正在特殊处理的 key，防止普通修改与大范围清理交叉。它与 RocksDB 的悲观事务类不是同一个概念。

### 5.15 MULTI/EXEC 与存储事务

标准 Redis MULTI 常被理解为命令队列，但当前 Tendis 测试明确说明中间命令立即执行。MULTI 设置 Session 标志，EXEC 做版本校验、清标志并返回 OK。

所以不能说“MULTI 自动把多个命令包进一个 RocksDB Transaction”。真正的存储事务通常由具体命令通过 SessionCtx 创建和提交。

### 5.16 并发修改同一个 Hash 的例子

两个 HSET 同时修改不同 field，也都要更新同一 meta count。没有 key 锁时，两者可能都读到 count=10，各自写 11，最终真实 element 有 12 个而 meta 写成 11。

有 key X 锁后，第二个请求等第一个提交和释放；它读到 count=11，再写 12。Transaction 同时保证 field 与 meta 要么一起出现，要么都不出现。

### 5.17 测试验证

本阶段直接运行已有 `mgl_test`，6 个测试全部通过，覆盖冲突表、不同目标、多线程等待和 starvation 场景，总耗时约 4 秒。第一次执行 `lock_test` 时过滤器与真实 suite 名称不匹配，只运行了 0 项；发现后先用 `--gtest_list_tests` 确认真正名称，再完整运行 `lock_test`。最终 13 项全部通过，总耗时约 65 秒，覆盖父子锁、key/chunk/store 冲突、等待超时和重复 store 锁等场景。

### 5.18 函数与对象中文速查

| 名称 | 中文解释 |
| --- | --- |
| `MGLockMgr` | 多粒度锁的全局调度器 |
| `LockSchedCtx` | 某个目标的运行/等待队列 |
| `StoresLock` | 全部 store 层级锁 |
| `StoreLock` | 单个 KVStore 层级锁 |
| `ChunkLock` | 单个 chunk 层级锁 |
| `KeyLock` | 单个 Redis key 锁 |
| `getParentMode` | 将 S/X 转成父级 IS/IX |
| `getAllKeysLocked` | 排序并一次取得多 key 锁 |
| `commitTransaction` | 提交一个 store 事务并移除它 |
| `commitAll` | 顺序提交 Session 中所有 store 事务 |
| `rollbackAll` | 回滚尚未提交事务 |
| starvation | 某请求长期被后来者插队而得不到锁 |
| deadlock | 多个请求循环等待彼此持有的资源 |
| isolation | 并发事务彼此看到数据的规则 |
| atomicity | 一组修改整体成功或整体失败 |

### 5.19 本阶段关键结论

- [x] 锁保护业务计算过程，事务保护修改集合原子提交。
- [x] 层级是 stores/store/chunk/key，子锁自动取得父级意向锁。
- [x] 不同 key 写入可以并行，同 key 写入必须串行。
- [x] 多 key 按 store、chunk、key 固定顺序加锁以避免死锁。
- [x] pending 队列采用公平策略避免写者饿死。
- [x] 锁和事务都使用 RAII/清理路径防止泄漏。
- [x] 单 store 有原子事务，跨 store commitAll 不保证全局原子。
- [x] 当前 MULTI/EXEC 不等于一个跨命令 RocksDB 事务。

### 5.20 下一阶段衔接

本地并发一致性解决后，第 6 阶段研究同一份数据怎样到达另一台节点：本地事务提交时生成什么日志，从节点怎样先获得快照，再持续重放增量变化。

## 第 6 阶段：主从复制

### 6.1 复制解决什么问题

单机事务只能保证一台机器内的数据。主从复制把主节点已经提交的变化传到从节点，用于故障切换、只读副本和数据冗余。

复制必须同时解决两个阶段：

- 全量同步：从节点没有可衔接基础时，复制一个一致的完整存储快照。
- 增量同步：从某个 binlog 位置起，持续应用之后的变化。

只做全量成本太高，只做增量又要求双方拥有共同历史，因此两者必须衔接。

### 6.2 每个 KVStore 独立复制

一个实例有多个 KVStore，每个 store 有自己的 RocksDB、binlog 序列和复制状态。StoreMeta 保存源主机、端口、源 storeId、已应用 binlogId 和 ReplState。

所以“节点已同步”是多个 store 状态的汇总。排障时不能只看总 offset，要检查是否某个 store 单独落后或报错。

### 6.3 写入如何生成 binlog

第 4 阶段已经看到：每次 `setKV/delKV` 除了修改数据，还把操作、时间戳、Record key/value 加入 `_replLogValues`。commit 时分配 binlogId，把本事务全部 entry 编成一个 ReplLogValueV2，并和数据在同一次 RocksDB 原子写中提交。

这提供一个关键不变量：客户端看见成功的数据一定有对应可复制日志；没有成功提交的修改也不会留下有效 binlog。

### 6.4 binlogId 表示什么

binlogId 是某个 store 内单调递增的复制位置。代码约定 `binlogPos` 表示“已经应用的最大 ID”，不是“下一条待应用 ID”。因此增量发送通常从 `binlogPos + 1` 开始。

这个定义必须统一，否则断线重连时容易重复一条或漏一条。重复在幂等不足时危险，漏一条会直接造成数据不一致。

### 6.5 从节点状态机

```text
REPL_NONE
  -> REPL_CONNECT
  -> REPL_TRANSFER
  -> REPL_CONNECTED
  -> 网络/应用错误时 REPL_ERR
  -> 调度器重试增量或重新全量
```

- NONE：没有复制源。
- CONNECT：准备连接、认证并请求初始同步。
- TRANSFER：正在接收物理备份文件。
- CONNECTED：基础数据就绪，持续同步 binlog。
- ERR：最近增量同步出错，等待恢复。

TRANSFER 不持久化。进程在文件传输中崩溃，重启后回 CONNECT 重新开始，避免把半份快照误认为可用数据库。

### 6.6 ReplManager 的两个视角

源码使用 MPov 和 SPov：

- MPov（master point of view）：主节点为哪些从节点提供全量/增量、它们推进到哪里。
- SPov（slave point of view）：本节点每个 store 从谁同步、当前处于什么状态。

同一个 ReplManager 同时包含这两类状态，因为一个节点可以对上游是从、对下游又是主。

### 6.7 全量同步时序

```text
从节点 REPL_CONNECT
  -> 建立 BlockingTcpClient 并认证
  -> 向主节点发送 FULLSYNC sourceStoreId
主节点
  -> 为 store 创建一致备份/checkpoint
  -> 返回备份对应的 binlogPos 和文件清单
  -> 分块发送文件，等待每块确认
从节点
  -> 对目标 store 取得 X 锁
  -> stop 并 clear 旧 store
  -> 状态改为 REPL_TRANSFER
  -> 接收文件到备份目录
  -> restore/restart RocksDB
  -> 记录快照 binlogPos
  -> 状态改为 REPL_CONNECTED
```

binlogPos 是桥梁：它说明备份已经包含到哪条日志，恢复后只需从下一条继续。

### 6.8 为什么传物理 RocksDB 文件

逐 key 导出和重建会重新编码、重新写 WAL/Compaction，速度慢且 IO 放大大。checkpoint/backup 直接传 SST、manifest 等物理文件，能快速建立一致基础。

但物理传输要求版本、文件完整性和恢复流程严格匹配，因此需要文件清单、大小、临时目录、确认和失败回滚。

### 6.9 全量失败怎样恢复

`slaveStartFullsync()` 使用 ScopeGuard。若任一步失败：

1. 状态退回 REPL_CONNECT。
2. binlogId 设为未初始化。
3. 删除未完成备份目录。
4. 尝试重启原 store。

只有全部成功才取消 rollback 标志。这避免半文件、停掉的 store 或 TRANSFER 状态永久残留。

### 6.10 增量同步握手

从节点携带源 storeId、目标 storeId 和已应用 binlogPos 注册 INCRSYNC。主节点检查：

- binlog 功能已启用。
- storeId 合法且源/目标对应。
- 请求位置没有早于最小有效 binlog。
- 回收线程没有同时截断所需日志。

双方通过 OK/PONG 握手分隔协议响应，随后主节点周期发送 binlog。注释特别说明 PONG 用于避免 OK 与第一批变长 RESP 粘在一起造成解析复杂。

### 6.11 主节点怎样推送增量

`masterPushRoutine()` 从从节点当前 binlogPos 之后读取一批日志，经 BlockingTcpClient 发送。若有新日志立即再次调度；暂时没有则短暂延后并按需发 heartbeat。

MPovStatus 保存对端、目标 store、已发送位置、时间戳和最近发送时间。网络失败后移除该推送状态，等待从节点重连注册，而不是让失效任务永久占线程。

### 6.12 从节点怎样应用

从节点接收 ReplLogV2，解析其中多个 entry，在 replOnly Session/Transaction 中按 SET、DEL、range delete 等操作重放，并把主节点 binlogId 写入本地。

重放不是再次执行原始 Redis 命令，而是应用已经确定的 Record 级变化。这样不会因为随机数、当前时间或命令实现差异重新计算出不同结果。

### 6.13 断线重连

连接中断时，本地已经成功提交的最大 binlogId仍保存在 store/Catalog 相关状态。重连携带这个位置：

- 主节点还保留后续日志：继续增量追赶。
- 请求位置早于主节点最小有效日志：共同历史断裂，只能重新全量。
- 日志应用或网络持续异常：进入 ERR，控制线程按状态重新调度。

因此 binlog 保留窗口决定允许从节点离线多久仍能增量恢复。

### 6.14 heartbeat 的作用

没有业务写入时不能永久沉默，否则双方无法区分“没有新数据”和“连接已经死掉”。心跳更新最后通信时间，也可以携带复制进度相关信息。

心跳不代表数据绝对一致，只代表通道仍活着。是否适合故障切换还要看最后 binlog 时间、offset 差距和集群策略。

### 6.15 binlog 回收

binlog 无限保留会耗尽磁盘。回收线程综合：

- 活跃从节点所需的最小位置。
- 全量同步快照的保护位置。
- 最小保留秒数和数量。
- 已落盘/导出的日志文件进度。

然后截断安全范围。注册增量与 truncate 互斥，避免刚判断日志可用就被回收。

回收过早会迫使从节点全量；错误地回收到仍需要的位置则可能无法恢复一致性。回收过晚则磁盘持续增长。

### 6.16 全量、增量、重连三张简图

```text
全量：slave 请求 -> master checkpoint -> 文件传输 -> slave restore -> 记住 offset

增量：本地 commit -> binlog CF -> master cursor -> 网络 -> slave apply -> 更新 offset

重连：读取本地 offset -> master 检查最小/最大日志 -> 可衔接则增量，否则全量
```

### 6.17 一致性边界

复制是异步的：主节点 commit 并回复客户端时，从节点可能尚未应用。主故障时，如果选出落后副本，最新已确认写入可能丢失。

Tendis 用 offset、时间戳、复制状态和 failover 条件降低风险，但异步复制不能凭空提供零数据丢失。业务必须理解 RPO（可接受丢多少）与 RTO（多久恢复）。

### 6.18 线程池与限速

全量发送、全量接收、增量推送和日志回收使用不同 WorkerPool。文件传输按批次并受 MB/s 配置限制，避免全量同步占满磁盘与网络导致前台请求失速。

在 2 核 4 GB 学习机上不应同时启动大规模多 store 全量同步测试。理解状态机可以先用少量数据和单对实例验证。

### 6.19 函数与对象中文速查

| 名称 | 中文解释 |
| --- | --- |
| `ReplManager` | 管理所有 store 主从状态和任务 |
| `StoreMeta` | 某个 store 的复制来源与持久状态 |
| `SPovStatus` | 从节点视角的运行状态 |
| `MPovStatus` | 主节点视角的下游推送状态 |
| `supplyFullSync` | 主节点接受全量同步请求 |
| `slaveStartFullsync` | 从节点执行全量接收与恢复 |
| `registerIncrSync` | 主节点登记增量复制连接 |
| `masterPushRoutine` | 主节点批量发送后续 binlog |
| `slaveSyncRoutine` | 从节点按状态选择全量或增量动作 |
| `applyRepllogV2` | 把 Record 级日志应用到本地 store |
| `recycleBinlog` | 安全截断不再需要的旧日志 |
| checkpoint | RocksDB 某一致时间点的物理文件集合 |
| offset/binlogPos | 已应用的最大复制日志 ID |
| RPO | 故障时可能丢失的数据量目标 |
| RTO | 故障后恢复服务所需时间目标 |

### 6.20 本阶段关键结论

- [x] 每个 KVStore 有独立复制状态和 binlog 序列。
- [x] 数据与对应 binlog 在本地同一事务提交。
- [x] 全量通过一致物理备份建立基础，binlogPos 连接后续增量。
- [x] TRANSFER 不持久化，失败后安全回到 CONNECT 重试。
- [x] 增量从“已应用最大 ID + 1”开始。
- [x] 从节点应用 Record 变化，不重新运行原始业务命令。
- [x] 断线能否增量恢复取决于所需 binlog 是否仍保留。
- [x] 回收与注册同步，避免日志检查和截断竞态。
- [x] 异步复制存在延迟和故障数据丢失窗口。

### 6.21 下一阶段衔接

复制解决“一份分片有多个副本”，第 7 阶段的 Cluster 解决“16384 个分片分别属于哪个主节点”。故障转移会把复制状态足够新的从节点提升为新的 slot 所有者，迁移则会改变 slot 的节点归属。

## 第 7 阶段：Cluster、Gossip、故障转移与在线迁移

### 7.1 先把四个问题分开

Cluster 代码复杂，是因为它同时解决：

1. 成员管理：集群里有哪些节点。
2. 数据路由：每个 slot 属于哪个主节点。
3. 高可用：主节点失败后由哪个从节点接管。
4. 在线迁移：slot 如何在仍有读写时从 A 搬到 B。

学习时不要把 PING/PONG、MOVED、failover 和 migration 当成一条流程。它们共享集群元数据，但目标不同。

### 7.2 16384 slot 是路由总表

Redis key 经 CRC16 和 hash tag 规则得到 0～16383 的 slot。ClusterState 的 slot 表把每个 slot 指向一个 ClusterNode。slot 同时就是 Tendis Record 中的 chunkId。

节点内部再执行 `slot % kvStoreCount` 选择本地 store。因此路由有两级：

```text
key -> slot/chunk -> 集群主节点 -> 该节点内 KVStore
```

slot 是跨节点所有权和迁移单位，KVStore 是单进程内部物理分片。

### 7.3 ClusterNode 保存什么

一个节点对象包含 nodeId、IP、客户端端口、cluster bus 端口、master/slave 标志、主节点引用、ping/pong 时间、configEpoch、slot bitmap、失败报告和网络 Session。

它是本节点对某个集群成员的“本地认知”，不是远端节点本身。不同节点短时间内可能持有不同认知，Gossip 的任务就是让它们逐步收敛。

### 7.4 MEET、PING、PONG

- MEET：第一次把陌生节点引入集群，要求对方加入成员表。
- PING：周期探活，同时携带发送者和部分其他节点状态。
- PONG：确认可达，并传播自己的 epoch、角色、slot 和复制 offset。

节点不需要每次把完整全局表广播给所有人。Gossip 在心跳中抽样传播成员信息，最终一致地扩散拓扑和故障报告。

### 7.5 为什么有独立 cluster bus

客户端端口传 RESP 业务命令，cluster bus 传二进制节点消息、心跳、FAIL 和选举请求。分离后内部消息不必伪装成客户端命令，也能携带固定头和 Gossip section。

这仍然共享 Network/Session 的部分基础设施，但协议、连接身份和处理路径不同。

### 7.6 PFAIL 与 FAIL

故障检测分两层：

- PFAIL：本节点主观认为对方可能失败，例如长时间没收到 PONG。
- FAIL：多个有投票资格的主节点报告后形成客观失败结论。

单节点不能轻易宣布另一个节点死亡，因为网络分区可能只隔离了观察者自己。通过多数主节点的故障报告，可减少瞬时抖动导致的误切换。

### 7.7 clusterCron 做什么

周期任务负责：建立/修复节点连接、选择节点发送 PING、检查 PONG 延迟、标记 PFAIL、清理过期失败报告、更新集群健康、驱动手动/自动 failover、修复复制关系和处理副本迁移。

它是状态机的时钟，不是执行所有重活的单线程。网络回调接收消息，cron 根据累积状态做下一步决策。

### 7.8 集群健康状态

ClusterState 检查：slot 是否全部有 owner、owner 是否失败、当前节点是否处于多数分区，以及配置是否要求 full coverage。条件不满足时进入 CLUSTER_FAIL，并拒绝部分请求。

这体现 CP 倾向：无法确认自己处于正确多数或 slot 无稳定 owner 时，宁可停止写入，也不让两个分区各自接受冲突数据。

### 7.9 请求到错误节点

命令识别出 key 后计算 slot，并调用 `clusterHandleRedirect()`：

1. 集群 FAIL：返回 CLUSTERDOWN 类错误。
2. slot 无 owner：返回未绑定错误。
3. 当前是该主节点：继续本地锁和事务。
4. 允许只读且当前是 owner 的从节点：只读命令可本地执行。
5. owner 是别的节点：返回 `-MOVED slot ip:port`。

客户端收到 MOVED 后应更新 slot 缓存，并把命令重新发给目标节点。服务端通常不替客户端透明转发，避免额外网络跳数和代理状态。

### 7.10 MOVED 与 ASK 的概念区别

MOVED 表示稳定所有权属于另一个节点，客户端应长期更新路由；ASK 通常表示迁移期间临时去目标节点试一次，客户端先发 ASKING 再发命令，不应永久修改 slot 表。

当前迁移代码还有自己的 importing/migrating 状态和路由协调。阅读具体响应时以本版本分支为准，但理解“永久重定向”和“迁移临时引导”的差异非常重要。

### 7.11 configEpoch 为什么存在

同一个 slot 可能因故障切换或管理操作出现冲突声明。configEpoch 是配置世代号：较新的所有权声明胜过旧声明。

它类似分布式系统中的逻辑版本，不是墙上时间。故障转移成功后新主节点获得更高 epoch并广播，其他节点据此接受新的 slot owner。

### 7.12 自动故障转移前提

从节点尝试晋升前大致检查：

- 自己确实是从节点且 master 被标记 FAIL。
- 配置没有禁止 failover。
- 自身复制数据没有落后过久。
- 等待与复制 offset/rank 相关的延迟，较新副本优先。
- 上次选举没有仍在有效窗口。

这不是“发现主断了立即自封为主”，否则多个从节点会同时接管。

### 7.13 选举流程

```text
候选从节点等待基于数据新鲜度的延迟
  -> 增加 currentEpoch
  -> 广播 FAILOVER_AUTH_REQUEST
有投票资格的主节点
  -> 检查 epoch、主故障、自己是否已投票
  -> 返回 FAILOVER_AUTH_ACK
候选者获得多数票
  -> 变为主节点
  -> 接管旧 master 的 slots
  -> 设置新 configEpoch
  -> 广播 PONG/配置
```

每个 epoch 每个主节点最多投一票，避免同一轮选出两个合法新主。

### 7.14 复制 offset 为什么影响候选顺序

多个从节点中，复制位置更靠后的副本通常数据更新。候选延迟会考虑 rank，让更完整的副本先发起选举，减少故障切换的数据丢失。

但异步复制仍不能保证零丢失。如果最新写只在故障主上、未到任何从节点，再聪明的选举也无法恢复它。

### 7.15 手动 failover

手动切换可让旧主与从节点协调 offset、暂停客户端写，并在数据追平后切换；FORCE 等模式会跳过部分条件。它适合维护，但强制模式风险更高。

源码为手动流程保存截止时间、可开始标志和主从 offset，并在 cron 中推进或超时取消。它不是一个同步函数里瞬间完成的动作。

### 7.16 在线迁移为什么是“快照 + 增量 + 短锁”

如果整个迁移期间锁住 slot，大 slot 可能让业务停几分钟。若完全不锁，扫描开始后产生的新写又会漏掉。

通用解法：

```text
记录起始 binlog 位置并建立 snapshot
  -> 不长时间阻塞业务地发送 snapshot 中该 slot 数据
  -> 根据 binlog 追赶 snapshot 期间的新写
  -> 接近实时后短暂锁住相关 chunk
  -> 发送最后一小段 binlog
  -> 切换 slot 元数据
  -> 解锁并异步清理源端旧数据
```

长阶段允许并发，只有最终一致性切点需要短锁。

### 7.17 迁移发送端状态

ChunkMigrateSender 依次经历：

```text
SNAPSHOT_BEGIN
 -> SNAPSHOT_DONE
 -> BINLOG_DONE
 -> LASTBINLOG_DONE
 -> SENDOVER_DONE
 -> METACHANGE_DONE
 -> DEL_DONE
```

外层 MigrateSendTask 还有 WAIT、START、SUCC、CLEAR、HALF、ERR，用来管理任务排队、成功、半完成和清理。

### 7.18 迁移接收端状态

```text
RECEIVE_SNAPSHOT
  -> RECEIVE_BINLOG
  -> SUCC
  或任何阶段进入 ERR
```

接收端按 batch 写入目标 store，之后应用过滤到相关 slot 的 repllog。任务记录重试次数和最后同步时间，超时或源节点失败时决定重连还是标错。

### 7.19 snapshot 只扫描目标 slot

RecordKey 以 chunkId 大端开头，SlotCursor/SlotsCursor 可以高效定位目标范围。发送端在一致 snapshot 上扫描指定 bitmap 中的 slot，并分 batch 发送，接收端把原始 Record 写入对应 store。

第 4 阶段的 Record 布局在这里兑现了价值：迁移无需理解每个 Hash field 的业务，只需按 chunk 复制所有相关 Record。

### 7.20 增量追赶和保护位置

迁移任务保存 snapshot 起点 binlogId，并向 ReplManager 暴露 `getProtectBinlogid()`。日志回收必须保留仍有迁移任务需要的位置。

发送端反复 catchup 到较新 end，最终取得 chunk 锁后发送 last binlog。这样 snapshot 后发生的 SET/DEL 不会丢失。

### 7.21 为什么最后必须锁 chunk

若不锁，发送“最后一条”以后仍可能马上出现新写，然后元数据切换到目标节点，这条写只留在源端。

锁住 chunk 后：阻止新业务修改，确定最终 binlog 边界，发送尾部，切换 owner，再释放。锁窗口只覆盖收尾，远短于全量扫描时间。

### 7.22 元数据切换顺序

数据复制完成不等于迁移完成。必须让目标确认接收完成，更新 slot 所有权和 epoch，广播新状态，再让客户端按新路由访问。过早切 owner 会让目标缺数据，过晚清源则只是暂时存在副本。

源码用迁移 start/end 特殊 binlog和任务 ID保存恢复线索，避免进程重启后不知道任务停在哪个阶段。

### 7.23 GC 为什么独立

切换 owner 后，源节点旧 Record 不能继续对外服务，但物理删除可能很重。GCManager 异步按 slot/chunk 清理；接收失败留下的脏数据也需要 GC。

“逻辑所有权切换”和“物理空间回收”分开，能缩短迁移关键路径。缺点是短时间磁盘上存在不再拥有的数据，所有读取必须以 Cluster slot owner为准。

### 7.24 迁移失败分类

- snapshot 前失败：目标通常没有或只有少量脏数据，可重试/清理。
- snapshot 中失败：保持旧 owner，目标脏数据由 GC 清理。
- binlog 追赶失败：仍不能切 owner，可从保护位置重试。
- 元数据已部分切换：进入 HALF 等状态，依靠任务记录和广播完成恢复，不能简单删除两边数据。
- 源节点失败：若无完整目标与合法所有权，需要复制/failover 机制共同处理。

因此迁移比普通复制更复杂：不仅复制数据，还改变路由权威。

### 7.25 客户端向错误节点 SET 的完整流程

```text
客户端 SET key value 到节点 A
  -> Command 元数据识别 key
  -> CRC16 算 slot
  -> ClusterState 查 slot owner
  -> 若 owner=B，A 返回 MOVED slot B:port
  -> 智能客户端更新 slot cache
  -> 重发 SET 到 B
  -> B 再检查集群健康和 owner
  -> SegmentMgr 选择本地 KVStore并加锁
  -> Transaction/Record/RocksDB 提交
  -> B 返回 OK
```

迁移中的临时状态可能增加 ASKING/重试，但稳定态主线就是上述过程。

### 7.26 常见误区

- Gossip 是最终传播机制，不代表所有节点每一毫秒视图完全相同。
- PFAIL 是主观怀疑，FAIL 才是协同确认。
- 从节点晋升依赖选举，不是复制模块自己单方面决定。
- slot 迁移不是复制关系切换，它改变分片 owner。
- 数据传完不等于迁移完成，元数据切换才决定请求去哪。
- 删除源数据应在 owner 切换后进行，且通常异步。

### 7.27 函数与对象中文速查

| 名称 | 中文解释 |
| --- | --- |
| `ClusterState` | 本节点维护的集群拓扑和 slot 权威视图 |
| `ClusterNode` | 对一个集群成员的本地描述 |
| `clusterCron` | 周期推进连接、心跳、失败检测和选举 |
| `clusterHandleRedirect` | 根据 slot 判断本地执行或返回 MOVED |
| `clusterSendPing` | 发送 PING/PONG/MEET 与 Gossip 信息 |
| `configEpoch` | 解决配置冲突的逻辑世代号 |
| `MigrateManager` | 组织发送端和接收端迁移任务 |
| `ChunkMigrateSender` | 发送 snapshot、binlog 并完成切换 |
| `ChunkMigrateReceiver` | 接收 Record batch 与后续日志 |
| `SlotsBitmap` | 16384 位的 slot 集合 |
| `GCManager` | 异步清理迁移旧数据/脏数据 |
| quorum | 多数投票门槛 |
| split brain | 网络分区后多个节点同时自认权威 |
| failover | 从节点经选举接管失败主节点 |
| migration | slot 数据及所有权从一个主节点移动到另一个 |

### 7.28 本阶段关键结论

- [x] slot/chunk 是跨节点路由与迁移单位，KVStore 是节点内部单位。
- [x] Gossip 通过 MEET/PING/PONG 最终传播拓扑。
- [x] PFAIL 是主观失败，FAIL 需要多数报告确认。
- [x] 错节点稳定态返回 MOVED，由客户端更新路由并重试。
- [x] configEpoch 解决冲突的 slot 所有权声明。
- [x] failover 用多数投票和复制新鲜度选择新主。
- [x] 在线迁移采用 snapshot、增量追赶、短锁收尾。
- [x] 迁移保护 binlog 起点，防止日志被过早回收。
- [x] 元数据切换决定新 owner，GC 延后物理清理。

### 7.29 下一阶段衔接

架构主线已经完整。第 8 阶段不再增加大型模块，而是学习怎样用测试、日志、GDB、perf 和一个小改动，把“看懂”转化成“能验证、能定位、能安全修改”。

## 第 8 阶段：测试、性能分析与安全修改方法

### 8.1 这一阶段的目标

读懂源码不等于能维护项目。真正的维护能力是：先把问题变成可重复现象，找到最小相关路径，用证据定位根因，做最小修改，再用分层测试证明没有破坏已有行为。

本阶段不擅自修改生产逻辑，而是给出第一次真实改动应遵循的完整方法。后续选择具体功能时，可以直接按本章执行。

### 8.2 测试金字塔

| 层次 | 例子 | 优点 | 局限 |
| --- | --- | --- | --- |
| 纯单元测试 | varint、Record、锁冲突表 | 快、定位准 | 不覆盖模块组合 |
| 组件测试 | RocksKVStore、Command、Network | 覆盖真实依赖边界 | 环境更复杂 |
| Redis 兼容测试 | Tcl `rr_unit/type/string` | 验证外部语义 | 定位失败较慢 |
| 多实例集成测试 | repl、cluster、migrate | 覆盖状态机和故障 | 慢、占端口和资源 |
| 性能/压力测试 | db_stress、perf | 发现瓶颈和竞态 | 不能替代正确性测试 |

修复越靠底层，越应先跑小测试；确认局部正确后再逐步扩大范围。

### 8.3 项目测试入口的真实行为

`unittest.sh` 顺序运行 Record、Lock、MGL、Index、Command、Network、RocksKVStore 等单元测试。`redistest.sh` 会清理 tests/tmp、启动大量 Tcl 用例和临时服务。

`testall.sh` 更激进：它把 unittest、repl_test、restore_test、cluster_test、redistest 和 Go 集成测试全部放到后台并行运行。

在 2 核 4 GB、无 Swap 的服务器上直接执行 testall，可能同时拉起多个 Tendis/RocksDB 实例并争夺内存、CPU、磁盘和端口。因此本机应先跑目标测试，再跑相关 suite；完整并行测试留给资源更充足的 CI。

### 8.4 低资源测试顺序

```text
一个 gtest case/filter
  -> 所属测试二进制
  -> 单个 Tcl 文件
  -> 串行 repl/cluster/migrate
  -> 高配 CI 跑 testall
```

先用 `--gtest_list_tests` 确认 suite 名。过滤器匹配 0 项时，即使退出码为 0 也不算通过；必须记录实际运行数量。

### 8.5 已建立的验证基线

当前构建包含 command_test、lock_test、mgl_test、record_test、rocks_kvstore_test、network_test、repl_test、cluster_test、migrate_test 等。

此前实际验证包括：MGL 6 项通过；Record 和 ReplRecord 百万次随机编解码通过；WriteBatch 基本读写、Cursor 可见性和 binlog 排序通过；五种数据类型经过真实服务与 ldb_tendis 验证。

这些是后续修改的基线。改 Record 要重跑 Record/RocksKVStore；改锁要重跑 MGL/Lock/Command；改复制或迁移则需隔离多实例测试。

### 8.6 从测试反推接口契约

阅读测试时固定回答：fixture 创建了哪些真实组件？输入覆盖哪些边界？成功之外预期什么错误码？commit 前后分别可见什么？结束时怎样停线程、释放端口和清目录？

例如 WBCursorVisible 的意义不只是“Cursor 能走”，而是确认未提交 batch 能通过 WriteBatchWithIndex 叠加到基础 DB iterator。

### 8.7 第一次真实修改推荐题目

最适合初学者的是增加一个只读调试统计，而不是改事务或迁移协议。例如给 INFO/DEBUG 增加某个已有 atomic 计数：

1. 找到计数的全部写入点和现有读取点。
2. 写一个失败测试，证明输出当前缺字段。
3. 只修改格式化函数，不改变核心路径。
4. 运行目标 command_test。
5. 启动低资源实例，用 redis-cli 验证。
6. 检查字段名兼容性、线程安全和重置行为。

这种改动小，却能练习搜索、测试、实现、运行和提交的完整闭环。

### 8.8 修改前先定义验收条件

用四句话写清：当前行为、期望行为、最小复现、验收条件。没有清晰验收条件，很容易在源码里越改越大。

例如：“INFO 没有锁等待计数；希望指定 section 增加只读字段；两个客户端制造等待可复现非零值；command_test 与 redis-cli 均得到正确字段且原字段不变。”

### 8.9 GDB 怎样用才有效

断点围绕假设，而不是到处单步。分析 SET 可停在 SetCommand::run、getDbWithKeyLock、RocksTxn::setKV、RocksTxn::commit。

每次记录线程名、Session ID、args、chunk/store、Record 类型、txnId/binlogId 和返回 Status。跨异步流程时查看所有线程栈，但不要一开始进入 RocksDB 所有内部模板。

条件断点只停目标测试 key，可以显著降噪。实验结束后确认没有 gdb、tendisplus 和临时端口残留。

### 8.10 日志、断点和指标怎样选择

- 一次性对象细节：GDB。
- 跨秒/分钟状态机：结构化日志。
- 高频路径：计数器、采样或 perf，避免逐请求日志。
- 偶发崩溃：core dump 和调用栈。
- 线上不可暂停：指标、trace、日志。

日志应包含 session/task/store/slot/binlog/epoch。只打印“failed”无法串起分布式时间线。

### 8.11 性能分析先拆总延迟

```text
网络排队
 + executor 队列
 + 锁等待
 + Record 编码
 + RocksDB Get/Put
 + WAL/commit
 + 响应排队和发送
```

先用 latency、slowlog、锁统计和 RocksDB perf context 判断属于哪段，再选择工具。若瓶颈是磁盘 fsync，盯 CPU 火焰图不会得到答案。

### 8.12 perf 基本方法

系统已有 `/usr/bin/perf`。先用固定数据和并发建立吞吐/P99 基线，再短时间采样目标 PID，例如 20 秒，最后查看带调用栈报告。

Debug 构建便于看符号，但性能不代表 Release。优化前后必须保持构建、配置、数据量、value 大小、读写比、并发和磁盘状态相同。

### 8.13 判断 CPU、锁与 IO

- CPU 满且热点在 encode/compare：计算或拷贝瓶颈。
- CPU 不满但锁等待高：锁争用或粒度问题。
- iowait 和 commit 延迟高：WAL/磁盘问题。
- executor queue 高：线程不足或命令过慢。
- output buffer 增长：客户端慢或网络背压。
- compaction pending 高：写放大和后台 IO 跟不上。

请求慢不等于线程少；盲目加线程可能加剧锁、内存和 IO 争用。

### 8.14 性能实验需要哪些记录

至少记录：构建类型、CPU/内存、block cache、线程数、数据规模、value 大小、读写比、并发、持续时间、吞吐、P50/P99 和磁盘状态。

每次只改变一个主要变量。否则即使变快，也无法知道原因。

### 8.15 常见 C++ 修改风险

- 异步回调捕获裸 `this`，对象先析构导致 UAF。
- Slice/string_view 指向已经释放的临时字符串。
- 锁内执行长网络或磁盘操作。
- 新 return 分支忘记 rollback 或清状态。
- 修改 Record 编码却不兼容旧数据。
- 改 RecordType 字节破坏排序和 Cursor。
- 新线程 stop 时没有 join。
- atomic 只保护一个字段，却误以为多个字段整体一致。

改动前先画所有权和生命周期，通常比事后追 core 更省时间。

### 8.16 新命令的最低测试范围

覆盖正确参数、参数不足/过多、不存在 key、错误类型、TTL、重复执行、边界大小、binlog 开关和集群 key 元数据。写命令还要检查 commit 后读取、失败后无残留。

实现顺序：定义语义和 RESP → 添加 Command 子类与 flags/arity/key metadata → 使用现有锁/事务 helper → 补 command_test → 补 Tcl 协议用例。

### 8.17 自己评审 diff

- 是否只有任务相关文件。
- 是否改变磁盘或网络协议。
- 错误路径是否释放锁、事务、线程、文件。
- 日志是否泄露密码或巨大 value。
- 新配置是否有默认值、范围、动态回调。
- 新指标是否线程安全、命名稳定。
- 测试是否真的命中而非 0 tests。
- 小服务器是否出现新内存峰值。

### 8.18 回归测试选择

| 修改区域 | 最少应跑 |
| --- | --- |
| Record/varint | record_test、varint_test、rocks_kvstore_test |
| 锁/SessionCtx | mgl_test、lock_test、相关 command_test |
| 单命令 | 对应 command_test + 单个 Tcl 用例 |
| 网络协议 | network_test + protocol Tcl |
| RocksDB transaction | rocks_kvstore_test + 写命令用例 |
| 复制 | repl_test + 小规模主从实验 |
| Cluster/迁移 | cluster_test/migrate_test + 隔离多实例实验 |

测试范围由风险决定，不是每次都在小服务器并行跑全部。

### 8.19 工具中文速查

| 工具 | 用途 |
| --- | --- |
| `rg` | 快速查定义、引用和测试 |
| `compile_commands.json` | 让 IDE/clangd 使用真实编译参数 |
| GDB | 断点、线程、栈和对象观察 |
| `redis-cli` | 从协议边界验证行为 |
| `ldb_tendis` | 停机后查看逻辑 Record 和 binlog |
| `perf` | 采样 CPU 调用栈和热点 |
| slowlog | 找命令层慢请求 |
| RocksDB statistics | 观察 cache、Bloom、IO 和 compaction |
| ASan | 发现越界、use-after-free 等内存问题 |
| TSan | 发现数据竞争，但资源开销很大 |

### 8.20 问题定位模板

```text
现象：客户端看见什么，频率多高？
范围：单 key、单 store、单节点还是全局？
时间线：请求、日志、状态按什么顺序变化？
证据：错误码、线程栈、指标、binlog、磁盘状态。
假设：最可能的三种原因是什么？
实验：每个实验只区分一个假设。
修复：最小变化是什么？
验证：目标测试、相关回归、资源变化。
```

### 8.21 本阶段关键结论

- [x] 测试应从小到大分层运行。
- [x] testall 并行启动大量任务，不适合当前小服务器直接运行。
- [x] 0 tests 不代表验证通过。
- [x] 调试先提出假设，再选择断点、日志或指标。
- [x] 性能问题先拆排队、锁、CPU、RocksDB 和网络。
- [x] 优化必须有可重复基线和单变量对照。
- [x] 第一次改动适合低风险可观测性功能，并先写测试。
- [x] 修改后按影响模块选择回归范围。

### 8.22 全部阶段总复习路线

```text
main/ServerEntry 启动组件
  -> Network accept 和 RESP 解析
  -> Command 注册、precheck、SET::run
  -> slot/chunk/KVStore 路由
  -> 多粒度 key X 锁
  -> RecordKey/RecordValue 编码
  -> Transaction + RocksDB WriteBatch
  -> 数据与 binlog 原子提交
  -> 主节点增量推送，从节点应用
  -> Cluster 根据 slot owner 本地执行或 MOVED
  -> 迁移时 snapshot + binlog + 短锁切换
  -> RESP 经 NetSession 异步返回
```

如果其中一步讲不清，就回到对应阶段，只沿一个 key 重走，不要重新通读仓库。

### 8.23 最终自测题

1. 为什么 TCP read 次数与命令数无关？
2. 为什么顶层 Hash 和 String 的 RecordKey 都可能是 `D`？
3. 为什么 Hash 更新既需要 key 锁又需要事务？
4. 为什么 binlog 和 RocksDB WAL 不能混为一谈？
5. 为什么从节点断线太久会被迫全量同步？
6. PFAIL 与 FAIL 有什么区别？
7. MOVED 后由谁重发请求？
8. 在线迁移为什么只在最后短暂锁 chunk？
9. 删除 key 后磁盘为何不马上变小？
10. 测试显示 PASSED 但运行 0 tests，为什么不能采信？

能用自己的话回答，并在源码中指出入口函数，就已经从第一次接触项目进展到可以独立继续研究。

### 8.24 后续长期学习建议

以后改用问题驱动：每周选择一个真实问题，例如“Hash 大 key 删除为何慢”或“从节点重连为何全量”，完成复现、源码链路、动态证据、结论和一个小测试。

把新结论继续追加到本文档对应阶段；若旧结论与动态证据冲突，保留修订说明。大型系统的理解是在可验证记录上逐渐收敛的。
