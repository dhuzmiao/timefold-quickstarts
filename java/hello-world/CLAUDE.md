[根目录](../../CLAUDE.md) > [java](../) > **hello-world**

---

# Hello World 模块文档

> 最后更新：2026-01-12

---

## 变更记录 (Changelog)

| 日期 | 版本 | 变更内容 |
|------|------|----------|
| 2026-01-12 | 1.0.0 | 初始化模块文档 |

---

## 模块职责

**Hello World** 是 Timefold 最简单的入门示例，展示了不依赖任何框架（Quarkus/Spring Boot）的纯 Java 使用方式。

### 特点

- **零框架依赖**：仅使用 Timefold Solver Core
- **命令行运行**：通过 `main()` 方法直接执行
- **控制台输出**：打印结果到控制台，无 Web UI
- **快速入门**：适合理解 Timefold 的核心概念

### 学习目标

通过本模块，你将学习：

1. 如何定义 **PlanningSolution**（解决方案）
2. 如何定义 **PlanningEntity**（规划实体）
3. 如何使用 **ConstraintProvider** 定义约束
4. 如何使用 **SolverFactory** 创建和运行求解器
5. 如何解读求解结果

---

## 入口与启动

### Maven 坐标

```xml
<groupId>org.acme</groupId>
<artifactId>hello-world-school-timetabling</artifactId>
<version>1.0-SNAPSHOT</version>
```

### 依赖项

```xml
<dependencies>
    <!-- Timefold 核心库 -->
    <dependency>
        <groupId>ai.timefold.solver</groupId>
        <artifactId>timefold-solver-core</artifactId>
    </dependency>

    <!-- 日志（运行时） -->
    <dependency>
        <groupId>ch.qos.logback</groupId>
        <artifactId>logback-classic</artifactId>
        <scope>runtime</scope>
    </dependency>

    <!-- 测试 -->
    <dependency>
        <groupId>ai.timefold.solver</groupId>
        <artifactId>timefold-solver-test</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.junit.jupiter</groupId>
        <artifactId>junit-jupiter</artifactId>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>org.assertj</groupId>
        <artifactId>assertj-core</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

### 启动方式

```bash
# 方式 1：使用 Maven exec 插件
mvn exec:java

# 方式 2：打包后运行
mvn package
java -jar target/hello-world-run.jar

# 方式 3：直接运行主类
mvn compile
mvn exec:java -Dexec.mainClass="org.acme.schooltimetabling.TimetableApp"
```

### 输出示例

```
...
INFO  o.a.s.TimetableApp - |
INFO  o.a.s.TimetableApp - |            | Room A     | Room B     | Room C     |
INFO  o.a.s.TimetableApp - |------------|------------|------------|------------|
INFO  o.a.s.TimetableApp - | MON 08:30  | Math       | Chemistry  | Biology    |
INFO  o.a.s.TimetableApp - |            | A. Turing  | M. Curie   | C. Darwin  |
INFO  o.a.s.TimetableApp - |            | 9th grade  | 9th grade  | 9th grade  |
INFO  o.a.s.TimetableApp - |------------|------------|------------|------------|
...
```

---

## 数据模型

### 核心领域类

与 `school-timetabling` 模块使用相同的数据模型（因为都是学校排课问题）：

#### 1. Timetable (@PlanningSolution)

```java
@PlanningSolution
public class Timetable {
    private String name;

    @ProblemFactCollectionProperty
    @ValueRangeProvider
    private List<Timeslot> timeslots;

    @ProblemFactCollectionProperty
    @ValueRangeProvider
    private List<Room> rooms;

    @PlanningEntityCollectionProperty
    private List<Lesson> lessons;

    @PlanningScore
    private HardSoftScore score;
}
```

#### 2. Lesson (@PlanningEntity)

```java
@PlanningEntity
public class Lesson {
    @PlanningId
    private String id;
    private String subject;
    private String teacher;
    private String studentGroup;

