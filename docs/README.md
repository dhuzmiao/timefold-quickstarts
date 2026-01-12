# School Timetabling 教学文档

> **面向有经验的 Java/Quarkus 开发者**，采用理论与实操并重、对照讲解的方式，深入理解 Timefold 约束规划引擎

---

## 📚 文档导航

### 🚀 快速开始

如果您是第一次接触 Timefold，建议按以下顺序阅读：

```
1. 核心概念（30 分钟）
   ↓
2. 领域模型解析（60 分钟）
   ↓
3. 约束定义解析（90 分钟）
   ↓
4. 实战练习（可选）
```

---

### 📖 章节列表

| 章节 | 标题 | 内容概要 | 预计时长 | 状态 |
|------|------|----------|----------|------|
| [01-concepts.md](./school-timetabling/01-concepts.md) | **核心概念** | 约束规划理论、Timefold 核心概念、求解原理 | 30 分钟 | ✅ 完成 |
| [02-domain-model.md](./school-timetabling/02-domain-model.md) | **领域模型逐行解析** | Timetable、Lesson、Timeslot、Room 的实现细节 | 60 分钟 | ✅ 完成 |
| [03-constraints.md](./school-timetabling/03-constraints.md) | **约束定义逐行解析** | 6 个约束的实现、Constraint Stream API 使用模式 | 90 分钟 | ✅ 完成 |
| [04-rest-api.md](./school-timetabling/04-rest-api.md) | **REST API 逐行解析** | SolverManager 使用、异步求解模式、事件驱动 | 60 分钟 | ✅ 完成 |
| [05-frontend.md](./school-timetabling/05-frontend.md) | **前端交互逐行解析** | 数据获取、轮询机制、课程表渲染、实时更新 | 45 分钟 | ✅ 完成 |
| [06-exercises.md](./school-timetabling/06-exercises.md) | **实战练习** | 添加新约束、扩展领域模型、性能优化、测试编写 | 120 分钟 | ✅ 完成 |
| [07-advanced.md](./school-timetabling/07-advanced.md) | **高级主题** | 生产部署、监控与日志、容器化、性能调优 | 90 分钟 | ✅ 完成 |

---

## 🎯 学习目标

### 第一阶段：理论基础（已完成）

**阅读章节**：[01-concepts.md](./school-timetabling/01-concepts.md)

**学习目标**：
- ✅ 理解什么是约束规划问题
- ✅ 掌握 Timefold 核心概念（PlanningSolution、PlanningEntity、PlanningVariable）
- ✅ 理解 HardSoftScore 的含义和比较规则
- ✅ 了解局部搜索算法的基本原理

**验证方式**：
- 能解释为什么穷举法不可行
- 能说出 `@PlanningSolution`、`@PlanningEntity`、`@PlanningVariable` 的作用
- 能比较两个 HardSoftScore 的大小

---

### 第二阶段：领域模型（已完成）

**阅读章节**：[02-domain-model.md](./school-timetabling/02-domain-model.md)

**学习目标**：
- ✅ 深入理解 Timetable 类的设计意图
- ✅ 掌握 Lesson 类的规划变量配置
- ✅ 理解问题事实（Timeslot、Room）与规划实体的区别
- ✅ 掌握 `@ValueRangeProvider` 的配置方式

**验证方式**：
- 能画出 Timetable 的类层次结构图
- 能解释为什么 `score` 字段不需要 setter
- 能配置一个简单的规划解决方案

---

### 第三阶段：约束定义（已完成）

**阅读章节**：[03-constraints.md](./school-timetabling/03-constraints.md)

**学习目标**：
- ✅ 掌握 Constraint Stream API 的基本用法
- ✅ 理解硬约束和软约束的区别
- ✅ 掌握 `forEachUniquePair`、`forEach` + `join` 的使用场景
- ✅ 理解 `penalize` 和 `reward` 的区别

**验证方式**：
- 能实现简单的冲突检测约束
- 能解释 `Joiners.equal` 的作用
- 能选择合适的约束方法（penalize vs reward）

---

