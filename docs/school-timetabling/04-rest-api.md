# REST API 逐行解析

> **章节目标**：深入理解 SolverManager 的使用方式，掌握异步求解模式的实现

---

## 学习路径

```
SolverManager 核心概念
  ↓
异步求解流程
  ↓
REST API 端点解析
  ↓
异常处理机制
```

---

## 一、SolverManager 核心概念

### 1.1 SolverManager 简介

**定义**：Timefold 提供的求解管理器，支持异步、多线程并行求解。

**核心特性**：

| 特性 | 说明 | 优势 |
|------|------|------|
| **异步求解** | 非阻塞，立即返回 jobId | 提升用户体验 |
| **并行求解** | 多个求解任务同时运行 | 充分利用多核 CPU |
| **事件驱动** | 通过监听器获取最佳解更新 | 实时反馈求解进度 |
| **状态管理** | 跟踪每个求解任务的状态 | 便于监控和控制 |

### 1.2 核心依赖

**文件路径**：`src/main/java/.../rest/TimetableResource.java` (第 46-47 行)

```java
private final SolverManager<Timetable, String> solverManager;
private final SolutionManager<Timetable, HardSoftScore> solutionManager;
```

**依赖注入**：

```java
@Inject
public TimetableResource(SolverManager<Timetable, String> solverManager,
        SolutionManager<Timetable, HardSoftScore> solutionManager) {
    this.solverManager = solverManager;
    this.solutionManager = solutionManager;
}
```

**类型参数说明**：
- `SolverManager<Solution_, ProblemId_>`
  - `Solution_`：解决方案类型（Timetable）
  - `ProblemId_`：问题标识符类型（String）

---

## 二、异步求解流程

### 2.1 提交求解（POST /timetables）

**完整代码**：

```java
// 第 81-97 行
@POST
@Consumes({ MediaType.APPLICATION_JSON })
@Produces(MediaType.TEXT_PLAIN)
public String solve(Timetable problem) {
    // 步骤 1：生成唯一作业 ID
    String jobId = UUID.randomUUID().toString();

    // 步骤 2：存储问题到内存映射
    jobIdToJob.put(jobId, Job.ofTimetable(problem));

    // 步骤 3：异步启动求解器
    solverManager.solveBuilder()
        .withProblemId(jobId)  // 设置问题 ID
        .withProblemFinder(jobId_ -> jobIdToJob.get(jobId_).timetable)  // 问题查找器
        .withBestSolutionEventConsumer(event -> {  // 最佳解事件监听器
            jobIdToJob.put(jobId, Job.ofTimetable(event.solution()));
            LOGGER.info("Updated best solution for jobId ({}).", jobId);
        })
        .withExceptionHandler((jobId_, exception) -> {  // 异常处理器
            jobIdToJob.put(jobId, Job.ofException(exception));
            LOGGER.error("Failed solving jobId ({}).", jobId, exception);
        })
        .run();  // 启动求解（非阻塞）

    // 步骤 4：立即返回 jobId
    return jobId;
}
```

**流程图**：

```
客户端 POST /timetables
  ↓
生成 jobId (UUID)
  ↓
存储问题数据 (jobId → Timetable)
  ↓
启动异步求解 (立即返回)
  ↓  ← 返回 jobId 给客户端
求解器运行中...
  ↓
每次找到更好解 → 触发事件 → 更新内存映射
  ↓
客户端轮询 GET /timetables/{jobId} → 获取最新解
```

### 2.2 求解器配置链

**solveBuilder() 方法链**：

| 方法 | 作用 | 必需性 |
|------|------|--------|
| `withProblemId(problemId)` | 设置问题 ID | ✅ 必需 |
| `withProblemFinder(findFunction)` | 问题查找器 | ✅ 必需 |
| `withBestSolutionEventConsumer(consumer)` | 最佳解事件监听器 | ⚠️ 推荐 |
| `withExceptionHandler(handler)` | 异常处理器 | ⚠️ 推荐 |
| `run()` | 启动求解 | ✅ 必需 |

**问题查找器（ProblemFinder）**：

```java
.withProblemFinder(jobId_ -> jobIdToJob.get(jobId_).timetable)
```

**作用**：根据 jobId 查找对应的问题数据。

**Lambda 参数**：
- `jobId_`：传入的问题 ID
- 返回值：Timetable 对象

**事件监听器（EventConsumer）**：

```java
.withBestSolutionEventConsumer(event -> {
    jobIdToJob.put(jobId, Job.ofTimetable(event.solution()));
    LOGGER.info("Updated best solution for jobId ({}).", jobId);
})
```

**事件对象**：
- `event.solution()`：获取最佳解
- `event.getSolverStatus()`：获取求解器状态

**触发时机**：每次找到更好的解时自动触发。

### 2.3 内存存储（Job Record）

**定义**（第 195-204 行）：

```java
private record Job(Timetable timetable, Throwable exception) {
    static Job ofTimetable(Timetable timetable) {
        return new Job(timetable, null);
    }

    static Job ofException(Throwable error) {
        return new Job(null, error);
    }
}
```

