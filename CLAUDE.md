# Timefold Quickstarts - AI 上下文架构文档

> 最后更新：2026-01-12

---

## 变更记录 (Changelog)

| 日期 | 版本 | 变更内容 |
|------|------|----------|
| 2026-01-12 | 1.0.0 | 初始化架构文档，识别 17 个模块并生成完整结构图 |

---

## 项目愿景

Timefold Quickstarts 是一个快速入门示例集合，展示如何使用 Timefold（AI 约束求解优化引擎）解决各种调度和优化问题。每个示例都是一个完整可运行的独立应用程序，演示了约束求解在实际场景中的应用。

### 核心价值

- **教学性**：为开发者提供开箱即用的示例，快速理解 Timefold 的核心概念
- **实用性**：覆盖 15+ 种实际业务场景（排课、员工排班、车辆路由等）
- **完整性**：每个示例包含完整的 REST API、Web UI、测试套件

### 技术栈

- **Java 17+**：主要开发语言
- **Kotlin**：部分示例使用 Kotlin
- **Quarkus 3.30+**：大多数示例的运行时框架
- **Spring Boot 3.5+**：Spring Boot 集成示例
- **Timefold Solver 1.29.0**：约束求解引擎核心
- **Maven**：项目构建工具
- **JUnit 5 + AssertJ**：单元测试和集成测试

---

## 架构总览

Timefold Quickstarts 采用**多模块 Maven 项目**结构，每个模块都是独立可运行的示例应用程序。

### 核心架构模式

每个模块遵循统一的架构模式：

```
                    +-------------------+
                    |   REST API Layer  |
                    |  (JAX-RS/Rest)    |
                    +-------------------+
                            |
                            v
                    +-------------------+
                    |   Solver Layer    |
                    | (ConstraintProvider|
                    |  + SolverManager) |
                    +-------------------+
                            |
                            v
                    +-------------------+
                    |   Domain Layer    |
                    | (@PlanningSolution|
                    |  + @PlanningEntity|
                    +-------------------+
```

### Timefold 核心概念

1. **@PlanningSolution**：表示优化问题的完整解决方案（如 `Timetable`、`VehicleRoutePlan`）
2. **@PlanningEntity**：可优化的实体（如 `Lesson`、`Visit`、`Shift`）
3. **@PlanningVariable**：规划变量（如教室、时间槽、车辆）
4. **ConstraintProvider**：使用 Java Stream API 定义约束规则
5. **SolverManager**：管理求解器生命周期和并发执行

### 评分系统

- **HardSoftScore**：硬约束（必须满足）+ 软约束（优化目标）
- **HardSoftLongScore**：用于需要更大数值范围的场景
- **BendableScore**：多级软约束（如 Task Assigning）

---

## 模块结构图

