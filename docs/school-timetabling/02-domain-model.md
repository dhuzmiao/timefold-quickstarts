# 领域模型逐行解析

> **章节目标**：深入理解 Timetable、Lesson、Timeslot、Room 的实现细节，掌握 Timefold 领域模型的设计模式

---

## 学习路径

```
Timetable（规划解决方案）
  ↓
Lesson（规划实体）
  ↓
Timeslot（问题事实）
  ↓
Room（问题事实）
```

---

## 一、Timetable.java - 规划解决方案

### 1.1 类声明与核心注解

**文件路径**：`src/main/java/.../domain/Timetable.java`
**行数**：83 行

```java
package org.acme.schooltimetabling.domain;

import java.util.List;

import ai.timefold.solver.core.api.domain.solution.PlanningEntityCollectionProperty;
import ai.timefold.solver.core.api.domain.solution.PlanningScore;
import ai.timefold.solver.core.api.domain.solution.PlanningSolution;
import ai.timefold.solver.core.api.domain.solution.ProblemFactCollectionProperty;
import ai.timefold.solver.core.api.domain.valuerange.ValueRangeProvider;
import ai.timefold.solver.core.api.score.buildin.hardsoft.HardSoftScore;
import ai.timefold.solver.core.api.solver.SolverStatus;

@PlanningSolution  // ← 第 13 行：核心注解
public class Timetable {
```

**代码逐行解析**：

| 行号 | 代码 | 作用 |
|------|------|------|
| 13 | `@PlanningSolution` | 标记此类为规划解决方案 |
| 1-12 | `import ...` | 导入 Timefold 核心注解和类 |

> 💡 **提示**：`@PlanningSolution` 是必需的，它告诉 Timefold 这是一个包含优化问题的容器类。

---

### 1.2 字段声明与注解详解

```java
    // 第 16 行：业务名称（用于 UI 显示）
    private String name;

    // 第 18-20 行：问题事实 - 时间槽列表
    @ProblemFactCollectionProperty  // 标记为问题事实集合
    @ValueRangeProvider             // 标记为值范围提供者
    private List<Timeslot> timeslots;

    // 第 21-23 行：问题事实 - 教室列表
    @ProblemFactCollectionProperty
    @ValueRangeProvider
    private List<Room> rooms;

    // 第 24-25 行：规划实体集合 - 课程列表
    @PlanningEntityCollectionProperty
    private List<Lesson> lessons;

    // 第 27-28 行：分数（求解器自动计算）
    @PlanningScore
    private HardSoftScore score;

    // 第 31 行：求解器状态（非持久化，仅 UI 使用）
    private SolverStatus solverStatus;
```

**注解深度解析**：

#### `@ProblemFactCollectionProperty`

**作用**：标记字段为问题事实集合。

**含义**：
- 这些数据在求解过程中**不会改变**
- 它们是约束条件的一部分
- 可以在约束定义中引用

**示例**：
```java
// 约束定义中可以引用问题事实
.constraintFactory.forEach(Lesson.class)
    .join(Lesson.class, Joiners.equal(
        (lesson) -> lesson.getTimeslot().getDayOfWeek()))  // ← 引用 Timeslot.dayOfWeek
```

#### `@ValueRangeProvider`

**作用**：为规划变量提供可选值范围。

**配置方式**：
```java
@PlanningSolution
public class Timetable {
    // 方式 1：直接引用字段名（默认）
    @ValueRangeProvider
    private List<Timeslot> timeslots;  // ← 默认 id 为 "timeslots"

    // 方式 2：自定义 id
    @ValueRangeProvider(id = "timeslotRange")
    private List<Timeslot> timeslots;  // ← id 为 "timeslotRange"
}
```

**关联到规划变量**：
```java
@PlanningEntity
public class Lesson {
    // 引用值范围提供者的 id
    @PlanningVariable(valueRangeProviderRefs = "timeslots")  // ← 对应 Timetable.timeslots
    private Timeslot timeslot;

    @PlanningVariable(valueRangeProviderRefs = "rooms")      // ← 对应 Timetable.rooms
    private Room room;
}
```

