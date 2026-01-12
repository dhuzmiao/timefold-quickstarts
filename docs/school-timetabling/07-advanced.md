# 高级主题

> **章节目标**：掌握生产部署、监控与日志、容器化等高级主题

---

## 学习路径

```
生产部署配置
  ↓
监控与日志
  ↓
性能优化
  ↓
容器化部署
```

---

## 一、生产部署配置

### 1.1 application.properties 生产配置

**文件路径**：`src/main/resources/application.properties`

```properties
# ================================================================================
# 生产环境配置
# ================================================================================

# 求解器配置
# -----------------
# 求解时长：根据问题规模调整
%prod.quarkus.timefold.solver.termination.spent-limit=5m

# 环境模式：生产环境使用快速模式
%prod.quarkus.timefold.solver.environment-mode=PROD
# 可选：REPRODUCIBLE（用于调试）

# 并行求解：多核服务器
%prod.timefold.solver-manager.parallel-solver-count=4
# 或者自动检测
%prod.timefold.solver-manager.parallel-solver-count=AUTO

# 日志配置
# -----------------
# Timefold 日志级别
%prod.quarkus.log.category."ai.timefold.solver".level=WARN

# Quarkus 日志级别
%prod.quarkus.log.level=INFO

# 性能配置
# -----------------
# Move thread count
%prod.quarkus.timefold.solver.move-thread-count=AUTO

# Enterprise 版本功能（需要授权）
%prod.quarkus.timefold.solver.move-thread-count=4
```

### 1.2 环境模式对比

| 模式 | 用途 | 性能 | 调试能力 |
|------|------|------|----------|
| `PROD` | 生产环境 | 最快 | 无断言 |
| `REPRODUCIBLE` | 可重现结果 | 较快 | 部分断言 |
| `FAST_ASSERT` | 快速验证 | 中等 | 完整断言 |
| `FULL_ASSERT` | 完整验证 | 最慢 | 所有断言 |

### 1.3 自定义 solverConfig.xml

**文件路径**：`src/main/resources/solverConfig.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<solver>
    <!-- 解决方案类 -->
    <solutionClass>org.acme.schooltimetabling.domain.Timetable</solutionClass>

    <!-- 实体类 -->
    <entityClass>org.acme.schooltimetabling.domain.Lesson</entityClass>

    <!-- 约束提供者 -->
    <constraintProviderClass>org.acme.schooltimetabling.solver.TimetableConstraintProvider</constraintProviderClass>

    <!-- 终止条件 -->
    <termination>
        <!-- 时间限制 -->
        <spentLimit>5m</spentLimit>

        <!-- 或最好分数限制 -->
        <!-- <bestScoreLimit>0hard/-10soft</bestScoreLimit> -->

        <!-- 或内存限制 -->
        <!-- <unimprovedSecondsSpentLimit>30</unimprovedSecondsSpentLimit> -->
    </termination>

    <!-- 构造启发式 -->
    <constructionHeuristic>FIRST_FIT</constructionHeuristic>
    <!-- 选项：FIRST_FIT、WEAKEST_FIT、STRONGEST_FIT -->

    <!-- 局部搜索 -->
    <localSearch>
        <!-- 移动选择器 -->
        <unionMoveSelector>
            <changeMoveSelector>
                <valueSelector>
                    <entitySelector id="entitySelector"/>
                </valueSelector>
            </changeMoveSelector>
            <swapMoveSelector>
                <entitySelector id="entitySelector"/>
            </swapMoveSelector>
        </unionMoveSelector>

        <!-- 接受器 -->
        <acceptor>
            <entityTabuSize>7</entityTabuSize>
        </acceptor>

        <!-- Forager -->
        <forager>
            <acceptedCountLimit>1000</acceptedCountLimit>
        </forager>
    </localSearch>
</solver>
```

**配置引用**：

```properties
quarkus.timefold.solver-config-xml=org/acme/schooltimetabling/solverConfig.xml
```

---

## 二、监控与日志

### 2.1 Micrometer 指标

**添加依赖**：

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-micrometer-registry-prometheus</artifactId>
</dependency>
```

**配置指标**：

```properties
# 启用 Micrometer
quarkus.micrometer.enabled=true
quarkus.micrometer.export.prometheus.enabled=true
```

**可用指标**：

| 指标 | 说明 |
|------|------|
| `solver.solveDuration` | 求解时长 |
| `solver.bestScore` | 最佳分数 |
| `solver.calculateCountPerSecond` | 每秒计算次数 |

### 2.2 自定义日志

**创建日志记录器**：

```java
public class SolvingProgressListener {
    private static final Logger LOGGER = LoggerFactory.getLogger(SolvingProgressListener.class);

