# 核心概念

> **章节目标**：建立约束规划的理论认知框架，理解 Timefold 的核心概念和求解原理

---

## 学习路径

```
约束规划是什么
  ↓
Timefold 核心概念
  ↓
求解器工作原理
  ↓
分数计算机制
```

---

## 一、什么是约束规划问题

### 1.1 业务场景

想象你是学校的教务管理员，需要为本学期安排课程表：

**输入数据**：
- 10 位教师
- 20 个学生组
- 6 间教室
- 每周 40 个时间槽（周一至周五，每天 8 节课）
- 120 节课待安排

**约束条件**：
- ❌ **硬约束**（必须满足）：
  - 同一时间同一教室只能有一节课
  - 同一教师不能同时上两节课
  - 同一学生组不能同时上两节课

- ⚠️ **软约束**（尽量满足）：
  - 教师尽量在固定教室上课
  - 教师的课程尽量连续不分散
  - 学生组不连续上相同科目

**求解目标**：
> 找到一个课程表安排，满足所有硬约束，且尽可能多地满足软约束

### 1.2 为什么这是一个困难的问题？

**搜索空间的规模**：

假设每节课可以分配到：
- 40 个时间槽 × 6 间教室 = 240 种可能

那么 120 节课的总分配方式：
```
240^120 ≈ 10^287 种可能
```

这比宇宙中的原子总数（约 10^80）还要多！

**穷举法不可行**：
- 即使每秒检查 10 亿个解
- 检查完所有解需要 10^270 年

**解决方案**：使用**启发式搜索算法**，在有限时间内找到"足够好"的解。

---

## 二、Timefold 核心概念

### 2.1 规划解决方案（PlanningSolution）

**定义**：包含整个优化问题的数据结构。

**组成部分**：

| 组成部分 | 作用 | 示例 |
|---------|------|------|
| **问题事实（Problem Facts）** | 不变的约束条件 | 时间槽、教室 |
| **规划实体（Planning Entities）** | 待优化的对象 | 课程（Lesson） |
| **规划变量（Planning Variables）** | 实体的待优化属性 | 课程的时间槽、教室 |
| **分数（Score）** | 解的质量评估 | HardSoftScore |

**代码对照**：

```java
// 文件：src/main/java/.../domain/Timetable.java

@PlanningSolution  // ← 标记为规划解决方案
public class Timetable {
    // 问题事实：时间槽（不变）
    @ProblemFactCollectionProperty
    @ValueRangeProvider
    private List<Timeslot> timeslots;

    // 问题事实：教室（不变）
    @ProblemFactCollectionProperty
    @ValueRangeProvider
    private List<Room> rooms;

    // 规划实体：课程（待优化）
    @PlanningEntityCollectionProperty
    private List<Lesson> lessons;

    // 分数（求解器自动计算）
    @PlanningScore
    private HardSoftScore score;
}
```

### 2.2 问题事实 vs 规划实体

**问题事实（Problem Facts）**：

> 在求解过程中不会改变的数据，用于约束判断和值范围提供。

**示例**：
- `Timeslot`（时间槽）：周一 8:30-9:30、周一 9:30-10:30...
- `Room`（教室）：Room A、Room B、Room C...

**规划实体（Planning Entities）**：

> 求解器需要优化的对象，其规划变量会被重新分配。

**示例**：
- `Lesson`（课程）：每节课需要分配到特定的时间槽和教室

**代码对照**：

```java
// 问题事实（不需要 @PlanningEntity 注解）
public class Timeslot {
    @PlanningId
    private String id;
    private DayOfWeek dayOfWeek;
    private LocalTime startTime;
    private LocalTime endTime;
}

// 规划实体（需要 @PlanningEntity 注解）
@PlanningEntity
public class Lesson {
    @PlanningId
    private String id;
    private String subject;
    private String teacher;
    private String studentGroup;

    // 规划变量：待求解
    @PlanningVariable(valueRangeProviderRefs = "timeslots")
    private Timeslot timeslot;

    @PlanningVariable(valueRangeProviderRefs = "rooms")
    private Room room;
}
```

**关键区别**：

| 特性 | 问题事实 | 规划实体 |
|------|---------|----------|
| 是否变化 | ❌ 不变 | ✅ 会变 |
| 作用 | 提供约束条件 | 被优化的对象 |
| 注解 | 无需特殊注解 | `@PlanningEntity` |
| 示例 | Timeslot、Room | Lesson |

### 2.3 规划变量与值范围