**数据流向图**：

```
Timetable.timeslots (List<Timeslot>)
  ↓ @ValueRangeProvider
值范围：[Timeslot#1, Timeslot#2, ..., Timeslot#40]
  ↓ @PlanningVariable(valueRangeProviderRefs = "timeslots")
Lesson.timeslot (Timeslot)
  ↓
求解器尝试：timeslots 中的每个值
```

#### `@PlanningEntityCollectionProperty`

**作用**：标记字段为规划实体集合。

**含义**：
- 集合中的每个对象都是规划实体
- 求解器会优化这些实体的规划变量

**示例**：
```java
@PlanningEntityCollectionProperty
private List<Lesson> lessons;  // ← 每个 Lesson 都是规划实体
```

#### `@PlanningScore`

**作用**：标记分数字段。

**关键特性**：
1. **自动计算**：求解器根据约束自动设置
2. **不要手动修改**：手动设置的值会被覆盖
3. **只读访问**：通过 getter 获取分数

**错误示例**：
```java
// ❌ 错误：手动设置分数
timetable.setScore(HardSoftScore.of(0, 0));
```

**正确用法**：
```java
// ✅ 正确：读取分数
HardSoftScore score = timetable.getScore();
System.out.println("Current score: " + score);
```

#### `SolverStatus` 字段

**作用**：存储求解器状态（非持久化）。

**状态枚举**：
```java
public enum SolverStatus {
    NOT_SOLVING,          // 未求解或已完成
    SOLVING,              // 正在求解
    TERMINATING_EARLY     // 正在提前终止
}
```

**使用场景**：
```java
// REST API 层
@GET
@Path("{jobId}")
public Timetable getTimeTable(@PathParam("jobId") String jobId) {
    Timetable timetable = findTimetable(jobId);

    // 获取求解器状态并设置
    SolverStatus status = solverManager.getSolverStatus(jobId);
    timetable.setSolverStatus(status);  // ← 更新状态

    return timetable;
}
```

> ⚠️ **注意**：`solverStatus` 字段不应该被持久化，它仅用于 UI 显示当前求解状态。

---

### 1.3 构造函数解析

```java
    // 第 34-35 行：无参构造函数（Timefold 要求）
    public Timetable() {
    }

    // 第 37-41 行：轻量级构造函数（用于状态查询）
    public Timetable(String name, HardSoftScore score, SolverStatus solverStatus) {
        this.name = name;
        this.score = score;
        this.solverStatus = solverStatus;
    }

    // 第 43-48 行：完整构造函数（用于创建问题）
    public Timetable(String name, List<Timeslot> timeslots, List<Room> rooms, List<Lesson> lessons) {
        this.name = name;
        this.timeslots = timeslots;
        this.rooms = rooms;
        this.lessons = lessons;
    }
```

**构造函数用途对照**：

| 构造函数 | 用途 | 使用场景 |
|---------|------|----------|
| `Timetable()` | 创建空对象 | Jackson 反序列化、Timefold 内部使用 |
| `Timetable(name, score, status)` | 创建轻量级对象 | 状态查询 API（不含完整数据） |
| `Timetable(name, timeslots, rooms, lessons)` | 创建完整问题 | 提交求解时使用 |

**使用示例**：

```java
// 场景 1：提交完整问题
Timetable problem = new Timetable(
    "1st Semester 2026",
    Arrays.asList(timeslot1, timeslot2, ...),
    Arrays.asList(room1, room2, ...),
    Arrays.asList(lesson1, lesson2, ...)
);
String jobId = solverManager.solve(problem);

// 场景 2：查询状态（不返回完整数据）
Timetable status = new Timetable(
    "1st Semester 2026",
    HardSoftScore.of(0, -5),
    SolverStatus.SOLVING
);
```

> 💡 **提示**：无参构造函数是必需的，因为：
> 1. Jackson 反序列化需要
> 2. Timefold 内部创建解决方案副本时需要

---

### 1.4 Getter 和 Setter

