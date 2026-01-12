[根目录](../../CLAUDE.md) > [java](../) > **school-timetabling**

---

# School Timetabling 模块文档

> 最后更新：2026-01-12

---

## 变更记录 (Changelog)

| 日期 | 版本 | 变更内容 |
|------|------|----------|
| 2026-01-12 | 1.0.0 | 初始化模块文档 |

---

## 模块职责

**学校排课**是 Timefold 的经典入门示例，展示如何将课程分配到时间槽和教室，生成最优的课程表。

### 业务场景

- 将 **Lesson（课程）** 分配到 **Timeslot（时间槽）** 和 **Room（教室）**
- 硬约束：同一时间同一教室只能有一节课、同一教师不能同时上两节课、同一学生组不能同时上两节课
- 软约束：教师尽量在固定教室上课、课程尽量连续不分散、学生组尽量不连续上相同科目

### 求解目标

最大化满足软约束，生成对教师和学生都友好的课程表。

---

## 入口与启动

### Maven 坐标

```xml
<groupId>org.acme</groupId>
<artifactId>school-timetabling</artifactId>
<version>1.0-SNAPSHOT</version>
```

### 依赖项

- `quarkus-rest`：REST API
- `quarkus-rest-jackson`：JSON 序列化
- `quarkus-smallrye-openapi`：OpenAPI 文档
- `timefold-solver-quarkus`：Timefold Quarkus 集成
- `timefold-solver-quarkus-jackson`：Jackson 序列化支持
- `webjars`：前端 UI 库（Bootstrap、jQuery）

### 启动方式

```bash
# 开发模式（支持热重载）
mvn quarkus:dev

# 生产构建
mvn package
java -jar target/quarkus-app/quarkus-run.jar

# Native 构建
mvn package -Pnative
./target/school-timetabling-1.0.0-runner
```

### 访问地址

- **应用主页**：http://localhost:8080
- **Swagger UI**：http://localhost:8080/q/swagger-ui
- **OpenAPI JSON**：http://localhost:8080/q/openapi

---

## 对外接口

### REST API 端点

#### 1. TimetableResource（核心求解 API）

```java
@Path("/timetables")
public class TimetableResource {
    // 获取所有作业 ID
    @GET
    Collection<String> list()

    // 提交排课问题开始求解
    @POST
    String solve(Timetable problem)  // 返回 jobId

    // 分析指定问题的分数（不求解）
    @PUT
    @Path("/analyze")
    ScoreAnalysis<HardSoftScore> analyze(Timetable problem, ScoreAnalysisFetchPolicy fetchPolicy)

    // 获取作业的当前最佳解
    @GET
    @Path("/{jobId}")
    Timetable getTimeTable(@PathParam("jobId") String jobId)

    // 获取作业状态和分数
    @GET
    @Path("/{jobId}/status")
    Timetable getStatus(@PathParam("jobId") String jobId)

    // 终止求解并返回当前最佳解
    @DELETE
    @Path("/{jobId}")
    Timetable terminateSolving(@PathParam("jobId") String jobId)
}
```

#### 2. TimetableDemoResource（演示数据 API）

```java
@Path("/demo-data")
public class TimetableDemoResource {
    // 获取可用的演示数据列表
    @GET
    DemoData[] list()  // 返回 [SMALL, LARGE]

    // 获取指定 ID 的演示数据（未求解）
    @GET
    @Path("/{demoDataId}")
    Response generate(@PathParam("demoDataId") DemoData demoData)
}
```

### OpenAPI 示例

**POST /timetables** 请求体：

```json
{
  "name": "1st Semester 2026",
  "timeslots": [
    {
      "id": "1",
      "dayOfWeek": "MONDAY",
      "startTime": "08:30",
      "endTime": "09:30"
    }
  ],
  "rooms": [
    {
      "id": "1",
      "name": "Room A"
    }
  ],
  "lessons": [
    {
      "id": "1",
      "subject": "Math",
      "teacher": "A. Turing",
      "studentGroup": "9th grade"
    }
  ]
}
```

**响应**：

```
"550e8400-e29b-41d4-a716-446655440000"  // jobId
```

