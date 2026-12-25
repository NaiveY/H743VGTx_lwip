# STM32H743 以太网时间同步与触发系统功能文档 - AI Generated

## 项目概述

本项目基于STM32H743微控制器实现了一个精确的时间同步与触发系统，主要应用于需要高精度时间同步的场景，如多传感器同步采集、相机触发等。

## 核心功能模块

### 1. PTP/gPTP 时间同步协议 (commit: 74e75d5, 2e2d5d3, da66a1e)

**功能描述：**
- 实现了完整的PTP (Precision Time Protocol) / gPTP (generalized Precision Time Protocol) 协议栈
- 支持IEEE 1588精确时间协议，可实现亚微秒级的时间同步精度
- 支持Slave模式，能够与网络中的Master时钟源进行同步

**关键实现：**
- 添加了完整的PTP协议栈代码，包含：
  - 协议核心逻辑 (`ptpd.c`, `protocol.c`)
  - 时间运算和伺服算法 (`arith.c`, `servo.c`)
  - 最佳主时钟算法 (`bmc.c`)
  - 网络通信层 (`net.c`, `msg.c`)
  - 系统时间接口 (`sys_time.c`)
  - gPTP扩展支持 (`gptp.c`)
- 直接操作硬件时间戳，不依赖HAL库的时间戳功能
- 启用LWIP的PTP RX接收功能，支持PTP报文的硬件时间戳
- 修复了gPTP L2层的内存释放问题，提高了系统稳定性
- 在以太网驱动中增加了PTP相关配置和时间戳处理

**配置参数：**
- 通过`lwipopts.h`配置LWIP的PTP支持
- ETH外设配置支持硬件时间戳

---

### 2. 硬件触发输出系统 (commit: f992818, 2f84e40)

**功能描述：**
- 实现了基于PTP同步时间的精确硬件触发输出
- 支持周期性触发信号生成
- 触发时序与PTP时钟严格对齐，确保多设备间的触发同步

**关键实现：**
- 新增了`StartTriggerTask`任务，专门处理触发信号生成
- 触发逻辑基于PTP时钟的纳秒级时间进行计算
- 使用GPIO输出触发信号 (TRG_1引脚)
- 触发周期可配置，默认实现了8分频的触发模式
- 重构触发任务，使其与PTP定时器对齐，确保时间精度

**触发算法：**
```c
// 基于PTP时间计算触发相位
int trigger_us = trigger_time.nanoseconds / 1000;
int period = 1000000 / 125; // 125Hz周期
int phase = trigger_us % period;
int cycles = trigger_us / period;
int trigger_cycle = cycles + (phase > period / 2);
// 每8个周期触发一次
if (trigger_cycle % 8 == 0) {
    HAL_GPIO_WritePin(TRG_1_GPIO_Port, TRG_1_Pin, GPIO_PIN_SET);
}
```

---

### 3. UDP网络通信模块 (commit: 7c79bbe, 1264f60, 5d9caa1)

**功能描述：**
- 实现了UDP数据收发功能
- 支持命令接收和数据回传
- 优化了UDP发送性能，减少内存分配开销

**关键实现：**
- 创建了`udp_conn.c/h`模块，封装UDP通信接口
- 实现了UDP发送函数：`do_udp_send()`
- 实现了UDP接收注册机制，支持多个接收回调函数
- 优化UDP发送：使用预分配的pbuf缓冲区，避免频繁的内存分配（PBUF_REF方式）
- 发送缓冲区大小：1500字节

**API接口：**
```c
void udp_conn_init();  // 初始化UDP连接模块
ip_addr_t create_ip_addr(u32_t a, u32_t b, u32_t c, u32_t d);  // 创建IP地址
struct udp_pcb* create_udp_send(u16_t local_port);  // 创建UDP发送PCB
struct udp_pcb* create_udp_recv(...);  // 创建UDP接收PCB
void do_udp_send(...);  // 发送UDP数据
```

---

### 4. 命令控制系统 (commit: c28fa2d, 493af6d)