**规划变量（Planning Variable）**：

> 规划实体的属性，求解器会尝试所有可能的分配组合。

**值范围（Value Range）**：

> 规划变量可以取值的集合。

**示例**：

```java
@PlanningEntity
public class Lesson {
    // 规划变量 1：时间槽
    @PlanningVariable(valueRangeProviderRefs = "timeslots")
    private Timeslot timeslot;
    // ↑ 值范围：[Timeslot#1, Timeslot#2, ..., Timeslot#40]

    // 规划变量 2：教室
    @PlanningVariable(valueRangeProviderRefs = "rooms")
    private Room room;
    // ↑ 值范围：[Room#1, Room#2, ..., Room#6]
}
```

**值范围配置**：

```java
@PlanningSolution
public class Timetable {
    // 值范围提供者：为 Lesson.timeslot 提供值范围
    @ProblemFactCollectionProperty
    @ValueRangeProvider  // ← 标记为值范围提供者
    private List<Timeslot> timeslots;

    // 值范围提供者：为 Lesson.room 提供值范围
    @ProblemFactCollectionProperty
    @ValueRangeProvider
    private List<Room> rooms;
}
```

**数据流向**：

```
Timetable.timeslots (值范围)
  ↓
Lesson.timeslot (规划变量)
  ↓
求解器尝试：timeslots 中的每个值
```

### 2.4 分数类型

**HardSoftScore**：由两部分组成

| 部分 | 含义 | 优先级 | 目标 |
|------|------|--------|------|
| **Hard Score** | 硬约束分数 | 高 | 0（无违反） |
| **Soft Score** | 软约束分数 | 低 | 越小越好 |

**分数格式**：`[hard]hard/[soft]soft`

**示例**：

| 分数 | 含义 | 是否可行 |
|------|------|----------|
| `0hard/-5soft` | 无硬约束违反，5 个软约束违反 | ✅ 可行 |
| `2hard/-3soft` | 2 个硬约束违反，3 个软约束违反 | ❌ 不可行 |
| `0hard/0soft` | 完美解 | ✅ 完美 |

**分数比较规则**：

```
1. 先比较 hard 分数：越小越好
   0hard/-10soft  >  1hard/-100soft

2. hard 相等时，比较 soft 分数：越小越好
   0hard/-5soft  >  0hard/-10soft
```

**代码对照**：

```java
@PlanningSolution
public class Timetable {
    @PlanningScore
    private HardSoftScore score;  // ← 分数字段（求解器自动计算）
}
```

---

## 三、Timefold 求解原理

### 3.1 局部搜索算法

**核心思想**：

1. 从一个**初始解**开始（通常是随机分配）
2. 评估当前解的**分数**
3. 应用一个**移动**（Move）生成新解
4. 如果新解更好，**接受**移动
5. 重复步骤 2-4，直到**终止条件**满足

**流程图**：

```
┌─────────────────────────────────────────┐
│  初始解（随机分配）                       │
│  Score: -10hard/-50soft                 │
└─────────────────┬───────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│  应用移动：交换 Lesson#1 和 Lesson#2 的时间槽 │
└─────────────────┬───────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│  新解                                    │
│  Score: -10hard/-45soft  ← 软约束改善    │
└─────────────────┬───────────────────────┘
                  ↓
            接受移动 ✅
                  ↓
        成为新的当前解
                  ↓
             继续搜索...
```

### 3.2 移动算子（Move）

**定义**：从一个解转换到另一个解的操作。

**常见移动类型**：

#### 1. Change Move（更改移动）

```
更改单个实体的规划变量：

Lesson#1.timeslot: Timeslot#1  →  Timeslot#2
Lesson#1.room:     Room#1      →  Room#2
```

**代码**：

```java
class LessonChangeMove extends AbstractMove<...> {
    private Lesson lesson;
    private Timeslot toTimeslot;
    private Room toRoom;

    @Override
    public Timetable doExecute(Timetable solution) {
        // 更新课程的时间槽和教室
        Lesson movedLesson = solution.findLesson(lesson.getId());
        movedLesson.setTimeslot(toTimeslot);
        movedLesson.setRoom(toRoom);
        return solution;
    }
}
```

#### 2. Swap Move（交换移动）

```
交换两个实体的规划变量：

Lesson#1.timeslot ↔ Lesson#2.timeslot
Lesson#1.room     ↔ Lesson#2.room
```

**代码**：

