# 前端交互逐行解析

> **章节目标**：深入理解前端轮询机制、课程表渲染逻辑、实时更新功能的实现

---

## 学习路径

```
前端架构概览
  ↓
数据获取与轮询
  ↓
课程表渲染
  ↓
实时更新机制
```

---

## 一、前端架构概览

### 1.1 技术栈

**文件路径**：`src/main/resources/META-INF/resources/app.js`

| 技术 | 版本 | 用途 |
|------|------|------|
| jQuery | 3.6.4 | DOM 操作、AJAX 请求 |
| Bootstrap | 5.2.3 | UI 组件、样式 |
| JSJoda | - | 日期时间处理 |

### 1.2 全局变量

```javascript
// 第 1-6 行
var autoRefreshIntervalId = null;  // 自动刷新定时器 ID
let demoDataId = null;             // 当前演示数据集 ID
let scheduleId = null;              // 当前求解作业 ID
let loadedSchedule = null;          // 当前加载的课程表
```

---

## 二、数据获取与轮询

### 2.1 获取演示数据列表

**代码**（第 68-92 行）：

```javascript
function fetchDemoData() {
  $.get("/demo-data", function (data) {
    // data = ["SMALL", "LARGE"]
    data.forEach(item => {
      // 创建下拉菜单项
      $("#testDataButton").append(
        $('<a id="' + item + 'TestData" class="dropdown-item" href="#">'
          + item + '</a>'));

      // 点击事件：切换数据集
      $("#" + item + "TestData").click(function () {
        switchDataDropDownItemActive(item);
        scheduleId = null;  // 清除当前求解 ID
        demoDataId = item;  // 设置新的数据集 ID
        refreshSchedule();  // 刷新显示
      });
    });

    // 加载第一个数据集
    demoDataId = data[0];
    switchDataDropDownItemActive(demoDataId);
    refreshSchedule();
  })
}
```

**流程图**：

```
页面加载
  ↓
GET /demo-data
  ↓
返回 ["SMALL", "LARGE"]
  ↓
创建下拉菜单项
  ↓
加载第一个数据集（SMALL）
  ↓
GET /demo-data/SMALL
  ↓
渲染课程表
```

### 2.2 刷新课程表

**代码**（第 100-119 行）：

```javascript
function refreshSchedule() {
  let path = "/timetables/" + scheduleId;
  if (scheduleId === null) {
    if (demoDataId === null) {
      alert("Please select a test data set.");
      return;
    }
    path = "/demo-data/" + demoDataId;
  }

  $.getJSON(path, function (schedule) {
    loadedSchedule = schedule;
    renderSchedule(schedule);  // 渲染课程表
  })
  .fail(function (xhr, ajaxOptions, thrownError) {
    showError("Getting the timetable has failed.", xhr);
    refreshSolvingButtons(false);
  });
}
```

**路径选择逻辑**：

```
scheduleId 是否为 null？
  ↓ 是
GET /demo-data/{demoDataId}  → 获取演示数据
  ↓ 否
GET /timetables/{scheduleId}  → 获取求解结果
```

### 2.3 提交求解

**代码**（第 231-240 行）：

```javascript
function solve() {
  $.post("/timetables", JSON.stringify(loadedSchedule), function (data) {
    scheduleId = data;  // data = jobId
    refreshSolvingButtons(true);  // 更新按钮状态
  }, "text")
  .fail(function (xhr, ajaxOptions, thrownError) {
    showError("Start solving failed.", xhr);
    refreshSolvingButtons(false);
  });
}
```

**流程**：

```
用户点击 "Solve"
  ↓
POST /timetables（提交问题）
  ↓
返回 jobId
  ↓
启动定时器（每 2 秒）
  ↓
refreshSchedule() 轮询
```

### 2.4 自动刷新机制

**代码**（第 329-344 行）：

```javascript
function refreshSolvingButtons(solving) {
  if (solving) {
    $("#solveButton").hide();
    $("#stopSolvingButton").show();

    // 启动自动刷新（每 2 秒）
    if (autoRefreshIntervalId == null) {
      autoRefreshIntervalId = setInterval(refreshSchedule, 2000);
    }
  } else {
    $("#solveButton").show();
    $("#stopSolvingButton").hide();

    // 停止自动刷新
    if (autoRefreshIntervalId != null) {
      clearInterval(autoRefreshIntervalId);
      autoRefreshIntervalId = null;
    }
  }
}
```

**状态切换**：

| 状态 | 按钮显示 | 定时器 |
|------|----------|--------|
| `solving = true` | 隐藏 Solve、显示 Stop | 启动定时器 |
| `solving = false` | 显示 Solve、隐藏 Stop | 停止定时器 |

### 2.5 终止求解

**代码**（第 346-353 行）：

```javascript
function stopSolving() {
  $.delete("/timetables/" + scheduleId, function () {
    refreshSolvingButtons(false);  // 停止定时器
    refreshSchedule();  // 最后一次刷新
  })
  .fail(function (xhr, ajaxOptions, thrownError) {
    showError("Stop solving failed.", xhr);
  });
}
```

---

## 三、课程表渲染

### 3.1 渲染主函数

**代码**（第 121-229 行）：