```java
    // ************************************************************************
    // Getters and setters
    // ************************************************************************

    public String getName() {
        return name;
    }

    public List<Timeslot> getTimeslots() {
        return timeslots;
    }

    public List<Room> getRooms() {
        return rooms;
    }

    public List<Lesson> getLessons() {
        return lessons;
    }

    public HardSoftScore getScore() {
        return score;
    }

    public SolverStatus getSolverStatus() {
        return solverStatus;
    }

    public void setSolverStatus(SolverStatus solverStatus) {
        this.solverStatus = solverStatus;
    }
```

**观察点**：

1. **只有 `solverStatus` 提供 setter**
   - 其他字段通过构造函数设置
   - `solverStatus` 需要动态更新（求解状态变化）

2. **`score` 没有 setter**
   - 由求解器通过反射自动设置
   - 避免手动修改

3. **所有字段都有 getter**
   - 约束定义中需要引用
   - JSON 序列化需要

---

### 1.5 设计意图总结

| 设计点 | 意图 |
|--------|------|
| `timeslots` 和 `rooms` 使用 `@ProblemFactCollectionProperty` | 它们在求解过程中不会改变 |
| `timeslots` 和 `rooms` 使用 `@ValueRangeProvider` | 为 `Lesson.timeslot` 和 `Lesson.room` 提供值范围 |
| `lessons` 使用 `@PlanningEntityCollectionProperty` | 它是求解器需要优化的对象 |
| `score` 使用 `@PlanningScore` | 求解器自动计算并优化 |
| `solverStatus` 不使用注解 | 非 Timefold 字段，仅用于 UI 显示 |

---

## 二、Lesson.java - 规划实体

### 2.1 类声明与核心注解

**文件路径**：`src/main/java/.../domain/Lesson.java`
**行数**：83 行

```java
package org.acme.schooltimetabling.domain;

import ai.timefold.solver.core.api.domain.entity.PlanningEntity;
import ai.timefold.solver.core.api.domain.lookup.PlanningId;
import ai.timefold.solver.core.api.domain.variable.PlanningVariable;
import com.fasterxml.jackson.annotation.JsonIdentityReference;

@PlanningEntity  // ← 第 8 行：核心注解
public class Lesson {
```

**注解解析**：

| 注解 | 作用 | 必需性 |
|------|------|--------|
| `@PlanningEntity` | 标记此类为规划实体 | ✅ 必需 |
| `@PlanningId` | 标记唯一标识符字段 | ✅ 必需 |
| `@PlanningVariable` | 标记规划变量字段 | ✅ 至少一个 |
| `@JsonIdentityReference` | JSON 序列化使用 ID 引用 | ⚠️ 推荐 |

---

### 2.2 字段声明与注解详解

```java
    // 第 11-12 行：唯一标识符
    @PlanningId
    private String id;

    // 第 14-16 行：业务属性（用于约束判断）
    private String subject;      // 科目
    private String teacher;      // 教师
    private String studentGroup; // 学生组

    // 第 18-20 行：规划变量 1 - 时间槽
    @JsonIdentityReference       // JSON 序列化使用 ID 引用
    @PlanningVariable            // 标记为规划变量
    private Timeslot timeslot;

    // 第 22-24 行：规划变量 2 - 教室
    @JsonIdentityReference
    @PlanningVariable
    private Room room;
```

**注解深度解析**：

#### `@PlanningId`

**作用**：标记实体的唯一标识符。

**要求**：
1. **必须唯一**：在同一解决方案中不能重复
2. **必须不变**：求解过程中不能修改
3. **类型灵活**：可以是 String、Long、UUID 等

**错误示例**：
```java
// ❌ 错误：ID 不唯一
Lesson lesson1 = new Lesson("1", ...);
Lesson lesson2 = new Lesson("1", ...);  // ← 重复 ID

// ❌ 错误：ID 被修改
lesson.setId("2");  // ← 求解过程中修改 ID
```

**正确用法**：
```java
// ✅ 正确：使用唯一且不变的 ID
Lesson lesson1 = new Lesson(UUID.randomUUID().toString(), ...);
Lesson lesson2 = new Lesson(UUID.randomUUID().toString(), ...);

// ✅ 正确：不修改 ID
// lesson.setId(...);  // 不要调用
```