**用途**：
- 存储问题数据或异常
- 线程安全（ConcurrentHashMap）
- 简化状态管理

**TODO 注释**（第 49 行）：

```java
// TODO: Without any "time to live", the map may eventually grow out of memory.
private final ConcurrentMap<String, Job> jobIdToJob = new ConcurrentHashMap<>();
```

**改进建议**：
- 添加 TTL 机制
- 定期清理已完成的任务
- 使用 LRU 缓存

---

## 三、REST API 端点解析

### 3.1 GET /timetables - 列出所有作业

**代码**（第 70-74 行）：

```java
@GET
@Produces(MediaType.APPLICATION_JSON)
public Collection<String> list() {
    return jobIdToJob.keySet();
}
```

**响应**：

```json
["550e8400-e29b-41d4-a716-446655440000", "550e8400-e29b-41d4-a716-446655440001"]
```

---

### 3.2 GET /timetables/{jobId} - 获取当前最佳解

**代码**（第 127-136 行）：

```java
@GET
@Path("{jobId}")
public Timetable getTimeTable(@PathParam("jobId") String jobId) {
    // 步骤 1：获取时间表并检查异常
    Timetable timetable = getTimetableAndCheckForExceptions(jobId);

    // 步骤 2：获取求解器状态
    SolverStatus solverStatus = solverManager.getSolverStatus(jobId);

    // 步骤 3：设置状态并返回
    timetable.setSolverStatus(solverStatus);
    return timetable;
}
```

**异常检查方法**（第 161-170 行）：

```java
private Timetable getTimetableAndCheckForExceptions(String jobId) {
    Job job = jobIdToJob.get(jobId);
    if (job == null) {
        throw new TimetableSolverException(jobId, Response.Status.NOT_FOUND, "No timetable found.");
    }
    if (job.exception != null) {
        throw new TimetableSolverException(jobId, job.exception);
    }
    return job.timetable;
}
```

**求解器状态**：

| 状态 | 说明 |
|------|------|
| `NOT_SOLVING` | 未求解或已完成 |
| `SOLVING` | 正在求解 |
| `TERMINATING_EARLY` | 正在提前终止 |

---

### 3.3 GET /timetables/{jobId}/status - 获取状态

**代码**（第 151-159 行）：

```java
@GET
@Path("{jobId}/status")
public Timetable getStatus(@PathParam("jobId") String jobId) {
    Timetable timetable = getTimetableAndCheckForExceptions(jobId);
    SolverStatus solverStatus = solverManager.getSolverStatus(jobId);
    return new Timetable(timetable.getName(), timetable.getScore(), solverStatus);
}
```

**与 GET /timetables/{jobId} 的区别**：

| 端点 | 返回内容 | 用途 |
|------|----------|------|
| `GET /timetables/{jobId}` | 完整解决方案 | 获取课程表 |
| `GET /timetables/{jobId}/status` | 仅状态和分数 | 轻量级状态查询 |

---

### 3.4 DELETE /timetables/{jobId} - 终止求解

**代码**（第 185-193 行）：

```java
@DELETE
@Path("{jobId}")
public Timetable terminateSolving(@PathParam("jobId") String jobId) {
    // 请求提前终止
    solverManager.terminateEarly(jobId);
    // 返回当前最佳解
    return getTimeTable(jobId);
}
```

**TODO 注释**（第 190 行）：

```java
// TODO: Replace with .terminateEarlyAndWait(... [, timeout]);
```

**改进方向**：
- 等待求解器完全终止
- 支持超时配置
- 避免 `TERMINATING_EARLY` 状态

---

### 3.5 PUT /timetables/analyze - 分析分数

**代码**（第 105-112 行）：

```java
@PUT
@Path("analyze")
public ScoreAnalysis<HardSoftScore> analyze(Timetable problem,
        @QueryParam("fetchPolicy") ScoreAnalysisFetchPolicy fetchPolicy) {
    return fetchPolicy == null
        ? solutionManager.analyze(problem)
        : solutionManager.analyze(problem, fetchPolicy);
}
```

**用途**：
- 分析给定解决方案的分数
- 展示每个约束的贡献
- 不运行求解器，仅计算分数

**FetchPolicy 选项**：

| Policy | 说明 |
|--------|------|
| `FETCH_SHALLOW` | 仅计算分数，不收集约束匹配 |
| `FETCH_DEFAULT` | 收集所有约束匹配（默认） |

---

## 四、演示数据 API

### 4.1 TimetableDemoResource

**文件路径**：`src/main/java/.../rest/TimetableDemoResource.java`

**枚举定义**（第 31-34 行）：

```java
public enum DemoData {
    SMALL,  // 小规模：2 天、3 个教室、20 节课
    LARGE   // 大规模：5 天、6 个教室、60+ 节课
}
```

### 4.2 GET /demo-data - 列出演示数据

**代码**（第 40-44 行）：

```java
@GET
public DemoData[] list() {
    return DemoData.values();
}
```