**功能描述：**
- 通过UDP接收PC端发送的控制命令
- 支持IP配置等命令
- 触发事件消息发送功能

**关键实现：**
- 实现了`pc_cmd_recv_udp()`函数处理接收到的命令
- 添加了`handle_cmd_recv()`函数解析和执行命令
- 实现了`trigger_packet()`函数，在触发事件发生时通过UDP发送消息
- 触发消息格式：`"trigger <sensor_name> <seconds> <nanoseconds>\n"`
- 默认监听端口：5001
- 默认发送端口：5004
- 使用广播地址：192.168.1.255

**命令示例：**
```c
// 触发消息发送
trigger_packet("cameras", seconds, nanoseconds);
// 输出格式："trigger cameras 1234567 890123456\n"
```

---

### 5. Flash配置存储模块 (commit: c853340)

**功能描述：**
- 实现了配置参数在Flash中的非易失性存储
- 支持配置的读取、写入和校验
- 使用CRC16校验确保数据完整性

**关键实现：**
- 新增CRC外设支持（CRC16，生成多项式：X15+X2+X0）
- 实现了`config.c/h`模块
- Flash存储地址：0x8100000（Bank1 Sector0）
- 配置结构体包含版本号和CRC校验
- 支持配置项：本地IP地址等

**配置数据结构：**
```c
struct flash_config_t {
    uint8_t version;      // 配置版本号
    uint32_t local_ip;    // 本地IP地址
    uint16_t crc_16;      // CRC16校验值
};
```

**API接口：**
```c
void init_config();                                   // 初始化配置
void save_flash_config(struct flash_config_t* cfg);  // 保存配置到Flash
void read_flash_config(struct flash_config_t* cfg);  // 从Flash读取配置
```

---

### 6. USB虚拟串口调试 (commit: 82fdacf, a049550)

**功能描述：**
- 通过USB CDC虚拟串口输出调试信息
- 支持printf风格的格式化输出

**关键实现：**
- 实现了`usb_printf()`函数
- 修复了USB传输的缓冲区管理问题
- 支持异步输出，不阻塞主程序

---

### 7. PTP状态LED指示 (commit: a3cb235)

**功能描述：**
- 通过LED2指示PTP同步状态
- 便于直观判断系统是否已完成时间同步

**关键实现：**
- 检测PTP状态为SLAVE时，LED2闪烁
- PTP未同步时，LED2熄灭

```c
if (ptpClock.portDS.portState == PTP_SLAVE){
    HAL_GPIO_TogglePin(LED2_GPIO_Port, LED2_Pin);
} else {
    HAL_GPIO_WritePin(LED2_GPIO_Port, LED2_Pin, GPIO_PIN_RESET);
}
```

---

### 8. 项目构建系统升级 (commit: 3370081, a2eb105)

**功能描述：**
- 升级到STM32CubeMX 6.14版本
- 优化CMake构建配置

**主要变更：**
- 更新HAL库配置
- 调整CMake链接库结构
- 添加新的链接器脚本支持

---

## 系统架构

### FreeRTOS任务划分

1. **defaultTask** - 主任务
   - 初始化UDP连接
   - 运行PTP协议栈
   - LED状态指示
   - 优先级：Normal

2. **adcTask** - ADC采集任务
   - 读取温度等模拟量
   - 优先级：Normal

3. **TriggerTask** - 触发任务
   - 生成同步触发信号
   - 基于PTP时间计算触发时刻
   - 优先级：Normal

### 网络通信架构

- **协议栈：** LWIP
- **物理接口：** 以太网 (RMII模式)
- **PHY芯片：** LAN8742
- **支持协议：**
  - PTP/gPTP (Layer 2)
  - UDP/IP
  - ICMP

### 时间系统

- **硬件时钟：** ETH外设的硬件时间戳单元
- **软件时钟：** PTP协议栈维护的系统时间
- **同步精度：** 理论可达亚微秒级

---

## 硬件配置

### GPIO配置
- **TRG_1 (PB0):** 触发输出引脚
- **LED1:** 系统运行指示
- **LED2:** PTP同步状态指示

