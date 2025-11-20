# openTCS 项目架构分析文档

> 分析日期：2025-11-20
> 项目版本：7.1.0
> 分析目标：理解 openTCS 在 ERP → WMS → WES → RCS → AGV 业务链条中的角色和实现

---

## 目录

1. [项目概述](#一项目概述)
2. [业务链条定位](#二业务链条定位)
3. [系统架构总览](#三系统架构总览)
4. [模块详细分析](#四模块详细分析)
5. [核心业务流程](#五核心业务流程)
6. [与上游系统集成](#六与上游系统集成)
7. [调度算法分析](#七调度算法分析)
8. [路径规划系统](#八路径规划系统)
9. [与下游AGV交互](#九与下游agv交互)
10. [关键文件位置速查](#十关键文件位置速查)
11. [技术栈](#十一技术栈)

---

## 一、项目概述

### 1.1 基本信息

| 项目 | 说明 |
|------|------|
| 项目名称 | openTCS (open Transportation Control System) |
| 版本 | 7.1.0 |
| 维护方 | Fraunhofer Institute for Material Flow and Logistics |
| 许可证 | MIT (源代码), CC-BY-4.0 (文档) |
| 构建工具 | Gradle |
| Java 版本 | Java 21 |

### 1.2 项目简介

openTCS 是用于控制自动导引车 (AGV) 和移动机器人的开放式平台。它提供了：
- 基础的数据结构和算法（路由、调度、分配）
- 可插拔的车辆驱动程序接口（通信适配器）
- REST API 和 RMI 远程调用接口
- 图形化操作界面

### 1.3 模块统计

| 统计项 | 数量 |
|--------|------|
| 子模块数量 | 19 个 |
| Java 源文件 | 1,244 个 |
| REST API 端点 | 46+ 个 |
| 核心服务接口 | 10+ 个 |

---

## 二、业务链条定位

### 2.1 完整业务链条

```
┌─────────┐     ┌─────────┐     ┌─────────┐     ┌──────────────┐     ┌─────────┐
│   ERP   │ ──> │   WMS   │ ──> │   WES   │ ──> │   openTCS    │ ──> │   AGV   │
│ 业务系统 │     │仓库管理 │     │仓库执行 │     │  (RCS角色)   │     │ 车机系统 │
└─────────┘     └─────────┘     └─────────┘     └──────────────┘     └─────────┘
  收发货指令      分解任务       进出指令       调度/路径/执行      物理执行
```

### 2.2 openTCS 角色定位

**openTCS 扮演 RCS (Robot Control System) 角色**，核心职责：

| 职责 | 说明 |
|------|------|
| 接收订单 | 从 WES/WMS 接收运输订单 (TransportOrder) |
| 任务调度 | 将订单分配给合适的车辆 |
| 路径规划 | 计算最优行驶路线 |
| 车队管理 | 管理多台 AGV 的状态和任务 |
| 资源调度 | 防止路径冲突和资源竞争 |
| 状态反馈 | 向上游系统报告执行状态 |

### 2.3 系统边界

```
上游边界（接收）：
├── REST API: POST /v1/transportorders
├── RMI: RemoteKernelServicePortal
└── SSE: GET /v1/sse (状态推送)

下游边界（控制）：
├── VehicleCommAdapter（车辆通信适配器）
└── 自定义协议（TCP/HTTP/串口等）
```

---

## 三、系统架构总览

### 3.1 分层架构

```
┌─────────────────────────────────────────────────────────────┐
│                      应用层 (Applications)                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐   │
│  │OperationsDesk│  │ ModelEditor  │  │KernelControlCenter│  │
│  │  (操作平台)   │  │ (模型编辑器) │  │   (控制中心)      │   │
│  └──────────────┘  └──────────────┘  └──────────────────┘   │
├─────────────────────────────────────────────────────────────┤
│                      接口层 (API Extensions)                 │
│  ┌────────────────────────┐  ┌────────────────────────┐     │
│  │  HTTP Services (REST)  │  │   RMI Services         │     │
│  │  46+ API Endpoints     │  │   10+ Remote Interfaces│     │
│  └────────────────────────┘  └────────────────────────┘     │
├─────────────────────────────────────────────────────────────┤
│                      核心层 (Kernel)                         │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐     │
│  │Dispatcher│  │  Router  │  │ Scheduler│  │ Services │     │
│  │  (调度)  │  │  (路由)  │  │ (资源)   │  │  (服务)  │     │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘     │
├─────────────────────────────────────────────────────────────┤
│                      策略层 (Strategies)                     │
│  ┌────────────────────────────────────────────────────┐     │
│  │  DefaultDispatcher, DefaultRouter, DefaultScheduler│     │
│  │  优先级策略、路由算法、分配算法                      │     │
│  └────────────────────────────────────────────────────┘     │
├─────────────────────────────────────────────────────────────┤
│                      适配层 (Adapters)                       │
│  ┌────────────────────────────────────────────────────┐     │
│  │  VehicleCommAdapter, PeripheralCommAdapter         │     │
│  │  车辆通信、外围设备通信                              │     │
│  └────────────────────────────────────────────────────┘     │
├─────────────────────────────────────────────────────────────┤
│                      基础层 (API Base)                       │
│  ┌────────────────────────────────────────────────────┐     │
│  │  数据模型、接口定义、传输对象                        │     │
│  │  254 个核心类                                       │     │
│  └────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### 3.2 模块职责表

| 模块 | 职责 | Java 文件数 |
|------|------|-------------|
| opentcs-api-base | 核心 API、接口定义、数据模型 | 254 |
| opentcs-api-injection | Guice 依赖注入集成 | 8 |
| opentcs-common | 通用工具类、持久化 | 73 |
| opentcs-kernel | 内核实现、服务管理 | 89 |
| opentcs-kernel-extension-http-services | REST API 服务 | 99 |
| opentcs-kernel-extension-rmi-services | RMI 远程服务 | 21 |
| opentcs-strategies-default | 默认调度/路由策略 | 151 |
| opentcs-commadapter-loopback | 虚拟车辆适配器（测试） | 27 |
| opentcs-operationsdesk | 操作平台 GUI | 121 |
| opentcs-modeleditor | 模型编辑器 GUI | 92 |
| opentcs-kernelcontrolcenter | 内核控制中心 GUI | 29 |

---

## 四、模块详细分析

### 4.1 opentcs-api-base（核心 API）

**包结构：**

```
org.opentcs/
├── access/                    # 访问层接口
│   ├── Kernel.java           # 内核主接口
│   ├── KernelServicePortal.java
│   ├── to/                   # 传输对象 (Transfer Objects)
│   │   ├── order/           # 订单 TO
│   │   ├── model/           # 模型 TO
│   │   └── peripherals/     # 外围设备 TO
│   └── rmi/                  # RMI 相关
├── components/
│   └── kernel/
│       ├── Dispatcher.java   # 调度器接口
│       ├── Router.java       # 路由器接口
│       ├── Scheduler.java    # 资源调度器接口
│       └── services/         # 内核服务接口
│           ├── TransportOrderService.java
│           ├── VehicleService.java
│           ├── PlantModelService.java
│           └── ...
├── data/
│   ├── model/               # 模型数据
│   │   ├── Point.java      # 点
│   │   ├── Path.java       # 路径
│   │   ├── Location.java   # 位置
│   │   ├── Vehicle.java    # 车辆
│   │   └── Block.java      # 资源块
│   ├── order/              # 订单数据
│   │   ├── TransportOrder.java  # 运输订单
│   │   ├── DriveOrder.java      # 驾驶订单
│   │   ├── OrderSequence.java   # 订单序列
│   │   └── Route.java           # 路线
│   └── peripherals/        # 外围设备
└── drivers/
    ├── vehicle/            # 车辆驱动接口
    │   ├── VehicleCommAdapter.java
    │   └── BasicVehicleCommAdapter.java
    └── peripherals/        # 外围设备驱动
```

### 4.2 opentcs-kernel（内核实现）

**核心组件：**

```
org.opentcs.kernel/
├── RunKernel.java           # 内核主程序入口
├── services/                # 服务实现
│   ├── StandardTransportOrderService.java
│   ├── StandardVehicleService.java
│   └── ...
├── vehicles/                # 车辆管理
│   ├── DefaultVehicleController.java
│   ├── DefaultVehicleControllerPool.java
│   └── VehicleCommAdapterRegistry.java
├── workingset/              # 工作集管理
│   └── TransportOrderPoolManager.java  # 订单池管理
├── peripherals/             # 外围设备管理
└── extensions/              # 扩展点
```

### 4.3 opentcs-strategies-default（默认策略）

**调度策略：**

```
org.opentcs.strategies.basic/
├── dispatching/
│   ├── DefaultDispatcher.java           # 主调度器
│   ├── FullDispatchTask.java            # 完整调度任务
│   ├── OrderReservationPool.java        # 订单预留池
│   ├── TransportOrderUtil.java          # 订单工具
│   ├── DriveOrderRouteAssigner.java     # 路由分配
│   ├── phase/                           # 调度阶段
│   │   ├── assignment/
│   │   │   ├── AssignFreeOrdersPhase.java
│   │   │   ├── AssignNextDriveOrdersPhase.java
│   │   │   └── OrderAssigner.java       # 核心分配逻辑
│   │   ├── parking/
│   │   └── recharging/
│   ├── priorization/                    # 优先级
│   │   ├── CompositeOrderComparator.java
│   │   └── CompositeVehicleComparator.java
│   └── rerouting/                       # 重新路由
├── routing/
│   ├── DefaultRouter.java               # 主路由器
│   ├── PointRouter.java                 # 点路由接口
│   ├── jgrapht/                         # JGraphT 实现
│   │   ├── ShortestPathPointRouter.java
│   │   ├── DijkstraPointRouterFactory.java
│   │   └── FloydWarshallPointRouterFactory.java
│   └── edgeevaluator/                   # 边评估器
│       ├── EdgeEvaluatorDistance.java
│       └── EdgeEvaluatorTravelTime.java
└── scheduling/
    └── DefaultScheduler.java            # 资源调度
```

---

## 五、核心业务流程

### 5.1 订单处理完整流程

```
ERP/WMS/WES 系统
    │
    │ HTTP POST /v1/transportorders
    ↓
┌──────────────────────────────────────┐
│ TransportOrderHandler.createOrder()  │
│ (opentcs-kernel-extension-http-services)
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ TransportOrderCreationTO             │
│ (传输对象 - 包含目的地列表)           │
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ StandardTransportOrderService        │
│ .createTransportOrder()              │
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ TransportOrderPoolManager            │
│ .toDriveOrders() [第723-762行]       │
│ 关键：将目的地转换为驾驶订单序列        │
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ TransportOrder (状态: RAW)           │
│ 包含: List<DriveOrder>               │
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ 发布事件: OBJECT_CREATED             │
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ DefaultDispatcher.dispatch()         │
│ 触发调度运行                          │
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ FullDispatchTask.run()               │
│ 执行 10 个调度阶段                    │
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ OrderAssigner.tryAssignments()       │
│ 核心分配算法                          │
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ DriveOrderRouteAssigner              │
│ .tryAssignRoutes()                   │
│ 计算路由                              │
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ TransportOrder (状态: BEING_PROCESSED)│
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ DefaultVehicleController             │
│ .setTransportOrder()                 │
│ 将订单下发给车辆控制器                 │
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ MovementCommand 生成                  │
│ 发送到 VehicleCommAdapter            │
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ AGV 车辆执行                          │
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ 命令完成反馈                          │
│ setTransportOrderNextDriveOrder()    │
└──────────────────┬───────────────────┘
                   ↓
┌──────────────────────────────────────┐
│ TransportOrder (状态: FINISHED)      │
│ 发送事件通知回 ERP/WMS                │
└──────────────────────────────────────┘
```

### 5.2 订单状态机

```
        ┌─────┐
        │ RAW │ ← 订单创建
        └──┬──┘
           ↓
      ┌────────┐
      │ ACTIVE │ ← 订单激活
      └───┬────┘
          ↓
   ┌──────────────┐
   │ DISPATCHABLE │ ← 可调度
   └──────┬───────┘
          ↓
┌─────────────────────┐
│ BEING_PROCESSED     │ ← 执行中
└─────────┬───────────┘
          ↓
    ┌─────┴─────┐
    ↓           ↓
┌────────┐ ┌────────┐
│FINISHED│ │ FAILED │
└────────┘ └────────┘

特殊状态：
- UNROUTABLE: 无法路由
- WITHDRAWN: 已撤回
```

### 5.3 数据模型关系

```
TransportOrder (运输订单)
├── name: String                    # 订单名称
├── state: State                    # 订单状态
├── intendedVehicle: Vehicle        # 指定车辆（可选）
├── processingVehicle: Vehicle      # 处理车辆
├── deadline: Instant               # 截止时间
├── dependencies: Set<TransportOrder> # 依赖订单
└── driveOrders: List<DriveOrder>   # 驾驶订单列表
    │
    └── DriveOrder (驾驶订单)
        ├── destination: Destination  # 目的地
        │   ├── location: Location   # 位置
        │   └── operation: String    # 操作 (LOAD/UNLOAD/MOVE/PARK)
        ├── route: Route             # 路线
        │   └── steps: List<Step>    # 路径步骤
        │       ├── sourcePoint: Point
        │       ├── destinationPoint: Point
        │       └── path: Path
        └── state: State             # 驾驶订单状态
```

---

## 六、与上游系统集成

### 6.1 REST API 接口

#### 6.1.1 API 配置

- **框架**：Javalin 6.7
- **端点基础路径**：`/v1/`
- **认证方式**：`X-Api-Access-Key` 头部
- **数据格式**：JSON (Jackson)

#### 6.1.2 主要端点

**运输订单管理：**

| 方法 | 端点 | 功能 |
|------|------|------|
| POST | `/v1/transportorders` | 创建运输订单 |
| GET | `/v1/transportorders` | 获取所有订单 |
| GET | `/v1/transportorders/{name}` | 获取指定订单 |
| PUT | `/v1/transportorders/{name}/withdrawal` | 撤回订单 |
| PUT | `/v1/transportorders/{name}/intendedVehicle` | 设置指定车辆 |

**车辆管理：**

| 方法 | 端点 | 功能 |
|------|------|------|
| GET | `/v1/vehicles` | 获取所有车辆 |
| GET | `/v1/vehicles/{name}` | 获取指定车辆 |
| PUT | `/v1/vehicles/{name}/integrationLevel` | 设置集成级别 |
| PUT | `/v1/vehicles/{name}/paused` | 暂停/恢复车辆 |
| POST | `/v1/vehicles/{name}/withdrawal` | 撤回车辆订单 |
| POST | `/v1/vehicles/{name}/rerouteRequest` | 请求重新路由 |

**订单序列：**

| 方法 | 端点 | 功能 |
|------|------|------|
| POST | `/v1/ordersequences` | 创建订单序列 |
| GET | `/v1/ordersequences` | 获取所有序列 |
| PUT | `/v1/ordersequences/{name}/complete` | 标记序列完成 |

**状态服务：**

| 方法 | 端点 | 功能 |
|------|------|------|
| GET | `/v1/sse` | SSE 事件流 |
| GET | `/v1/kernel` | 内核状态 |

#### 6.1.3 请求示例

**创建运输订单：**

```json
POST /v1/transportorders
Content-Type: application/json
X-Api-Access-Key: your-api-key

{
  "name": "Order-001",
  "destinations": [
    {
      "destinationName": "Storage-A",
      "operation": "LOAD",
      "properties": [
        {"key": "sku", "value": "SKU-12345"}
      ]
    },
    {
      "destinationName": "Workstation-1",
      "operation": "UNLOAD"
    }
  ],
  "intendedVehicle": "AGV-01",
  "deadline": "2025-11-20T18:00:00Z",
  "properties": [
    {"key": "priority", "value": "high"}
  ]
}
```

**响应：**

```json
{
  "name": "Order-001",
  "state": "RAW",
  "creationTime": "2025-11-20T10:30:00Z",
  "intendedVehicle": "AGV-01",
  "processingVehicle": null,
  "destinations": [...],
  "currentDriveOrderIndex": 0
}
```

### 6.2 RMI 远程调用

#### 6.2.1 服务接口

| 远程服务 | 功能 |
|----------|------|
| `RemoteKernelServicePortal` | 服务门户入口 |
| `RemoteTransportOrderService` | 运输订单服务 |
| `RemoteVehicleService` | 车辆服务 |
| `RemotePlantModelService` | 厂房模型服务 |
| `RemoteDispatcherService` | 调度服务 |
| `RemoteRouterService` | 路由服务 |
| `RemoteNotificationService` | 通知服务 |
| `RemotePeripheralService` | 外围设备服务 |
| `RemotePeripheralJobService` | 外围作业服务 |
| `RemoteQueryService` | 查询服务 |

#### 6.2.2 使用示例

```java
// 连接到内核
KernelServicePortal portal = KernelServicePortalBuilder
    .servicePortalFor("localhost", 1099)
    .build();

// 登录
portal.login("admin", "password");

// 获取服务
TransportOrderService orderService = portal.getTransportOrderService();

// 创建订单
TransportOrderCreationTO orderTO = new TransportOrderCreationTO("Order-001")
    .withDestinations(
        new DestinationCreationTO("Location-A", "LOAD"),
        new DestinationCreationTO("Location-B", "UNLOAD")
    )
    .withIntendedVehicleName("AGV-01");

TransportOrder order = orderService.createTransportOrder(orderTO);

// 登出
portal.logout();
```

### 6.3 SSE 事件流

#### 6.3.1 事件类型

| 事件类型 | 说明 |
|----------|------|
| `TransportOrder` | 订单状态变化 |
| `Vehicle` | 车辆状态变化 |
| `OrderSequence` | 序列状态变化 |
| `PeripheralJob` | 外围作业变化 |

#### 6.3.2 使用示例

```javascript
const eventSource = new EventSource('/v1/sse', {
  headers: { 'X-Api-Access-Key': 'your-key' }
});

eventSource.addEventListener('TransportOrder', (event) => {
  const order = JSON.parse(event.data);
  console.log(`订单 ${order.name} 状态: ${order.state}`);
});

eventSource.addEventListener('Vehicle', (event) => {
  const vehicle = JSON.parse(event.data);
  console.log(`车辆 ${vehicle.name} 位置: ${vehicle.currentPosition}`);
});
```

---

## 七、调度算法分析

### 7.1 调度器架构

```
VehicleDispatchTrigger (事件监听)
    │ 监听车辆状态变化
    ↓
StandardDispatcherService (服务接口)
    ↓
DefaultDispatcher (核心调度器)
    │ 管理调度生命周期
    ↓
FullDispatchTask (完整调度任务)
    │ 执行调度阶段
    ↓
┌─────────────────────────────────────┐
│ 10 个调度阶段 (Phases)              │
├─────────────────────────────────────┤
│ 1. CheckNewOrdersPhase              │
│ 2. FinishWithdrawalsPhase           │
│ 3. AssignNextDriveOrdersPhase       │
│ 4. AssignReservedOrdersPhase        │
│ 5. AssignSequenceSuccessorsPhase    │
│ 6. AssignFreeOrdersPhase            │
│ 7. RechargeIdleVehiclesPhase        │
│ 8. PrioritizedReparkPhase           │
│ 9. PrioritizedParkingPhase          │
│ 10. ParkIdleVehiclesPhase           │
└─────────────────────────────────────┘
```

### 7.2 核心分配算法

**OrderAssigner.tryAssignments() 逻辑：**

```java
public void tryAssignments(Set<Vehicle> vehicles, Set<TransportOrder> orders) {
    if (vehicles.size() < orders.size()) {
        // 车辆少于订单：遍历车辆，为每个车辆寻找最优订单
        for (Vehicle vehicle : vehicles.sorted(vehicleComparator)) {
            tryAssignOrder(vehicle, orders, state);
        }
    } else {
        // 订单少于车辆：遍历订单，为每个订单寻找最优车辆
        for (TransportOrder order : orders.sorted(orderComparator)) {
            tryAssignVehicle(order, vehicles, state);
        }
    }
}

private void tryAssignOrder(Vehicle vehicle, Set<TransportOrder> orders) {
    // 1. 获取候选订单列表
    List<AssignmentCandidate> candidates = getCandidates(vehicle, orders);

    // 2. 应用过滤器
    candidates = selectionFilter.apply(candidates);

    // 3. 按优先级排序
    candidates.sort(candidateComparator);

    // 4. 分配最优候选
    if (!candidates.isEmpty()) {
        assign(candidates.get(0));
    }
}
```

### 7.3 优先级配置

#### 7.3.1 订单优先级 (orderPriorities)

| 优先级 | 说明 |
|--------|------|
| BY_AGE | 按创建时间（最旧优先） |
| BY_DEADLINE | 按截止时间（最紧急优先） |
| DEADLINE_AT_RISK_FIRST | 超期风险优先 |
| BY_NAME | 按名称字母顺序 |

#### 7.3.2 车辆优先级 (vehiclePriorities)

| 优先级 | 说明 |
|--------|------|
| BY_ENERGY_LEVEL | 按电池电量（高优先） |
| IDLE_FIRST | 空闲状态优先 |
| BY_NAME | 按名称字母顺序 |

#### 7.3.3 候选优先级 (vehicleCandidatePriorities)

| 优先级 | 说明 |
|--------|------|
| BY_ENERGY_LEVEL | 电量高的车辆优先 |
| IDLE_FIRST | 空闲车辆优先 |
| BY_COMPLETE_ROUTING_COSTS | 总路由成本最低 |
| BY_INITIAL_ROUTING_COSTS | 初始路由成本最低 |
| BY_VEHICLE_NAME | 车辆名称 |
| BY_ORDER_TYPE_PRIORITY | 订单类型优先级 |

### 7.4 调度触发机制

**VehicleDispatchTrigger 监听事件：**

```java
触发条件：
1. driveOrderFinished() && rerouteOnDriveOrderFinished()
   → 驾驶命令完成，触发正常重新路由

2. idleAndEnergyLevelChanged()
   → 电量变化可能需要充电，触发调度

3. awaitingNextOrder()
   → 车辆等待下一个订单，触发调度

4. orderSequenceNulled()
   → 订单序列被清除，触发调度
```

### 7.5 配置参数

| 参数 | 说明 | 默认值 |
|------|------|--------|
| idleVehicleRedispatchingInterval | 空闲车辆重新调度间隔（毫秒） | - |
| rerouteOnDriveOrderFinished | 驾驶命令完成时重新路由 | true |
| maxRoutesToConsider | 考虑的最大路由数 | 4 |
| deadlineAtRiskPeriod | 截止时间风险期（毫秒） | - |

---

## 八、路径规划系统

### 8.1 路由器架构

```
DefaultRouter (主路由器)
    │
    ├── PointRouterProvider
    │   └── 根据车辆路由组获取 PointRouter
    │
    ├── RouteSelector
    │   └── LowestCostRouteSelector (选择最低成本路由)
    │
    └── PointRouter (点路由器)
        └── ShortestPathPointRouter
            └── JGraphT 图算法
                ├── DijkstraPointRouterFactory
                ├── FloydWarshallPointRouterFactory
                └── BellmanFordPointRouterFactory
```

### 8.2 路由计算流程

```
DriveOrderRouteAssigner.assignRoute(driveOrder)
    ↓
DefaultRouter.updateRouting(driveOrder)
    ↓
获取源点和目标点
    ↓
PointRouter.getRouteSteps(srcPoint, destPoint)
    ↓
ShortestPathPointRouter 执行图算法
    ↓
返回 List<Route.Step>
    ↓
RouteSelector.selectRoute() 选择最优路由
    ↓
更新 DriveOrder.route
```

### 8.3 边评估器

| 评估器 | 评估维度 |
|--------|----------|
| EdgeEvaluatorDistance | 路径距离 |
| EdgeEvaluatorTravelTime | 行驶时间 |
| EdgeEvaluatorHops | 路径跳数 |
| EdgeEvaluatorBoundingBox | 边界框碰撞检测 |
| EdgeEvaluatorExplicitProperties | 显式属性（自定义成本） |
| EdgeEvaluatorComposite | 复合评估器 |

### 8.4 路由属性

**路径属性键：**

```java
PROPKEY_ROUTING_GROUP = "tcs:routingGroup"
PROPKEY_ROUTING_COST_FORWARD = "tcs:routingCostForward"
PROPKEY_ROUTING_COST_REVERSE = "tcs:routingCostReverse"
```

### 8.5 重新路由策略

| 策略 | 说明 |
|------|------|
| RegularReroutingStrategy | 定期重新路由（优化路径） |
| ForcedReroutingStrategy | 强制重新路由（必须执行） |

---

## 九、与下游AGV交互

### 9.1 通信适配器架构

```
内核 (Kernel)
    ↓
车辆服务 (VehicleService)
    ↓
车辆控制器 (VehicleController)
    │
    ├── 管理订单状态
    ├── 生成移动命令
    └── 处理状态反馈
    │
    ↓
通信适配器 (VehicleCommAdapter)
    │
    ├── 命令队列管理
    ├── 协议转换
    └── 状态上报
    │
    ↓ (自定义协议: TCP/HTTP/串口等)
    │
AGV 车机系统
```

### 9.2 VehicleCommAdapter 接口

**关键方法：**

```java
public interface VehicleCommAdapter extends Lifecycle {

    // 启用/禁用
    void enable();
    void disable();
    boolean isEnabled();

    // 获取车辆进程模型
    VehicleProcessModel getProcessModel();
    VehicleProcessModelTO createTransferableProcessModel();

    // 命令队列
    Queue<MovementCommand> getUnsentCommands();  // 未发送命令
    Queue<MovementCommand> getSentCommands();    // 已发送命令
    int getCommandsCapacity();                   // 命令容量

    // 发送消息
    void sendCommadapterMessage(VehicleCommAdapterMessage message);
}
```

### 9.3 VehicleController 接口

**关键方法：**

```java
public interface VehicleController extends Lifecycle {

    // 设置运输订单
    void setTransportOrder(TransportOrder newOrder);

    // 中止订单
    void abortTransportOrder(boolean immediate);

    // 检查可处理性
    ExplainedBoolean canProcess(TransportOrder order);

    // 暂停通知
    void onVehiclePaused(boolean paused);

    // 发送消息
    void sendCommAdapterMessage(VehicleCommAdapterMessage message);

    // 获取已发送命令
    List<MovementCommand> getCommandsSentToVehicle();
}
```

### 9.4 车辆状态管理

#### 9.4.1 车辆运行状态 (State)

```java
public enum State {
    UNKNOWN,      // 状态未知（通信中断）
    UNAVAILABLE,  // 不可用（已知但不接收订单）
    ERROR,        // 错误状态
    IDLE,         // 空闲状态（可接收订单）
    EXECUTING,    // 执行驱动命令中
    CHARGING      // 充电中
}
```

#### 9.4.2 车辆处理状态 (ProcState)

```java
public enum ProcState {
    IDLE,              // 未处理任何订单
    AWAITING_ORDER,    // 处理中，等待下一个驾驶命令
    PROCESSING_ORDER   // 处理驾驶命令中
}
```

#### 9.4.3 车辆集成级别 (IntegrationLevel)

```java
public enum IntegrationLevel {
    TO_BE_IGNORED,     // 完全忽略
    TO_BE_NOTICED,     // 注意位置（不预留资源）
    TO_BE_RESPECTED,   // 尊重位置（预留资源）
    TO_BE_UTILIZED     // 完全集成（可分配订单）
}
```

### 9.5 MovementCommand 结构

```java
MovementCommand {
    step: Route.Step          // 路径步骤
    operation: String         // 操作 (MOVE/LOAD/UNLOAD/PARK)
    finalMovement: boolean    // 是否最终移动
    finalOperation: boolean   // 是否最终操作
    finalDestination: Location // 最终目的地
    properties: Map<String, String> // 自定义属性
}
```

### 9.6 实现自定义通信适配器

**步骤：**

1. **继承 BasicVehicleCommAdapter**

```java
public class MyVehicleAdapter extends BasicVehicleCommAdapter {

    @Override
    public void enable() {
        // 初始化通信连接
        super.enable();
    }

    @Override
    public void disable() {
        // 关闭通信连接
        super.disable();
    }
}
```

2. **实现命令处理**

```java
@Override
protected void processMessage(Object message) {
    if (message instanceof SendCommandMessage) {
        MovementCommand cmd = getUnsentCommands().poll();
        if (cmd != null) {
            // 转换为车辆协议
            byte[] data = convertToProtocol(cmd);
            // 发送到车辆
            sendToVehicle(data);
            // 移到已发送队列
            getSentCommands().offer(cmd);
        }
    }
}
```

3. **处理状态反馈**

```java
private void handleVehicleFeedback(VehicleFeedback feedback) {
    // 更新位置
    getProcessModel().setPosition(feedback.getPosition());
    // 更新状态
    getProcessModel().setState(feedback.getState());
    // 更新电量
    getProcessModel().setEnergyLevel(feedback.getEnergyLevel());
    // 命令完成
    if (feedback.isCommandCompleted()) {
        getSentCommands().poll();
        // 通知控制器
    }
}
```

4. **创建工厂类**

```java
public class MyVehicleAdapterFactory
    implements VehicleCommAdapterFactory {

    @Override
    public VehicleCommAdapter createVehicleCommAdapter(Vehicle vehicle) {
        return new MyVehicleAdapter(vehicle);
    }

    @Override
    public VehicleCommAdapterDescription getDescription() {
        return new MyVehicleAdapterDescription();
    }
}
```

### 9.7 虚拟车辆实现（参考）

**LoopbackCommunicationAdapter** 提供了完整的参考实现：

- 位置：`/opentcs-commadapter-loopback/.../virtualvehicle/LoopbackCommunicationAdapter.java`
- 功能：模拟车辆行为、支持单步执行、电量模拟

---

## 十、关键文件位置速查

### 10.1 API 入口

| 功能 | 文件位置 |
|------|---------|
| REST API 主服务 | `opentcs-kernel-extension-http-services/.../servicewebapi/ServiceWebApi.java` |
| 路由定义 | `opentcs-kernel-extension-http-services/.../servicewebapi/v1/V1RequestHandler.java` |
| SSE 处理 | `opentcs-kernel-extension-http-services/.../servicewebapi/v1/V1SseHandler.java` |
| 订单处理 | `opentcs-kernel-extension-http-services/.../servicewebapi/v1/TransportOrderHandler.java` |
| 车辆处理 | `opentcs-kernel-extension-http-services/.../servicewebapi/v1/VehicleHandler.java` |
| RMI 门户 | `opentcs-api-base/.../access/rmi/services/RemoteKernelServicePortal.java` |

### 10.2 订单管理

| 功能 | 文件位置 |
|------|---------|
| 订单数据模型 | `opentcs-api-base/.../data/order/TransportOrder.java` |
| 驾驶订单 | `opentcs-api-base/.../data/order/DriveOrder.java` |
| 订单序列 | `opentcs-api-base/.../data/order/OrderSequence.java` |
| 路线 | `opentcs-api-base/.../data/order/Route.java` |
| 订单服务接口 | `opentcs-api-base/.../components/kernel/services/TransportOrderService.java` |
| 订单服务实现 | `opentcs-kernel/.../services/StandardTransportOrderService.java` |
| 任务分解 | `opentcs-kernel/.../workingset/TransportOrderPoolManager.java` (第723-762行) |

### 10.3 调度系统

| 功能 | 文件位置 |
|------|---------|
| 调度器接口 | `opentcs-api-base/.../components/kernel/Dispatcher.java` |
| 主调度器 | `opentcs-strategies-default/.../dispatching/DefaultDispatcher.java` |
| 调度任务 | `opentcs-strategies-default/.../dispatching/FullDispatchTask.java` |
| 订单分配 | `opentcs-strategies-default/.../dispatching/phase/assignment/OrderAssigner.java` |
| 路由分配 | `opentcs-strategies-default/.../dispatching/DriveOrderRouteAssigner.java` |
| 订单预留池 | `opentcs-strategies-default/.../dispatching/OrderReservationPool.java` |
| 调度配置 | `opentcs-strategies-default/.../dispatching/DefaultDispatcherConfiguration.java` |

### 10.4 路由系统

| 功能 | 文件位置 |
|------|---------|
| 路由器接口 | `opentcs-api-base/.../components/kernel/Router.java` |
| 主路由器 | `opentcs-strategies-default/.../routing/DefaultRouter.java` |
| 点路由接口 | `opentcs-strategies-default/.../routing/PointRouter.java` |
| 最短路径 | `opentcs-strategies-default/.../routing/jgrapht/ShortestPathPointRouter.java` |
| Dijkstra | `opentcs-strategies-default/.../routing/jgrapht/DijkstraPointRouterFactory.java` |
| Floyd-Warshall | `opentcs-strategies-default/.../routing/jgrapht/FloydWarshallPointRouterFactory.java` |
| 边评估器 | `opentcs-strategies-default/.../routing/edgeevaluator/` |

### 10.5 车辆管理

| 功能 | 文件位置 |
|------|---------|
| 车辆模型 | `opentcs-api-base/.../data/model/Vehicle.java` |
| 车辆控制器接口 | `opentcs-api-base/.../drivers/vehicle/VehicleController.java` |
| 车辆控制器实现 | `opentcs-kernel/.../vehicles/DefaultVehicleController.java` |
| 控制器池 | `opentcs-kernel/.../vehicles/DefaultVehicleControllerPool.java` |
| 适配器注册表 | `opentcs-kernel/.../vehicles/VehicleCommAdapterRegistry.java` |
| 通信适配器接口 | `opentcs-api-base/.../drivers/vehicle/VehicleCommAdapter.java` |
| 基础适配器 | `opentcs-api-base/.../drivers/vehicle/BasicVehicleCommAdapter.java` |
| 虚拟车辆 | `opentcs-commadapter-loopback/.../virtualvehicle/LoopbackCommunicationAdapter.java` |

### 10.6 模型数据

| 功能 | 文件位置 |
|------|---------|
| 点 | `opentcs-api-base/.../data/model/Point.java` |
| 路径 | `opentcs-api-base/.../data/model/Path.java` |
| 位置 | `opentcs-api-base/.../data/model/Location.java` |
| 资源块 | `opentcs-api-base/.../data/model/Block.java` |

---

## 十一、技术栈

### 11.1 核心技术

| 类别 | 技术 | 版本 |
|------|------|------|
| 语言 | Java | 21 |
| 构建 | Gradle | - |
| 依赖注入 | Google Guice | 7.0.0 |
| HTTP 框架 | Javalin | 6.7.0 |
| 序列化 | Jackson | 2.20.0 |
| 图算法 | JGraphT | 1.5.2 |
| 几何计算 | JTS Core | 1.20.0 |
| XML | JAXB Runtime | 4.0.6 |
| 日志 | SLF4J | 2.0.17 |
| 配置 | Gestalt Config | 0.36.0 |

### 11.2 GUI 技术

| 类别 | 技术 | 版本 |
|------|------|------|
| 图形框架 | JHotDraw | 7.6 |
| 窗口布局 | DockingFrames | 1.1.2p11 |

### 11.3 测试技术

| 类别 | 技术 | 版本 |
|------|------|------|
| 测试框架 | JUnit Jupiter | 6.0.0 |
| 模拟 | Mockito | 5.20.0 |
| 断言 | AssertJ | 3.27.6 |
| 匹配器 | Hamcrest | 3.0 |

### 11.4 代码质量

| 类别 | 技术 | 版本 |
|------|------|------|
| 格式化 | Spotless | 8.0.0 |
| 代码检查 | Checkstyle | 10.25.0 |

---

## 附录 A：设计模式

### A.1 使用的设计模式

| 模式 | 应用场景 |
|------|----------|
| 工厂模式 | VehicleCommAdapterFactory, RouterFactory |
| 策略模式 | Dispatcher, Router, EdgeEvaluator |
| 观察者模式 | VehicleDispatchTrigger, TCSObjectEvent |
| 模板方法 | BasicVehicleCommAdapter |
| 组合模式 | CompositeOrderComparator, CompositeEdgeEvaluator |
| 服务定位器 | KernelServicePortal |
| 传输对象 | *CreationTO, *ResponseTO |

### A.2 扩展点

| 扩展点 | 说明 |
|--------|------|
| VehicleCommAdapterFactory | 自定义车辆通信适配器 |
| EdgeEvaluator | 自定义路由成本评估 |
| DispatchPhase | 自定义调度阶段 |
| RouteSelector | 自定义路由选择策略 |
| VehicleComparator | 自定义车辆优先级 |
| OrderComparator | 自定义订单优先级 |

---

## 附录 B：常用配置

### B.1 调度配置

```properties
# 空闲车辆重新调度间隔（毫秒）
defaultdispatcher.idleVehicleRedispatchingInterval=30000

# 驾驶命令完成时重新路由
defaultdispatcher.rerouteOnDriveOrderFinished=true

# 考虑的最大路由数
defaultdispatcher.maxRoutesToConsider=4

# 订单优先级
defaultdispatcher.orderPriorities=BY_DEADLINE,BY_AGE

# 车辆优先级
defaultdispatcher.vehiclePriorities=BY_ENERGY_LEVEL,IDLE_FIRST
```

### B.2 HTTP 服务配置

```properties
# 绑定地址
servicewebapi.bindAddress=0.0.0.0

# 端口
servicewebapi.bindPort=55200

# API 密钥
servicewebapi.accessKey=your-secret-key
```

### B.3 RMI 服务配置

```properties
# RMI 注册端口
rmi.registryPort=1099

# 是否启用 SSL
rmi.useSsl=false
```

---

## 附录 C：术语表

| 术语 | 英文 | 说明 |
|------|------|------|
| 运输订单 | TransportOrder | 从源到目的地的运输任务 |
| 驾驶订单 | DriveOrder | 单个移动和操作指令 |
| 订单序列 | OrderSequence | 由同一车辆顺序执行的订单集合 |
| 路线 | Route | 路径步骤的序列 |
| 点 | Point | 地图上的位置点 |
| 路径 | Path | 连接两个点的边 |
| 位置 | Location | 带操作的位置（如装卸点） |
| 资源块 | Block | 互斥访问的资源集合 |
| 通信适配器 | CommAdapter | 车辆通信驱动程序 |
| 调度器 | Dispatcher | 订单分配组件 |
| 路由器 | Router | 路径计算组件 |

---

*文档结束*
