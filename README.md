# Threadpool + Kvstore

可复用线程池与 epoll-Reactor KV 存储原型：C 语言线程池库（`libthrd_pool.so`）接入 epoll-Reactor TCP KV 服务，实现「主线程 I/O + Worker 计算」异步卸载，避免单线程 Reactor 被磁盘 fsync、范围扫描等耗时操作阻塞。

---

## 架构

```
客户端 (bench / testcase)
        │  TCP 文本协议
        ▼
┌──────────────────────────────────────────┐
│  Reactor 主线程 (epoll)                  │
│  · accept / recv / send                  │
│  · O(1)：SET / GET / HSET / HGET（同步）  │
│  · 耗时：RRANGE / SAVE / SYNC → 投递池   │
└─────────────────┬────────────────────────┘
                  │ thrdpool_post (NONBLOCK)
                  ▼
┌──────────────────────────────────────────┐
│  threadpool (libthrd_pool.so)            │
│  · N Worker · 有界队列 · 背压 / 指标     │
└─────────────────┬────────────────────────┘
                  │ eventfd 唤醒
                  ▼
┌──────────────────────────────────────────┐
│  Reactor 主线程回包 (EPOLLOUT → send)    │
└─────────────────┬────────────────────────┘
                  ▼
         Array / RBTree / Hash 引擎
```

分层关系：

| 层 | 职责 |
|----|------|
| 网络层 | `epoll` 事件循环，仅主线程做 socket 收发 |
| 线程池层 | 有界任务队列 + Worker；通过 `eventfd` 通知主线程 |
| 协议 / 引擎层 | 文本命令解析；Array / RBTree / Hash 存储 |

---

## threadpool 核心特性

| 能力 | 说明 |
|------|------|
| 调度 | 默认 FIFO；可选 HIGH / NORMAL / LOW 三级优先级 |
| 背压 | `BLOCK` 等待空位；`NONBLOCK` 立即返回 `QUEUE_FULL` |
| 关闭 | `drain=1` 排空再退出；`drain=0` 丢弃 pending |
| 指标 | `queue_size` / `active_threads` / `tasks_completed` / `tasks_rejected` |
| 质量 | GTest（11/11）、ASan / Valgrind、并发压测保留 |

产出：`threadpool/libthrd_pool.so`

---

## kvstore 设计要点

| 命令类型 | 示例 | 执行位置 | 原因 |
|----------|------|----------|------|
| O(1) | SET / GET / HSET / HGET | **主线程** | 避免线程切换，降低延迟 |
| 耗时 | RRANGE / SAVE / SYNC | **线程池 Worker** | 不阻塞 epoll 主循环 |
| 其他 | DEL / MOD / RSET … | 主线程 | 同步路径 |

接入约定（业务侧配置，非库硬编码）：

- Worker 数：8  
- 队列容量：**4096**  
- 投递策略：`THRDPOOL_POST_NONBLOCK`  
- 队列满：回复 `BUSY`，`tasks_rejected++`  
- 压测期间约每 2s 向 stderr 打印队列指标  

