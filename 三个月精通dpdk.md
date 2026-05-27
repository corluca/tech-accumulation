# 三个月精通 DPDK 完整学习路径

> 本文档提供一套完整、可实际执行的 DPDK 学习计划，从零基础到具备独立开发高性能网络应用的能力。

---

## 目录

- [前置条件](#前置条件)
- [第一阶段：基础筑基（第 1-4 周）](#第一阶段基础筑基第-1-4-周)
  - [第 1 周：环境搭建 + 核心概念](#第-1-周环境搭建--核心概念)
  - [第 2 周：内存与队列](#第-2-周内存与队列)
  - [第 3 周：收发包全流程](#第-3-周收发包全流程)
  - [第 4 周：多核编程 + 第一个完整项目](#第-4-周多核编程--第一个完整项目)
- [第二阶段：核心深入（第 5-8 周）](#第二阶段核心深入第-5-8-周)
  - [第 5 周：Flow Director 与包分类](#第-5-周flow-director-与包分类)
  - [第 6 周：零拷贝与性能优化](#第-6-周零拷贝与性能优化)
  - [第 7 周：协议栈实现（用户态）](#第-7-周协议栈实现用户态)
  - [第 8 周：QoS 与多队列高级主题](#第-8-周qos-与多队列高级主题)
- [第三阶段：实战进阶（第 9-12 周）](#第三阶段实战进阶第-9-12-周)
  - [第 9 周：VFIO 直通与 SR-IOV](#第-9-周vfio-直通与-sr-iov)
  - [第 10 周：高级项目 1 — 高性能防火墙](#第-10-周高级项目-1--高性能防火墙)
  - [第 11 周：高级项目 2 — 简易路由器](#第-11-周高级项目-2--简易路由器)
  - [第 12 周：性能调优 + 生产化](#第-12-周性能调优--生产化)
- [推荐学习资源](#推荐学习资源)
- [每周学习建议](#每周学习建议)

---

## 前置条件

在开始学习 DPDK 之前，请确认满足以下要求：

| 要求 | 最低标准 |
|------|----------|
| C 语言 | 熟练掌握指针、结构体、内存管理 |
| Linux 操作 | 熟悉命令行、编译、网络配置 |
| 计算机网络 | 理解 TCP/IP 协议栈、以太网帧 |
| 操作系统 | 了解用户态/内核态、中断、DMA |
| 硬件 | x86_64 服务器/虚拟机，至少 2 核，支持大页内存 |

---

## 第一阶段：基础筑基（第 1-4 周）

### 第 1 周：环境搭建 + 核心概念

#### Day 1-2：环境准备

以 Ubuntu 22.04 为例：

```bash
# 安装依赖
sudo apt update
sudo apt install -y build-essential python3 python3-pip ninja-build meson \
    libnuma-dev linux-headers-$(uname -r) pciutils

# 下载 DPDK（推荐 23.11 LTS 版本）
wget https://fast.dpdk.org/rel/dpdk-23.11.tar.xz
tar xf dpdk-23.11.tar.xz
cd dpdk-stable-23.11

# 编译安装
meson setup build
ninja -C build
sudo ninja -C build install
sudo ldconfig
```

#### Day 3-4：理解 DPDK 架构

阅读官方文档：`doc/guides/prog_guide/overview.rst`

**核心要点：**

- **轮询模式 (PMD)** vs 中断模式
- **大页内存 (Hugepages)** 原理
- **用户态驱动** 绕过内核的路径
- **EAL (Environment Abstraction Layer)** 的角色

**数据路径对比：**

```
传统路径：  网卡 → 内核驱动 → 协议栈 → Socket → 应用
DPDK路径：  网卡 → UIO/VFIO → 应用(用户态轮询)
```

**DPDK 核心组件关系图：**

```
+---------------------------------------------------------------+
|                        应用层                                  |
|   (L2/L3转发、防火墙、负载均衡、DPI 等)                        |
+---------------------------------------------------------------+
|                        库层                                    |
|  +-----------+  +-----------+  +-----------+  +-------------+ |
|  |   Ethdev  |  |   Mempool |  |    Ring   |  |    Mbuf     | |
|  +-----------+  +-----------+  +-----------+  +-------------+ |
|  +-----------+  +-----------+  +-----------+  +-------------+ |
|  |   Hash    |  |    LPM    |  |   Timer   |  |    KNI      | |
|  +-----------+  +-----------+  +-----------+  +-------------+ |
+---------------------------------------------------------------+
|                     EAL (环境抽象层)                            |
|  +------------------+  +------------------+  +---------------+ |
|  |   Memory Mgmt    |  |   Core Affinity  |  |  PCI/VFIO   | |
|  +------------------+  +------------------+  +---------------+ |
+---------------------------------------------------------------+
|              UIO / VFIO 驱动 (用户态驱动)                      |
+---------------------------------------------------------------+
|                        硬件                                    |
|           Intel/Mellanox/Broadcom 网卡                         |
+---------------------------------------------------------------+
```

#### Day 5-7：运行第一个示例

```bash
# 配置大页内存
echo 1024 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
sudo mkdir -p /mnt/huge
sudo mount -t hugetlbfs nodev /mnt/huge

# 绑定网卡到 DPDK 驱动
sudo modprobe uio
sudo insmod /path/to/igb_uio.ko  # 或使用 vfio-pci
sudo ./usertools/dpdk-devbind.py --bind=igb_uio 0000:03:00.0

# 运行 helloworld 示例
cd examples/helloworld
make
sudo ./build/helloworld -l 0-1 -n 4
```

**本周产出：** DPDK 环境跑通，能运行 hello world 和 l2fwd 示例

---

### 第 2 周：内存与队列

#### 核心模块学习

**1. 大页内存分配**

```c
struct rte_mempool *mbuf_pool = rte_pktmbuf_pool_create(
    "MBUF_POOL",       // 名称
    8192 - 1,          // 元素数量
    256,               // 缓存大小（Per-lcore cache）
    0,                 // 私有数据大小
    RTE_MBUF_DEFAULT_BUF_SIZE,  // 数据区大小
    rte_socket_id()    // NUMA 节点
);
```

**内存池结构图：**

```
+------------------+
|   Mempool        |
+------------------+
| Object 0 | Cache |  <-- Per-lcore cache (无锁访问)
| Object 1 |       |
| Object 2 |       |
| ...      |       |
+------------------+
|   Ring (Lock-free)|  <-- 多生产者/多消费者无锁队列
+------------------+
```

**2. Ring Buffer 无锁队列**

```c
// 创建 ring
struct rte_ring *ring = rte_ring_create(
    "MY_RING",         // 名称
    4096,              // 大小（必须是 2 的幂）
    rte_socket_id(),   // NUMA 节点
    RING_F_SP_ENQ | RING_F_SC_DEQ  // 单生产者/单消费者模式
);

// 生产者
rte_ring_enqueue(ring, obj);

// 消费者
void *obj;
rte_ring_dequeue(ring, &obj);
```

**Ring Buffer 工作原理：**

```
Producer                              Consumer
    |                                     |
    v                                     v
+---+---+---+---+---+---+---+---+       |
| 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |       |
+---+---+---+---+---+---+---+---+       |
    ^       ^                               ^
  head    tail                            dequeue
  (原子操作 CAS)                        (原子操作 CAS)
```

#### 本周练习任务

1. 写一个程序，从 mempool 分配 1000 个 mbuf，填充数据，再释放
2. 用 ring buffer 实现两个 lcore 间的生产者-消费者模型
3. 观察 Per-lcore cache 对性能的影响

---

### 第 3 周：收发包全流程

#### 核心 API 掌握

**1. 端口初始化**

```c
static int port_init(uint16_t port, struct rte_mempool *mbuf_pool) {
    struct rte_eth_conf port_conf = {0};
    const uint16_t rx_rings = 1, tx_rings = 1;
    uint16_t nb_rxd = 1024, nb_txd = 1024;

    // 配置端口
    rte_eth_dev_configure(port, rx_rings, tx_rings, &port_conf);

    // 设置接收队列
    rte_eth_rx_queue_setup(port, 0, nb_rxd,
        rte_eth_dev_socket_id(port), NULL, mbuf_pool);

    // 设置发送队列
    rte_eth_tx_queue_setup(port, 0, nb_txd,
        rte_eth_dev_socket_id(port), NULL);

    // 启动端口
    rte_eth_dev_start(port);

    // 开启混杂模式
    rte_eth_promiscuous_enable(port);

    return 0;
}
```

**2. 主收发循环**

```c
#define BURST_SIZE 32

static void lcore_main(void) {
    struct rte_mbuf *bufs[BURST_SIZE];
    uint16_t port = 0;

    while (1) {
        // 批量收包
        const uint16_t nb_rx = rte_eth_rx_burst(port, 0, bufs, BURST_SIZE);
        if (nb_rx == 0) continue;

        // 处理每个包
        for (int i = 0; i < nb_rx; i++) {
            process_packet(bufs[i]);
        }

        // 批量发包
        const uint16_t nb_tx = rte_eth_tx_burst(port, 0, bufs, nb_rx);

        // 释放未发送的包
        if (unlikely(nb_tx < nb_rx)) {
            for (uint16_t i = nb_tx; i < nb_rx; i++)
                rte_pktmbuf_free(bufs[i]);
        }
    }
}
```

**收发包数据流：**

```
                    Rx Ring                         Tx Ring
NIC HW  ──→  ┌────────────┐  ──→  PMD  ──→  ┌────────────┐  ──→  NIC HW
              │  HW Queue  │      (poll)      │  HW Queue  │
              └────────────┘                  └────────────┘
                   ↑                               ↑
              rte_eth_rx_burst()            rte_eth_tx_burst()
```

**Mbuf 结构详解：**

```
+---------------------------+
|  rte_mbuf 元数据 (128B)   |
|  +---------------------+  |
|  | buf_addr ─────────────────→ 数据区起始地址
|  | buf_len              |  |
|  | data_off             |  |
|  | pkt_len / data_len   |  |
|  | refcnt               |  |
|  | nb_segs              |  |
|  | ol_flags             |  |
|  +---------------------+  |
+---------------------------+
|  Headroom (128B)          |
+---------------------------+ ← data_off 指向这里
|  Packet Data              |
|  (RTE_MBUF_DEFAULT_BUF_SIZE - 128)
+---------------------------+
|  Tailroom                 |
+---------------------------+
```

#### 本周练习

改造 l2fwd 示例，加入简单的包计数统计，每隔 1 秒打印收发包数量和速率。

---

### 第 4 周：多核编程 + 第一个完整项目

#### 多核启动机制

```c
// EAL 启动参数与 lcore 绑定
// ./app -l 0,2-4 -n 4 -- -p 0xf
// 含义：lcore 0 为 master，lcore 2-4 为 worker

// worker 函数
static int lcore_worker(void *arg) {
    uint16_t lcore_id = rte_lcore_id();
    printf("Worker on lcore %u\n", lcore_id);

    while (!force_quit) {
        // 处理逻辑
        process_packets(lcore_id);
    }
    return 0;
}

// 启动所有 worker
RTE_LCORE_FOREACH_WORKER(lcore) {
    rte_eal_remote_launch(lcore_worker, NULL, lcore);
}

// 等待所有 worker 结束
rte_eal_mp_wait_lcore();
```

**多核架构模式：**

```
模式一：Run-to-Completion（运行至完成）
+--------+     +--------+     +--------+
| Lcore 0|     | Lcore 1|     | Lcore 2|
| Rx+Tx  |     | Rx+Tx  |     | Rx+Tx  |
| 处理   |     | 处理   |     | 处理   |
+--------+     +--------+     +--------+
   Port 0         Port 0         Port 0
（每个核独立完成收包→处理→发包的全流程）

模式二：Pipeline（流水线）
+--------+     +--------+     +--------+
| Lcore 0|     | Lcore 1|     | Lcore 2|
| Rx     |────→| 处理   |────→| Tx     |
+--------+     +--------+     +--------+
  Ring 0→1       Ring 1→2
（每个核只负责一个阶段，通过 ring 传递）
```

#### 第一个完整项目：L2 转发器（增强版）

**功能要求：**

1. 支持多端口（至少 2 个）
2. 基于 MAC 地址的简单转发
3. 实时统计：PPS（每秒包数）、BPS（每秒字节数）、丢包率
4. 支持优雅退出（SIGINT 信号处理）

**代码框架：**

```c
#include <rte_eal.h>
#include <rte_ethdev.h>
#include <rte_mbuf.h>
#include <signal.h>

static volatile bool force_quit = false;

static void signal_handler(int signum) {
    if (signum == SIGINT || signum == SIGTERM) {
        force_quit = true;
    }
}

// 统计结构
struct port_stats {
    uint64_t rx_packets;
    uint64_t tx_packets;
    uint64_t rx_bytes;
    uint64_t tx_bytes;
    uint64_t rx_dropped;
} __rte_cache_aligned;

static struct port_stats stats[RTE_MAX_ETHPORTS];

// 包处理函数
static void process_packet(struct rte_mbuf *m, uint16_t port_in) {
    struct rte_ether_hdr *eth = rte_pktmbuf_mtod(m, struct rte_ether_hdr *);

    // 简单 L2 转发：从另一个端口发出
    uint16_t port_out = (port_in == 0) ? 1 : 0;

    // 发送
    uint16_t nb_tx = rte_eth_tx_burst(port_out, 0, &m, 1);
    if (nb_tx == 0) {
        rte_pktmbuf_free(m);
        stats[port_in].rx_dropped++;
    } else {
        stats[port_in].tx_packets++;
        stats[port_in].tx_bytes += rte_pktmbuf_pkt_len(m);
    }
}

// 主处理循环
static void lcore_main(void) {
    struct rte_mbuf *bufs[BURST_SIZE];
    uint16_t nb_ports = rte_eth_dev_count_avail();

    while (!force_quit) {
        for (uint16_t port = 0; port < nb_ports; port++) {
            const uint16_t nb_rx = rte_eth_rx_burst(port, 0, bufs, BURST_SIZE);

            if (nb_rx == 0) continue;

            stats[port].rx_packets += nb_rx;
            for (int i = 0; i < nb_rx; i++) {
                stats[port].rx_bytes += rte_pktmbuf_pkt_len(bufs[i]);
                process_packet(bufs[i], port);
            }
        }
    }
}

// 定时打印统计
static void print_stats(void) {
    printf("\n%-8s %-12s %-12s %-12s %-12s\n",
           "Port", "RX Pkts", "TX Pkts", "RX Bytes", "Dropped");
    printf("--------------------------------------------------------\n");

    for (int i = 0; i < RTE_MAX_ETHPORTS; i++) {
        if (stats[i].rx_packets > 0) {
            printf("%-8d %-12lu %-12lu %-12lu %-12lu\n",
                   i, stats[i].rx_packets, stats[i].tx_packets,
                   stats[i].rx_bytes, stats[i].rx_dropped);
        }
    }
}

int main(int argc, char *argv[]) {
    // EAL 初始化
    rte_eal_init(argc, argv);

    // 信号处理
    signal(SIGINT, signal_handler);
    signal(SIGTERM, signal_handler);

    // 初始化端口
    uint16_t nb_ports = rte_eth_dev_count_avail();
    struct rte_mempool *mbuf_pool = rte_pktmbuf_pool_create(
        "MBUF_POOL", 8192, 256, 0, RTE_MBUF_DEFAULT_BUF_SIZE, rte_socket_id());

    for (uint16_t port = 0; port < nb_ports; port++)
        port_init(port, mbuf_pool);

    // 启动 worker
    rte_eal_mp_remote_launch((lcore_function_t *)lcore_main, NULL, CALL_MAIN);

    // 主循环：打印统计
    while (!force_quit) {
        sleep(1);
        print_stats();
    }

    // 清理
    rte_eal_mp_wait_lcore();
    RTE_ETH_FOREACH_DEV(port) {
        rte_eth_dev_stop(port);
        rte_eth_dev_close(port);
    }
    rte_eal_cleanup();

    return 0;
}
```

---

## 第二阶段：核心深入（第 5-8 周）

### 第 5 周：Flow Director 与包分类

#### 流规则 API (RTE_FLOW)

```c
// 创建流规则：将特定流导向指定队列
static int create_flow_rule(uint16_t port, uint16_t queue) {
    struct rte_flow_error error;
    struct rte_flow_attr attr = { .ingress = 1 };

    // 匹配模式：IPv4 + TCP
    struct rte_flow_item pattern[] = {
        {
            .type = RTE_FLOW_ITEM_TYPE_IPV4,
            .spec = &(struct rte_flow_item_ipv4){
                .hdr.dst_addr = rte_be_to_cpu_32(0x0A000001),
            },
            .mask = &(struct rte_flow_item_ipv4){
                .hdr.dst_addr = 0xFFFFFFFF,
            },
        },
        {
            .type = RTE_FLOW_ITEM_TYPE_TCP,
            .spec = &(struct rte_flow_item_tcp){
                .hdr.dst_port = rte_be_to_cpu_16(80),
            },
            .mask = &(struct rte_flow_item_tcp){
                .hdr.dst_port = 0xFFFF,
            },
        },
        { .type = RTE_FLOW_ITEM_TYPE_END },
    };

    // 动作：导向指定队列
    struct rte_flow_action action[] = {
        {
            .type = RTE_FLOW_ACTION_TYPE_QUEUE,
            .conf = &(struct rte_flow_action_queue){ .index = queue },
        },
        { .type = RTE_FLOW_ACTION_TYPE_END },
    };

    return rte_flow_create(port, &attr, pattern, action, &error) ? 0 : -1;
}
```

#### RSS（Receive Side Scaling）

```
RSS 原理：
                    +------------------+
                    |   RSS Hash Key   |
                    +------------------+
                           |
    +----------+     +-----v------+     +----------+
    | Packet   |----→| Toeplitz   |----→| Queue ID |
    | Header   |     | Hash       |     | Selection|
    +----------+     +------------+     +----------+
         |                                    |
    src_ip, dst_ip                    hash % nb_queues
    src_port, dst_port
```

#### 本周练习

1. 配置 RSS，观察流量如何分配到不同队列
2. 创建流规则，将 HTTP 流量导向专用队列
3. 测试多队列并行收包的性能

---

### 第 6 周：零拷贝与性能优化

#### 优化技术详解

**1. 避免 mbuf 拷贝**

```c
// ❌ 错误：不必要的内存拷贝
memcpy(new_buf->buf_addr, old_buf->buf_addr, len);

// ✅ 正确：引用计数 + 直接传递指针
rte_pktmbuf_refcnt_update(old_buf, 1);
```

**2. 批处理优化**

```c
// ✅ 批量处理
rte_eth_tx_burst(port, 0, bufs, nb_rx);
```

**3. 预取优化**

```c
#define PREFETCH_OFFSET 4

for (int i = 0; i < nb_rx; i++) {
    if (i + PREFETCH_OFFSET < nb_rx)
        rte_prefetch0(rte_pktmbuf_mtod(bufs[i + PREFETCH_OFFSET], void *));
    process_packet(bufs[i]);
}
```

#### 性能优化清单

| 优化项 | 方法 | 预期收益 |
|--------|------|----------|
| 批处理 | 收发包使用 burst (32-64) | 3-5x |
| 预取 | `rte_prefetch0` | 10-20% |
| 内存对齐 | `__rte_cache_aligned` | 避免 false sharing |
| NUMA 亲和 | `rte_socket_id()` 本地分配 | 30-50% |
| 编译优化 | `-O3 -march=native` | 20-30% |

---

### 第 7 周：协议栈实现（用户态）

#### ARP 处理

```c
static void handle_arp(struct rte_mbuf *m, uint16_t port) {
    struct rte_ether_hdr *eth = rte_pktmbuf_mtod(m, struct rte_ether_hdr *);
    struct rte_arp_hdr *arp = (struct rte_arp_hdr *)(eth + 1);

    if (arp->arp_opcode != rte_cpu_to_be_16(RTE_ARP_OP_REQUEST))
        return;

    if (arp->arp_data.arp_tip != my_ip)
        return;

    // 构造 ARP Reply
    arp->arp_opcode = rte_cpu_to_be_16(RTE_ARP_OP_REPLY);
    // ... 交换 MAC/IP 地址

    rte_eth_tx_burst(port, 0, &m, 1);
}
```

#### 本周目标

实现 ARP + ICMP 响应，能从外部主机 ping 通 DPDK 程序。

---

### 第 8 周：QoS 与多队列高级主题

#### 流量限速（Token Bucket）

```c
struct token_bucket {
    uint64_t tokens;
    uint64_t max_tokens;
    uint64_t rate;
    uint64_t last_update;
};

static bool token_bucket_check(struct token_bucket *tb, uint64_t pkt_len) {
    uint64_t now = rte_get_tsc_cycles();
    tb->tokens += (now - tb->last_update) * tb->rate / rte_get_tsc_hz();
    if (tb->tokens > tb->max_tokens)
        tb->tokens = tb->max_tokens;

    if (tb->tokens >= pkt_len) {
        tb->tokens -= pkt_len;
        tb->last_update = now;
        return true;
    }
    return false;
}
```

---

## 第三阶段：实战进阶（第 9-12 周）

### 第 9 周：VFIO 直通与 SR-IOV

```bash
# VFIO 绑定（生产环境推荐）
sudo modprobe vfio-pci
sudo ./usertools/dpdk-devbind.py --bind=vfio-pci 0000:03:00.0

# SR-IOV 配置
echo 4 > /sys/class/net/ens3/device/sriov_numvfs
```

| 特性 | UIO | VFIO |
|------|-----|------|
| 安全性 | 低 | 高（IOMMU 保护） |
| 生产环境 | 不推荐 | 推荐 |

---

### 第 10 周：高级项目 1 — 高性能防火墙

#### 架构设计

```
                    +-------------------------+
                    |      Rule Manager       |
                    |    (控制平面 - lcore 0)  |
                    +------------+------------+
                                 |
    +----------+       +--------v--------+       +----------+
    | NIC Rx   |------>|   Classifier    |------>| NIC Tx   |
    +----------+       +-----------------+       +----------+
```

#### 核心数据结构

```c
struct flow_entry {
    uint32_t src_ip;
    uint32_t dst_ip;
    uint16_t src_port;
    uint16_t dst_port;
    uint8_t  proto;
    uint8_t  state;         // NEW, ESTABLISHED, FIN_WAIT
    uint64_t packets;
    uint64_t bytes;
} __rte_cache_aligned;
```

---

### 第 11 周：高级项目 2 — 简易路由器

#### LPM 路由查找

```c
#include <rte_lpm.h>

struct rte_lpm *lpm = rte_lpm_create("route_table", rte_socket_id(), &config);

// 添加路由
rte_lpm_add(lpm, 0x0A000000, 24, 1);  // 10.0.0.0/24

// 查找
uint32_t next_hop;
if (rte_lpm_lookup(lpm, dst_ip, &next_hop) == 0) {
    forward_packet(m, next_hop);
}
```

---

### 第 12 周：性能调优 + 生产化

#### 生产化检查清单

```
□ NUMA 亲和性配置
□ 大页内存预留（grub: hugepages=1024）
□ CPU 隔离（isolcpus=2-7）
□ 关闭 irqbalance
□ 编译优化（-O3 -march=native）
□ 使用 VFIO 代替 UIO
□ 优雅退出与信号处理
□ 日志与监控集成
```

---

## 推荐学习资源

| 资源 | 链接 |
|------|------|
| DPDK Programmer's Guide | https://doc.dpdk.org/guides/prog_guide/ |
| DPDK API Reference | https://doc.dpdk.org/api/ |
| DPDK Examples | https://github.com/DPDK/dpdk/tree/main/examples |

### 开源参考项目

```bash
# 官方示例
examples/l2fwd/          # L2 转发入门
examples/skeleton/       # 最小框架

# 成熟项目
# VPP - 思科开源转发平面
# OVS-DPDK - Open vSwitch DPDK 加速版
# F-Stack - 用户态协议栈
```

---

## 每周检查点

**第 1 周：** DPDK 环境跑通，能运行 l2fwd
**第 4 周：** 能编写多核程序，完成 L2 转发器
**第 8 周：** 掌握流规则和性能优化
**第 12 周：** 能独立开发高性能网络应用

---

> **最后提醒：** DPDK 学习曲线较陡，坚持动手实践，多看官方示例代码。三个月后，你将具备开发高性能网络应用的核心能力。