---

## 关键依赖与配置

### Maven 依赖版本

```xml
<version.io.quarkus>3.30.2</version.io.quarkus>
<version.ai.timefold.solver>1.29.0</version.ai.timefold.solver>
```

### application.properties 关键配置

```properties
# 求解器运行时长（30秒）
quarkus.timefold.solver.termination.spent-limit=30s

# 并行求解器数量（默认自动）
# timefold.solver-manager.parallel-solver-count=4

# 环境模式（调试时开启 FULL_ASSERT）
# quarkus.timefold.solver.environment-mode=FULL_ASSERT

# 最好分数限制（快速找到可行解）
# quarkus.timefold.solver.termination.best-score-limit=0hard/*soft

# Timefold 日志级别
quarkus.log.category."ai.timefold.solver".level=INFO

# 测试配置
%test.quarkus.timefold.solver.termination.spent-limit=1h
%test.quarkus.timefold.solver.termination.best-score-limit=0hard/*soft

# Enterprise 版本配置
%enterprise.quarkus.timefold.solver.move-thread-count=AUTO
```

### 求解器配置

默认使用 `solverConfig.xml`（如果存在），否则使用 Java 配置。

---

## 数据模型

### 核心领域类

#### 1. Timetable (@PlanningSolution)

```java
@PlanningSolution
public class Timetable {
    private String name;

    @ProblemFactCollectionProperty
    @ValueRangeProvider
    private List<Timeslot> timeslots;        // 时间槽列表

    @ProblemFactCollectionProperty
    @ValueRangeProvider
    private List<Room> rooms;                // 教室列表

    @PlanningEntityCollectionProperty
    private List<Lesson> lessons;            // 课程列表（待分配）

    @PlanningScore
    private HardSoftScore score;             // 分数（硬约束/软约束）

    private SolverStatus solverStatus;       // 求解器状态（非持久化）
}
```

**关键字段说明**：
- `timeslots` 和 `rooms` 是 **Problem Facts**（不变的规划事实）
- `lessons` 是 **Planning Entities**（待优化的实体）
- `score` 由 Timefold 自动计算

#### 2. Lesson (@PlanningEntity)

```java
@PlanningEntity
public class Lesson {
    @PlanningId
    private String id;

    private String subject;          // 科目
    private String teacher;          // 教师
    private String studentGroup;     // 学生组

    @PlanningVariable
    private Timeslot timeslot;       // 分配的时间槽（待优化）

    @PlanningVariable
    private Room room;               // 分配的教室（待优化）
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

### 数据流向

```
用户提交 Timetable (包含未分配的 lessons)
       ↓
SolverManager.solverBuilder()
       ↓
Timefold 求解（分配 timeslot 和 room）
       ↓
最佳解通过事件监听器更新
       ↓
