# 「世界迷雾」App 技术调研报告

> 调研日期：2026-06-19
> 目标：开发一款类似「世界迷雾」的 Android App

---

## 一、核心结论

「世界迷雾」(Fog of the World) 是一款基于 GPS 轨迹记录的探索型应用，用户走过的地方会在地图上"驱散迷雾"。该 App 采用**本地优先**的数据架构，无用户账户，所有探索数据存储在设备本地，支持坚果云、iCloud、OneDrive、Dropbox 等多云服务同步备份。其雾层渲染技术基于 **Canvas 覆盖层 + 矩形清除**的方式实现，使用 Tile/Block/Bitmap 三级层次结构管理地图瓦片数据。

推荐技术栈：**Kotlin + Jetpack Compose + Mapbox Maps SDK**，利用 Mapbox 的 Canvas 源 API 实现雾层效果，配合 Room 数据库进行本地持久化。

---

## 二、App 核心功能分析

**确定性：高** | 来源：App Store 官方页面（开发者 Ollix 发布）

| 功能 | 说明 |
|------|------|
| GPS 后台轨迹记录 | 支持 App 在后台运行时持续记录用户移动轨迹 |
| 轨迹地图显示 | 在地图上同时显示用户走过的所有轨迹 |
| 文件导入 | 支持导入 GPX 和 KML 格式的轨迹文件 |
| 本地数据存储 | 无用户账户，所有探索数据存储在用户设备本地 |
| 多云同步 | 支持坚果云、iCloud、OneDrive、Dropbox 同步备份 |

---

## 三、雾层渲染技术方案

**确定性：高** | 来源：Fog Machine 开源项目源码（GitHub）

### 3.1 渲染原理

Fog Machine（世界迷雾的开源第三方工具）采用以下方案实现雾层效果：

```
核心思路：Canvas 覆盖层 + 矩形操作

1. 创建半透明黑色遮罩覆盖整个地图
2. 用户访问过的区域用 clearRect 挖空
3. 底层地图透过挖空区域显示
```

**关键代码逻辑：**
- 使用 Mapbox GL JS 的 Canvas 源 API 作为雾层载体
- `fillStyle = 'rgba(0, 0, 0, opacity)'` 设置半透明黑色
- `fillRect(0, 0, 512, 512)` 绘制整块遮罩瓦片
- `clearRect(dx, dy, size, size)` 将已访问区域清除

### 3.2 数据层次结构

```
Tile (512×512)         ← 最大层级，对应地图瓦片
  └── Block (128×128)  ← 中间层级
       └── Bitmap (64×64) ← 最小粒度，位图记录访问状态
```

**参数定义：**
- `TILE_WIDTH_OFFSET = 7` → Tile 尺寸 = 2^7 = 128（Block 数量维度）
- `BITMAP_WIDTH_OFFSET = 6` → Bitmap 尺寸 = 2^6 = 64
- `FOW_TILE_ZOOM = 9` → 雾层瓦片的缩放级别

每个 block 由 512 字节 bitmap + 3 字节 extra_data 组成（共 515 字节），使用 zlib 压缩存储。

### 3.3 Mapbox 样式表达式

Mapbox 提供两种核心表达式用于动态样式控制：

**Property Expressions（数据驱动）：**
- 允许图层外观（颜色、透明度、半径）根据要素属性在运行时变化
- 使用 `match`、`get` 等操作符

**Camera Expressions（缩放驱动）：**
- 使用 `interpolate + zoom()` 实现值随缩放级别平滑过渡
- 示例：`circle-radius` 从 zoom 12 的 2 到 zoom 22 的 180

---

## 四、技术架构参考

**确定性：高** | 来源：Fog Machine 项目 Cargo.toml

### 4.1 Fog Machine 技术栈（开源参考）

| 层级 | 技术选型 |
|------|----------|
| 后端语言 | Rust |
| Web 框架 | Rocket v0.5.1 |
| ORM | SeaORM |
| 异步运行时 | Tokio v1.40.0 |
| 核心库 | MemoLanes（FoW 数据处理） |
| 前端渲染 | Mapbox GL JS |

### 4.2 Mapbox GPS 追踪能力

**确定性：高** | 来源：Mapbox 官方 Android 文档

Mapbox Maps SDK for Android 提供：

- **实时位置监听**：`OnIndicatorPositionChangedListener` 监听 GPS 位置变化
- **相机跟随**：通过 `setCamera()` 实现地图自动跟随用户移动
- **位置提供者**：内置 Google Fused Location Provider 支持

---

## 五、Android App 开发技术方案建议

### 5.1 开发框架选择

| 方案 | 推荐度 | 说明 |
|------|--------|------|
| **Kotlin + Jetpack Compose** | ⭐⭐⭐⭐⭐ | 现代 Android 开发首选，声明式 UI，与 Java 高度互操作 |
| Java + XML 布局 | ⭐⭐⭐ | 传统方案，学习曲线低但维护成本高 |
| Flutter | ⭐⭐⭐⭐ | 跨平台方案，Dart 语言需额外学习 |

**建议**：从 Kotlin + Jetpack Compose 起步，Java 经验可直接迁移，且 Compose 的声明式 UI 更适合地图交互场景。

### 5.2 地图 SDK 推荐

