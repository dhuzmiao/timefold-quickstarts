[根目录](../../CLAUDE.md) > [java](../) > **vehicle-routing**

---

# Vehicle Routing 模块文档

> 最后更新：2026-01-12

---

## 变更记录 (Changelog)

| 日期 | 版本 | 变更内容 |
|------|------|----------|
| 2026-01-12 | 1.0.0 | 初始化模块文档 |

---

## 模块职责

**车辆路由规划**（CVRPTW - Capacitated Vehicle Routing Problem with Time Windows）展示如何为车辆规划最优路径，在满足时间窗和容量约束的前提下，最小化总行驶时间。

### 业务场景

- **车辆（Vehicle）**：从起始点出发，访问一系列 **访问点（Visit）**，最终返回起点
- **时间窗**：每个访问点有最早和最晚服务时间
- **容量约束**：每辆车有载重限制
- **目标**：最小化总行驶时间，同时满足所有硬约束

### 核心概念

1. **Chained Through Time**：访问点按时间顺序链接
2. **Shadow Variables**：影子变量（如到达时间）由其他变量自动计算
3. **Anchor Shadow**：锚定影子变量（如车辆的总行驶时间）

---

## 入口与启动

### Maven 坐标

```xml
<groupId>org.acme</groupId>
<artifactId>vehicle-routing</artifactId>
<version>1.0-SNAPSHOT</version>
```

### 依赖项

与 school-timetabling 类似，基于 Quarkus + Timefold。

### 启动方式

```bash
mvn quarkus:dev
```

### 访问地址

- **应用主页**：http://localhost:8080
- **Swagger UI**：http://localhost:8080/q/swagger-ui

---

## 对外接口

### REST API 端点

#### 1. VehicleRoutePlanResource（核心求解 API）

```java
@Path("routepplans")
public class VehicleRoutePlanResource {
    // 获取所有作业 ID
    @GET
    Collection<String> list()

    // 提交路由规划问题
    @POST
    String solve(VehicleRoutePlan problem)

    // 获取当前最佳解
    @GET
    @Path("/{jobId}")
    VehicleRoutePlan getTimeTable(@PathParam("jobId") String jobId)

    // 获取状态和分数
    @GET
    @Path("/{jobId}/status")
    VehicleRoutePlan getStatus(@PathParam("jobId") String jobId)

    // 终止求解
    @DELETE
    @Path("/{jobId}")
    VehicleRoutePlan terminateSolving(@PathParam("jobId") String jobId)

    // 分析分数（不求解）
    @PUT
    @Path("analyze")
    ScoreAnalysis<HardSoftLongScore> analyze(
        VehicleRoutePlan problem,
        @QueryParam("fetchPolicy") ScoreAnalysisFetchPolicy fetchPolicy)
}
```

#### 2. VehicleRouteDemoResource（演示数据 API）

```java
@Path("demo-data")
public class VehicleRouteDemoResource {
    // 列出可用的演示数据
    @GET
    public DemoData[] list()

    // 生成演示数据（未求解）
    @GET
    @Path("/{demoDataId}")
    public Response generate(@PathParam("demoDataId") DemoData demoData)
}
```

---

## 关键依赖与配置

### application.properties

```properties
# 求解器时长
quarkus.timefold.solver.termination.spent-limit=30s

# 测试配置
%test.quarkus.timefold.solver.termination.spent-limit=5m
%test.quarkus.timefold.solver.termination.best-score-limit=-10hard/-999999soft
```

**注意**：Vehicle Routing 使用 `HardSoftLongScore` 而非 `HardSoftScore`，因为行驶时间数值较大。

---

## 数据模型

### 核心领域类

#### 1. VehicleRoutePlan (@PlanningSolution)