```java
class LessonSwapMove extends AbstractMove<...> {
    private Lesson leftLesson;
    private Lesson rightLesson;

    @Override
    public Timetable doExecute(Timetable solution) {
        // 交换两节课的时间槽和教室
        Timeslot tempTimeslot = leftLesson.getTimeslot();
        Room tempRoom = leftLesson.getRoom();

        leftLesson.setTimeslot(rightLesson.getTimeslot());
        leftLesson.setRoom(rightLesson.getRoom());

        rightLesson.setTimeslot(tempTimeslot);
        rightLesson.setRoom(tempRoom);

        return solution;
    }
}
```

### 3.3 搜索策略

**Tabu Search（禁忌搜索）**：

- 避免回到最近访问过的解
- 使用"禁忌表"记录最近的移动
- 可以逃离局部最优

**Simulated Annealing（模拟退火）**：

- 以一定概率接受更差的解
- 温度越高，接受差解的概率越大
- 随时间降低温度（降低接受差解的概率）

**Late Acceptance（延迟接受）**：

- 与最近几次迭代的最佳解比较
- 不一定是当前解

**代码配置**：

```xml
<!-- solverConfig.xml -->
<solver>
    <moveThreadCount>AUTO</moveThreadCount>
    <termination>
        <spentLimit>30s</spentLimit>
    </termination>
    <constructionHeuristic>FIRST_FIT</constructionHeuristic>
    <localSearch>
        <unionMoveSelector>
            <changeMoveSelector />
            <swapMoveSelector />
        </unionMoveSelector>
        <acceptor>
            <entityTabuSize>7</entityTabuSize>  <!-- Tabu Search -->
        </acceptor>
        <forager>
            <acceptedCountLimit>1000</acceptedCountLimit>
        </forager>
    </localSearch>
</solver>
```

### 3.4 分数计算与约束流

**约束流（Constraint Streams）**：

> Timefold 的类型安全的约束定义 API，类似 Java Stream API。

**核心优势**：

| 特性 | Constraint Streams | Drools 规则文件 |
|------|-------------------|----------------|
| 类型安全 | ✅ 编译时检查 | ❌ 运行时错误 |
| 可读性 | ✅ 类似 SQL | ⚠️ 需学习 DRL |
| 调试 | ✅ IDE 支持 | ❌ 困难 |
| 性能 | ✅ 增量计算 | ✅ 增量计算 |

**示例**：

```java
// 约束：同一时间同一教室只能有一节课
Constraint roomConflict(ConstraintFactory constraintFactory) {
    return constraintFactory
        // 遍历所有课程对
        .forEachUniquePair(Lesson.class,
            // 筛选条件：同一时间槽
            Joiners.equal(Lesson::getTimeslot),
            // 筛选条件：同一教室
            Joiners.equal(Lesson::getRoom))
        // 惩罚：每对冲突课程 +1 硬约束分数
        .penalize(HardSoftScore.ONE_HARD)
        // 创建约束
        .asConstraint("Room conflict");
}
```

**增量计算**：

```
初始移动：
Lesson#1: Timeslot#1, Room#1
Lesson#2: Timeslot#1, Room#1
→ roomConflict 惩罚：1hard

移动后：
Lesson#1: Timeslot#1, Room#2  ← 移动
Lesson#2: Timeslot#1, Room#1
→ roomConflict 惩罚：0hard  ← 无冲突

分数变化：+1hard（改善）
```

**增量计算的优势**：
- 不需要重新计算所有约束
- 只重新计算受影响的约束
- 大幅提升性能

---

## 四、完整求解流程

### 4.1 数据流向图

```
┌─────────────────────────────────────────────┐
│  1. 准备问题数据                              │
│  - 创建 Timetable 对象                       │
│  - 设置 timeslots（40 个）                   │
│  - 设置 rooms（6 个）                        │
│  - 设置 lessons（120 个，未分配）            │
└─────────────────┬───────────────────────────┘
                  ↓
┌─────────────────────────────────────────────┐
│  2. 初始解生成（Construction Heuristic）     │
│  - 随机分配 timeslot 和 room 给 lessons      │
│  - Score: -8hard/-120soft（初始解）         │
└─────────────────┬───────────────────────────┘
                  ↓
┌─────────────────────────────────────────────┐
│  3. 局部搜索（Local Search）                 │
│  ┌─────────────────────────────────────┐   │
│  │  迭代 1：应用 Change Move            │   │
│  │  Score: -8hard/-115soft  ← 改善     │   │
│  └─────────────────────────────────────┘   │
│  ┌─────────────────────────────────────┐   │
│  │  迭代 2：应用 Swap Move              │   │
│  │  Score: -7hard/-110soft  ← 改善     │   │
│  └─────────────────────────────────────┘   │
│  ...                                        │
│  ┌─────────────────────────────────────┐   │
│  │  迭代 N：最终解                      │   │
│  │  Score: 0hard/-8soft  ← 最优解      │   │
│  └─────────────────────────────────────┘   │
└─────────────────┬───────────────────────────┘
                  ↓
┌─────────────────────────────────────────────┐
│  4. 终止条件满足                              │
│  - 求解时间达到 30 秒                         │
│  - 或找到完美解（0hard/0soft）              │
└─────────────────────────────────────────────┘
```

