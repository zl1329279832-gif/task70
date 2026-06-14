# Admin ng-grid 分页与数据流指南

> 面向前端维护人员，说明「管理全部类别」与「管理全部书籍」两个 ng-grid 页面的路由、数据加载、分页、搜索机制及已知坑点。

---

## 目录

1. [技术栈速查](#1-技术栈速查)
2. [ui-router 路由结构](#2-ui-router-路由结构)
3. [seeAllType 控制器数据流](#3-seealltype-控制器数据流)
4. [seeAllBook 控制器数据流](#4-seeallbook-控制器数据流)
5. [分页 + 搜索 完整时序](#5-分页--搜索-完整时序)
6. [常见不同步现象对照表](#6-常见不同步现象对照表)
7. [关键源文件索引](#7-关键源文件索引)

---

## 1. 技术栈速查

| 层 | 技术 | 版本 |
|----|------|------|
| 前端框架 | AngularJS | 1.3.x |
| 路由 | angular-ui-router | — |
| 表格 | ng-grid | 2.0.12 |
| CSS | Bootstrap | 3.3.6 |
| 后端 | Express + Node.js | — |
| 数据库 | MySQL (`db_book`) | — |

---

## 2. ui-router 路由结构

源文件：`app/static/scripts/adminApp.js`

```
adminApp 模块
  依赖: ngAnimate, ui.router, ngGrid
```

### 状态树

```mermaid
stateDiagram-v2
    [*] --> admin : /admin
    state admin {
        [*] --> addType
        addType : 添加类别
        seeAllType : 管理全部类别 ★
        addBook : 添加书籍
        seeAllBook : 管理全部书籍 ★
        addAdmin : 添加管理员
        manageAccount : 更改密码
    }
```

### 各状态对应关系

| 状态名 | URL | 模板 | 控制器 |
|---------|-----|------|--------|
| `admin` | `/admin` | `indexAdmin.html` (壳) + `navSideBar.html` (侧栏) | — / `navCtrl` |
| `admin.addType` | `/admin/addType` | `addBookType.html` | `addBookType` |
| **`admin.seeAllType`** | `/admin/seeAllType` | `seeAllType.html` | **`seeAllType`** |
| `admin.addBook` | `/admin/addBook` | `addBook.html` | `addBook` |
| **`admin.seeAllBook`** | `/admin/seeAllBook` | `seeAllBook.html` | **`seeAllBook`** |
| `admin.addAdmin` | `/admin/addAdmin` | `addAdmin.html` | `addAdmin` |
| `admin.manageAccount` | `/admin/manageAccount` | `manageAccount.html` | `manageAccount` |

默认路由：`$urlRouterProvider.otherwise('/admin/addType')`

### 视图嵌套

```
admin.html                       ← ng-app="adminApp", 加载所有 JS/CSS
└─ <div ui-view>
   └─ indexAdmin.html             ← 顶部导航栏 + 两列布局
      ├─ <div ui-view="navSideBar">
      │   └─ navSideBar.html      ← 左侧菜单 (navCtrl)
      └─ <div id="content" ui-view>
          └─ seeAllType.html      ← ★ ng-grid 在这里渲染
             或 seeAllBook.html
```

---

## 3. seeAllType 控制器数据流

源文件：`app/static/scripts/controllers/admin.js` 第 71–217 行

### 3.1 $scope 上的核心变量

```javascript
$scope.pagingOptions = {
    pageSizes: [5, 10, 50],  // 下拉可选
    pageSize: 10,            // 当前每页条数
    currentPage: 1           // 当前页码
};

$scope.filterOptions = {
    filterText: "",          // 搜索关键词
    useExternalFilter: true  // 告诉 ng-grid 由外部控制过滤
};

$scope.totalServerItems = 0; // 记录总数，ng-grid 据此渲染分页脚
$scope.bookTypes = [];       // ng-grid 的 data 绑定源 (gridOptions.data = 'bookTypes')
```

### 3.2 两个核心函数

#### `getPagedDataAsync(pageSize, page, searchText)`

```
调用时机：控制器初始化 / $watch 触发
         ↓
    setTimeout(fn, 100)    ← 100ms 延迟，脱离 Angular digest
         ↓
    有 searchText?
    ├─ 是 → $http.get('/seeAllType')
    │       → 全量数据 JSON.stringify 模糊匹配
    │       → 过滤后数组传入 setPagingData
    └─ 否 → $http.get('/seeAllType')
            → 全量数据直接传入 setPagingData
```

> **关键点：API 返回的是全部记录**，前端做切片分页，不是真正的服务端分页。

#### `setPagingData(data, page, pageSize)`

```javascript
var pagedData = data.slice((page - 1) * pageSize, page * pageSize);
$scope.bookTypes = pagedData;          // 只展示当前页
$scope.totalServerItems = data.length; // 总条数供 ng-grid footer 使用
// $$phase 检测：因 setTimeout 导致在 digest 外，需手动 $apply
if (!$scope.$$phase) { $scope.$apply(); }
```

### 3.3 $watch 监听

```javascript
// ① 监听分页参数
$scope.$watch('pagingOptions', function(newVal, oldVal) {
    if (newVal !== oldVal && newVal.currentPage !== oldVal.currentPage) {
        //  ⚠️ 只判断了 currentPage 是否变化
        //  → 仅改 pageSize 时不会进入此分支！
        $scope.getPagedDataAsync(...);
    }
}, true);  // deep watch

// ② 监听搜索参数
$scope.$watch('filterOptions', function(newVal, oldVal) {
    if (newVal !== oldVal) {
        // 任何变化都会重新加载
        $scope.getPagedDataAsync(...);
    }
}, true);
```

### 3.4 行内编辑 & 删除

```
双击单元格 → ng-grid 内建 cell edit → 直接修改 row.entity 对象
点击「确认修改」→ updateType(row)
  → $http.put('/seeAllType/:id', { id, typeName })
  → 成功后 alert，⚠️ 不刷新 grid

点击「删除」→ deleteType(row)
  → $http.delete('/seeAllType/:id')
  → 成功后调 getPagedDataAsync 刷新 grid ✓
```

### 3.5 完整流程图

```mermaid
flowchart TD
    A[控制器初始化] --> B["getPagedDataAsync(10, 1)"]
    B --> C{setTimeout 100ms}
    C --> D["$http.get('/seeAllType')"]
    D --> E[服务端返回全部记录]
    E --> F["setPagingData(allData, page, pageSize)"]
    F --> G["data.slice() → $scope.bookTypes"]
    F --> H["data.length → $scope.totalServerItems"]
    G --> I[ng-grid 渲染当前页]
    H --> I

    J[用户翻页] --> K["pagingOptions.currentPage 变化"]
    K --> L["$watch 触发"]
    L --> B

    M[用户输入搜索] --> N["filterOptions.filterText 变化"]
    N --> O["$watch 触发"]
    O --> B

    P[用户改 pageSize] -. "⚠️ $watch 条件不满足" .-> Q[不触发刷新!]

    R[用户双击编辑] --> S[修改 row.entity]
    S --> T["点击确认修改"]
    T --> U["$http.put → alert"]
    U -. "⚠️ 不刷新 grid" .-> I

    V["点击删除"] --> W["$http.delete"]
    W --> X["成功 → 重新调用 getPagedDataAsync ✓"]
    X --> B
```

---

## 4. seeAllBook 控制器数据流

源文件：`app/static/scripts/controllers/admin.js` 第 271–477 行

seeAllBook 与 seeAllType 结构**完全相同**，差异仅在：

| 对比项 | seeAllType | seeAllBook |
|--------|------------|------------|
| API 端点 | `GET /seeAllType` | `GET /seeAllBook` |
| 数据绑定变量 | `$scope.bookTypes` | `$scope.books` |
| gridOptions.data | `'bookTypes'` | `'books'` |
| 列定义数量 | 4 列 (id, 类别名, 修改, 删除) | 13 列 (id, 书名, 作者, 类别, 价格...) |
| `enableColumnResize` | 无 | `true` (可拖拽列宽) |
| 隐藏列 | 无 | `Sort_id` (`visible: false`，供修改时传参) |
| 日期格式化 | 无 | `Pub_date` 列使用 `cellFilter: "date:'yyyy-MM-dd'"` |
| 修改时日期处理 | 无 | `new Date(row.entity.Pub_date).toLocaleDateString()` |
| 后端 SQL | `SELECT * FROM t_type` | `SELECT * FROM t_book, t_type WHERE t_book.Sort_id = t_type.Sort_id` (隐式 JOIN) |

**分页、搜索、$watch 逻辑完全一样**，共享相同的 bug 模式。

### seeAllBook 列定义速查

| 字段 | 显示名 | 宽度 | 可编辑 | 备注 |
|------|--------|------|--------|------|
| `Book_num` | id | 5% | 否 | 主键 |
| `Book_name` | 书名 | auto | 是 | — |
| `Writer` | 作者 | 10% | 是 | — |
| `Sort_name` | 类别 | 8% | **否** | 来自 JOIN |
| `Sort_id` | 类别id | — | — | `visible: false` |
| `Price` | 价格 | 5% | 是 | — |
| `Pub_company` | 出版社 | 10% | 是 | — |
| `Pub_date` | 出版日期 | 10% | 是 | cellFilter 格式化 |
| `Current_num` | 现有 | 5% | 是 | — |
| `Total_num` | 总共 | 5% | 是 | — |
| `Brief` | 简介 | 10% | 是 | — |
| `Book_num` | 修改 | 8% | — | 按钮列 |
| `Book_num` | 删除 | 5% | — | 按钮列 |

---

## 5. 分页 + 搜索 完整时序

```mermaid
sequenceDiagram
    participant U as 用户
    participant NG as ng-grid
    participant C as Controller ($scope)
    participant H as $http
    participant S as Express 服务端
    participant DB as MySQL

    Note over U,DB: ===== 初始化加载 =====
    C->>C: 初始化 pagingOptions(page=1, size=10)
    C->>+H: getPagedDataAsync(10, 1, "")
    Note right of C: setTimeout(fn, 100)
    H->>+S: GET /seeAllType
    S->>+DB: SELECT * FROM t_type
    DB-->>-S: 全部行
    S-->>-H: JSON [所有记录]
    H->>C: setPagingData(allData, 1, 10)
    C->>C: bookTypes = allData.slice(0, 10)
    C->>C: totalServerItems = allData.length
    C->>C: $$phase? → $apply()
    C->>NG: 数据绑定更新
    NG-->>U: 渲染第 1 页 (10条)

    Note over U,DB: ===== 用户翻到第 2 页 =====
    U->>NG: 点击 page 2
    NG->>C: pagingOptions.currentPage = 2
    C->>C: $watch 检测 currentPage 变化 ✓
    C->>+H: getPagedDataAsync(10, 2, "")
    H->>+S: GET /seeAllType (再次全量!)
    S-->>-H: JSON [所有记录]
    H->>C: setPagingData(allData, 2, 10)
    C->>C: bookTypes = allData.slice(10, 20)
    C->>NG: 数据绑定更新
    NG-->>U: 渲染第 2 页

    Note over U,DB: ===== 用户搜索 =====
    U->>NG: 输入 filterText = "科技"
    NG->>C: filterOptions.filterText = "科技"
    C->>C: $watch 检测 filterOptions 变化 ✓
    C->>+H: getPagedDataAsync(10, 1, "科技")
    H->>+S: GET /seeAllType (全量!)
    S-->>-H: JSON [所有记录]
    H->>C: allData.filter(JSON.stringify匹配)
    C->>C: setPagingData(filtered, 1, 10)
    C->>C: totalServerItems = filtered.length
    Note right of C: ⚠️ total 变为过滤后的数量
    C->>NG: 数据绑定更新
    NG-->>U: 渲染过滤结果
```

---

## 6. 常见不同步现象对照表

| # | 现象 | 根因 | 涉及代码 | 修复方向 |
|---|------|------|----------|----------|
| 1 | **改 pageSize 后表格不刷新** | `$watch('pagingOptions')` 内只判断了 `currentPage !== oldVal.currentPage`，pageSize 变化时条件为 `false`，不触发 `getPagedDataAsync` | `admin.js` 第 126–130 行 (seeAllType)<br>第 327–330 行 (seeAllBook) | 去掉 `&& newVal.currentPage !== oldVal.currentPage` 条件，或增加 `newVal.pageSize !== oldVal.pageSize` 分支 |
| 2 | **搜索后 totalServerItems 不对** | 搜索时 `setPagingData` 接收的是过滤后数组，`totalServerItems = data.length` 被设为过滤后的条数，分页脚显示的总数是匹配数而非全库总数 | `admin.js` 第 85–92 行 (seeAllType)<br>第 285–292 行 (seeAllBook) | 如果需要显示"共 N 条中匹配 M 条"，需额外保存原始总数 |
| 3 | **编辑后不点「确认修改」直接翻页，修改丢失** | ng-grid cell edit 只改了前端 `row.entity` 对象；翻页触发 `getPagedDataAsync` 会重新 GET 全量数据覆盖 `$scope.bookTypes`/`$scope.books` | `admin.js` 第 194–206 行 / 第 444–467 行 | 翻页前检测脏行并提示保存，或改为自动保存 |
| 4 | **点「确认修改」成功但 grid 显示旧值** | `updateType` / `updateBook` 在 PUT 成功后只 `alert`，不调 `getPagedDataAsync` 刷新。通常看不到问题是因为 ng-grid cell edit 已就地修改了 entity，但如果服务端做了额外处理（如 trim），前端不会同步 | `admin.js` 第 194–206 行 / 第 444–467 行 | PUT 成功回调中追加 `getPagedDataAsync(...)` |
| 5 | **删除最后一页的最后一条后显示空白页** | 删除成功后调 `getPagedDataAsync` 保持当前 `currentPage` 不变，但该页已无数据，`slice()` 返回空数组 | `admin.js` 第 208–215 行 / 第 469–476 行 | 删除后检查 `currentPage * pageSize >= totalServerItems`，是则 `currentPage--` |
| 6 | **快速连续翻页导致数据闪烁** | 每次翻页都发 `$http.get` 全量请求，无请求取消机制；若上一次请求慢于下一次，后到的旧响应会覆盖新数据 | `getPagedDataAsync` 中无 `canceler` / 去抖 | 增加 `$q` canceler 或在 `setPagingData` 中校验请求序号 |
| 7 | **setTimeout 100ms 导致首屏闪空** | 控制器初始化时 `getPagedDataAsync` 被 `setTimeout(..., 100)` 延迟，ng-grid 先绑定空数组渲染一次空表格，100ms 后数据到达再渲染第二次 | `admin.js` 第 96 行 / 第 295 行 | 去掉 `setTimeout` 包裹，改用 `$timeout`（自动触发 digest），或用 resolve 在路由层预加载数据 |
| 8 | **搜索匹配到 id 等非预期字段** | 过滤逻辑用 `JSON.stringify(item).toLowerCase().indexOf(ft)` 做全字段匹配，搜"1"会匹配所有 id 含 1 的记录 | `admin.js` 第 103–104 行 / 第 303–304 行 | 限定搜索字段：`item.Sort_name.toLowerCase().indexOf(ft)` |
| 9 | **修改书籍出版日期后格式异常** | `updateBook` 中 `new Date(row.entity.Pub_date).toLocaleDateString()` 结果依赖浏览器 locale（可能输出 "6/14/2026" 而非 "2026-06-14"），与数据库 DATE 字段格式不一致 | `admin.js` 第 455 行 | 使用固定格式化，如 `moment(date).format('YYYY-MM-DD')` 或手动拼接 |
| 10 | **$http 回调风格不一致** | 有搜索时用已废弃的 `.success()`，无搜索时用 `.then()`；AngularJS 1.6+ 移除了 `.success()`，升级后会报错 | `admin.js` 第 101–107 行 vs 第 109–119 行 | 统一使用 `.then(response => response.data)` |

---

## 7. 关键源文件索引

| 文件 | 作用 | 维护时重点关注 |
|------|------|----------------|
| `app/static/scripts/adminApp.js` | 模块声明 + ui-router 路由配置 | 新增页面时在此添加 `.state()` |
| `app/static/scripts/controllers/admin.js` | 全部前端控制器 | ng-grid 逻辑集中在 `seeAllType`(L71) 和 `seeAllBook`(L271) |
| `app/views/seeAllType.html` | 类别管理模板 | 仅一个 `<div ng-grid="gridOptions">` |
| `app/views/seeAllBook.html` | 书籍管理模板 | 同上 |
| `app/routes.js` | Express 路由 | `GET /seeAllType`、`GET /seeAllBook` 返回全量 JSON |
| `app/controller/AdminCtrl.js` | 后端控制器 | `seeAllType()` → `BookTypeDao.selectAll()`，无分页参数 |
| `app/dao/BookTypeDao.js` | 类别 DAO | `selectAll()` = `SELECT * FROM t_type` |
| `app/dao/BookDao.js` | 书籍 DAO | `selectAll()` = `SELECT * FROM t_book, t_type WHERE ...` (隐式 JOIN) |
| `app/views/admin.html` | SPA 入口页 | 加载 ng-grid 2.0.12 debug 版本 |

---

## 附录：`$watch` 条件速查

```
pagingOptions $watch
  触发条件: newVal !== oldVal AND currentPage 发生变化
  ⚠️ 不覆盖: pageSize 变化
  动作: getPagedDataAsync(pageSize, currentPage, filterText)

filterOptions $watch
  触发条件: newVal !== oldVal (任何变化)
  动作: getPagedDataAsync(pageSize, currentPage, filterText)
  注意: currentPage 不会重置为 1，搜索后可能停留在无数据的页码
```

### 数据流一句话总结

```
全量 GET → 前端 filter(可选) → slice(page, size) → 绑定到 ng-grid
           ↑                                          ↑
      每次翻页/搜索都重新 GET              $watch 驱动，非手动调用
```