```java
@PlanningSolution
public class VehicleRoutePlan {
    private String name;
    private Location southWestCorner;
    private Location northEastCorner;
    private LocalDateTime startDateTime;
    private LocalDateTime endDateTime;

    @PlanningEntityCollectionProperty
    private List<Vehicle> vehicles;

    @PlanningEntityCollectionProperty
    @ValueRangeProvider
    private List<Visit> visits;

    @PlanningScore
    private HardSoftLongScore score;

    private SolverStatus solverStatus;
    private String scoreExplanation;
}
```

#### 2. Vehicle (@PlanningEntity)

```java
@PlanningEntity
public class Vehicle {
    @PlanningId
    private String id;

    private Location homeLocation;  // 车辆起始/结束位置
    private int capacity;            // 载重能力

    @DeepPlanningClone
    private Visit nextVisit;         // Chained Through Time: 链式规划变量

    @PlanningScore
    private HardSoftLongScore score;

    // Shadow Variables (自动计算)
    @ShadowVariable(variableListenerClass = VehicleUpdatingVariableListener.class,
                    sourceVariableName = "nextVisit")
    private Visit lastVisit;

    @ShadowVariable(variableListenerClass = VehicleUpdatingVariableListener.class,
                    sourceVariableName = "nextVisit")
    private long totalDrivingTimeSeconds;

    @AnchorShadowVariable(sourceVariableName = "nextVisit")
    private Vehicle route;
}
```

**关键注解说明**：
- `@DeepPlanningClone`：深拷贝（Visit 包含复杂对象）
- `@ShadowVariable`：影子变量，由 VariableListener 自动更新
- `@AnchorShadowVariable`：锚点影子变量，指向车辆本身

#### 3. Visit (@PlanningEntity)

```java
@PlanningEntity(difficultyWeightComparatorClass = VisitDifficultyComparator.class)
public class Visit {
    @PlanningId
    private String id;

    private Location location;
    private LocalDateTime demandStartTime;  // 时间窗开始
    private LocalDateTime demandEndTime;    // 时间窗结束
    private int demandDurationMinutes;      // 服务时长
    private int demandDemand;               // 需求量（占用容量）

    @PlanningVariable(valueRangeProviderRefs = "vehicles",
                      nullable = true,
                      graphType = PlanningVariableGraphType.CHAINED)
    private Vehicle vehicle;

    @ShadowVariable(variableListenerClass = TransportTimeAndCapacityUpdatingVariableListener.class,
                    sourceVariableName = "nextVisit")
    private LocalDateTime departureTime;

    @ShadowVariable(variableListenerClass = TransportTimeAndCapacityUpdatingVariableListener.class,
                    sourceVariableName = "nextVisit")
    private Long drivingTimeSecondsFromPreviousStandstill;

    @ShadowVariable(variableListenerClass = TransportTimeAndCapacityUpdatingVariableListener.class,
                    sourceVariableName = "nextVisit")
    private Long arrivalTime;

    @DeepPlanningClone
    private Visit nextVisit;  // 链式结构：当前访问点的下一个
}
```

**关键注解说明**：
- `difficultyWeightComparatorClass`：难度比较器，优先分配困难的访问点
- `graphType = CHAINED`：链式图结构
- `nullable = true`：允许访问点不被分配（未满足需求）

#### 4. Location

```java
public class Location {
    private double latitude;
    private double longitude;
    // Haversine 公式计算两点间距离
}
```

### 数据流向

```
车辆 A: [起点] -> Visit 1 -> Visit 2 -> Visit 3 -> [返回起点]
车辆 B: [起点] -> Visit 4 -> Visit 5 -> [返回起点]
```

**Chained Through Time** 示例：

```
Vehicle.nextVisit = Visit1
Visit1.nextVisit = Visit2
Visit2.nextVisit = Visit3
Visit3.nextVisit = null (链的终点)
```

---

## 约束定义

### VehicleRoutingConstraintProvider

