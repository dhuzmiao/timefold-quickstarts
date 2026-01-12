# 实战练习

> **章节目标**：通过动手实践巩固所学知识，掌握 Timefold 的实际应用技能

---

## 练习列表

| 练习 | 难度 | 预计时长 | 涉及知识点 |
|------|------|----------|-----------|
| 练习 1：添加午休时间约束 | ⭐ 简单 | 15 分钟 | filter、penalize |
| 练习 2：教室类型约束 | ⭐⭐ 中等 | 30 分钟 | 领域模型扩展、硬约束 |
| 练习 3：连续课程奖励 | ⭐⭐ 中等 | 30 分钟 | reward、Duration 计算 |
| 练习 4：约束测试 | ⭐ 简单 | 15 分钟 | ConstraintVerifier |
| 练习 5：求解器配置 | ⭐⭐ 中等 | 20 分钟 | application.properties |

---

## 练习 1：添加午休时间约束

### 目标

添加一个软约束，尽量不在 12:00-13:00 安排课程。

### 要求

1. 在 `TimetableConstraintProvider` 中添加新约束方法
2. 在 `defineConstraints` 中注册新约束
3. 验证约束是否生效

### 提示

参考 `teacherRoomStability` 约束的实现模式：

```java
Constraint lunchTime(ConstraintFactory constraintFactory) {
    return constraintFactory
        .forEach(Lesson.class)
        .filter(lesson -> {
            LocalTime time = lesson.getTimeslot().getStartTime();
            // 12:00-13:00 的时间范围
            return time.isAfter(LocalTime.of(11, 59)) &&
                   time.isBefore(LocalTime.of(13, 1));
        })
        .penalize(HardSoftScore.ONE_SOFT)
        .asConstraint("Lunch time");
}
```

### 验证

```bash
# 运行应用
mvn quarkus:dev

# 访问 http://localhost:8080
# 观察 12:00-13:00 时间槽的课程是否减少
```

---

## 练习 2：教室类型约束

### 目标

为教室添加类型（LECTURE_HALL、LAB、CLASSROOM），课程必须分配到匹配类型的教室。

### 要求

1. **扩展 Room 类**：
   - 添加 `roomType` 字段
   - 创建枚举 `RoomType`

2. **扩展 Lesson 类**：
   - 添加 `requiredRoomType` 字段

3. **添加硬约束**：
   - 课程必须分配到匹配类型的教室

### 参考答案

**步骤 1：创建枚举**

```java
public enum RoomType {
    LECTURE_HALL,
    LAB,
    CLASSROOM
}
```

**步骤 2：扩展 Room 类**

```java
public class Room {
    @PlanningId
    private String id;
    private String name;
    private RoomType roomType;  // ← 新增字段
}
```

**步骤 3：扩展 Lesson 类**

```java
public class Lesson {
    // ... 现有字段

    private RoomType requiredRoomType;  // ← 新增字段
}
```

**步骤 4：添加约束**

```java
Constraint roomTypeMatch(ConstraintFactory constraintFactory) {
    return constraintFactory
        .forEach(Lesson.class)
        .filter(lesson -> {
            RoomType required = lesson.getRequiredRoomType();
            RoomType actual = lesson.getRoom().getRoomType();
            return required != null && !required.equals(actual);
        })
        .penalize(HardSoftScore.ONE_HARD)
        .asConstraint("Room type match");
}
```

---

## 练习 3：连续课程奖励

### 目标

为教师添加时间效率约束（奖励），使教师的课程尽量连续。

### 要求

1. 识别同一教师在同一天的课程
2. 找出时间间隔 ≤ 30 分钟的课程对
3. 奖励连续课程

### 提示

参考 `teacherTimeEfficiency` 约束：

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
            return !between.isNegative() &&
                   between.compareTo(Duration.ofMinutes(30)) <= 0;
        })
        .reward(HardSoftScore.ONE_SOFT)
        .asConstraint("Teacher time efficiency");
}
```

---

## 练习 4：编写约束测试

### 目标

为新添加的约束编写单元测试。

### 要求

1. 创建 `TimetableConstraintProviderTest` 测试方法
2. 使用 `ConstraintVerifier` 验证约束
3. 测试正常和边界情况

### 参考答案

```java
@QuarkusTest
class TimetableConstraintProviderTest {
    @Inject
    ConstraintVerifier<TimetableConstraintProvider, Timetable> constraintVerifier;

    @Test
    void lunchTime() {
        // 准备测试数据
        Lesson lessonAt12 = new Lesson("1", "Math", "A. Turing", "9th grade",
                                        TIMESLOT_12_00, ROOM1);
        Lesson lessonAt14 = new Lesson("2", "Physics", "M. Curie", "9th grade",
                                        TIMESLOT_14_00, ROOM1);

        // 验证约束
        constraintVerifier.verifyThat(TimetableConstraintProvider::lunchTime)
            .given(lessonAt12, lessonAt14)
            .penalizesBy(1);  // 12:00 的课程被惩罚
    }
}
```

### 运行测试

```bash
mvn test -Dtest=TimetableConstraintProviderTest#lunchTime
```

---

## 练习 5：调整求解器配置

### 目标

通过调整 `application.properties` 优化求解性能。

### 要求

1. 修改求解时长
2. 启用环境模式（调试）
3. 观察求解过程

### 配置选项

```properties
# 求解时长（默认 30 秒）
quarkus.timefold.solver.termination.spent-limit=10s