```mermaid
graph TD
    ROOT["(根) timefold-quickstarts"]

    ROOT --> JAVA["java/"];
    ROOT --> KOTLIN["kotlin/"];

    JAVA --> HW["hello-world/"];
    JAVA --> ST["school-timetabling/"];
    JAVA --> FL["facility-location/"];
    JAVA --> MS["maintenance-scheduling/"];
    JAVA --> VR["vehicle-routing/"];
    JAVA --> OP["order-picking/"];
    JAVA --> ES["employee-scheduling/"];
    JAVA --> FP["food-packaging/"];
    JAVA --> CS["conference-scheduling/"];
    JAVA --> BA["bed-allocation/"];
    JAVA --> FS["flight-crew-scheduling/"];
    JAVA --> ME["meeting-scheduling/"];
    JAVA --> TA["task-assigning/"];
    JAVA --> PJ["project-job-scheduling/"];
    JAVA --> SL["sports-league-scheduling/"];
    JAVA --> TO["tournament-scheduling/"];
    JAVA --> SBI["spring-boot-integration/"];

    KOTLIN --> KST["school-timetabling/"];

    click HW "./java/hello-world/CLAUDE.md" "查看 hello-world 模块文档"
    click ST "./java/school-timetabling/CLAUDE.md" "查看 school-timetabling 模块文档"
    click FL "./java/facility-location/CLAUDE.md" "查看 facility-location 模块文档"
    click MS "./java/maintenance-scheduling/CLAUDE.md" "查看 maintenance-scheduling 模块文档"
    click VR "./java/vehicle-routing/CLAUDE.md" "查看 vehicle-routing 模块文档"
    click OP "./java/order-picking/CLAUDE.md" "查看 order-picking 模块文档"
    click ES "./java/employee-scheduling/CLAUDE.md" "查看 employee-scheduling 模块文档"
    click FP "./java/food-packaging/CLAUDE.md" "查看 food-packaging 模块文档"
    click CS "./java/conference-scheduling/CLAUDE.md" "查看 conference-scheduling 模块文档"
    click BA "./java/bed-allocation/CLAUDE.md" "查看 bed-allocation 模块文档"
    click FS "./java/flight-crew-scheduling/CLAUDE.md" "查看 flight-crew-scheduling 模块文档"
    click ME "./java/meeting-scheduling/CLAUDE.md" "查看 meeting-scheduling 模块文档"
    click TA "./java/task-assigning/CLAUDE.md" "查看 task-assigning 模块文档"
    click PJ "./java/project-job-scheduling/CLAUDE.md" "查看 project-job-scheduling 模块文档"
    click SL "./java/sports-league-scheduling/CLAUDE.md" "查看 sports-league-scheduling 模块文档"
    click TO "./java/tournament-scheduling/CLAUDE.md" "查看 tournament-scheduling 模块文档"
    click SBI "./java/spring-boot-integration/CLAUDE.md" "查看 spring-boot-integration 模块文档"
    click KST "./kotlin/school-timetabling/CLAUDE.md" "查看 kotlin school-timetabling 模块文档"
```

---

## 模块索引

| 模块路径 | 名称 | 框架 | 核心概念 | 文档 |
|---------|------|------|----------|------|
| `java/hello-world` | Hello World | 无框架（纯 Java） | 基础约束求解 | [详情](./java/hello-world/CLAUDE.md) |
| `java/school-timetabling` | 学校排课 | Quarkus | Timeslot, 冲突检测 | [详情](./java/school-timetabling/CLAUDE.md) |
| `java/vehicle-routing` | 车辆路由 | Quarkus | Chained Through Time, Shadow Variables | [详情](./java/vehicle-routing/CLAUDE.md) |
| `java/employee-scheduling` | 员工排班 | Quarkus | Load Balancing | [详情](./java/employee-scheduling/CLAUDE.md) |
| `java/maintenance-scheduling` | 维护调度 | Quarkus | TimeGrain, Shadow Variable, Variable Listener | [详情](./java/maintenance-scheduling/CLAUDE.md) |
| `java/food-packaging` | 食品包装 | Quarkus | Chained Through Time, Pinning | [详情](./java/food-packaging/CLAUDE.md) |
| `java/order-picking` | 订单拣货 | Quarkus | Chained Planning Variable | [详情](./java/order-picking/CLAUDE.md) |
| `java/facility-location` | 设施选址 | Quarkus | Shadow Variable | [详情](./java/facility-location/CLAUDE.md) |
| `java/conference-scheduling` | 会议调度 | Quarkus | Timeslot, Justifications | [详情](./java/conference-scheduling/CLAUDE.md) |
| `java/bed-allocation` | 床位分配 | Quarkus | Allows Unassigned | [详情](./java/bed-allocation/CLAUDE.md) |
| `java/flight-crew-scheduling` | 机组排班 | Quarkus | 资源分配 | [详情](./java/flight-crew-scheduling/CLAUDE.md) |
| `java/meeting-scheduling` | 会议调度 | Quarkus | TimeGrain | [详情](./java/meeting-scheduling/CLAUDE.md) |
| `java/task-assigning` | 任务分配 | Quarkus | Bendable Score, Chained Through Time | [详情](./java/task-assigning/CLAUDE.md) |
| `java/project-job-scheduling` | 项目作业调度 | Quarkus | Shadow Variables, Variable Listener | [详情](./java/project-job-scheduling/CLAUDE.md) |
| `java/sports-league-scheduling` | 体育联盟调度 | Quarkus | Consecutive Sequences | [详情](./java/sports-league-scheduling/CLAUDE.md) |
| `java/tournament-scheduling` | 锦标赛调度 | Quarkus | Pinning, Load Balancing | [详情](./java/tournament-scheduling/CLAUDE.md) |
| `java/spring-boot-integration` | Spring Boot 集成 | Spring Boot | 与 Quarkus 版本对比 | [详情](./java/spring-boot-integration/CLAUDE.md) |
| `kotlin/school-timetabling` | Kotlin 排课 | Quarkus + Kotlin | Kotlin DSL 示例 | [详情](./kotlin/school-timetabling/CLAUDE.md) |