```java
public class VehicleRoutingConstraintProvider implements ConstraintProvider {
    @Override
    public Constraint[] defineConstraints(ConstraintFactory constraintFactory) {
        return new Constraint[] {
            // 硬约束
            vehicleCapacity(constraintFactory),
            serviceTimeWindow(constraintFactory),
            // 软约束
            minimizeTotalDrivingTime(constraintFactory),
            arrivalAfterServiceStart(constraintFactory)
        };
    }
}
```

### 硬约束

#### 1. vehicleCapacity - 车辆容量约束

```java
Constraint vehicleCapacity(ConstraintFactory constraintFactory) {
    return constraintFactory.forEach(Visit.class)
        .filter(visit -> visit.getVehicle() != null)
        .join(Visit.class,
            Joiners.equal(Visit::getVehicle),
            Joiners.equal(visit -> visit.getDepartureTime().toLocalDate()))
        .filter((visit1, visit2) ->
            visit1.getDepartureTime().isBefore(visit2.getDepartureTime()))
        .penalize("Vehicle capacity",
            HardSoftLongScore.ONE_HARD,
            visit -> {
                // 计算累积需求
                // 如果超过容量，返回超出的量
                long capacity = visit.getVehicle().getCapacity();
                // ... 计算逻辑
            });
}
```

**含义**：车辆任何时刻的累积需求量不能超过其容量

#### 2. serviceTimeWindow - 服务时间窗约束

```java
Constraint serviceTimeWindow(ConstraintFactory constraintFactory) {
    return constraintFactory.forEach(Visit.class)
        .filter(visit -> visit.getVehicle() != null)
        .filter(visit -> visit.getArrivalTime().isAfter(visit.getDemandEndTime()))
        .penalize("Service time window",
            HardSoftLongScore.ONE_HARD,
            visit -> visit.getArrivalTime()
                .until(visit.getDemandEndTime(), ChronoUnit.MINUTES));
}
```

**含义**：车辆必须在时间窗内到达，否则惩罚延迟的分钟数

### 软约束

#### 1. minimizeTotalDrivingTime - 最小化总行驶时间

```java
Constraint minimizeTotalDrivingTime(ConstraintFactory constraintFactory) {
    return constraintFactory
        .from(Vehicle.class)
        .join(Visit.class, Joiners.equal(Vehicle::getNextVisit))
        .penalize("Total driving time",
            HardSoftLongScore.ONE_SOFT,
            visit -> visit.getDrivingTimeSecondsFromPreviousStandstill());
}
```

**含义**：最小化所有车辆的总行驶时间

#### 2. arrivalAfterServiceStart - 提前到达惩罚

```java
Constraint arrivalAfterServiceStart(ConstraintFactory constraintFactory) {
    return constraintFactory.forEach(Visit.class)
        .filter(visit -> visit.getVehicle() != null)
        .filter(visit -> visit.getArrivalTime().isBefore(visit.getDemandStartTime()))
        .penalize("Arrival after service start",
            HardSoftLongScore.ONE_SOFT,
            visit -> visit.getArrivalTime()
                .until(visit.getDemandStartTime(), ChronoUnit.MINUTES));
}
```

**含义**：车辆最好不早于服务开始时间到达（减少等待）

---

## Variable Listener（影子变量更新器）

### VehicleUpdatingVariableListener

```java
public class VehicleUpdatingVariableListener implements VariableListener<VehicleRoutePlan, Visit, LocalDateTime> {
    @Override
    void afterEntityAdded(Solver<VehicleRoutePlan> solver, Visit entity) {
        updateVehicle(entity);
    }

    @Override
    void beforeVariableChanged(Solver<VehicleRoutePlan> solver, Visit entity) {
        // 在变量改变前保存旧值
    }

    @Override
    void afterVariableChanged(Solver<VehicleRoutePlan> solver, Visit entity) {
        updateVehicle(entity);
    }

    private void updateVehicle(Visit visit) {
        Vehicle vehicle = visit.getVehicle();
        // 更新车辆的总行驶时间、最后访问点等影子变量
        long totalDrivingTime = 0;
        Visit current = vehicle.getNextVisit();
        while (current != null) {
            totalDrivingTime += current.getDrivingTimeSecondsFromPreviousStandstill();
            current = current.getNextVisit();
        }
        vehicle.setTotalDrivingTimeSeconds(totalDrivingTime);
        // ... 更新 lastVisit
    }
}
```