> ⚠️ **注意**：`@PlanningId` 不是数据库主键，它是 Timefold 实体追踪的标识符。

#### `@PlanningVariable`

**作用**：标记字段为规划变量。

**配置参数**：
```java
@PlanningVariable(
    valueRangeProviderRefs = "timeslots",  // 引用值范围提供者的 id
    nullable = false                        // 是否允许 null 值（默认 false）
)
private Timeslot timeslot;
```

**关键属性**：

| 属性 | 类型 | 默认值 | 作用 |
|------|------|--------|------|
| `valueRangeProviderRefs` | String[] | "{}" | 引用值范围提供者的 id |
| `nullable` | boolean | false | 是否允许规划变量为 null |
| `strengthComparatorClass` | Class | None | 自定义值强度比较器 |

**示例 1：基本配置**
```java
@PlanningVariable(valueRangeProviderRefs = "timeslots")
private Timeslot timeslot;
```

**示例 2：允许 null 值（课程可不分配）**
```java
@PlanningVariable(valueRangeProviderRefs = "timeslots", nullable = true)
private Timeslot timeslot;
```

**示例 3：多个规划变量**
```java
@PlanningEntity
public class Lesson {
    @PlanningVariable(valueRangeProviderRefs = "timeslots")
    private Timeslot timeslot;

    @PlanningVariable(valueRangeProviderRefs = "rooms")
    private Room room;
}
```

#### `@JsonIdentityReference`

**作用**：JSON 序列化时使用 ID 引用，避免循环引用和冗余数据。

**问题场景**：
```java
// 没有 @JsonIdentityReference 时的 JSON 输出
{
  "id": "1",
  "subject": "Math",
  "timeslot": {          // ← 嵌套整个对象
    "id": "1",
    "dayOfWeek": "MONDAY",
    "startTime": "08:30",
    "endTime": "09:30"
  },
  "room": {              // ← 嵌套整个对象
    "id": "1",
    "name": "Room A"
  }
}
```

**使用 @JsonIdentityReference 后**：
```java
{
  "id": "1",
  "subject": "Math",
  "timeslot": "1",       // ← 仅引用 ID
  "room": "1"            // ← 仅引用 ID
}
```

**配置方式**：
```java
@JsonIdentityInfo(
    scope = Timeslot.class,  // 作用域
    generator = ObjectIdGenerators.PropertyGenerator.class,
    property = "id"          // 使用 id 属性作为标识
)
public class Timeslot {
    @PlanningId
    private String id;
    // ...
}

@PlanningEntity
public class Lesson {
    @JsonIdentityReference  // 引用 Timeslot 的 ID
    @PlanningVariable
    private Timeslot timeslot;
}
```

---

### 2.3 业务属性 vs 规划变量

**区别对照**：

| 特性 | 业务属性 | 规划变量 |
|------|---------|----------|
| 示例 | `subject`、`teacher`、`studentGroup` | `timeslot`、`room` |
| 作用 | 约束判断的依据 | 求解器的决策变量 |
| 是否变化 | ❌ 不变 | ✅ 会变 |
| 注解 | 无需注解 | `@PlanningVariable` |
| 约束引用 | `lesson.getTeacher()` | `lesson.getTimeslot()` |

**约束定义中的使用**：

```java
// 业务属性用于连接条件
.constraintFactory.forEachUniquePair(Lesson.class,
    Joiners.equal(Lesson::getTeacher))  // ← 使用业务属性

// 规划变量用于连接条件
.constraintFactory.forEachUniquePair(Lesson.class,
    Joiners.equal(Lesson::getTimeslot))  // ← 使用规划变量
```

---

### 2.4 构造函数解析

