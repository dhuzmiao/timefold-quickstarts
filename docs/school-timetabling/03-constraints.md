# 约束定义逐行解析

> **章节目标**：深入理解 Constraint Stream API 的使用模式，掌握 6 个约束的实现细节

---

## 学习路径

```
约束提供者结构
  ↓
硬约束实现（3 个）
  ↓
软约束实现（3 个）
  ↓
Constraint Stream API 总结
```

---

## 一、约束提供者结构

### 1.1 类声明与接口实现

**文件路径**：`src/main/java/.../solver/TimetableConstraintProvider.java`
**行数**：106 行

```java
package org.acme.schooltimetabling.solver;

import java.time.Duration;

import ai.timefold.solver.core.api.score.buildin.hardsoft.HardSoftScore;
import ai.timefold.solver.core.api.score.stream.Constraint;
import ai.timefold.solver.core.api.score.stream.ConstraintFactory;
import ai.timefold.solver.core.api.score.stream.ConstraintProvider;
import ai.timefold.solver.core.api.score.stream.Joiners;

import org.acme.schooltimetabling.domain.Lesson;

public class TimetableConstraintProvider implements ConstraintProvider {  // ← 第 13 行
```

**核心接口**：

```java
public interface ConstraintProvider {
    /**
     * 定义所有约束
     * @param constraintFactory 约束工厂，用于创建约束
     * @return 约束数组
     */
    Constraint[] defineConstraints(ConstraintFactory constraintFactory);
}
```

**实现要点**：
1. 实现 `ConstraintProvider` 接口
2. 重写 `defineConstraints` 方法
3. 返回所有约束的数组

---

### 1.2 defineConstraints 方法解析

```java
    // 第 15-27 行：定义所有约束
    @Override
    public Constraint[] defineConstraints(ConstraintFactory constraintFactory) {
        return new Constraint[] {
            // 硬约束（Hard Constraints）
            roomConflict(constraintFactory),              // 教室冲突
            teacherConflict(constraintFactory),           // 教师冲突
            studentGroupConflict(constraintFactory),      // 学生组冲突
            // 软约束（Soft Constraints）
            teacherRoomStability(constraintFactory),      // 教师教室稳定性
            teacherTimeEfficiency(constraintFactory),     // 教师时间效率
            studentGroupSubjectVariety(constraintFactory) // 学生组科目多样性
        };
    }
```

**约束分类**：

| 类型 | 约束 | 分数类型 | 优先级 |
|------|------|----------|--------|
| **硬约束** | roomConflict | HardSoftScore.ONE_HARD | 高 |
| **硬约束** | teacherConflict | HardSoftScore.ONE_HARD | 高 |
| **硬约束** | studentGroupConflict | HardSoftScore.ONE_HARD | 高 |
| **软约束** | teacherRoomStability | HardSoftScore.ONE_SOFT | 低 |
| **软约束** | teacherTimeEfficiency | HardSoftScore.ONE_SOFT | 低 |
| **软约束** | studentGroupSubjectVariety | HardSoftScore.ONE_SOFT | 低 |

**硬约束 vs 软约束**：

```
硬约束违反：
Score: 2hard/-5soft  →  不可行解（即使软约束分数很好）

软约束违反：
Score: 0hard/-10soft →  可行解（但质量不够好）

完美解：
Score: 0hard/0soft    →  无任何约束违反
```

> 💡 **提示**：Timefold 会优先优化硬约束，当所有硬约束满足后，才优化软约束。

---

## 二、硬约束实现

### 2.1 roomConflict - 教室冲突

**业务含义**：同一时间同一教室只能有一节课。

```java
    // 第 29-41 行
    Constraint roomConflict(ConstraintFactory constraintFactory) {
        // A room can accommodate at most one lesson at the same time.
        return constraintFactory
                // Select each pair of 2 different lessons ...
                .forEachUniquePair(Lesson.class,
                        // ... in the same timeslot ...
                        Joiners.equal(Lesson::getTimeslot),
                        // ... in the same room ...
                        Joiners.equal(Lesson::getRoom))
                // ... and penalize each pair with a hard weight.
                .penalize(HardSoftScore.ONE_HARD)
                .asConstraint("Room conflict");
    }
```