```javascript
function renderSchedule(timetable) {
  // 1. 更新按钮状态
  refreshSolvingButtons(
    timetable.solverStatus != null && timetable.solverStatus !== "NOT_SOLVING");

  // 2. 更新分数显示
  $("#score").text("Score: " + (timetable.score == null ? "?" : timetable.score));

  // 3. 清空现有表格
  const timetableByRoom = $("#timetableByRoom");
  timetableByRoom.children().remove();
  // ...

  // 4. 构建表头
  const theadByRoom = $("<thead>").appendTo(timetableByRoom);
  const headerRowByRoom = $("<tr>").appendTo(theadByRoom);
  headerRowByRoom.append($("<th>Timeslot</th>"));

  $.each(timetable.rooms, (index, room) => {
    headerRowByRoom.append($("<th/>")
      .append($("<span/>").text(room.name)));
  });

  // 5. 构建表格行和单元格
  const tbodyByRoom = $("<tbody>").appendTo(timetableByRoom);

  $.each(timetable.timeslots, (index, timeslot) => {
    const rowByRoom = $("<tr>").appendTo(tbodyByRoom);
    rowByRoom.append($("<th>").text(formatTime(timeslot)));

    $.each(timetable.rooms, (index, room) => {
      rowByRoom.append($("<td/>")
        .prop("id", `timeslot${timeslot.id}room${room.id}`));
    });
  });

  // 6. 填充课程卡片
  $.each(timetable.lessons, (index, lesson) => {
    const color = pickColor(lesson.subject);
    const lessonElement = createLessonElement(lesson, color);

    if (lesson.timeslot == null || lesson.room == null) {
      // 未分配课程
      $("#unassignedLessons").append(lessonElement);
    } else {
      // 已分配课程
      $(`#timeslot${lesson.timeslot}room${lesson.room}`)
        .append(lessonElement.clone());
    }
  });
}
```

### 3.2 颜色分配机制

**代码**（第 8-23 行）：

```javascript
// 色盲友好调色板
const BG_COLORS = ["#009E73","#0072B2","#D55E00","#000000",...];
const FG_COLORS = ["#FFFFFF","#FFFFFF","#FFFFFF","#FFFFFF",...];
let COLOR_MAP = new Map();
let nextColorIndex = 0;

function pickColor(object) {
  let color = COLOR_MAP.get(object);
  if (color !== undefined) {
    return color;  // 已分配，返回相同颜色
  }
  let index = nextColorIndex++;
  color = {bg: BG_COLORS[index], fg: FG_COLORS[index]};
  COLOR_MAP.set(object, color);
  return color;
}
```

**特点**：
- 每个科目分配固定颜色
- 色盲友好（经过科学验证）
- 自动循环（23 种颜色）

---

## 四、分数分析功能

### 4.1 分析函数

**代码**（第 242-316 行）：

```javascript
function analyze() {
  new bootstrap.Modal("#scoreAnalysisModal").show();

  if (loadedSchedule.score == null) {
    // 未求解
    scoreAnalysisModalContent.text("No score to analyze yet.");
  } else {
    $('#scoreAnalysisScoreLabel').text(`(${loadedSchedule.score})`);

    $.put("/timetables/analyze", JSON.stringify(loadedSchedule),
      function (scoreAnalysis) {
        // 按影响程度排序约束
        let constraints = scoreAnalysis.constraints;
        constraints.sort((a, b) => {
          // 排序逻辑...
        });

        // 渲染分析表格
        const analysisTable = $(`<table class="table"/>`);
        // ... 填充表格数据
      }
    );
  }
}
```

**分析表格结构**：

| 约束名称 | 类型 | 匹配数 | 权重 | 分数 |
|---------|------|--------|------|------|
| Room conflict | hard | 2 | 1hard | 2hard |
| Teacher room stability | soft | 5 | 1soft | 5soft |

---

## 五、关键知识点总结

### 5.1 轮询模式

```javascript
// 启动轮询
autoRefreshIntervalId = setInterval(refreshSchedule, 2000);

// 停止轮询
clearInterval(autoRefreshIntervalId);
autoRefreshIntervalId = null;
```

### 5.2 状态管理

```javascript
// 数据集切换
scheduleId = null;
demoDataId = item;

// 求解状态
refreshSolvingButtons(
  timetable.solverStatus != null &&
  timetable.solverStatus !== "NOT_SOLVING"
);
```

### 5.3 课程表渲染模式

```
3 种视图：
├── By room（按教室）
├── By teacher（按教师）
└── By student group（按学生组）

未分配课程：
└── Unassigned lessons
```

---

## 六、思考题

### ❓ 思考 1：如何实现 WebSocket 实时更新？

<details>
<summary>查看答案</summary>

**答案**：

**当前轮询模式的问题**：
- 延迟（最多 2 秒）
- 服务器压力大（频繁请求）

**WebSocket 改进**：

```javascript
// 建立 WebSocket 连接
const ws = new WebSocket("ws://localhost:8080/timetables/subscribe");

ws.onmessage = function(event) {
  const timetable = JSON.parse(event.data);
  renderSchedule(timetable);  // 实时更新
};

// 订阅求解进度
function subscribe(jobId) {
  ws.send(JSON.stringify({action: "subscribe", jobId: jobId}));
}
```

**优势**：
- 真正的实时更新
- 减少服务器负载
- 更好的用户体验
</details>

---

## 七、扩展阅读

- **jQuery 文档**：https://api.jquery.com/
- **Bootstrap 文档**：https://getbootstrap.com/docs/5.2/
- **WebSocket 教程**：https://developer.mozilla.org/en-US/docs/Web/API/WebSocket

---

## 八、下一步

**恭喜！** 🎉 您已经掌握了前端交互的实现方式。

**下一章节**：[06-exercises.md](./06-exercises.md) - 实战练习

**学习目标**：
- 独立添加新约束
- 扩展领域模型
- 优化求解性能