连接关闭用 `conn->alive` + 完成队列做基本防护；fd 复用场景见 [Known Limitations](#known-limitations)。

---

## 编译与运行

依赖：Linux / WSL、`gcc`、`make`、`pthread`（GTest / Valgrind 可选）。

```bash
# 1) 编译线程池动态库
cd threadpool
make clean && make

# 2) 编译 kvstore（自动链接 ../threadpool）
cd ../kvstore
make clean && make

# 3) 启动服务（stderr 可见 [thrdpool] 指标）
./kvstore 2000
```

另开终端压测：

```bash
cd kvstore

# 压测 A：O(1) 混合（主线程路径，兼容原乒乓模式）
./bench 127.0.0.1 2000 8 10000 0

# 压测 A'：Pipeline（推荐 -P 在 8~32 梯度扫描）
./bench 127.0.0.1 2000 8 100000 0 -P 16

# 压测 B：耗时命令 SYNC（线程池路径，观察 queue/active）
./bench 127.0.0.1 2000 8 1000 3 -P 8
```

`bench` 输出含 QPS 与延迟分位（avg/min/max/P50/P95/P99）。

线程池自测（可选）：

```bash
cd threadpool
make gtest-deps && make test    # gtest + stress + memleak
make asan                       # AddressSanitizer
make valgrind                   # Valgrind（需已安装）
```

---

## 性能指标说明（请勿误读）

两类数字**分列**，请勿混用：

| 指标 | 含义 | 环境 / 备注 |
|------|------|-------------|
| 队列容量 **4096** | kvstore 接入时的业务配置 | 在 `reactor` 侧传入 `thrdpool_create`；不是线程池库写死的常量 |
| **~70 万 tasks/s** | **线程池空任务基准吞吐** | WSL2 / GCC / 约 4 Worker / 空任务微基准；**不是** KV 业务 QPS |
| **KV 业务 QPS** | 端到端 TCP + 协议 + 引擎 | 见下方约束条件与截图 |

**KV 业务 QPS（本机对照实验，非生产容量指标）：**  
本机 WSL2、回环、8 连接压测：乒乓约 **5.6 万 QPS**，`-P 16` 约 **39 万 QPS**（约 **7×**），用于验证减少 RTT/系统调用效果，非生产容量指标。

压测截图见 [`docs/bench/`](docs/bench/)（WSL2，8 线程 × 10 万，mode=0）：

| 文件 | 内容 | 实测 |
|------|------|------|
| [`mode0-pingpong.png`](docs/bench/mode0-pingpong.png) | `-P 1` 乒乓基线 | QPS ≈ **56,172** |
| [`mode0-pipeline.png`](docs/bench/mode0-pipeline.png) | `-P 16` Pipeline | QPS ≈ **391,198**（约 **7×**） |

**`-P 1` 乒乓基线：**

![乒乓基线 -P 1](docs/bench/mode0-pingpong.png)

**`-P 16` Pipeline：**

![Pipeline -P 16](docs/bench/mode0-pipeline.png)

---

## 仓库结构

```
.
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   └── bench/              # 压测截图（见上表）
├── threadpool/             # 可复用线程池库
│   ├── thrd_pool.h / .c
│   ├── memleak_test.c
│   ├── stress_test.c
│   ├── thrdpool_gtest.cc
│   └── README.md
├── kvstore/                # TCP KV + Reactor 集成原型
│   ├── reactor.c
│   ├── kvstore.c / .h
│   ├── bench.c
│   └── README.md
└── 项目总结.md             # 补充说明（可选阅读）
```

---

## 面试高频问题

1. **为什么 O(1) 命令不进线程池？**  
   线程切换与队列开销可能大于计算本身；留在主线程延迟更低。

2. **eventfd 做什么？**  
   Worker 完成后写 eventfd，epoll 唤醒主线程，把结果写入连接缓冲并 `send`；Worker 不做 socket I/O。

3. **背压如何做？**  
   接入侧使用 `NONBLOCK`；队列满返回 `BUSY`，并累计 `tasks_rejected`，避免 `post` 堵死 epoll 线程。

4. **drain=0 / drain=1 区别？**  
   `1`：尽量执行完已入队任务再退出；`0`：尽快停，丢弃 pending。

5. **如何避免连接关闭后的野指针？**  
   当前用 `conn->alive=0`；Worker 与完成队列处理前检查。fd 复用场景下的加固见 Known Limitations。

6. **70 万 tasks/s 和 KV 业务 QPS 是一回事吗？**  
   不是。前者是**线程池空任务基准吞吐**；后者是 TCP + 协议 + 引擎路径的端到端吞吐，且仅在本机回环对照条件下有意义。

7. **队列 4096 写在库里吗？**  
   否，是 kvstore 创建线程池时的参数，可按负载调大/调小。

---

## Known Limitations

- 压测基于 **WSL2 本机回环**，非生产网络环境。
- 存储引擎为简单 Hash/Array/RBTree；**无完整持久化语义、无主从复制、无引擎级并发锁**（`SAVE`/`SYNC` 仅为演示路径）。
- 当前为**学习 / 实习项目**，未经过生产环境长稳测试。
- 异步命令（线程池 Worker）与主线程 O(1) 命令**共享引擎**，存在**数据竞争**（演示模式）；并发写场景需加锁或改为单写者模型。
- 连接生命周期当前使用 `alive` 标志；**fd 复用**场景下计划引入 **generation** 机制，避免异步回包落到新连接。

---

## License

[MIT](LICENSE)