```java
    // 第 26-27 行：无参构造函数（Timefold 要求）
    public Lesson() {
    }

    // 第 29-34 行：业务数据构造函数（创建未分配的课程）
    public Lesson(String id, String subject, String teacher, String studentGroup) {
        this.id = id;
        this.subject = subject;
        this.teacher = teacher;
        this.studentGroup = studentGroup;
        // timeslot 和 room 为 null
    }

    // 第 36-40 行：完整构造函数（创建已分配的课程）
    public Lesson(String id, String subject, String teacher, String studentGroup,
                  Timeslot timeslot, Room room) {
        this(id, subject, teacher, studentGroup);  // 调用上一个构造函数
        this.timeslot = timeslot;
        this.room = room;
    }
```

**使用场景**：

```java
// 场景 1：创建问题数据（未分配）
Lesson lesson1 = new Lesson("1", "Math", "A. Turing", "9th grade");
// lesson1.timeslot == null
// lesson1.room == null

// 场景 2：创建初始解（已分配）
Lesson lesson2 = new Lesson("2", "Physics", "M. Curie", "10th grade",
                            timeslot1, room1);
// lesson2.timeslot == timeslot1
// lesson2.room == room1
```

> 💡 **提示**：规划变量可以初始化为 `null`，求解器会自动分配值。

---

### 2.5 toString 方法

```java
    // 第 42-45 行：toString 方法
    @Override
    public String toString() {
        return subject + "(" + id + ")";
    }
```

**示例**：
```java
Lesson lesson = new Lesson("1", "Math", "A. Turing", "9th grade");
System.out.println(lesson);  // 输出：Math(1)
```

**用途**：
- 调试时输出对象信息
- 日志记录
- 不包含敏感信息（教师、学生组）

---

### 2.6 Getter 和 Setter

```java
    // ************************************************************************
    // Getters and setters
    // ************************************************************************

    public String getId() {
        return id;
    }

    public String getSubject() {
        return subject;
    }

    public String getTeacher() {
        return teacher;
    }

    public String getStudentGroup() {
        return studentGroup;
    }

    public Timeslot getTimeslot() {
        return timeslot;
    }

    public void setTimeslot(Timeslot timeslot) {  // ← 规划变量需要 setter
        this.timeslot = timeslot;
    }

    public Room getRoom() {
        return room;
    }

    public void setRoom(Room room) {  // ← 规划变量需要 setter
        this.room = room;
    }
```

**观察点**：

1. **规划变量需要 setter**
   - 求解器通过 setter 更新规划变量
   - 必须是 public 或 package-private

2. **业务属性没有 setter**
   - 通过构造函数设置
   - 保持不可变性

3. **所有字段都有 getter**
   - 约束定义中需要引用
   - JSON 序列化需要

> ⚠️ **注意**：规划变量的 setter 必须存在，否则 Timefold 无法更新变量值。

---

## 三、Timeslot.java - 问题事实

### 3.1 类声明与注解

**文件路径**：`src/main/java/.../domain/Timeslot.java`
**行数**：59 行

```java
package org.acme.schooltimetabling.domain;

import java.time.DayOfWeek;
import java.time.LocalTime;

import ai.timefold.solver.core.api.domain.lookup.PlanningId;
import com.fasterxml.jackson.annotation.JsonIdentityInfo;
import com.fasterxml.jackson.annotation.ObjectIdGenerators;

@JsonIdentityInfo(  // ← 第 10 行：JSON 序列化配置
    scope = Timeslot.class,
    generator = ObjectIdGenerators.PropertyGenerator.class,
    property = "id"
)
public class Timeslot {
```

**关键观察**：

1. **没有 `@PlanningEntity` 注解**
   - Timeslot 是问题事实，不是规划实体

2. **使用 `@JsonIdentityInfo`**
   - 配置 JSON 序列化行为
   - 使用 `id` 属性作为唯一标识

---

### 3.2 字段声明

```java
    // 第 13-14 行：唯一标识符
    @PlanningId
    private String id;

    // 第 16-18 行：时间属性
    private DayOfWeek dayOfWeek;  // 星期几
    private LocalTime startTime;  // 开始时间
    private LocalTime endTime;    // 结束时间
```

**为什么 Timeslot 不需要 `@PlanningEntity`？**