### 第四阶段：实践应用（已完成）

**阅读章节**：
- [04-rest-api.md](./school-timetabling/04-rest-api.md)
- [05-frontend.md](./school-timetabling/05-frontend.md)
- [06-exercises.md](./school-timetabling/06-exercises.md)
- [07-advanced.md](./school-timetabling/07-advanced.md)

**学习目标**：
- ✅ 掌握 SolverManager 的异步求解模式
- ✅ 理解事件驱动的最佳解更新机制
- ✅ 能够独立添加新约束
- ✅ 能够扩展领域模型
- ✅ 能够部署到生产环境

**验证方式**：
- ✅ 实现一个自定义约束
- ✅ 扩展领域模型添加新字段
- ✅ 编写约束测试
- ✅ 优化求解性能
- ✅ 部署到容器环境

---

## 🔑 核心知识点

### Timefold 注解速查

| 注解 | 作用 | 位置 |
|------|------|------|
| `@PlanningSolution` | 标记规划解决方案类 | Timetable |
| `@PlanningEntity` | 标记规划实体类 | Lesson |
| `@PlanningVariable` | 标记规划变量字段 | Lesson.timeslot, Lesson.room |
| `@ProblemFactCollectionProperty` | 标记问题事实集合 | Timetable.timeslots, Timetable.rooms |
| `@PlanningEntityCollectionProperty` | 标记规划实体集合 | Timetable.lessons |
| `@ValueRangeProvider` | 提供值范围 | Timetable.timeslots, Timetable.rooms |
| `@PlanningScore` | 标记分数字段 | Timetable.score |
| `@PlanningId` | 标记唯一标识符 | 所有领域类 |

### Constraint Stream API 速查

| 方法 | 作用 | 使用场景 |
|------|------|----------|
| `forEachUniquePair(Class, Joiner...)` | 遍历不重复对 | 冲突检测 |
| `forEach(Class) + join(Class, Joiner...)` | 自连接 | 复杂条件连接 |
| `filter(Predicate)` | 过滤 | 自定义条件判断 |
| `penalize(Score)` | 惩罚 | 违反约束时 |
| `reward(Score)` | 奖励 | 满足约束时 |
| `asConstraint(String)` | 创建约束 | 命名并返回 |

### 分数类型速查

| 分数 | 含义 | 可行性 |
|------|------|--------|
| `0hard/0soft` | 完美解 | ✅ 完美 |
| `0hard/-5soft` | 无硬约束违反，5 个软约束违反 | ✅ 可行 |
| `2hard/-3soft` | 2 个硬约束违反，3 个软约束违反 | ❌ 不可行 |

**比较规则**：
1. 先比较 hard 分数：越小越好
2. hard 相等时，比较 soft 分数：越小越好

---

## 🛠️ 快速参考

### 运行示例

```bash
# 进入项目目录
cd java/school-timetabling

# 开发模式启动
mvn quarkus:dev

# 访问应用
open http://localhost:8080
```

### 测试约束

```bash
# 运行所有测试
mvn test

# 运行约束测试
mvn test -Dtest=TimetableConstraintProviderTest

# 运行特定约束测试
mvn test -Dtest=TimetableConstraintProviderTest#roomConflict
```

### 查看 API 文档

```
Swagger UI: http://localhost:8080/q/swagger-ui
OpenAPI: http://localhost:8080/q/openapi
```

---

## 📝 代码示例

### 创建规划解决方案

```java
@PlanningSolution
public class Timetable {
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

### 创建规划实体

```java
@PlanningEntity
public class Lesson {
    @PlanningId
    private String id;

    private String subject;
    private String teacher;
    private String studentGroup;

    @PlanningVariable(valueRangeProviderRefs = "timeslots")
    private Timeslot timeslot;

    @PlanningVariable(valueRangeProviderRefs = "rooms")
    private Room room;
}
```

### 定义约束

```java
public class TimetableConstraintProvider implements ConstraintProvider {
    @Override
    public Constraint[] defineConstraints(ConstraintFactory constraintFactory) {
        return new Constraint[] {
            roomConflict(constraintFactory),
            teacherConflict(constraintFactory)
        };
    }