---

## 运行与开发

### 构建整个项目

```bash
# 编译所有模块（跳过测试）
mvn clean install -DskipTests

# 编译并运行所有测试
mvn clean install

# 仅构建特定模块
cd java/school-timetabling
mvn clean install
```

### 运行单个模块（开发模式）

```bash
# Quarkus 模块（支持热重载）
cd java/school-timetabling
mvn quarkus:dev

# Spring Boot 模块
cd java/spring-boot-integration
mvn spring-boot:run

# Hello World（纯 Java）
cd java/hello-world
mvn package exec:java
```

### 运行测试

```bash
# 单元测试
cd java/school-timetabling
mvn test

# 集成测试
mvn verify

# 特定测试类
mvn test -Dtest=TimetableConstraintProviderTest
```

### 构建 Native 可执行文件

```bash
# 需要 GraalVM
cd java/school-timetabling
mvn package -Pnative
./target/school-timetabling-runner
```

---

## 测试策略

Timefold Quickstarts 采用三层测试策略：

### 1. 约束测试（ConstraintVerifier Tests）

**目的**：验证单个约束的正确性

**示例**：`TimetableConstraintProviderTest`

```java
@QuarkusTest
class TimetableConstraintProviderTest {
    @Inject
    ConstraintVerifier<TimetableConstraintProvider, Timetable> constraintVerifier;

    @Test
    void roomConflict() {
        constraintVerifier.verifyThat(TimetableConstraintProvider::roomConflict)
            .given(firstLesson, conflictingLesson, nonConflictingLesson)
            .penalizesBy(1);
    }
}
```

### 2. 单元测试（Unit Tests）

**文件模式**：`*ResourceTest.java`

**目的**：测试 REST 资源的业务逻辑

### 3. 集成测试（Integration Tests）

**文件模式**：`*ResourceIT.java`

**目的**：端到端测试，验证完整的求解流程

### 4. 环境测试（Environment Tests）

**文件模式**：`*EnvironmentTest.java`

**目的**：验证求解器配置和依赖注入

---

## 编码规范

### Java 命名约定

| 类型 | 约定 | 示例 |
|------|------|------|
| Domain 类 | 简单名词 | `Lesson`, `Room`, `Vehicle` |
| ConstraintProvider | `{模块名}ConstraintProvider` | `TimetableConstraintProvider` |
| REST Resource | `{用例}Resource` | `TimetableResource`, `VehicleRoutePlanResource` |
| Demo Resource | `{用例}DemoResource` | `TimetableDemoResource` |
| 异常 | `{用例}SolverException` | `TimetableSolverException` |

### 包结构规范

```
org.acme.{模块名}
├── domain/          # 领域模型（PlanningSolution, PlanningEntity）
├── rest/            # REST API 层
│   ├── exception/   # 异常处理
├── solver/          # 约束定义
│   └── justifications/  # 约束说明（可选）
├── persistence/     # 数据持久化（部分模块）
└── bootstrap/       # 演示数据生成（部分模块）
```

### Timefold 注解使用规范

1. **@PlanningSolution**：放在解决方案类上
   - 必须有无参构造函数
   - 包含 `@PlanningScore` 字段

2. **@PlanningEntity**：放在可优化实体上
   - 包含 `@PlanningVariable` 字段
   - 通常有 `@PlanningId` 标识唯一 ID

3. **@ProblemFact**：放在不变的规划事实（如 `Room`、`Timeslot`）

4. **@ValueRangeProvider**：提供规划变量的取值范围

---

## AI 使用指引