| 问题 | Timeslot | Lesson |
|------|----------|--------|
| 是否需要优化？ | ❌ 不变 | ✅ 会变 |
| 注解 | 无需注解 | `@PlanningEntity` |
| 作用 | 提供约束条件 | 被优化的对象 |

**示例**：
```java
// 问题事实：创建后不会改变
Timeslot timeslot = new Timeslot("1", DayOfWeek.MONDAY,
                                 LocalTime.of(8, 30),
                                 LocalTime.of(9, 30));

// 规划实体：求解器会修改
Lesson lesson = new Lesson("1", "Math", "A. Turing", "9th grade");
lesson.setTimeslot(timeslot);  // ← 求解器会重新分配
```

---

### 3.3 构造函数解析

```java
    // 第 20-21 行：无参构造函数
    public Timeslot() {
    }

    // 第 23-28 行：完整构造函数
    public Timeslot(String id, DayOfWeek dayOfWeek, LocalTime startTime, LocalTime endTime) {
        this.id = id;
        this.dayOfWeek = dayOfWeek;
        this.startTime = startTime;
        this.endTime = endTime;
    }

    // 第 30-32 行：便捷构造函数（自动计算结束时间）
    public Timeslot(String id, DayOfWeek dayOfWeek, LocalTime startTime) {
        this(id, dayOfWeek, startTime, startTime.plusMinutes(50));  // ← 默认 50 分钟
    }
```

**使用示例**：

```java
// 方式 1：指定开始和结束时间
Timeslot timeslot1 = new Timeslot("1", DayOfWeek.MONDAY,
                                  LocalTime.of(8, 30),
                                  LocalTime.of(9, 30));

// 方式 2：仅指定开始时间（结束时间自动 +50 分钟）
Timeslot timeslot2 = new Timeslot("2", DayOfWeek.MONDAY,
                                  LocalTime.of(9, 30));
// timeslot2.endTime == 10:20
```

---

### 3.4 toString 方法

```java
    // 第 34-37 行：toString 方法
    @Override
    public String toString() {
        return dayOfWeek + " " + startTime;
    }
```

**示例**：
```java
Timeslot timeslot = new Timeslot("1", DayOfWeek.MONDAY, LocalTime.of(8, 30));
System.out.println(timeslot);  // 输出：MONDAY 08:30
```

---

## 四、Room.java - 问题事实

### 4.1 类声明与注解

**文件路径**：`src/main/java/.../domain/Room.java`
**行数**：40 行

```java
package org.acme.schooltimetabling.domain;

import ai.timefold.solver.core.api.domain.lookup.PlanningId;
import com.fasterxml.jackson.annotation.JsonIdentityInfo;
import com.fasterxml.jackson.annotation.ObjectIdGenerators;

@JsonIdentityInfo(  // ← 第 7 行：JSON 序列化配置
    scope = Room.class,
    generator = ObjectIdGenerators.PropertyGenerator.class,
    property = "id"
)
public class Room {
```

**结构**：与 Timeslot 类似，但更简单（仅 2 个字段）。

---

### 4.2 字段声明

```java
    // 第 10-11 行：唯一标识符
    @PlanningId
    private String id;

    // 第 13 行：教室名称
    private String name;
```

**为什么 Room 更简单？**

| 问题事实 | 字段数量 | 原因 |
|---------|---------|------|
| Timeslot | 4 个 | 需要存储星期几、开始时间、结束时间 |
| Room | 2 个 | 仅需要 ID 和名称 |

---

### 4.3 构造函数

```java
    // 第 15-16 行：无参构造函数
    public Room() {
    }

    // 第 18-21 行：完整构造函数
    public Room(String id, String name) {
        this.id = id;
        this.name = name;
    }
```

---

### 4.4 toString 方法

```java
    // 第 23-26 行：toString 方法
    @Override
    public String toString() {
        return name;
    }
```

---

## 五、领域模型关系图

### 5.1 类层次结构