### 4.2 异步求解模式

**REST API 端点**：

```java
@POST
public String solve(Timetable problem) {
    String jobId = UUID.randomUUID().toString();

    // 异步启动求解（非阻塞）
    solverManager.solveBuilder()
        .withProblemId(jobId)
        .withProblemFinder(id -> findProblem(id))
        .withBestSolutionEventConsumer(event -> {
            // 每次找到更好解时触发
            updateSolution(event.solution());
        })
        .run();  // 立即返回

    return jobId;  // ← 立即返回 jobId
}
```

**客户端轮询**：

```javascript
// 1. 提交求解
const jobId = await POST("/timetables", problem);

// 2. 轮询获取最佳解
setInterval(async () => {
    const solution = await GET(`/timetables/${jobId}`);
    updateUI(solution);
}, 2000);  // 每 2 秒
```

---

## 五、关键知识点总结

### 5.1 Timefold 注解速查表

| 注解 | 作用 | 位置 |
|------|------|------|
| `@PlanningSolution` | 标记规划解决方案类 | Timetable |
| `@PlanningEntity` | 标记规划实体类 | Lesson |
| `@PlanningVariable` | 标记规划变量 | Lesson.timeslot, Lesson.room |
| `@ProblemFactCollectionProperty` | 标记问题事实集合 | Timetable.timeslots, Timetable.rooms |
| `@PlanningEntityCollectionProperty` | 标记规划实体集合 | Timetable.lessons |
| `@ValueRangeProvider` | 提供值范围 | Timetable.timeslots, Timetable.rooms |
| `@PlanningScore` | 标记分数字段 | Timetable.score |
| `@PlanningId` | 标记唯一标识符 | 所有领域类 |

### 5.2 核心概念对照表

| 理论概念 | 代码实现 | 示例值 |
|---------|---------|--------|
| 规划解决方案 | `@PlanningSolution` class | Timetable |
| 问题事实 | 无需注解的类 | Timeslot、Room |
| 规划实体 | `@PlanningEntity` class | Lesson |
| 规划变量 | `@PlanningVariable` 字段 | Lesson.timeslot、Lesson.room |
| 值范围 | `@ValueRangeProvider` 集合 | timeslots、rooms |
| 分数 | `@PlanningScore` 字段 | HardSoftScore |
| 约束 | `Constraint` 方法 | roomConflict、teacherConflict |

### 5.3 求解流程关键步骤

```
1️⃣ 定义领域模型（@PlanningSolution、@PlanningEntity）
2️⃣ 定义约束（ConstraintProvider）
3️⃣ 配置求解器（solverConfig.xml 或 application.properties）
4️⃣ 提交问题（SolverManager.solveBuilder()）
5️⃣ 获取最佳解（轮询或事件监听）
```

---

## 六、思考题

### ❓ 思考 1：为什么 score 字段不需要手动设置？

<details>
<summary>查看答案</summary>

**答案**：

`@PlanningScore` 标记的字段由求解器自动管理：

1. 求解器根据约束自动计算分数
2. 每次移动后重新评估
3. 通过约束流增量计算（高效）

**如果手动设置会怎样？**

```java
// ❌ 错误：手动设置分数会被求解器覆盖
timetable.setScore(HardSoftScore.of(0, 0));

// ✅ 正确：让求解器自动计算
// timetable.setScore(...)  // 不要调用
```
</details>

---

### ❓ 思考 2：为什么问题事实不需要 `@PlanningEntity` 注解？

<details>
<summary>查看答案</summary>

**答案**：

问题事实（Problem Facts）在求解过程中**不会改变**：

| 特性 | 问题事实 | 规划实体 |
|------|---------|----------|
| 是否变化 | ❌ 不变 | ✅ 会变 |
| 需要注解 | ❌ 不需要 | ✅ 需要 `@PlanningEntity` |
| 示例 | Timeslot、Room | Lesson |