# 环境模式（检测 Bug）
quarkus.timefold.solver.environment-mode=FULL_ASSERT

# 最好分数限制（快速找到可行解）
quarkus.timefold.solver.termination.best-score-limit=0hard/*soft

# 日志级别
quarkus.log.category."ai.timefold.solver".level=TRACE
```

### 验证

```bash
# 启动应用
mvn quarkus:dev

# 观察日志输出
# 查看求解过程和分数变化
```

---

## 练习 6：添加课程容量约束

### 目标

为教室添加容量限制，教室内的学生总数不能超过容量。

### 要求

1. **扩展 StudentGroup 类**：
   - 添加 `studentCount` 字段

2. **扩展 Room 类**：
   - 添加 `capacity` 字段

3. **添加硬约束**：
   - 同一时间教室内的学生总数不能超过容量

### 参考答案

**步骤 1：扩展 StudentGroup**

```java
public class StudentGroup {
    @PlanningId
    private String id;
    private int studentCount;  // ← 新增字段
}
```

**步骤 2：扩展 Room**

```java
public class Room {
    @PlanningId
    private String id;
    private String name;
    private int capacity;  // ← 新增字段
}
```

**步骤 3：添加约束**

```java
Constraint roomCapacity(ConstraintFactory constraintFactory) {
    return constraintFactory
        .forEach(Lesson.class)
        .join(Lesson.class,
            Joiners.equal(Lesson::getTimeslot),
            Joiners.equal(Lesson::getRoom))
        .filter((lesson1, lesson2) -> {
            int totalStudents = lesson1.getStudentGroup().getStudentCount() +
                               lesson2.getStudentGroup().getStudentCount();
            return totalStudents > lesson1.getRoom().getCapacity();
        })
        .penalize(HardSoftScore.ONE_HARD)
        .asConstraint("Room capacity");
}
```

---

## 练习 7：实现自定义分数分析

### 目标

在 REST API 中添加自定义分数分析端点。

### 要求

1. 添加端点：`GET /timetables/{jobId}/analysis`
2. 返回每个约束的详细分析
3. 包括约束违反的实体列表

### 参考答案

```java
@GET
@Path("{jobId}/analysis")
public ScoreAnalysis<HardSoftScore> getAnalysis(@PathParam("jobId") String jobId) {
    Timetable timetable = getTimetableAndCheckForExceptions(jobId);
    return solutionManager.analyze(timetable, ScoreAnalysisFetchPolicy.FETCH_DEFAULT);
}
```

---

## 练习 8：添加求解进度监控

### 目标

通过 WebSocket 实现求解进度实时推送。

### 要求

1. 添加 WebSocket 端点
2. 推送求解进度事件
3. 前端订阅并更新 UI

### 参考答案

**服务端**：

```java
@ServerEndpoint("/timetables/subscribe")
public class TimetableWebSocket {

    @OnOpen
    public void onOpen(Session session) {
        // 处理连接
    }

    public void broadcastProgress(String jobId, Timetable solution) {
        // 广播进度
    }
}
```

**客户端**：

```javascript
const ws = new WebSocket("ws://localhost:8080/timetables/subscribe");

ws.onmessage = function(event) {
  const timetable = JSON.parse(event.data);
  renderSchedule(timetable);
};
```

---

## 测试验证清单

完成所有练习后，使用以下清单验证：

### 功能验证

- [ ] 所有约束正常工作
- [ ] 求解器能找到可行解
- [ ] 分数正确计算
- [ ] 前端正确显示结果

### 性能验证

- [ ] 求解时间在预期范围内
- [ ] 内存使用正常
- [ ] 无内存泄漏

### 测试验证

- [ ] 所有单元测试通过
- [ ] 约束测试覆盖所有约束
- [ ] 集成测试通过

---

## 常见问题

### Q1：约束没有生效？

**A**: 检查以下几点：
1. 约束是否在 `defineConstraints` 中注册
2. 约束条件是否正确
3. 是否重启了应用

### Q2：求解时间过长？

**A**: 尝试以下优化：
1. 减少 `spent-limit` 时间
2. 设置 `best-score-limit`
3. 检查是否有冲突的硬约束

### Q3：课程未分配？

**A**: 可能原因：
1. 时间槽数量不足
2. 教室数量不足
3. 约束冲突导致无解

---

## 进阶挑战

完成基本练习后，尝试以下挑战：

### 挑战 1：多目标优化

同时优化多个软约束，平衡不同目标。

### 挑战 2：动态约束

支持约束的动态添加和删除。

### 挑战 3：分布式求解

使用多台机器并行求解。

---

## 总结

通过这些练习，您应该能够：

- ✅ 独立添加新约束
- ✅ 扩展领域模型
- ✅ 编写约束测试
- ✅ 调整求解器配置
- ✅ 分析和优化求解性能

**恭喜！** 🎉 您已经掌握了 Timefold 的核心技能！

---

## 下一步

**扩展阅读**：
- [Timefold 官方文档](https://docs.timefold.ai/)
- [更多示例项目](https://github.com/TimefoldAI/timefold-quickstarts)

**实战项目**：
- 将 Timefold 集成到现有系统
- 解决实际的排课问题
- 优化求解性能