### 外设配置
- **ETH:** RMII模式，支持硬件时间戳
- **USB_OTG_HS:** 虚拟串口调试
- **ADC3:** 温度传感器采集
- **CRC:** CRC16校验
- **TIM6:** 系统Tick定时器

### 内存配置
- **FLASH:** 1MB (0x08000000 - 0x080FFFFF, 0x08100000 - 0x081FFFFF)
- **DTCMRAM:** 128KB (0x20000000)
- **RAM:** 512KB (0x24000000)
- **RAM_D2:** 288KB (0x30000000) - 用于LWIP DMA缓冲区
- **RAM_D3:** 64KB (0x38000000)

---

## 应用场景

1. **多相机同步采集系统**
   - 利用PTP实现多个相机的时间同步
   - 通过触发信号实现同步曝光
   - 触发时间信息通过UDP回传给主控

2. **分布式传感器网络**
   - 多个传感器节点通过PTP同步时间
   - 精确的时间戳记录
   - 便于后期数据融合

3. **精确定时控制系统**
   - 基于网络的精确定时
   - 适用于需要多设备协同的场景

---

## 技术特点

1. **高精度时间同步**
   - 硬件时间戳支持
   - gPTP协议栈
   - 亚微秒级同步精度

2. **可靠的存储机制**
   - Flash非易失性存储
   - CRC校验保护
   - 版本管理

3. **灵活的网络通信**
   - UDP命令控制
   - 实时状态反馈
   - 高效的内存管理

4. **实时操作系统**
   - FreeRTOS任务调度
   - 确保系统响应性
   - 多任务并行处理

5. **便捷的调试接口**
   - USB虚拟串口
   - LED状态指示
   - 网络调试支持

---

## 开发工具链

- **IDE:** VS Code + CMake
- **编译器:** GCC ARM Embedded
- **配置工具:** STM32CubeMX 6.14
- **调试工具:** ST-Link (SWD接口)
- **Flash工具:** STM32_Programmer_CLI

---

## 编译与烧录

### 编译
```bash
cmake --build build/Release
```

### 烧录
```bash
# 使用Task运行
# Task: "CubeProg: Flash project (SWD)"
# 或
# Task: "Build + Flash"
```

---

## 版本历史

| 提交ID | 日期 | 功能描述 |
|--------|------|----------|
| 493af6d | 2025-04-24 | 发送触发消息 |
| a3cb235 | 2025-04-14 | PTP状态指示 |
| 2f84e40 | 2025-04-07 | 重构触发任务，与PTP定时器对齐 |
| c28fa2d | 2025-03-26 | IP配置功能 |
| c853340 | 2025-03-19 | 添加CRC和Flash配置存储 |
| 5d9caa1 | 2025-03-13 | 优化UDP发送，避免内存分配 |
| 3370081 | 2025-03-11 | 升级到CubeMX 6.14 |
| a2eb105 | 2025-03-11 | 升级到CubeMX 6.14 |
| 1264f60 | 2025-03-11 | 更新UDP连接 |
| 7c79bbe | 2025-03-10 | 添加UDP发送功能 |
| f992818 | 2025-03-08 | 添加触发功能 |
| 2e2d5d3 | 2025-03-08 | 修复gPTP L2内存释放问题 |
| da66a1e | 2025-01-16 | 启用LWIP PTP RX |
| 82fdacf | 2025-01-16 | 修复USB printf |
| 74e75d5 | 2025-01-16 | PTP不使用HAL时间戳 |
| a049550 | 2025-01-15 | USB printf修复 |

---

## 未来扩展方向

1. **配置界面**
   - Web配置界面
   - 参数动态调整

2. **更多触发模式**
   - 支持外部触发输入
   - 可配置的触发频率和相位

3. **数据记录**
   - SD卡数据存储
   - 时间戳日志

4. **多主机支持**
   - PTP Master模式
   - 主备切换

---

## 技术支持

- 开发者：cxnaive
- 邮箱：1012033254@qq.com
- 基于：STM32H743VGTx微控制器
