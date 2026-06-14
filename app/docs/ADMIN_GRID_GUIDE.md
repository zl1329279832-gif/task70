# 管理后台 ng-grid 外部分页 + $http 数据流指南

> 面向前端维护人员。本文档覆盖 `adminApp.js` 的 ui-router 子路由配置，以及 `seeAllType`（查看全部类别）和 `seeAllBook`（查看全部书籍）两个控制器中 ng-grid 分页与 `$http` 的协作机制。

---

## 目录

1. [项目文件速查表](#1-项目文件速查表)
2. [ui-router 子路由全景图](#2-ui-router-子路由全景图)
3. [核心概念：「假服务端分页」模式](#3-核心概念假服务端分页模式)
4. [控制器数据流详解（seeAllType / seeAllBook）](#4-控制器数据流详解seealltype--seeallbook)
   - 4.1 Scope 初始化
   - 4.2 getPagedDataAsync — 数据获取入口
   - 4.3 setPagingData — 客户端切片
   - 4.4 $watch 监听器 — 驱动刷新的引擎
   - 4.5 gridOptions — 把一切绑到 ng-grid
5. [完整数据流时序图](#5-完整数据流时序图)
6. [CRUD 操作如何回流到 Grid](#6-crud-操作如何回流到-grid)
7. [seeAllType vs seeAllBook 差异对照](#7-seealltype-vs-seeallbook-差异对照)
8. [常见不同步现象对照表](#8-常见不同步现象对照表)
9. [调试检查清单](#9-调试检查清单)

---

## 1. 项目文件速查表

```
app/
├── views/
│   ├── indexAdmin.html          ← ng-app="adminApp" 入口壳
│   ├── admin.html               ← 顶栏 + <div ui-view>
│   ├── navSideBar.html          ← 侧边栏 (ui-sref 链接)
│   ├── seeAllType.html          ← <div ng-grid="gridOptions">
│   └── seeAllBook.html          ← <div ng-grid="gridOptions">
├── static/scripts/
│   ├── adminApp.js              ← Angular 模块声明 + ui-router 配置
│   └── controllers/
│       └── admin.js             ← 所有控制器（含 seeAllType、seeAllBook）
├── routes.js                    ← Express 路由 → 控制器方法映射
├── controller/AdminCtrl.js      ← 服务端 CRUD 逻辑
└── dao/                         ← 数据访问层 (SQL)
```

**你需要关注的核心文件：**

| 要改什么 | 去看哪个文件 |
|---------|------------|
| 路由 / 新增页面 | `adminApp.js` |
| Grid 分页 / 搜索 / 列定义 | `controllers/admin.js` 里对应的控制器 |
| Grid 的 HTML 容器 | `seeAllType.html` / `seeAllBook.html` |
| API 返回什么数据 | `routes.js` + `controller/AdminCtrl.js` |

---

## 2. ui-router 子路由全景图

```mermaid
graph TD
    A["adminApp.config()<br/>$stateProvider"] --> B["state: 'admin'<br/>url: /admin<br/>tpl: indexAdmin.html"]

    B --> C["navSideBar@admin<br/>(命名视图)<br/>tpl: navSideBar.html<br/>ctrl: navCtrl"]
    B --> D["admin.addType<br/>/addType<br/>tpl: addBookType.html<br/>ctrl: addBookType"]
    B --> E["admin.seeAllType<br/>/seeAllType<br/>tpl: seeAllType.html<br/>ctrl: seeAllType ⭐"]
    B --> F["admin.addBook<br/>/addBook<br/>tpl: addBook.html<br/>ctrl: addBook"]
    B --> G["admin.seeAllBook<br/>/seeAllBook<br/>tpl: seeAllBook.html<br/>ctrl: seeAllBook ⭐"]
    B --> H["admin.addAdmin<br/>/addAdmin<br/>tpl: addAdmin.html<br/>ctrl: addAdmin"]
    B --> I["admin.manageAccount<br/>/manageAccount<br/>tpl: manageAccount.html<br/>ctrl: manageAccount"]

    J["$urlRouterProvider.otherwise"] --> D

    style E fill:#ffe066,stroke:#333
    style G fill:#ffe066,stroke:#333
```

> ⭐ 标记的两个 state 就是本文重点——它们包含 ng-grid 分页逻辑。

**视图嵌套关系：**

```
indexAdmin.html          (admin state 的壳，加载 JS/CSS)
  └─ admin.html          (通过 admin state 的 ''  unnamed view)
       ├─ <div ui-view="navSideBar">  ← navSideBar@admin 注入
       └─ <div ui-view>               ← 子 state 的模板注入到这里
              ├─ seeAllType.html      (当 URL = /admin/seeAllType)
              └─ seeAllBook.html      (当 URL = /admin/seeAllBook)
```

---

## 3. 核心概念：「假服务端分页」模式

⚠️ **最重要的事情先说：**

虽然代码里用了 `totalServerItems`、`enablePaging` 这些看起来像「服务端分页」的 ng-grid 配置项，但实际上：

> **服务器一次返回全部数据，分页完全在浏览器端用 `Array.slice()` 完成。**

```
┌────────────┐   GET /seeAllType   ┌────────────┐
│  浏览器     │ ──────────────────► │  Express    │
│  (Angular)  │                     │  (Node.js)  │
│             │ ◄────────────────── │             │
│             │   返回全部 N 条记录   │             │
│             │                     └────────────┘
│  slice()    │
│  取当前页    │
│  的 10 条    │
└────────────┘
```

`totalServerItems` 只是 ng-grid 的一个配置 key 名字，不代表真正的服务端分页。理解这一点是理解整个数据流的前提。

---

## 4. 控制器数据流详解（seeAllType / seeAllBook）

两个控制器的分页逻辑几乎完全相同，下面以 `seeAllType` 为例逐步拆解。

### 4.1 Scope 初始化

```javascript
// controllers/admin.js → seeAllType 控制器顶部

$scope.filterOptions = {
    filterText: "",
    useExternalFilter: true    // ← 告诉 ng-grid：过滤我自己来，你别管
};

$scope.totalServerItems = 0;   // ← 绑定到 gridOptions，ng-grid 用来算总页数

$scope.pagingOptions = {
    pageSizes: [5, 10, 50],    // ← 用户可选的每页条数
    pageSize: 10,               // ← 默认每页 10 条
    currentPage: 1              // ← 默认第 1 页
};
```

**三个 scope 对象的角色：**

```
filterOptions ─────► 控制搜索关键词
     │
     ▼
pagingOptions ─────► 控制当前页码 + 每页条数
     │
     ▼
totalServerItems ──► 告诉 ng-grid 总共有多少条（用于渲染分页栏）
```

### 4.2 getPagedDataAsync — 数据获取入口

这是整个分页系统的**核心调度函数**。每次翻页、搜索、刷新都调用它。

```javascript
$scope.getPagedDataAsync = function (pageSize, page, searchText) {
    setTimeout(function () {           // ← 延迟 100ms（见下方解释）
        if (searchText) {
            // ──── 搜索分支 ────
            var ft = searchText.toLowerCase();
            $http.get('/seeAllType').success(function (largeLoad) {
                data = largeLoad.filter(function (item) {
                    // 把整行 JSON 序列化后做子串匹配（暴力全字段搜索）
                    return JSON.stringify(item)
                                 .toLowerCase()
                                 .indexOf(ft) != -1;
                });
                $scope.setPagingData(data, page, pageSize);
            });
        } else {
            // ──── 普通分支 ────
            $http({ method: 'GET', url: '/seeAllType' })
                .then(function (response) {
                    $scope.setPagingData(response.data, page, pageSize);
                });
        }
    }, 100);
};
```

**执行流程：**

```mermaid
flowchart TD
    A["getPagedDataAsync<br/>(pageSize, page, searchText)"] --> B{"searchText<br/>有值？"}
    B -- 有 --> C["setTimeout 100ms"]
    B -- 无 --> D["setTimeout 100ms"]
    C --> E["$http.get('/seeAllType')<br/>.success()"]
    D --> F["$http GET '/seeAllType'<br/>.then()"]
    E --> G["data = largeLoad.filter()<br/>JSON.stringify 全字段匹配"]
    G --> H["setPagingData(data, page, pageSize)"]
    F --> H
    H --> I["setPagingData 内部:<br/>1. data.slice() 切片<br/>2. $scope.bookTypes = 切片结果<br/>3. $scope.totalServerItems = data.length<br/>4. $scope.$apply()"]
```

**为什么套 `setTimeout(100)`？**

ng-grid 在翻页时会触发 `$watch`，而 `$watch` 回调中如果再触发 digest 会报 `$digest already in progress`。`setTimeout` 把 `$http` 调用推到下一个事件循环，避开 digest 冲突。副作用是回调脱离了 Angular 的 digest 周期，所以 `setPagingData` 末尾需要手动 `$scope.$apply()`。

**⚠️ 两套 $http API 混用：**

| 分支 | API 风格 | 注意 |
|------|---------|------|
| 搜索分支 | `.success(callback)` — **已废弃**的旧式 API | Angular 1.4+ 已移除 |
| 普通分支 | `.then(callback)` — Promise 标准 API | 推荐使用 |

维护时建议统一为 `.then()`，避免 Angular 升级后出问题。

### 4.3 setPagingData — 客户端切片

```javascript
$scope.setPagingData = function (data, page, pageSize) {
    // 1. 计算切片范围
    var pagedData = data.slice((page - 1) * pageSize, page * pageSize);

    // 2. 把当前页数据绑到 scope（ng-grid 的 data 属性指向它）
    $scope.bookTypes = pagedData;        // seeAllBook 里是 $scope.books

    // 3. 更新总条数（ng-grid 用它来算「共 X 页」）
    $scope.totalServerItems = data.length;

    // 4. 强制触发 digest（因为我们在 setTimeout 回调里，Angular 不知道数据变了）
    if (!$scope.$$phase) {
        $scope.$apply();
    }
};
```

**切片示意（pageSize=10，翻到第 3 页）：**

```
服务器返回 47 条数据: [0] [1] [2] ... [46]

page=3, pageSize=10
slice((3-1)*10, 3*10) = slice(20, 30)

                        ┌─── 取这 10 条 ───┐
[0] [1] ... [19] [20] [21] ... [29] [30] ... [46]
                        └──────────────────┘
                              ▼
                     $scope.bookTypes = 这 10 条
                     $scope.totalServerItems = 47
```

### 4.4 $watch 监听器 — 驱动刷新的引擎

控制器底部有两个 `$watch`，它们是**所有刷新的触发点**：

```javascript
// ──── Watch 1: 监听翻页 / 改 pageSize ────
$scope.$watch('pagingOptions', function (newVal, oldVal) {
    if (newVal !== oldVal && newVal.currentPage !== oldVal.currentPage) {
        $scope.getPagedDataAsync(
            newVal.pageSize,
            newVal.currentPage,
            $scope.filterOptions.filterText
        );
    }
}, true);  // ← true = 深度监听（比较对象内部属性，不只是引用）

// ──── Watch 2: 监听搜索词变化 ────
$scope.$watch('filterOptions', function (newVal, oldVal) {
    if (newVal !== oldVal) {
        $scope.getPagedDataAsync(
            $scope.pagingOptions.pageSize,
            $scope.pagingOptions.currentPage,
            newVal.filterText
        );
    }
}, true);
```

**触发链路：**

```mermaid
sequenceDiagram
    participant U as 用户
    participant G as ng-grid
    participant W as $watch
    participant F as getPagedDataAsync
    participant S as setPagingData

    Note over U,S: 场景 A：点击翻页
    U->>G: 点击「第 2 页」
    G->>G: pagingOptions.currentPage = 2
    G->>W: $watch('pagingOptions') 触发
    W->>W: currentPage 变了？✅
    W->>F: getPagedDataAsync(10, 2, '')
    F->>S: setPagingData(data, 2, 10)
    S->>G: $scope.bookTypes 更新 → grid 重绘

    Note over U,S: 场景 B：输入搜索词
    U->>G: 搜索框输入 "Java"
    G->>G: filterOptions.filterText = "Java"
    G->>W: $watch('filterOptions') 触发
    W->>F: getPagedDataAsync(10, 1, "Java")
    F->>F: $http.get → .filter() 全字段匹配
    F->>S: setPagingData(过滤后数据, 1, 10)
    S->>G: $scope.bookTypes 更新 → grid 重绘
```

**⚠️ Watch 1 的隐藏陷阱：**

```javascript
if (newVal !== oldVal && newVal.currentPage !== oldVal.currentPage)
```

这个条件只检查了 `currentPage`，**没有检查 `pageSize`**。意味着：
- 用户从 pageSize=10 改成 pageSize=50 → `currentPage` 没变 → **不触发刷新**
- 这是一个已知 bug，详见第 8 节对照表。

### 4.5 gridOptions — 把一切绑到 ng-grid

```javascript
$scope.gridOptions = {
    data: 'bookTypes',                    // ← 指向 $scope.bookTypes（setPagingData 写入）
    enablePaging: true,                   // ← 开启分页栏
    showFooter: true,                     // ← 显示底部（含分页控件）
    totalServerItems: 'totalServerItems', // ← 指向 $scope.totalServerItems
    pagingOptions: $scope.pagingOptions,  // ← 双向绑定分页参数
    filterOptions: $scope.filterOptions,  // ← 双向绑定搜索参数
    enableCellEdit: true,                 // ← 允许双击编辑单元格
    showGroupPanel: true,                 // ← 允许拖拽列头分组
    columnDefs: [                         // ← 列定义
        { field: 'Sort_id',   displayName: '类别编号' },
        { field: 'Sort_name', displayName: '类别名称' },
        { field: 'modify', cellTemplate: '...ng-click="updateType(row)"...' },
        { field: 'delete', cellTemplate: '...ng-click="deleteType(row)"...' }
    ]
};
```

**绑定关系一览：**

```
gridOptions.data ──────────────► $scope.bookTypes ◄──── setPagingData() 写入
gridOptions.totalServerItems ──► $scope.totalServerItems ◄──── setPagingData() 写入
gridOptions.pagingOptions ────► $scope.pagingOptions ◄──── ng-grid 翻页时写入
gridOptions.filterOptions ────► $scope.filterOptions ◄──── ng-grid 搜索时写入
```

---

## 5. 完整数据流时序图

从页面加载到用户看到数据的全过程：

```mermaid
sequenceDiagram
    participant R as ui-router
    participant C as seeAllType Ctrl
    participant W as $watch
    participant H as $http
    participant E as Express Server
    participant DB as MySQL
    participant G as ng-grid

    R->>C: 路由到 /admin/seeAllType<br/>实例化控制器
    C->>C: 初始化 filterOptions, pagingOptions,<br/>totalServerItems, gridOptions
    C->>C: 注册两个 $watch
    C->>H: getPagedDataAsync(10, 1, '')<br/>初始加载（由 $watch 或直接调用触发）
    H->>E: GET /seeAllType
    E->>DB: SELECT * FROM t_type
    DB-->>E: 全部 N 条记录
    E-->>H: res.json(rows) — 完整 JSON 数组
    H->>C: .then(response) → setPagingData(data, 1, 10)
    C->>C: slice(0, 10) → $scope.bookTypes = 前 10 条<br/>$scope.totalServerItems = N
    C->>C: $scope.$apply()
    C-->>G: bookTypes 变化 → ng-grid 重绘<br/>显示第 1 页，共 ⌈N/10⌉ 页
```

---

## 6. CRUD 操作如何回流到 Grid

Grid 中每行有「修改」和「删除」按钮，通过 `cellTemplate` 中的 `ng-click` 调用控制器方法：

```
┌─────────────────────────────────────────────────────────────┐
│  用户双击单元格编辑 → 点击「修改」按钮                        │
│    ↓                                                        │
│  updateType(row)                                            │
│    ↓                                                        │
│  $http.put('/seeAllType/' + row.entity.Sort_id, {           │
│      id: row.entity.Sort_id,                                │
│      typeName: row.entity.Sort_name                         │
│  })                                                         │
│    ↓                                                        │
│  ⚠️ 注意：PUT 之后没有调用 getPagedDataAsync()               │
│     → Grid 不会自动刷新（显示的是本地编辑后的值）              │
│     → 如果服务端校验失败，Grid 上看到的和数据库不一致          │
├─────────────────────────────────────────────────────────────┤
│  用户点击「删除」按钮                                        │
│    ↓                                                        │
│  deleteType(row)                                            │
│    ↓                                                        │
│  $http.delete('/seeAllType/' + row.entity.Sort_id)          │
│    .success(function() {                                    │
│        $scope.getPagedDataAsync(...)   ← ✅ 删完会刷新       │
│    })                                                       │
│    ↓                                                        │
│  重新拉全量数据 → 重新切片 → Grid 更新                       │
└─────────────────────────────────────────────────────────────┘
```

**关键差异：删除后会自动刷新，修改后不会。** 这是维护时容易踩的坑。

---

## 7. seeAllType vs seeAllBook 差异对照

两个控制器结构几乎一致，以下是关键差异点：

| 维度 | seeAllType（类别管理） | seeAllBook（书籍管理） |
|------|----------------------|----------------------|
| 数据 scope 变量 | `$scope.bookTypes` | `$scope.books` |
| API 端点 | `GET /seeAllType` | `GET /seeAllBook` |
| 主键字段 | `Sort_id` | `Book_num` |
| 表格列数 | 4 列（编号、名称、修改、删除） | 13 列（含隐藏 Sort_id 列用于更新） |
| 服务器 SQL | `SELECT * FROM t_type` | `SELECT * FROM t_book, t_type WHERE t_book.Sort_id = t_type.Sort_id`（JOIN） |
| 删除方法名 | `deleteType(row)` | `deleteBook(row)` |
| 更新方法名 | `updateType(row)` | `updateBook(row)` |
| 删除后刷新 | ✅ 调用 `getPagedDataAsync` | ✅ 调用 `getPagedDataAsync` |
| 更新后刷新 | ❌ 不刷新 | ❌ 不刷新 |
| 分页/搜索逻辑 | 完全相同 | 完全相同 |

> `seeAllBook` 的 `columnDefs` 中有一列 `{ field: 'Sort_id', visible: false }`，虽然不在 Grid 中显示，但 `updateBook(row)` 会用到它来告诉服务器这本书属于哪个类别。

---

## 8. 常见不同步现象对照表

以下是维护中最常遇到的「数据显示不对」问题，按发生频率排列：

| # | 现象 | 根因 | 代码位置 | 修复方向 |
|---|------|------|---------|---------|
| 1 | **改 pageSize 后 Grid 不刷新**（例如从 10 改成 50，数据不变） | `$watch('pagingOptions')` 的条件只检查了 `currentPage` 是否变化，没检查 `pageSize` | `admin.js` 中 `$watch('pagingOptions', ...)` 的 `if` 条件 | 条件改为同时检查 `pageSize`：`newVal.pageSize !== oldVal.pageSize \|\| newVal.currentPage !== oldVal.currentPage` |
| 2 | **搜索后 totalServerItems 显示的是过滤后的条数，不是全量** | `setPagingData` 里 `$scope.totalServerItems = data.length`，搜索时 `data` 已经是 `.filter()` 后的子集 | `setPagingData()` 函数 | 这是设计如此——搜索后 total 确实应该是过滤后的数量。但如果需要显示"共 X 条（全量）"，需单独保存全量 count |
| 3 | **搜索后翻页，搜索结果丢失** | 用户搜索后翻到第 2 页 → `$watch('pagingOptions')` 触发 → `getPagedDataAsync` 被调用时传入的 `filterText` 来自 `$scope.filterOptions.filterText`，值是对的；但如果 ng-grid 内部在翻页时清空了 filterText，就会重新加载全量数据 | `$watch('pagingOptions', ...)` 回调 | 确认 ng-grid 版本行为；可在翻页 watch 中主动保留 filterText |
| 4 | **`$digest already in progress` 报错** | `setTimeout` 延迟不够或浏览器卡顿导致 `$http` 回调与 Angular digest 周期重叠 | `setPagingData()` 末尾的 `$scope.$apply()` | 已有的 `if (!$scope.$$phase)` 保护可以缓解；彻底修复应改用 `$timeout` 代替 `setTimeout` |
| 5 | **修改单元格后数据没同步到服务器** | `updateType(row)` / `updateBook(row)` 中 `$http.put` 后没有 `.then()` 或 `.success()` 回调来刷新 Grid | `updateType()` / `updateBook()` | 加 `.then()` 回调，在其中调用 `getPagedDataAsync` 刷新 |
| 6 | **修改单元格后，服务器实际更新失败但 Grid 上看起来已改** | 同上——PUT 请求即使返回 500，Grid 上显示的仍是用户编辑后的本地值 | `updateType()` / `updateBook()` | PUT 回调中检查 status，失败时回滚或弹出提示 |
| 7 | **删除某行后，当前页数据为空但分页栏显示还有下一页** | 删除最后一条记录后重新拉取数据，总数变少，但 `pagingOptions.currentPage` 没被重置 | `deleteType()` / `deleteBook()` 的 `.success()` 回调 | 删后检查 `currentPage` 是否超出新的总页数，超出则减 1 |
| 8 | **初始加载时 Grid 空白，需要手动翻页才有数据** | 控制器初始化时没有主动调用 `getPagedDataAsync`，依赖 `$watch` 的首次触发（但首次 `newVal === oldVal` 可能跳过） | 控制器底部 | 确保控制器末尾有 `$scope.getPagedDataAsync(...)` 初始调用 |
| 9 | **搜索词清空后，Grid 仍只显示部分数据** | 清空搜索框 → `filterText = ""` → `$watch('filterOptions')` 触发 → `getPagedDataAsync` 的 `searchText` 为 `""` → 走 `else` 分支拉全量数据 → 正常。**但如果 `searchText` 是 `" "` (含空格)，走搜索分支，filter 匹配空格 → 可能匹配不到任何行** | `getPagedDataAsync` 的 `if (searchText)` 判断 | 改为 `if (searchText && searchText.trim())` |
| 10 | **快速连续翻页时数据错乱** | 多个 `setTimeout(100)` + `$http` 请求并发，先发的请求可能后返回，覆盖掉新页的数据 | `getPagedDataAsync` | 加请求版本号或 cancel 旧请求（`$http` 的 `timeout` 配置 + `$q.defer`） |

---

## 9. 调试检查清单

遇到 Grid 显示问题时，按以下顺序逐项排查：

```
□ 1. 打开浏览器 DevTools → Network 面板
      └─ 确认 GET /seeAllType (或 /seeAllBook) 请求已发出
      └─ 确认响应 status = 200
      └─ 确认响应体是完整的 JSON 数组

□ 2. Console 面板
      └─ 有没有 "$digest already in progress" 错误？
         → 问题出在 $scope.$apply()，检查是否被重复调用
      └─ 有没有 "$http.get is not a function" 错误？
         → 检查 Angular 版本是否 ≥ 1.4（.success 已移除）

□ 3. 在 setPagingData 入口加 console.log
      └─ console.log('setPagingData called:', data.length, page, pageSize)
      └─ 确认被调用、参数正确

□ 4. 在 $watch 回调入口加 console.log
      └─ console.log('pagingOptions changed:', newVal, oldVal)
      └─ 确认翻页 / 改 pageSize 时 watch 被触发
      └─ 如果 pageSize 变了但没进 if 分支 → 问题 #1

□ 5. 检查 scope 变量当前值
      └─ angular.element($0).scope()  （在 Elements 面板选中 grid 容器后执行）
      └─ 查看 bookTypes/books 数组长度
      └─ 查看 totalServerItems 值
      └─ 查看 pagingOptions.currentPage
```

---

## 附录：架构决策备忘

| 决策 | 原因 / 背景 | 后续改进方向 |
|------|------------|-------------|
| 全量拉取 + 客户端分页 | 数据量小（图书/类别总数有限），开发快 | 数据量大后改为服务端 LIMIT/OFFSET |
| `setTimeout` 而非 `$timeout` | 原作者可能不熟悉 Angular 的 `$timeout` 服务 | 改用 `$timeout` 可自动触发 digest，去掉手动 `$apply` |
| `JSON.stringify` 全字段搜索 | 实现简单，无需指定搜索哪个字段 | 改为按字段搜索（如只搜书名）提升性能和用户体验 |
| `.success()` 与 `.then()` 混用 | 开发时复制粘贴 + Angular 版本迭代过渡期 | 统一为 `.then()` |
| PUT 后不刷新 | 假设本地编辑即成功（乐观更新） | 加 error handler + 失败回滚 |