用户通过 jobId 获取最佳解
```

---

## 约束定义

### TimetableConstraintProvider

约束使用 Java Stream API 定义，类型安全且易读。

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

### 硬约束（Hard Constraints）

#### 1. roomConflict - 教室冲突

```java
Constraint roomConflict(ConstraintFactory constraintFactory) {
    return constraintFactory
        .forEachUniquePair(Lesson.class,
            Joiners.equal(Lesson::getTimeslot),
            Joiners.equal(Lesson::getRoom))
        .penalize(HardSoftScore.ONE_HARD)
        .asConstraint("Room conflict");
}
```

**含义**：同一时间同一教室只能有一节课

#### 2. teacherConflict - 教师冲突

```java
Constraint teacherConflict(ConstraintFactory constraintFactory) {
    return constraintFactory
        .forEachUniquePair(Lesson.class,
            Joiners.equal(Lesson::getTimeslot),
            Joiners.equal(Lesson::getTeacher))
        .penalize(HardSoftScore.ONE_HARD)
        .asConstraint("Teacher conflict");
}
```

**含义**：同一教师不能同时上两节课

#### 3. studentGroupConflict - 学生组冲突

```java
Constraint studentGroupConflict(ConstraintFactory constraintFactory) {
    return constraintFactory
        .forEachUniquePair(Lesson.class,
            Joiners.equal(Lesson::getTimeslot),
            Joiners.equal(Lesson::getStudentGroup))
        .penalize(HardSoftScore.ONE_HARD)
        .asConstraint("Student group conflict");
}
```

**含义**：同一学生组不能同时上两节课

### 软约束（Soft Constraints）

#### 1. teacherRoomStability - 教师教室稳定性

```java
Constraint teacherRoomStability(ConstraintFactory constraintFactory) {
    return constraintFactory
        .forEachUniquePair(Lesson.class, Joiners.equal(Lesson::getTeacher))
        .filter((lesson1, lesson2) -> lesson1.getRoom() != lesson2.getRoom())
        .penalize(HardSoftScore.ONE_SOFT)
        .asConstraint("Teacher room stability");
}
```

**含义**：教师尽量在固定教室上课（减少换教室）

#### 2. teacherTimeEfficiency - 教师时间效率

```java
Constraint teacherTimeEfficiency(ConstraintFactory constraintFactory) {
    return constraintFactory
        .forEach(Lesson.class)
        .join(Lesson.class,
            Joiners.equal(Lesson::getTeacher),
            Joiners.equal((lesson) -> lesson.getTimeslot().getDayOfWeek()))
        .filter((lesson1, lesson2) -> {
            Duration between = Duration.between(
                lesson1.getTimeslot().getEndTime(),
                lesson2.getTimeslot().getStartTime());
            return !between.isNegative() && between.compareTo(Duration.ofMinutes(30)) <= 0;
        })
        .reward(HardSoftScore.ONE_SOFT)
        .asConstraint("Teacher time efficiency");
}
```

**含义**：教师的课程尽量连续，不分散

#### 3. studentGroupSubjectVariety - 学生组科目多样性

```java
Constraint studentGroupSubjectVariety(ConstraintFactory constraintFactory) {
    return constraintFactory
        .forEach(Lesson.class)
        .join(Lesson.class,
            Joiners.equal(Lesson::getSubject),
            Joiners.equal(Lesson::getStudentGroup),
            Joiners.equal((lesson) -> lesson.getTimeslot().getDayOfWeek()))
        .filter((lesson1, lesson2) -> {
            Duration between = Duration.between(
                lesson1.getTimeslot().getEndTime(),
                lesson2.getTimeslot().getStartTime());
            return !between.isNegative() && between.compareTo(Duration.ofMinutes(30)) <= 0;
        })
        .penalize(HardSoftScore.ONE_SOFT)
        .asConstraint("Student group subject variety");
}
```

**含义**：学生组不连续上相同科目

---

## 测试与质量

### 测试文件列表

| 测试文件 | 类型 | 覆盖内容 |
|---------|------|----------|
| `TimetableConstraintProviderTest.java` | 约束测试 | 验证每个约束的正确性 |
| `TimetableResourceTest.java` | 单元测试 | REST API 业务逻辑 |
| `TimetableResourceIT.java` | 集成测试 | 端到端求解流程 |
| `TimetableEnvironmentTest.java` | 环境测试 | 依赖注入和配置 |

### 约束测试示例

```java
@QuarkusTest
class TimetableConstraintProviderTest {
    @Inject
    ConstraintVerifier<TimetableConstraintProvider, Timetable> constraintVerifier;

    @Test
    void roomConflict() {
        Lesson firstLesson = new Lesson("1", "Subject1", "Teacher1", "Group1", TIMESLOT1, ROOM1);
        Lesson conflictingLesson = new Lesson("2", "Subject2", "Teacher2", "Group2", TIMESLOT1, ROOM1);
        Lesson nonConflictingLesson = new Lesson("3", "Subject3", "Teacher3", "Group3", TIMESLOT2, ROOM1);

        constraintVerifier.verifyThat(TimetableConstraintProvider::roomConflict)
            .given(firstLesson, conflictingLesson, nonConflictingLesson)
            .penalizesBy(1);  // 期望惩罚 1 分（1对冲突）
    }
}
```

### 运行测试

```bash
# 所有测试
mvn test

# 特定测试类
mvn test -Dtest=TimetableConstraintProviderTest