    public void onBestSolutionChanged(SolutionManager<Solution, Score> solutionManager,
                                       Timetable bestSolution) {
        LOGGER.info("New best solution: {}", bestSolution.getScore());
    }
}
```

**日志格式化**：

```properties
# 日志格式
quarkus.log.console.format=%d{yyyy-MM-dd HH:mm:ss} %-5p [%c{2.}] (%t) %s%e%n
```

### 2.3 分布式追踪

**添加 OpenTelemetry**：

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-opentelemetry</artifactId>
</dependency>
```

**配置追踪**：

```properties
quarkus.application.name=school-timetabling
quarkus.opentelemetry.enabled=true
quarkus.opentelemetry.tracer.exporter.otlp.endpoint=http://jaeger:4317
```

---

## 三、性能优化

### 3.1 求解器调优策略

**终止条件优化**：

```properties
# 策略 1：时间限制（简单）
quarkus.timefold.solver.termination.spent-limit=5m

# 策略 2：最好分数限制（快速找到可行解）
quarkus.timefold.solver.termination.best-score-limit=0hard/*soft

# 策略 3：无改进时间限制（避免无限运行）
quarkus.timefold.solver.termination.unimproved-spent-limit-spent-limit=30s
```

**移动选择器优化**：

```xml
<unionMoveSelector>
    <!-- 优先使用高效移动 -->
    <changeMoveSelector/>
    <swapMoveSelector/>
    <!-- 谨整权重 -->
</unionMoveSelector>
```

### 3.2 内存优化

**问题规模控制**：

```java
// 限制规划实体数量
@PlanningEntityCollectionProperty
private List<Lesson> lessons;

// 分页处理大规模问题
public List<Lesson> getLessonsByPage(int page, int pageSize) {
    return lessons.stream()
        .skip(page * pageSize)
        .limit(pageSize)
        .toList();
}
```

**内存泄漏预防**：

```java
// 定期清理已完成的任务
@Scheduled(every = "1h")
public void cleanupCompletedJobs() {
    jobIdToJob.entrySet().removeIf(entry -> {
        SolverStatus status = solverManager.getSolverStatus(entry.getKey());
        return status == SolverStatus.NOT_SOLVING;
    });
}
```

### 3.3 并行求解

**多线程配置**：

```properties
# 并行求解器数量
timefold.solver-manager.parallel-solver-count=4

# Move thread count
quarkus.timefold.solver.move-thread-count=2
```

**最佳实践**：

```
CPU 核心数：8
并行求解器：4
每个求解器的线程数：2

总计：4 × 2 = 8 个线程
```

---

## 四、容器化部署

### 4.1 Dockerfile

**多阶段构建**：

```dockerfile
# 构建阶段
FROM maven:3.8.6-openjdk-17-slim AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn package -DskipTests

# 运行阶段
FROM quay.io/quarkus/quarkus-micro-image:2.0
COPY --from=build /app/target/quarkus-app/lib /deployments/lib
COPY --from=build /app/target/quarkus-app/*.jar /deployments/app.jar

# 环境变量
ENV JAVA_OPTS="-Xmx512m -Xms512m"
ENV QUARKUS_HTTP_PORT=8080

# 暴露端口
EXPOSE 8080

# 启动应用
ENTRYPOINT ["java", "-jar", "deployments/app.jar"]
```

### 4.2 Kubernetes 部署

**Deployment 配置**：

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: school-timetabling
spec:
  replicas: 3
  selector:
    matchLabels:
      app: school-timetabling
  template:
    metadata:
      labels:
        app: school-timetabling
    spec:
      containers:
      - name: school-timetabling
        image: timefold/school-timetabling:latest
        ports:
        - containerPort: 8080
        env:
        - name: QUARKUS_TIMEFOLD_SOLVER_TERMINATION_SPENT_LIMIT
          value: "5m"
        resources:
          requests:
            memory: "512Mi"
            cpu: "500m"
          limits:
            memory: "1Gi"
            cpu: "2000m"
        livenessProbe:
          httpGet:
            path: /q/health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /q/health/ready
            port: 8080
          initialDelaySeconds: 10
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: school-timetabling
spec:
  selector:
    app: school-timetabling
  ports:
  - protocol: TCP
    port: 8080
    targetPort: 8080
  type: LoadBalancer
```

### 4.3 Docker Compose

**docker-compose.yml**：

```yaml
version: '3.8'

