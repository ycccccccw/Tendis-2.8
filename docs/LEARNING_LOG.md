# Tendis 2.8 学习记录

> 本文档记录实际学习过程、执行命令、实验结果和阶段结论。后续每完成一个阶段，就继续在本文档末尾追加，不覆盖之前的记录。
>
> 学习路线参见：[TENDIS_LEARNING_PLAN.md](./TENDIS_LEARNING_PLAN.md)

## 学习进度

| 阶段 | 内容 | 状态 | 完成日期 |
| --- | --- | --- | --- |
| 第 0 阶段 | 环境、编译、运行与调试 | 已完成 | 2026-08-02 |
| 第 1 阶段 | 启动过程 | 未开始 | - |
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

问题是 `executorWorkPoolSize` 的默认值为 0，参与取模不合法。补充：

```text
executorWorkPoolSize 1
```

之后启动成功。这说明配置项之间存在约束，调整线程数时不能只改一个参数。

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
| 精简配置首次启动失败 | `executorWorkPoolSize` 默认为 0 | 显式配置为 1，使线程参数满足约束 |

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