**逐步解析**：

#### 步骤 1：`forEachUniquePair(Lesson.class, ...)`

**作用**：遍历所有不重复的课程对。

**示例**：
```
输入：3 节课 [Lesson#1, Lesson#2, Lesson#3]

生成的对：
(Lesson#1, Lesson#2)
(Lesson#1, Lesson#3)
(Lesson#2, Lesson#3)

总计：C(3,2) = 3 对
```

**为什么是 "unique pair"？**
- 不包含重复对（如 (Lesson#1, Lesson#1)）
- 不包含顺序对（如有 (A, B) 就没有 (B, A)）

#### 步骤 2-3：`Joiners.equal(...)`

**作用**：添加连接条件，筛选满足条件的课程对。

```java
Joiners.equal(Lesson::getTimeslot),  // 同一时间槽
Joiners.equal(Lesson::getRoom)       // 同一教室
```

**示例**：
```
原始对（9 对）：
(L1@T1,R1, L2@T1,R1)  ← 满足条件
(L1@T1,R1, L2@T1,R2)  ← 不满足（教室不同）
(L1@T1,R1, L2@T2,R1)  ← 不满足（时间不同）
...

筛选后（2 对）：
(L1@T1,R1, L2@T1,R1)  ← 冲突！
(L3@T1,R2, L4@T1,R2)  ← 冲突！
```

#### 步骤 4：`penalize(HardSoftScore.ONE_HARD)`

**作用**：每对冲突课程惩罚 1 个硬约束分数。

**分数计算**：
```
2 对冲突 × 1hard = 2hard
```

**示例**：
```
初始解：
Lesson#1: Timeslot#1, Room#1
Lesson#2: Timeslot#1, Room#1  ← 冲突
Lesson#3: Timeslot#2, Room#1
Lesson#4: Timeslot#2, Room#2

冲突对：(Lesson#1, Lesson#2)
分数：1hard/0soft  ← 不可行
```

#### 步骤 5：`asConstraint("Room conflict")`

**作用**：创建约束并命名。

**用途**：
- 日志输出时显示约束名称
- 分数分析时显示约束贡献
- 调试时定位问题

---

### 2.2 teacherConflict - 教师冲突

**业务含义**：同一教师不能同时上两节课。

```java
    // 第 43-51 行
    Constraint teacherConflict(ConstraintFactory constraintFactory) {
        // A teacher can teach at most one lesson at the same time.
        return constraintFactory
                .forEachUniquePair(Lesson.class,
                        Joiners.equal(Lesson::getTimeslot),  // 同一时间槽
                        Joiners.equal(Lesson::getTeacher))    // 同一教师
                .penalize(HardSoftScore.ONE_HARD)
                .asConstraint("Teacher conflict");
    }
```

**与 roomConflict 的对比**：

| 约束 | 连接条件 1 | 连接条件 2 |
|------|-----------|-----------|
| roomConflict | `getTimeslot()` | `getRoom()` |
| teacherConflict | `getTimeslot()` | `getTeacher()` |

**示例**：
```
初始解：
Lesson#1: Timeslot#1, Room#1, Teacher "A. Turing"
Lesson#2: Timeslot#1, Room#2, Teacher "A. Turing"  ← 冲突！
Lesson#3: Timeslot#2, Room#1, Teacher "M. Curie"

冲突对：(Lesson#1, Lesson#2)
分数：1hard/0soft
```

---

### 2.3 studentGroupConflict - 学生组冲突

**业务含义**：同一学生组不能同时上两节课。

```java
    // 第 53-61 行
    Constraint studentGroupConflict(ConstraintFactory constraintFactory) {
        // A student can attend at most one lesson at the same time.
        return constraintFactory
                .forEachUniquePair(Lesson.class,
                        Joiners.equal(Lesson::getTimeslot),     // 同一时间槽
                        Joiners.equal(Lesson::getStudentGroup)) // 同一学生组
                .penalize(HardSoftScore.ONE_HARD)
                .asConstraint("Student group conflict");
    }
```

**三个硬约束的总结**：

| 约束 | 业务含义 | 连接条件 1 | 连接条件 2 |
|------|---------|-----------|-----------|
| roomConflict | 教室冲突 | `getTimeslot()` | `getRoom()` |
| teacherConflict | 教师冲突 | `getTimeslot()` | `getTeacher()` |
| studentGroupConflict | 学生组冲突 | `getTimeslot()` | `getStudentGroup()` |

**代码模式**：

```java
constraintFactory
    .forEachUniquePair(Lesson.class,
        Joiners.equal(Lesson::getProperty1),
        Joiners.equal(Lesson::getProperty2))
    .penalize(HardSoftScore.ONE_HARD)
    .asConstraint("Constraint name");
```

---

## 三、软约束实现

### 3.1 teacherRoomStability - 教师教室稳定性

**业务含义**：教师尽量在固定教室上课（减少换教室）。

```java
    // 第 63-71 行
    Constraint teacherRoomStability(ConstraintFactory constraintFactory) {
        // A teacher prefers to teach in a single room.
        return constraintFactory
                .forEachUniquePair(Lesson.class,
                        Joiners.equal(Lesson::getTeacher))  // 同一教师
                .filter((lesson1, lesson2) ->
                        lesson1.getRoom() != lesson2.getRoom())  // 不同教室
                .penalize(HardSoftScore.ONE_SOFT)
                .asConstraint("Teacher room stability");
    }
```

**逐步解析**：

#### 步骤 1：`forEachUniquePair(Lesson.class, Joiners.equal(Lesson::getTeacher))`

**作用**：遍历同一教师的每对课程。

**示例**：
```
教师 "A. Turing" 有 3 节课：
Lesson#1: Room#1
Lesson#2: Room#1
Lesson#3: Room#2

生成的对：
(Lesson#1, Lesson#2)  → 同一教室 → 不惩罚
(Lesson#1, Lesson#3)  → 不同教室 → 惩罚 1soft
(Lesson#2, Lesson#3)  → 不同教室 → 惩罚 1soft

总惩罚：2soft
```

#### 步骤 2：`filter((lesson1, lesson2) -> lesson1.getRoom() != lesson2.getRoom())`

**作用**：过滤出在不同教室的课程对。

**Lambda 表达式解析**：
```java
.filter((lesson1, lesson2) -> {
    // lesson1：第一节课
    // lesson2：第二节课
    return lesson1.getRoom() != lesson2.getRoom();
})
```

**过滤逻辑**：
```
原始对（3 对）：
(Lesson#1@Room1, Lesson#2@Room1)  → filter 返回 false → 过滤掉
(Lesson#1@Room1, Lesson#3@Room2)  → filter 返回 true  → 保留
(Lesson#2@Room1, Lesson#3@Room2)  → filter 返回 true  → 保留

结果（2 对）：
(Lesson#1@Room1, Lesson#3@Room2)
(Lesson#2@Room1, Lesson#3@Room2)
```

#### 步骤 3：`penalize(HardSoftScore.ONE_SOFT)`

**作用**：每对在不同教室的课程惩罚 1 个软约束分数。

**分数计算**：
```
2 对 × 1soft = 2soft
```

**优化目标**：
```
优化前：
A. Turing: Room#1, Room#2, Room#3  → 3 对换教室 → 3soft

优化后：
A. Turing: Room#1, Room#1, Room#1  → 0 对换教室 → 0soft
```

---

### 3.2 teacherTimeEfficiency - 教师时间效率

**业务含义**：教师的课程尽量连续，不分散（间隔 ≤ 30 分钟视为连续）。

```java
    // 第 73-86 行
    Constraint teacherTimeEfficiency(ConstraintFactory constraintFactory) {
        // A teacher prefers to teach sequential lessons and dislikes gaps between lessons.
        return constraintFactory
                .forEach(Lesson.class)  // ← 注意：使用 forEach，不是 forEachUniquePair
                .join(Lesson.class,     // ← 自连接
                        Joiners.equal(Lesson::getTeacher),
                        Joiners.equal((lesson) -> lesson.getTimeslot().getDayOfWeek()))
                .filter((lesson1, lesson2) -> {
                    Duration between = Duration.between(
                            lesson1.getTimeslot().getEndTime(),
                            lesson2.getTimeslot().getStartTime());
                    return !between.isNegative() && between.compareTo(Duration.ofMinutes(30)) <= 0;
                })
                .reward(HardSoftScore.ONE_SOFT)  // ← 注意：使用 reward，不是 penalize
                .asConstraint("Teacher time efficiency");
    }
```

**逐步解析**：

#### 步骤 1：`forEach(Lesson.class)`

**作用**：选择所有课程（左表）。

**与 forEachUniquePair 的区别**：
| 方法 | 用途 | 结果 |
|------|------|------|
| `forEachUniquePair` | 遍历不重复对 | (L1, L2), (L1, L3), ... |
| `forEach` + `join` | 自连接 | 包含所有可能的组合 |

#### 步骤 2：`.join(Lesson.class, Joiners.equal(Lesson::getTeacher), Joiners.equal(...))`

**作用**：自连接，生成所有可能的课程对。

**连接条件**：
```java
Joiners.equal(Lesson::getTeacher)              // 同一教师
Joiners.equal((lesson) -> lesson.getTimeslot().getDayOfWeek())  // 同一天
```

**示例**：
```
教师 "A. Turing" 周一的 3 节课：
Lesson#1: MONDAY 08:30-09:30
Lesson#2: MONDAY 09:30-10:20
Lesson#3: MONDAY 14:00-14:50

自连接结果（9 对）：
(Lesson#1, Lesson#1)  ← 自对（通常会被过滤）
(Lesson#1, Lesson#2)  ← 连续
(Lesson#1, Lesson#3)  ← 不连续
(Lesson#2, Lesson#1)  ← 顺序相反
...
```

#### 步骤 3：`filter((lesson1, lesson2) -> { ... })`

**作用**：筛选时间间隔 ≤ 30 分钟的课程对。

**时间计算逻辑**：
```java
Duration between = Duration.between(
    lesson1.getTimeslot().getEndTime(),    // 第一节课的结束时间
    lesson2.getTimeslot().getStartTime()   // 第二节课的开始时间
);

// 条件：
// 1. !between.isNegative() → lesson2 在 lesson1 之后
// 2. between.compareTo(Duration.ofMinutes(30)) <= 0 → 间隔 ≤ 30 分钟
return !between.isNegative() && between.compareTo(Duration.ofMinutes(30)) <= 0;
```

**示例**：
```
对 1：Lesson#1 (08:30-09:30) → Lesson#2 (09:30-10:20)
between = 0 分钟
条件：true  ← 奖励 1soft

对 2：Lesson#1 (08:30-09:30) → Lesson#3 (14:00-14:50)
between = 4 小时 30 分钟
条件：false  ← 不奖励

对 3：Lesson#2 (09:30-10:20) → Lesson#1 (08:30-09:30)
between = -60 分钟（负数）
条件：false  ← 不奖励（lesson1 在 lesson2 之后）
```

#### 步骤 4：`reward(HardSoftScore.ONE_SOFT)`

**作用**：每对连续课程奖励 1 个软约束分数。

**`reward` vs `penalize`**：
| 方法 | 作用 | 分数变化 |
|------|------|----------|
| `penalize(score)` | 惩罚违反约束 | 分数增加（变差） |
| `reward(score)` | 奖励满足约束 | 分数减少（变好） |

**示例**：
```
教师 "A. Turing" 的课程：
Lesson#1: 08:30-09:30
Lesson#2: 09:30-10:20  ← 连续
Lesson#3: 14:00-14:50  ← 不连续

连续对：(Lesson#1, Lesson#2)
奖励：1soft

总分变化：-1soft（分数减少，质量提升）
```

---

### 3.3 studentGroupSubjectVariety - 学生组科目多样性

**业务含义**：学生组不连续上相同科目（避免疲劳）。

```java
    // 第 88-103 行
    Constraint studentGroupSubjectVariety(ConstraintFactory constraintFactory) {
        // A student group dislikes sequential lessons on the same subject.
        return constraintFactory
                .forEach(Lesson.class)
                .join(Lesson.class,
                        Joiners.equal(Lesson::getSubject),         // 同一科目
                        Joiners.equal(Lesson::getStudentGroup),    // 同一学生组
                        Joiners.equal((lesson) -> lesson.getTimeslot().getDayOfWeek()))  // 同一天
                .filter((lesson1, lesson2) -> {
                    Duration between = Duration.between(
                            lesson1.getTimeslot().getEndTime(),
                            lesson2.getTimeslot().getStartTime());
                    return !between.isNegative() && between.compareTo(Duration.ofMinutes(30)) <= 0;
                })
                .penalize(HardSoftScore.ONE_SOFT)  // ← 惩罚（与 teacherTimeEfficiency 相反）
                .asConstraint("Student group subject variety");
    }
```

**与 teacherTimeEfficiency 的对比**：

| 特性 | teacherTimeEfficiency | studentGroupSubjectVariety |
|------|----------------------|---------------------------|
| 连接条件 | 教师、星期 | 科目、学生组、星期 |
| 过滤条件 | 时间间隔 ≤ 30 分钟 | 时间间隔 ≤ 30 分钟 |
| 分数影响 | `reward`（奖励） | `penalize`（惩罚） |
| 优化目标 | 连续上课 | 不连续上相同科目 |

**示例**：
```
学生组 "9th grade" 的课程：
Lesson#1: Math, 08:30-09:30
Lesson#2: Math, 09:30-10:20  ← 连续上相同科目
Lesson#3: English, 14:00-14:50

连续对：(Lesson#1, Lesson#2)
惩罚：1soft

总分：0hard/1soft
```

---

## 四、Constraint Stream API 总结

### 4.1 核心方法速查表

| 方法 | 作用 | 使用场景 | 返回类型 |
|------|------|----------|----------|
| `forEach(Class)` | 选择所有实体 | 作为流的基础 | `ConstraintStream` |
| `forEachUniquePair(Class, Joiner...)` | 遍历不重复对 | 冲突检测 | `BiConstraintStream` |
| `join(Class, Joiner...)` | 自连接 | 比较同一集合内元素 | `BiConstraintStream` |
| `filter(Predicate)` | 过滤 | 自定义条件 | `ConstraintStream` |
| `penalize(Score)` | 惩罚 | 违反约束时 | `Constraint` |
| `reward(Score)` | 奖励 | 满足约束时 | `Constraint` |
| `asConstraint(String)` | 创建约束 | 命名并返回 | `Constraint` |

### 4.2 Joiners 速查表

| Joiner | 作用 | 示例 |
|--------|------|------|
| `Joiners.equal(Function)` | 相等连接 | `Joiners.equal(Lesson::getTeacher)` |
| `Joiners.lessThan(Function)` | 小于连接 | `Joiners.lessThan(Lesson::getTimeslot)` |
| `Joiners.greaterThan(Function)` | 大于连接 | `Joiners.greaterThan(Lesson::getTimeslot)` |
| `Joiners.lessThanOrEqual(Function)` | 小于等于 | `Joiners.lessThanOrEqual(...)` |
| `Joiners.greaterThanOrEqual(Function)` | 大于等于 | `Joiners.greaterThanOrEqual(...)` |

### 4.3 常见模式

#### 模式 1：成对冲突检测

```java
constraintFactory
    .forEachUniquePair(Entity.class,
        Joiners.equal(Entity::getProperty1),
        Joiners.equal(Entity::getProperty2))
    .penalize(Score.ONE_HARD)
    .asConstraint("Conflict");
```

**使用场景**：
- 教室冲突
- 教师冲突
- 学生组冲突

#### 模式 2：过滤条件

```java
constraintFactory
    .forEachUniquePair(Entity.class, Joiners.equal(Entity::getProperty))
    .filter((e1, e2) -> e1.getValue() != e2.getValue())
    .penalize(Score.ONE_SOFT)
    .asConstraint("Stability");
```

**使用场景**：
- 教师教室稳定性

#### 模式 3：自连接与奖励

```java
constraintFactory
    .forEach(Entity.class)
    .join(Entity.class,
        Joiners.equal(Entity::getProperty1),
        Joiners.equal(Entity::getProperty2))
    .filter((e1, e2) -> /* 条件 */)
    .reward(Score.ONE_SOFT)
    .asConstraint("Efficiency");
```

**使用场景**：
- 教师时间效率

#### 模式 4：自连接与惩罚

```java
constraintFactory
    .forEach(Entity.class)
    .join(Entity.class,
        Joiners.equal(Entity::getProperty1),
        Joiners.equal(Entity::getProperty2))
    .filter((e1, e2) -> /* 条件 */)
    .penalize(Score.ONE_SOFT)
    .asConstraint("Variety");
```

**使用场景**：
- 学生组科目多样性

---

### 4.4 SQL 类比

**Constraint Stream API 与 SQL 的相似性**：

| Constraint Stream | SQL | 作用 |
|-------------------|-----|------|
| `forEachUniquePair(Lesson.class, ...)` | `FROM Lesson l1, Lesson l2 WHERE l1.id <> l2.id` | 遍历对 |
| `Joiners.equal(Lesson::getTimeslot)` | `AND l1.timeslot = l2.timeslot` | 连接条件 |
| `filter((l1, l2) -> ...)` | `AND ...` | 过滤条件 |
| `penalize(ONE_HARD)` | `COUNT(*)` | 聚合函数 |

**示例对比**：

```java
// Constraint Stream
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

---

## 五、约束测试

### 5.1 ConstraintVerifier 使用

**文件路径**：`src/test/java/.../solver/TimetableConstraintProviderTest.java`

```java
@QuarkusTest
class TimetableConstraintProviderTest {
    @Inject
    ConstraintVerifier<TimetableConstraintProvider, Timetable> constraintVerifier;

    @Test
    void roomConflict() {
        // 准备测试数据
        Lesson firstLesson = new Lesson("1", "Subject1", "Teacher1",
                                       "Group1", TIMESLOT1, ROOM1);
        Lesson conflictingLesson = new Lesson("2", "Subject2", "Teacher2",
                                             "Group2", TIMESLOT1, ROOM1);  // ← 冲突
        Lesson nonConflictingLesson = new Lesson("3", "Subject3", "Teacher3",
                                                "Group3", TIMESLOT2, ROOM1);

        // 验证约束
        constraintVerifier.verifyThat(TimetableConstraintProvider::roomConflict)
            .given(firstLesson, conflictingLesson, nonConflictingLesson)
            .penalizesBy(1);  // ← 期望惩罚 1 分（1 对冲突）
    }
}
```

**测试模式**：
```java
constraintVerifier.verifyThat(ConstraintProvider::method)
    .given(entities...)           // 提供测试数据
    .penalizesBy(score);          // 验证惩罚分数

// 或
.rewardsBy(score);               // 验证奖励分数
```

---

## 六、思考题

### ❓ 思考 1：为什么使用 `reward` 而不是 `penalize`？

<details>
<summary>查看答案</summary>

**答案**：

**`penalize`（惩罚）**：
- 违反约束时增加分数
- 分数越高，解越差

**`reward`（奖励）**：
- 满足约束时减少分数
- 分数越低，解越好

**示例对比**：

```java
// 使用 penalize
.penalize(HardSoftScore.ONE_SOFT)
// 1 对违反 → +1soft
// 2 对违反 → +2soft（分数更高，更差）

// 使用 reward
.reward(HardSoftScore.ONE_SOFT)
// 1 对满足 → -1soft（分数更低，更好）
// 2 对满足 → -2soft（分数更低，更好）
```

**选择原则**：
- **惩罚**：约束违反是坏事（如冲突、不连续换教室）
- **奖励**：约束满足是好事（如连续上课）

**教师时间效率约束使用 `reward` 的原因**：
- 连续上课是好事
- 连续课程越多，分数越低（越好）
</details>

---

### ❓ 思考 2：`forEach` + `join` 与 `forEachUniquePair` 有什么区别？

<details>
<summary>查看答案</summary>

**答案**：

| 特性 | `forEachUniquePair` | `forEach` + `join` |
|------|---------------------|-------------------|
| 包含的对 | 不重复对 | 所有组合（包括自对） |
| 数量 | C(n,2) = n×(n-1)/2 | n² |
| 是否包含自对 | ❌ 不包含 | ✅ 包含 |
| 是否包含顺序对 | ❌ 不包含 | ✅ 包含 |
| 使用场景 | 冲突检测 | 复杂条件连接 |

**示例**：

```
3 节课：[L1, L2, L3]

forEachUniquePair 结果（3 对）：
(L1, L2), (L1, L3), (L2, L3)

forEach + join 结果（9 对）：
(L1, L1), (L1, L2), (L1, L3)
(L2, L1), (L2, L2), (L2, L3)
(L3, L1), (L3, L2), (L3, L3)
```

**选择建议**：
- **冲突检测**：使用 `forEachUniquePair`（更高效）
- **复杂条件**：使用 `forEach` + `join`（更灵活）
</details>

---

### ❓ 思考 3：如何添加"午休时间"约束？

<details>
<summary>查看答案</summary>

**答案**：

```java
Constraint lunchTime(ConstraintFactory constraintFactory) {
    return constraintFactory
        .forEach(Lesson.class)
        .filter(lesson -> {
            LocalTime time = lesson.getTimeslot().getStartTime();
            // 12:00-13:00 不安排课程
            return time.isAfter(LocalTime.of(11, 59)) &&
                   time.isBefore(LocalTime.of(13, 1));
        })
        .penalize(HardSoftScore.ONE_SOFT)
        .asConstraint("Lunch time");
}
```

**然后在 `defineConstraints` 中注册**：

```java
@Override
public Constraint[] defineConstraints(ConstraintFactory constraintFactory) {
    return new Constraint[] {
        // 现有约束...
        roomConflict(constraintFactory),
        teacherConflict(constraintFactory),
        studentGroupConflict(constraintFactory),
        teacherRoomStability(constraintFactory),
        teacherTimeEfficiency(constraintFactory),
        studentGroupSubjectVariety(constraintFactory),
        // 新约束
        lunchTime(constraintFactory)
    };
}
```
</details>

---

## 七、扩展阅读

- **Timefold 官方文档 - Constraint Streams**：https://docs.timefold.ai/core/constraint-streams/constraint-streams
- **约束定义指南**：https://docs.timefold.ai/core/constraint-streams/constraint-streams
- **约束测试指南**：https://docs.timefold.ai/core/constraint-streams/constraint-verifier

---

## 八、下一步

**恭喜！** 🎉 您已经深入理解了 Constraint Stream API 的使用模式。

**下一章节**：[04-rest-api.md](./04-rest-api.md) - REST API 逐行解析

**学习目标**：
- 深入理解 SolverManager 的使用方式
- 掌握异步求解模式的实现
- 理解事件驱动的最佳解更新机制