**响应**：

```json
["SMALL", "LARGE"]
```

### 4.3 GET /demo-data/{demoDataId} - 获取演示数据

**代码片段**（第 52-207 行）：

```java
@GET
@Path("/{demoDataId}")
public Response generate(@PathParam("demoDataId") DemoData demoData) {
    // 创建时间槽列表
    List<Timeslot> timeslots = new ArrayList<>(10);
    timeslots.add(new Timeslot(...));
    // ...

    // 创建教室列表
    List<Room> rooms = new ArrayList<>(3);
    rooms.add(new Room(...));
    // ...

    // 创建课程列表（未分配）
    List<Lesson> lessons = new ArrayList<>();
    lessons.add(new Lesson(...));
    // ...

    return Response.ok(new Timetable(demoData.name(), timeslots, rooms, lessons)).build();
}
```

---

## 五、异常处理机制

### 5.1 自定义异常

**TimetableSolverException.java**：

```java
public class TimetableSolverException extends RuntimeException {
    private final String jobId;
    private final Response.Status status;
}
```

### 5.2 异常映射器

**TimetableSolverExceptionMapper.java**：

```java
@Provider
public class TimetableSolverExceptionMapper implements ExceptionMapper<TimetableSolverException> {
    @Override
    public Response toResponse(TimetableSolverException exception) {
        return Response
            .status(exception.getStatus())
            .type(MediaType.APPLICATION_JSON)
            .entity(new ErrorInfo(exception.getJobId(), exception.getMessage()))
            .build();
    }
}
```

**ErrorInfo.java**：

```java
public record ErrorInfo(String jobId, String message) {}
```

---

## 六、关键知识点总结

### 6.1 SolverManager 使用模式

```java
// 1. 注入依赖
@Inject
private SolverManager<Timetable, String> solverManager;

// 2. 提交求解
solverManager.solveBuilder()
    .withProblemId(jobId)
    .withProblemFinder(id -> findProblem(id))
    .withBestSolutionEventConsumer(event -> updateSolution(event))
    .withExceptionHandler((id, ex) -> handleException(id, ex))
    .run();

// 3. 获取状态
SolverStatus status = solverManager.getSolverStatus(jobId);

// 4. 终止求解
solverManager.terminateEarly(jobId);
```

### 6.2 REST API 设计模式

| 操作 | HTTP 方法 | 端点 | 返回值 |
|------|-----------|------|--------|
| 列出作业 | GET | `/timetables` | `Collection<String>` |
| 提交求解 | POST | `/timetables` | `String` (jobId) |
| 获取解 | GET | `/timetables/{jobId}` | `Timetable` |
| 获取状态 | GET | `/timetables/{jobId}/status` | `Timetable` |
| 终止求解 | DELETE | `/timetables/{jobId}` | `Timetable` |
| 分析分数 | PUT | `/timetables/analyze` | `ScoreAnalysis` |

---

## 七、思考题

### ❓ 思考 1：为什么使用异步求解？

<details>
<summary>查看答案</summary>

**答案**：

**同步求解的问题**：
- 阻塞 HTTP 请求
- 超时风险（求解可能需要几分钟）
- 用户体验差（等待页面空白）

**异步求解的优势**：
- 立即返回 jobId
- 通过轮询或 WebSocket 获取进度
- 支持多任务并行

**流程对比**：

```
同步求解：
POST /timetables → 等待 30 秒 → 返回结果 ❌

异步求解：
POST /timetables → 立即返回 jobId → 轮询获取进度 ✅
```
</details>

---

### ❓ 思考 2：如何改进内存管理？

<details>
<summary>查看答案</summary>

**答案**：

**问题**：`jobIdToJob` 会无限增长，可能导致内存溢出。

**改进方案**：

1. **添加 TTL 机制**：
```java
// 使用 Caffeine 缓存
private final Cache<String, Job> jobIdToJob = Caffeine.newBuilder()
    .expireAfterWrite(1, TimeUnit.HOURS)
    .maximumSize(1000)
    .build();
```

2. **定期清理**：
```java
@Scheduled(every = "1h")
public void cleanupOldJobs() {
    // 删除超过 1 小时的已完成任务
}
```

3. **手动删除**：
```java
@DELETE
@Path("/{jobId}")
public Response cleanupJob(@PathParam("jobId") String jobId) {
    jobIdToJob.remove(jobId);
    return Response.ok().build();
}
```
</details>

---

## 八、扩展阅读

- **Timefold SolverManager 文档**：https://docs.timefold.ai/core/quarkus/solver-manager
- **Quarkus REST 文档**：https://quarkus.io/guides/rest-json
- **JAX-RS 规范**：https://jakarta.ee/specifications/restful-ws/

---

## 九、下一步

**恭喜！** 🎉 您已经掌握了 REST API 的使用方式。

**下一章节**：[05-frontend.md](./05-frontend.md) - 前端交互逐行解析

**学习目标**：
- 理解前端轮询机制
- 掌握课程表渲染逻辑
- 实现实时更新功能