services:
  school-timetabling:
    build: .
    ports:
      - "8080:8080"
    environment:
      - QUARKUS_DATASOURCE_JDBC_URL=jdbc:postgresql://db:5432/timetabling
      - QUARKUS_DATASOURCE_USERNAME=timetabling
      - QUARKUS_DATASOURCE_PASSWORD=timetabling
      - QUARKUS_TIMEFOLD_SOLVER_TERMINATION_SPENT_LIMIT=5m
    depends_on:
      - db

  db:
    image: postgres:15
    environment:
      - POSTGRES_USER=timetabling
      - POSTGRES_PASSWORD=timetabling
      - POSTGRES_DB=timetabling
    volumes:
      - db-data:/var/lib/postgresql/data

  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml

  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana-data:/var/lib/grafana

volumes:
  db-data:
  grafana-data:
```

---

## 五、生产最佳实践

### 5.1 配置管理

**使用 ConfigMap**：

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: timefold-config
data:
  application.properties: |
    quarkus.timefold.solver.termination.spent-limit=5m
    quarkus.timefold.solver.environment-mode=PROD
    quarkus.log.category."ai.timefold.solver".level=WARN
```

**引用配置**：

```yaml
env:
- name: QUARKUS_TIMEFOLD_SOLVER_TERMINATION_SPENT_LIMIT
  valueFrom:
    configMapKeyRef:
      name: timefold-config
      key: spent-limit
```

### 5.2 健康检查

**实现健康检查**：

```java
@ApplicationScoped
public class HealthCheck implements HealthCheck {

    @Inject
    SolverManager<Timetable, String> solverManager;

    @Override
    public HealthCheckResponse call() {
        // 检查求解器状态
        int activeSolverCount = getActiveSolverCount();

        if (activeSolverCount > MAX_CAPACITY) {
            return HealthCheckResponse.down("Too many active solvers");
        }

        return HealthCheckResponse.up();
    }
}
```

### 5.3 优雅关闭

**配置关闭超时**：

```properties
quarkus.shutdown.timeout=30s
```

**实现优雅关闭**：

```java
@PreDestroy
public void shutdown() {
    // 终止所有求解器
    solverManager.getSolverJobIds().forEach(jobId -> {
        solverManager.terminateEarly(jobId);
    });

    // 等待求解器关闭
    try {
        Thread.sleep(5000);
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
    }
}
```

---

## 六、故障排查

### 6.1 常见问题

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| 求解时间过长 | 问题规模太大 | 分段求解、增加约束 |
| 内存溢出 | 内存泄漏 | 检查日志、使用分析工具 |
| 分数不改善 | 约束冲突 | 检查约束定义 |
| 求解器卡死 | 死循环 | 启用 FULL_ASSERT 模式 |

### 6.2 调试技巧

**启用详细日志**：

```properties
quarkus.log.category."ai.timefold.solver".level=TRACE
quarkus.log.category."org.acme.schooltimetabling".level=DEBUG
```

**使用断点调试**：

```java
@BreakpointMode
public class TimetableConstraintProvider {
    // 在约束方法中设置断点
}
```

**分析约束贡献**：

```java
ScoreAnalysis<HardSoftScore> analysis = solutionManager
    .analyze(timetable, ScoreAnalysisFetchPolicy.FETCH_DEFAULT);

analysis.constraints.forEach(constraint -> {
    System.out.println(constraint.name() + ": " + constraint.score);
});
```

---

## 七、安全考虑

### 7.1 认证与授权

**添加安全约束**：

```java
@RolesAllowed("admin")
@POST
public String solve(Timetable problem) {
    // 仅管理员可以提交求解
}
```

### 7.2 输入验证

**验证问题数据**：

```java
@POST
public String solve(@Valid Timetable problem) {
    // 使用 Bean Validation
}

public class Timetable {
    @Size(min = 1, max = 1000)
    private List<Lesson> lessons;
}
```

### 7.3 资源限制

**限制求解数量**：

```java
private static final int MAX_CONCURRENT_SOLVERS = 10;

@POST
public String solve(Timetable problem) {
    if (jobIdToJob.size() >= MAX_CONCURRENT_SOLVERS) {
        throw new WebApplicationException("Too many solvers", 429);
    }
    // ...
}
```

---

## 八、总结

通过本章学习，您应该能够：

- ✅ 配置生产环境
- ✅ 实现监控和日志
- ✅ 优化求解性能
- ✅ 部署到容器环境
- ✅ 排查常见问题

**恭喜！** 🎉 您已经完全掌握了 Timefold 的应用技能！

---

## 扩展阅读

- **Timefold 生产部署指南**：https://docs.timefold.ai/core/production/deployment
- **Kubernetes 最佳实践**：https://kubernetes.io/docs/concepts/configuration/overview/
- **Docker 官方文档**：https://docs.docker.com/