### TransportTimeAndCapacityUpdatingVariableListener

```java
public class TransportTimeAndCapacityUpdatingVariableListener
        implements VariableListener<VehicleRoutePlan, Visit, Visit> {
    // 更新每个 Visit 的到达时间、出发时间、行驶时间
}
```

---

## 测试与质量

### 测试文件列表

| 测试文件 | 类型 | 覆盖内容 |
|---------|------|----------|
| `VehicleRoutingConstraintProviderTest.java` | 约束测试 | 验证每个约束 |
| `VehicleRoutingResourceTest.java` | 单元测试 | REST API |
| `VehicleRoutingResourceIT.java` | 集成测试 | 端到端流程 |
| `VehicleRoutingEnvironmentTest.java` | 环境测试 | 配置验证 |
| `HaversineDrivingTimeCalculatorTest.java` | 单元测试 | 距离计算 |

---

## 常见问题 (FAQ)

### Q1: 什么是 Chained Through Time？

**A**: 一种规划变量类型，实体按时间顺序链接成链：

```
Vehicle -> Visit1 -> Visit2 -> Visit3 -> null
```

适用于：车辆路由、任务分配等有序场景。

### Q2: Shadow Variable 是如何工作的？

**A**: Shadow Variable 是自动计算的派生变量：

1. 当 `@PlanningVariable` 改变时触发
2. `VariableListener` 自动更新相关 Shadow Variable
3. 无需手动维护，保证一致性

### Q3: 为什么使用 `HardSoftLongScore` 而不是 `HardSoftScore`？

**A**: 行驶时间用秒计算，数值较大（可能超过 Integer.MAX_VALUE），使用 Long 类型避免溢出。

### Q4: 如何添加新的车辆？

**A**: 在 `VehicleRoutePlan` 的 `vehicles` 列表中添加：

```java
List<Vehicle> vehicles = new ArrayList<>();
vehicles.add(new Vehicle("1", homeLocation, 1000));
vehicles.add(new Vehicle("2", homeLocation, 1500));
```

### Q5: 如何处理动态访问点？

**A**: 使用 `Pinning` 机制固定部分访问点的分配，其他访问点动态优化。

---

## 相关文件清单

### 源代码文件

```
src/main/java/org/acme/vehiclerouting/
├── domain/
│   ├── Location.java
│   ├── LocationDistanceMeter.java
│   ├── Vehicle.java
│   ├── Visit.java
│   ├── VehicleRoutePlan.java
│   ├── geo/
│   │   ├── DrivingTimeCalculator.java
│   │   └── HaversineDrivingTimeCalculator.java
│   └── dto/
│       ├── ApplyRecommendationRequest.java
│       ├── RecommendationRequest.java
│       └── VehicleRecommendation.java
├── rest/
│   ├── VehicleRoutePlanResource.java
│   ├── VehicleRouteDemoResource.java
│   └── exception/
│       ├── ErrorInfo.java
│       ├── VehicleRoutingSolverException.java
│       └── VehicleRoutingSolverExceptionMapper.java
└── solver/
    └── VehicleRoutingConstraintProvider.java
```

---

## 扩展阅读

- **Timefold 车辆路由教程**：https://docs.timefold.ai/learning/tutorials
- **Shadow Variables**：https://docs.timefold.ai/core/score-calculation/shadow-variables
- **Chained Through Time**：https://docs.timefold.ai/core/planning-variables/#chainedplanningvariable