    Constraint roomConflict(ConstraintFactory constraintFactory) {
        return constraintFactory
            .forEachUniquePair(Lesson.class,
                Joiners.equal(Lesson::getTimeslot),
                Joiners.equal(Lesson::getRoom))
            .penalize(HardSoftScore.ONE_HARD)
            .asConstraint("Room conflict");
    }
}
```

---

## 🤔 常见问题

### Q1: 为什么 score 字段不需要手动设置？

**A**: `@PlanningScore` 标记的字段由求解器自动管理。求解器根据约束自动计算分数，每次移动后重新评估。

### Q2: 为什么问题事实不需要 `@PlanningEntity` 注解？

**A**: 问题事实（Problem Facts）在求解过程中不会改变，它们提供约束条件和值范围。只有规划实体需要 `@PlanningEntity` 注解。

### Q3: HardSoftScore 的比较规则是什么？

**A**: 遵循字典序：
1. 先比较 hard 分数：越小越好
2. hard 相等时，比较 soft 分数：越小越好

示例：`0hard/-5soft` > `0hard/-10soft` > `1hard/-100soft`

### Q4: Constraint Stream API 与 SQL 有什么相似之处？

**A**: 两者都使用声明式查询语法：
- `forEachUniquePair` ≈ `FROM ... WHERE ...`
- `Joiners.equal` ≈ `AND ... = ...`
- `filter` ≈ `AND ...`
- `penalize` ≈ `COUNT(*)`

---

## 📚 扩展阅读

### 官方文档

- **Timefold 官方文档**：https://docs.timefold.ai/
- **核心概念**：https://docs.timefold.ai/core/concepts/core-concepts
- **约束流 API**：https://docs.timefold.ai/core/constraint-streams/constraint-streams
- **Quarkus 集成**：https://docs.timefold.ai/core/quarkus/introduction

### 教程

- **学校排课教程**：https://docs.timefold.ai/learning/tutorials
- **车辆路径规划**：https://docs.timefold.ai/learning/tutorials
- **员工排班**：https://docs.timefold.ai/learning/tutorials

---

## 🎓 学习路径建议

### 路径 1：快速入门（2 小时）

```
1. 核心概念（30 分钟）
2. 领域模型解析（60 分钟）
3. 运行示例（30 分钟）
```

### 路径 2：深入学习（4 小时）

```
1. 核心概念（30 分钟）
2. 领域模型解析（60 分钟）
3. 约束定义解析（90 分钟）
4. 实战练习（60 分钟）
```

### 路径 3：完全掌握（8 小时）

```
1. 核心概念（30 分钟）
2. 领域模型解析（60 分钟）
3. 约束定义解析（90 分钟）
4. REST API 解析（60 分钟）
5. 前端交互解析（60 分钟）
6. 实战练习（120 分钟）
7. 高级主题（60 分钟）
8. 扩展项目（60 分钟）
```

---

## 🏆 学习成果检验

### 初级（必掌握）

- [ ] 能解释约束规划问题的基本概念
- [ ] 能配置简单的规划解决方案
- [ ] 能实现基本的冲突检测约束
- [ ] 能运行和调试示例项目

### 中级（推荐掌握）

- [ ] 能独立添加新约束
- [ ] 能扩展领域模型
- [ ] 能编写约束测试
- [ ] 能调整求解器配置

### 高级（可选掌握）

- [ ] 能优化求解性能
- [ ] 能设计复杂的约束
- [ ] 能部署到生产环境
- [ ] 能集成到现有系统

---

## 📞 获取帮助

- **Timefold 社区**：https://groups.google.com/g/timefold
- **GitHub Issues**：https://github.com/TimefoldAI/timefold-quickstarts/issues
- **Stack Overflow**：https://stackoverflow.com/questions/tagged/timefold

---

**文档版本**：v1.0.0
**最后更新**：2026-01-12
**维护者**：Timefold 社区

---

## 📄 许可证

本文档基于 Apache License 2.0 开源协议。