    @PlanningVariable
    private Timeslot timeslot;

    @PlanningVariable
    private Room room;
}
```

#### 3. Timeslot (@ProblemFact)

```java
public class Timeslot {
    @PlanningId
    private String id;
    private DayOfWeek dayOfWeek;
    private LocalTime startTime;
    private LocalTime endTime;
}
```

#### 4. Room (@ProblemFact)

```java
public class Room {
    @PlanningId
    private String id;
    private String name;
}
```

---

## 约束定义

### TimetableConstraintProvider

与 `school-timetabling` 模块使用相同的约束定义：

```java
public class TimetableConstraintProvider implements ConstraintProvider {
    @Override
    public Constraint[] defineConstraints(ConstraintFactory constraintFactory) {
        return new Constraint[] {
            // 硬约束
            roomConflict(constraintFactory),
            teacherConflict(constraintFactory),
            studentGroupConflict(constraintFactory),
            // 软约束
            teacherRoomStability(constraintFactory),
            teacherTimeEfficiency(constraintFactory),
            studentGroupSubjectVariety(constraintFactory)
        };
    }
}
```

---

## 主程序流程

### TimetableApp.main()

```java
public static void main(String[] args) {
    // 1. 创建 SolverFactory
    SolverFactory<Timetable> solverFactory = SolverFactory.create(new SolverConfig()
        .withSolutionClass(Timetable.class)
        .withEntityClasses(Lesson.class)
        .withConstraintProviderClass(TimetableConstraintProvider.class)
        .withTerminationSpentLimit(Duration.ofSeconds(5)));

    // 2. 加载问题
    Timetable problem = generateDemoData(DemoData.SMALL);

    // 3. 创建并运行求解器
    Solver<Timetable> solver = solverFactory.buildSolver();
    Timetable solution = solver.solve(problem);

    // 4. 输出结果
    printTimetable(solution);
}
```

### 流程图

```
SolverFactory.create(SolverConfig)
       ↓
    buildSolver()
       ↓
    solver.solve(problem)
       ↓
    [Timefold 内部优化]
       ↓
    返回最佳解 solution
       ↓
    打印课程表
```

---

## 测试与质量

### 测试文件

| 测试文件 | 类型 | 覆盖内容 |
|---------|------|----------|
| `TimetableConstraintProviderTest.java` | 约束测试 | 验证约束正确性 |
| `TimetableEnvironmentTest.java` | 环境测试 | 求解器环境 |
| `JarWithDependenciesIT.java` | 集成测试 | JAR 包运行 |

### 运行测试

```bash
mvn test
```

---

## 与其他模块的区别

### Hello World vs School Timetabling (Quarkus)

| 特性 | Hello World | School Timetabling (Quarkus) |
|------|-------------|------------------------------|
| 框架依赖 | 无 | Quarkus |
| 运行方式 | 命令行 main() | Quarkus dev mode / JAR |
| REST API | 无 | JAX-RS (Jackson) |
| Web UI | 无 | Bootstrap + jQuery |
| SolverManager | 无 | 有（支持多线程） |
| 适用场景 | 学习核心概念 | 生产环境 |
| 启动时间 | 极快 | 较慢（Quarkus 启动） |
| 内存占用 | 最小 | 较大 |

### 何时使用 Hello World？

**适合**：
- 学习 Timefold 核心概念
- 快速原型开发
- 嵌入式应用（如批处理作业）

**不适合**：
- 需要 REST API 的 Web 应用
- 需要实时监控求解进度
- 需要管理多个并发求解任务

---

## 代码清单

### 完整的主程序

```java
package org.acme.schooltimetabling;

import ai.timefold.solver.core.api.solver.Solver;
import ai.timefold.solver.core.api.solver.SolverFactory;
import ai.timefold.solver.core.config.solver.SolverConfig;
import org.acme.schooltimetabling.domain.*;
import org.acme.schooltimetabling.solver.TimetableConstraintProvider;