| SDK | 推荐度 | 优势 | 劣势 |
|-----|--------|------|------|
| **Mapbox Maps SDK** | ⭐⭐⭐⭐⭐ | Canvas 源 API 原生支持、样式表达式强大、离线地图完善 | 需要 API Token |
| Google Maps SDK | ⭐⭐⭐ | 国内访问不稳定 | 自定义渲染能力弱 |
| 高德地图 SDK | ⭐⭐⭐⭐ | 国内定位精准、合规 | 雾层自定义需额外开发 |
| MapLibre | ⭐⭐⭐⭐ | 开源免费、Mapbox GL JS 分支 | 社区规模较小 |

**建议**：优先选择 Mapbox（国际化场景）或高德（国内场景），两者都支持自定义 Canvas 层。

### 5.3 雾层效果实现方案

**方案 A：Canvas 覆盖层（推荐）**
```
1. 创建自定义 Canvas 层覆盖在地图之上
2. 根据用户轨迹数据，计算已访问的瓦片区域
3. 对未访问区域绘制半透明遮罩
4. 对已访问区域执行 clearRect 清除
5. 监听地图缩放/平移事件，动态更新雾层
```

**方案 B：GeoJSON 多边形**
```
1. 将用户轨迹转换为 GeoJSON 多边形
2. 使用 Mapbox FillLayer 渲染已探索/未探索区域
3. 利用 property expressions 动态控制样式
```

**方案 C：栅格瓦片叠加**
```
1. 预渲染雾层瓦片图片
2. 通过 TileOverlay 叠加到地图
3. 根据访问状态切换瓦片
```

### 5.4 数据持久化策略

| 方案 | 适用场景 | 说明 |
|------|----------|------|
| **Room 数据库** | 主存储 | Android 官方 ORM，支持 LiveData 响应式查询 |
| DataStore | 偏好设置 | 替代 SharedPreferences，支持协程 |
| 文件存储 | 轨迹导出 | GPX/KML 文件读写 |
| 云同步 | 备份 | WorkManager + Cloud Storage API |

**推荐架构：**
```
本地主存储：Room 数据库
  ├── 用户轨迹表（经纬度、时间戳、速度）
  ├── 已探索区域表（瓦片 ID、访问状态、时间戳）
  └── 元数据表（统计信息、设置）

同步层：
  ├── WorkManager 定时同步
  ├── 冲突解决策略（Last-Write-Wins 或 CRDT）
  └── 支持多云服务（WebDAV/坚果云、iCloud、OneDrive）
```

### 5.5 项目结构建议

```
app/
├── data/
│   ├── local/
│   │   ├── database/     # Room 数据库
│   │   ├── datastore/    # 偏好设置
│   │   └── file/         # 文件操作
│   ├── remote/           # 云同步 API
│   └── repository/       # 数据仓库层
├── domain/
│   ├── model/            # 业务模型
│   ├── usecase/          # 用例
│   └── service/          # 业务服务
├── presentation/
│   ├── map/              # 地图 UI
│   ├── stats/            # 统计 UI
│   └── settings/         # 设置 UI
└── util/
    ├── gpx/              # GPX 解析
    └── tile/             # 瓦片计算
```

---

## 六、局限性与风险提示

1. **世界迷雾 App 本身为闭源**：研究主要基于 Fog Machine（第三方开源工具）和 Mapbox 官方文档，世界迷雾的内部实现可能有差异
2. **坐标系问题**：中国地区使用 GCJ-02 坐标系，国际使用 WGS-84，开发时需处理坐标转换
3. **离线地图**：Mapbox 支持离线地图下载，但需注意存储空间管理和地图数据更新策略
4. **电量优化**：GPS 后台持续记录是主要电量消耗源，需实现智能采样策略（如停留时降低频率）
5. **数据迁移**：如需支持从世界迷雾导入数据，需研究其私有数据格式（Fog Machine 的 MemoLanes 库可能有参考价值）

---

## 七、未解答的问题

1. 世界迷雾的雾层颗粒度如何确定？Tile/Block/Bitmap 的具体参数和缩放级别映射策略
2. 轨迹数据压缩算法？本地存储的轨迹数据是否使用特定压缩算法以节省空间
3. 多设备同步的冲突解决机制？当用户在多设备上记录轨迹时如何合并和去重
4. 地图渲染性能优化？大量轨迹点和雾层瓦片的渲染性能如何保证

---

## 八、关键参考资源

| 资源 | 说明 |
|------|------|
| [Fog Machine](https://github.com/CaviarChen/fog-machine) | 雾层渲染实现参考（Rust + Mapbox GL JS） |
| [Fog-of-World-Data-Parser](https://github.com/CaviarChen/Fog-of-World-Data-Parser) | 世界迷雾数据格式解析 |
| [FogOfWorld](https://github.com/WilliamYuhangLee/FogOfWorld) | 另一个开源参考实现（Spring Boot + React） |
| [Mapbox Android 文档](https://docs.mapbox.com/android/maps/guides/) | 地图 SDK 集成指南 |
| [Android Location Samples](https://github.com/android/location-samples) | GPS 追踪示例代码 |
| [Mapbox Offline](https://docs.mapbox.com/android/maps/guides/offline/concepts/) | 离线地图实现 |