# 特定测试方法
mvn test -Dtest=TimetableConstraintProviderTest#roomConflict
```

---

## 常见问题 (FAQ)

### Q1: 如何添加新的约束？

**A**: 在 `TimetableConstraintProvider` 中添加新方法：

```java
Constraint myNewConstraint(ConstraintFactory constraintFactory) {
    return constraintFactory
        .forEach(Lesson.class)
        .filter(lesson -> /* 你的条件 */)
        .penalize(HardSoftScore.ONE_SOFT)
        .asConstraint("My new constraint");
}
```

然后在 `defineConstraints` 中注册：

```java
return new Constraint[] {
    // ... 现有约束
    myNewConstraint(constraintFactory)
};
```

### Q2: 为什么我的课程没有被分配？

**A**: 可能原因：
1. **时间槽数量不足**：增加 `timeslots`
2. **教室数量不足**：增加 `rooms`
3. **约束冲突**：检查是否有相互冲突的硬约束
4. **求解时间太短**：增加 `quarkus.timefold.solver.termination.spent-limit`

### Q3: 如何允许课程不被分配？

**A**: 在 Lesson 类中添加 `@PlanningVariable` 的 `nullable = true`：

```java
@PlanningVariable(valueRangeProviderRefs = "timeslots", nullable = true)
private Timeslot timeslot;
```

然后在约束中处理 `null` 值：

```java
.filter((lesson1, lesson2) ->
    lesson1.getTimeslot() != null && lesson2.getTimeslot() != null &&
    lesson1.getTimeslot().equals(lesson2.getTimeslot()))
```

### Q4: 如何自定义求解器配置？

**A**: 创建 `src/main/resources/solverConfig.xml`：

```xml
<solver>
    <solutionClass>org.acme.schooltimetabling.domain.Timetable</solutionClass>
    <entityClass>org.acme.schooltimetabling.domain.Lesson</entityClass>
    <constraintProviderClass>org.acme.schooltimetabling.solver.TimetableConstraintProvider</constraintProviderClass>
    <termination>
        <spentLimit>30s</spentLimit>
    </termination>
</solver>
```

然后在 `application.properties` 中引用：

```properties
quarkus.timefold.solver-config-xml=org/acme/schooltimetabling/solverConfig.xml
```

### Q5: 如何调试求解过程？

**A**: 启用 TRACE 日志：

```properties
quarkus.log.category."ai.timefold.solver".level=TRACE
```

或启用环境模式（检测 Bug）：

```properties
quarkus.timefold.solver.environment-mode=FULL_ASSERT
```

---

## 相关文件清单

### 源代码文件

```
src/main/java/org/acme/schooltimetabling/
├── domain/
│   ├── Lesson.java              # 规划实体
│   ├── Room.java                # 规划事实
│   ├── Timeslot.java            # 规划事实
│   └── Timetable.java           # 规划解决方案
├── rest/
│   ├── TimetableResource.java   # 核心 REST API
│   ├── TimetableDemoResource.java  # 演示数据 API
│   └── exception/
│       ├── ErrorInfo.java
│       ├── TimetableSolverException.java
│       └── TimetableSolverExceptionMapper.java
└── solver/
    └── TimetableConstraintProvider.java  # 约束定义
```

### 测试文件

```
src/test/java/org/acme/schooltimetabling/
├── rest/
│   ├── TimetableResourceTest.java
│   ├── TimetableResourceIT.java
│   └── TimetableEnvironmentTest.java
└── solver/
    └── TimetableConstraintProviderTest.java
```

### 配置文件

```
src/main/resources/
├── application.properties       # Quarkus 配置
├── META-INF/resources/
│   ├── index.html              # Web UI
│   └── app.js                  # 前端逻辑
```

### 构建文件

```
pom.xml                         # Maven 配置
```

---

## 扩展阅读

- **Timefold 官方文档 - 学校排课教程**：https://docs.timefold.ai/learning/tutorials
- **Constraint Stream API**：https://docs.timefold.ai/core/constraint-streams
- **Quarkus 集成**：https://docs.timefold.ai/core/quarkus/introduction