### 使用 Claude Code 进行开发

#### 1. 添加新的约束

**场景**：在 School Timetabling 中添加"教室容量不能超过 30 人"的约束

```
请查看 java/school-timetabling/src/main/java/.../TimetableConstraintProvider.java
并添加一个新约束：roomCapacityConstraint，检查教室容量是否超限
```

#### 2. 修改规划变量

**场景**：让 Lesson 可以不分配教室

```
在 java/school-timetabling 模块中，
修改 Lesson 类的 room 字段，使其允许不分配（null值）
请更新 @PlanningVariable 注解并调整相关约束
```

#### 3. 调试约束冲突

**场景**：分数一直为 0hard/-100soft，不知道哪里出了问题

```
分析 java/vehicle-routing 模块的约束，
为什么我的解决方案分数是 0hard/-100soft？
请帮我找出哪个约束被违反了
```

#### 4. 性能优化

**场景**：求解太慢，需要优化

```
请查看 java/conference-scheduling 的 application.properties
帮我调整求解器配置，让它在 5 分钟内找到更好的解
```

### 常见任务

| 任务 | 命令示例 |
|------|----------|
| 查看约束定义 | `查看 {模块} 的 ConstraintProvider` |
| 运行测试 | `运行 {模块} 的所有测试` |
| 添加新约束 | `在 {模块} 中添加一个约束：{描述}` |
| 修改评分 | `修改 {模块} 的评分类型为 HardSoftLongScore` |
| 生成演示数据 | `查看 {模块} 的 DemoDataGenerator` |

---

## 覆盖率报告

### 文件统计

- **总模块数**：17 个（16 Java + 1 Kotlin）
- **Java 文件**：约 400+ 个
- **测试文件**：约 100+ 个
- **配置文件**：每个模块 1 个 pom.xml + 1 个 application.properties

### 模块覆盖率

| 模块 | 入口文件 | REST API | 约束定义 | 单元测试 | 集成测试 | 覆盖率 |
|------|---------|----------|----------|---------|---------|--------|
| hello-world | ✅ | - | ✅ | ✅ | ✅ | 100% |
| school-timetabling | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| vehicle-routing | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| employee-scheduling | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| maintenance-scheduling | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| food-packaging | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| order-picking | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| facility-location | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| conference-scheduling | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| bed-allocation | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| flight-crew-scheduling | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| meeting-scheduling | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| task-assigning | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| project-job-scheduling | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| sports-league-scheduling | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| tournament-scheduling | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| spring-boot-integration | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |
| kotlin/school-timetabling | ✅ | ✅ | ✅ | ✅ | ✅ | 100% |

### 已忽略目录

- `target/`：Maven 构建输出
- `.gradle/`、`build/`：Gradle 构建输出
- `.github/`：GitHub CI/CD 配置（已记录）
- `*.png`、`*.jpg`：截图文件

---

## 下一步建议

### 对于新开发者

1. **入门顺序**：
   - 先学习 `hello-world`（最简单，无框架）
   - 再学习 `school-timetabling`（经典示例，Quarkus）
   - 最后学习 `vehicle-routing`（复杂概念）

2. **学习路径**：
   ```
   hello-world
      ↓
   school-timetabling (理解 Timeslot 和冲突检测)
      ↓
   vehicle-routing (理解 Chained Through Time 和 Shadow Variables)
      ↓
   employee-scheduling (理解 Load Balancing)
      ↓
   其他感兴趣的模块
   ```

### 对于项目维护

1. **待补充内容**：
   - 每个模块的详细 README 中文翻译
   - 更多单元测试边界情况
   - 性能基准测试

2. **潜在的改进点**：
   - 统一日志格式
   - 添加更多 Justification 示例
   - 补充 Kotlin 版本的更多模块

### 文档维护

本文档应随以下情况更新：

1. 新增模块时
2. Timefold Solver API 重大变更时
3. 架构模式调整时

---

## 相关资源

- **Timefold 官方文档**：https://docs.timefold.ai
- **Timefold GitHub**：https://github.com/TimefoldAI/timefold-solver
- **Timefold 社区**：https://github.com/TimefoldAI/timefold-solver/discussions
