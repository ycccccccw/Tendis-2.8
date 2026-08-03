# Tendis 2.8 学习记录

> 本文档记录实际学习过程、执行命令、实验结果和阶段结论。后续每完成一个阶段，就继续在本文档末尾追加，不覆盖之前的记录。
>
> 学习路线参见：[TENDIS_LEARNING_PLAN.md](./TENDIS_LEARNING_PLAN.md)

## 学习进度

| 阶段 | 内容 | 状态 | 完成日期 |
| --- | --- | --- | --- |
| 第 0 阶段 | 环境、编译、运行与调试 | 已完成 | 2026-08-02 |
| 第 1 阶段 | 启动过程 | 已完成 | 2026-08-03 |
| 第 2 阶段 | 网络与请求链路 | 未开始 | - |
| 第 3 阶段 | 命令框架 | 未开始 | - |
| 第 4 阶段 | 存储模型与 RocksDB | 未开始 | - |
| 第 5 阶段 | 锁、事务与并发 | 未开始 | - |
| 第 6 阶段 | 主从复制 | 未开始 | - |
| 第 7 阶段 | Cluster、Gossip 与迁移 | 未开始 | - |
| 第 8 阶段 | 测试、性能与源码修改 | 未开始 | - |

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