**问题事实的作用**：
1. 提供约束条件（如时间槽数量）
2. 为规划变量提供值范围
3. 在约束判断中使用（如 `lesson.getTimeslot().equals(other.getTimeslot())`）

**代码示例**：

```java
// 问题事实：无需注解
public class Timeslot {
    @PlanningId
    private String id;
    // ...
}

// 规划实体：需要注解
@PlanningEntity
public class Lesson {
    @PlanningId
    private String id;
    @PlanningVariable
    private Timeslot timeslot;  // 引用问题事实
    // ...
}
```
</details>

---

### ❓ 思考 3：HardSoftScore 的比较规则是什么？

<details>
<summary>查看答案</summary>

**答案**：

分数比较遵循**字典序**：

```
1. 先比较 hard 分数：越小越好
   0hard/-10soft  >  1hard/-100soft
   (无硬约束违反)  >  (有硬约束违反)

2. hard 相等时，比较 soft 分数：越小越好
   0hard/-5soft  >  0hard/-10soft
   (软约束违反少)  >  (软约束违反多)
```

**示例排序**（从优到劣）：

| 排名 | 分数 | 可行性 | 说明 |
|------|------|--------|------|
| 1 | `0hard/0soft` | ✅ 完美 | 无任何约束违反 |
| 2 | `0hard/-5soft` | ✅ 可行 | 少量软约束违反 |
| 3 | `0hard/-10soft` | ✅ 可行 | 较多软约束违反 |
| 4 | `1hard/-100soft` | ❌ 不可行 | 有硬约束违反 |
| 5 | `2hard/-50soft` | ❌ 不可行 | 更多硬约束违反 |

**代码验证**：

```java
HardSoftScore score1 = HardSoftScore.of(0, -5);    // 0hard/-5soft
HardSoftScore score2 = HardSoftScore.of(0, -10);   // 0hard/-10soft
HardSoftScore score3 = HardSoftScore.of(1, -100);  // 1hard/-100soft

// 比较
assertThat(score1).isGreaterThan(score2);  // 0hard/-5soft > 0hard/-10soft
assertThat(score2).isGreaterThan(score3);  // 0hard/-10soft > 1hard/-100soft
```
</details>

---

### ❓ 思考 4：Constraint Stream API 与 SQL 有什么相似之处？

<details>
<summary>查看答案</summary>

**答案**：

两者都使用**声明式查询**语法：

| Constraint Streams | SQL | 作用 |
|-------------------|-----|------|
| `forEachUniquePair(Lesson.class)` | `FROM Lesson l1, Lesson l2 WHERE l1 <> l2` | 遍历课程对 |
| `Joiners.equal(Lesson::getTimeslot)` | `AND l1.timeslot = l2.timeslot` | 连接条件 |
| `filter((l1, l2) -> ...)` | `AND ...` | 过滤条件 |
| `penalize(ONE_HARD)` | `COUNT(*)` | 聚合函数 |

**示例对比**：

```java
// Constraint Streams
constraintFactory
    .forEachUniquePair(Lesson.class,
        Joiners.equal(Lesson::getTimeslot),
        Joiners.equal(Lesson::getRoom))
    .penalize(HardSoftScore.ONE_HARD);
```

```sql
-- SQL 等价查询
SELECT COUNT(*) AS conflict_count
FROM Lesson l1
JOIN Lesson l2 ON l1.id <> l2.id
    AND l1.timeslot = l2.timeslot
    AND l1.room = l2.room;
```

**关键优势**：
- 类型安全（编译时检查）
- IDE 自动完成
- 重构友好
</details>

---

## 七、扩展阅读

- **Timefold 官方文档 - 核心概念**：https://docs.timefold.ai/core/concepts/core-concepts
- **约束规划入门教程**：https://docs.timefold.ai/learning/tutorials
- **Constraint Stream API 指南**：https://docs.timefold.ai/core/constraint-streams/constraint-streams

---

## 八、下一步

**恭喜！** 🎉 您已经理解了 Timefold 的核心概念。

**下一章节**：[02-domain-model.md](./02-domain-model.md) - 领域模型逐行解析

**学习目标**：
- 深入理解 Timetable、Lesson、Timeslot、Room 的实现细节
- 掌握 `@PlanningSolution`、`@PlanningEntity`、`@PlanningVariable` 的使用方法
- 理解值范围配置和 JSON 序列化处理