import java.time.Duration;
import java.util.List;

public class TimetableApp {

    public static void main(String[] args) {
        // 创建 SolverFactory
        SolverFactory<Timetable> solverFactory = SolverFactory.create(new SolverConfig()
            .withSolutionClass(Timetable.class)
            .withEntityClasses(Lesson.class)
            .withConstraintProviderClass(TimetableConstraintProvider.class)
            .withTerminationSpentLimit(Duration.ofSeconds(5)));

        // 加载问题
        Timetable problem = generateDemoData();

        // 求解
        Solver<Timetable> solver = solverFactory.buildSolver();
        Timetable solution = solver.solve(problem);

        // 输出结果
        printTimetable(solution);
    }

    private static Timetable generateDemoData() {
        // 创建时间槽、教室、课程
        List<Timeslot> timeslots = List.of(
            new Timeslot("1", DayOfWeek.MONDAY, LocalTime.of(8, 30), LocalTime.of(9, 30)),
            new Timeslot("2", DayOfWeek.MONDAY, LocalTime.of(9, 30), LocalTime.of(10, 30))
        );
        List<Room> rooms = List.of(
            new Room("1", "Room A"),
            new Room("2", "Room B")
        );
        List<Lesson> lessons = List.of(
            new Lesson("1", "Math", "A. Turing", "9th grade"),
            new Lesson("2", "Chemistry", "M. Curie", "9th grade")
        );
        return new Timetable("Demo", timeslots, rooms, lessons);
    }

    private static void printTimetable(Timetable timetable) {
        System.out.println("Score: " + timetable.getScore());
        // 打印课程表...
    }
}
```

---

## 常见问题 (FAQ)

### Q1: Hello World 与 Quarkus 版本有什么不同？

**A**: 核心算法完全相同，区别在于：

- Hello World：无框架，直接调用 `Solver` API
- Quarkus 版本：使用 `SolverManager`，支持 REST API 和并发求解

### Q2: 如何调整求解时间？

**A**: 修改 `SolverConfig`：

```java
.withTerminationSpentLimit(Duration.ofMinutes(5))  // 改为 5 分钟
```

### Q3: 如何添加日志？

**A**: 使用 SLF4J：

```java
private static final Logger LOGGER = LoggerFactory.getLogger(TimetableApp.class);

LOGGER.info("Solving...");
LOGGER.info("Best score: {}", solution.getScore());
```

### Q4: 如何导出为可执行 JAR？

**A**: 使用 Maven Assembly Plugin（已配置）：

```bash
mvn package
# 生成的 JAR: target/hello-world-run.jar
java -jar target/hello-world-run.jar
```

### Q5: 能否在 IDE 中直接运行？

**A**: 可以，直接运行 `TimetableApp.main()` 方法即可。

---

## 相关文件清单

### 源代码文件

```
src/main/java/org/acme/schooltimetabling/
├── TimetableApp.java              # 主程序入口
├── domain/
│   ├── Lesson.java
│   ├── Room.java
│   ├── Timeslot.java
│   └── Timetable.java
└── solver/
    └── TimetableConstraintProvider.java
```

### 测试文件

```
src/test/java/org/acme/schooltimetabling/
├── solver/
│   ├── TimetableConstraintProviderTest.java
│   └── TimetableEnvironmentTest.java
└── JarWithDependenciesIT.java
```

### 配置文件

```
src/main/resources/
└── logback.xml                    # Logback 配置
src/assembly/
└── jar-with-dependencies-and-services.xml  # Assembly 配置
```

---

## 扩展阅读

- **Timefold 核心概念**：https://docs.timefold.ai/core/planning-problem
- **SolverFactory API**：https://docs.timefold.ai/core/solver-configuration
- **从 Hello World 到生产应用**：https://docs.timefold.ai/learning/tutorials