```
Timetable (@PlanningSolution)
├── timeslots: List<Timeslot> (@ProblemFactCollectionProperty, @ValueRangeProvider)
│   └── Timeslot (@PlanningId: id, dayOfWeek, startTime, endTime)
│
├── rooms: List<Room> (@ProblemFactCollectionProperty, @ValueRangeProvider)
│   └── Room (@PlanningId: id, name)
│
└── lessons: List<Lesson> (@PlanningEntityCollectionProperty)
    └── Lesson (@PlanningEntity)
        ├── @PlanningId: id
        ├── subject, teacher, studentGroup (业务属性)
        ├── timeslot: Timeslot (@PlanningVariable)
        └── room: Room (@PlanningVariable)
```

### 5.2 数据流向

```
┌─────────────────────────────────────────────┐
│  Timetable（解决方案容器）                    │
│  - name: "1st Semester 2026"                │
│  - score: 0hard/-5soft                      │
│  - solverStatus: SOLVING                    │
└─────────────────────────────────────────────┘
                  │
                  ├── timeslots ──→ [Timeslot#1, Timeslot#2, ...]
                  │                   └── 问题事实：MONDAY 08:30
                  │
                  ├── rooms ────────→ [Room#1, Room#2, ...]
                  │                   └── 问题事实："Room A"
                  │
                  └── lessons ───────→ [Lesson#1, Lesson#2, ...]
                                      └── 规划实体：
                                          - timeslot → Timeslot#1  ← 会变
                                          - room → Room#1         ← 会变
```

### 5.3 值范围关联

```
Timetable.timeslots (@ValueRangeProvider)
  ↓
Lesson.timeslot (@PlanningVariable valueRangeProviderRefs = "timeslots")
  ↓
求解器尝试：timeslots 中的每个值

Timetable.rooms (@ValueRangeProvider)
  ↓
Lesson.room (@PlanningVariable valueRangeProviderRefs = "rooms")
  ↓
求解器尝试：rooms 中的每个值
```

---

## 六、设计模式总结

### 6.1 Timefold 注解速查表

| 注解 | 作用 | 位置 | 必需性 |
|------|------|------|--------|
| `@PlanningSolution` | 标记规划解决方案类 | Timetable | ✅ 必需 |
| `@PlanningEntity` | 标记规划实体类 | Lesson | ✅ 必需 |
| `@PlanningVariable` | 标记规划变量字段 | Lesson.timeslot, Lesson.room | ✅ 至少一个 |
| `@ProblemFactCollectionProperty` | 标记问题事实集合 | Timetable.timeslots, Timetable.rooms | ⚠️ 推荐 |
| `@PlanningEntityCollectionProperty` | 标记规划实体集合 | Timetable.lessons | ✅ 必需 |
| `@ValueRangeProvider` | 提供值范围 | Timetable.timeslots, Timetable.rooms | ✅ 必需 |
| `@PlanningScore` | 标记分数字段 | Timetable.score | ✅ 必需 |
| `@PlanningId` | 标记唯一标识符 | 所有类 | ✅ 必需 |

### 6.2 Jackson 注解速查表

| 注解 | 作用 | 位置 |
|------|------|------|
| `@JsonIdentityInfo` | 配置 JSON 序列化使用 ID 引用 | Timeslot、Room |
| `@JsonIdentityReference` | 引用其他对象的 ID | Lesson.timeslot, Lesson.room |

### 6.3 最佳实践

#### ✅ 推荐做法

1. **使用不可变的业务属性**
```java
@PlanningEntity
public class Lesson {
    private final String id;        // ← final，不可变
    private String subject;         // ← 无 setter
    // ...
}
```

2. **提供多个构造函数**
```java
public Lesson() {}  // 无参（Timefold 要求）
public Lesson(String id, String subject, ...) {}  // 业务构造函数
public Lesson(String id, ..., Timeslot timeslot, Room room) {}  // 完整构造函数
```

3. **为规划变量提供 setter**
```java
public void setTimeslot(Timeslot timeslot) {
    this.timeslot = timeslot;
}
```

#### ❌ 避免的做法

1. **不要手动修改规划变量**
```java
// ❌ 错误：手动修改规划变量
lesson.setTimeslot(newTimeslot);  // 应该由求解器管理
```

2. **不要手动设置分数**
```java
// ❌ 错误：手动设置分数
timetable.setScore(HardSoftScore.of(0, 0));  // 应该由求解器计算
```

3. **不要修改 @PlanningId**
```java
// ❌ 错误：修改 ID
lesson.setId("new-id");  // ID 必须唯一且不变
```

---

## 七、思考题

### ❓ 思考 1：为什么 `solverStatus` 字段不需要注解？

<details>
<summary>查看答案</summary>

**答案**：

`solverStatus` 不是 Timefold 的字段，它仅用于 UI 显示：

| 特性 | `solverStatus` | Timefold 字段 |
|------|---------------|-------------|
| 用途 | UI 显示求解状态 | 求解器使用 |
| 是否需要注解 | ❌ 不需要 | ✅ 需要 |
| 是否持久化 | ❌ 否 | ✅ 是 |
| 示例 | `SolverStatus.SOLVING` | `@PlanningScore` |

**代码示例**：
```java
@PlanningSolution
public class Timetable {
    // Timefold 字段（需要注解）
    @PlanningScore
    private HardSoftScore score;

    // 非 Timefold 字段（无需注解）
    private SolverStatus solverStatus;  // ← 仅用于 UI
}
```
</details>

---

### ❓ 思考 2：为什么规划变量需要 setter，而业务属性不需要？

<details>
<summary>查看答案</summary>

**答案**：

**规划变量需要 setter**：
- 求解器通过 setter 更新规划变量的值
- 每次移动（Move）都会调用 setter

**业务属性不需要 setter**：
- 业务属性在求解过程中不会改变
- 通过构造函数设置即可

**代码示例**：
```java
@PlanningEntity
public class Lesson {
    // 业务属性：无 setter（不可变）
    private String subject;
    public String getSubject() { return subject; }
    // public void setSubject(String subject) { }  // ← 不需要

    // 规划变量：有 setter（可变）
    private Timeslot timeslot;
    public Timeslot getTimeslot() { return timeslot; }
    public void setTimeslot(Timeslot timeslot) {  // ← 需要
        this.timeslot = timeslot;
    }
}
```
</details>

---

### ❓ 思考 3：`@JsonIdentityReference` 和 `@JsonIdentityInfo` 如何协同工作？

<details>
<summary>查看答案</summary>

**答案**：

**`@JsonIdentityInfo`**（配置在问题事实类上）：
```java
@JsonIdentityInfo(
    scope = Timeslot.class,
    generator = ObjectIdGenerators.PropertyGenerator.class,
    property = "id"
)
public class Timeslot {
    @PlanningId
    private String id;  // ← 使用 id 作为标识
}
```

**`@JsonIdentityReference`**（配置在规划实体类上）：
```java
@PlanningEntity
public class Lesson {
    @JsonIdentityReference  // ← 引用 Timeslot 的 ID
    @PlanningVariable
    private Timeslot timeslot;
}
```

**协同效果**：
```json
// 序列化时
{
  "id": "1",
  "subject": "Math",
  "timeslot": "1"  // ← 仅引用 ID，而不是整个对象
}

// 反序列化时
// Timefold 会根据 ID "1" 查找对应的 Timeslot 对象
```

**优势**：
1. 避免 JSON 循环引用
2. 减少数据传输量
3. 提高性能
</details>

---

## 八、扩展阅读

- **Timefold 官方文档 - 领域模型**：https://docs.timefold.ai/core/concepts/domain-model
- **规划解决方案设计指南**：https://docs.timefold.ai/core/concepts/solution
- **规划实体设计指南**：https://docs.timefold.ai/core/concepts/entity

---

## 九、下一步

**恭喜！** 🎉 您已经深入理解了 Timetable 的领域模型。

**下一章节**：[03-constraints.md](./03-constraints.md) - 约束定义逐行解析

**学习目标**：
- 深入理解 6 个约束的实现细节
- 掌握 Constraint Stream API 的使用模式
- 理解硬约束和软约束的区别
