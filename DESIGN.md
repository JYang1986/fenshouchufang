# 《胡闹厨房》1-1 洋葱汤厨房 · 3D 网页游戏 设计文档

> 版本：阶段 1（场景 / 建模 / 基础移动）  
> 代码位置：`H:\game\index.html`（单文件，约 815 行）  
> 更新日期：2026-11-29

---

## 1. 项目概述

用 Three.js 复刻《胡闹厨房》第一关"洋葱汤厨房"的 3D 网页游戏。本阶段交付：完整厨房场景、全部 Q 版低多边形模型、固定俯视斜角相机、WASD 移动 + 碰撞、交互目标高亮。架构按"配置 → 数据 → 工具 → 引擎 → 纹理 → 模型 → 网格/实体 → 交互 → 输入 → 角色 → 主循环"分层，为后续阶段（拾取 / 切菜 / 烹饪 / 出餐 / 订单计分）预留扩展点。

### 1.1 硬性技术约束

| 约束 | 落实方式 |
|---|---|
| 单个 `index.html` | 所有 HTML / CSS / JS 都在一个文件内 |
| 仅通过 CDN importmap 引入 Three.js | `<script type="importmap">` → `https://unpkg.com/three@0.160.0/build/three.module.js` |
| 禁止外部图片 / 模型 / 音频 | 纹理全部用 `CanvasTexture` 程序化绘制；模型全部用基础几何体（Box / Cylinder / Sphere / Torus / Plane / Cone）拼接 |
| 开启阴影 | `PCFSoftShadowMap`，日光方向光 2048² 阴影贴图；所有台面与厨师 `castShadow + receiveShadow` |

### 1.2 运行方式

直接双击 `index.html`（首次需联网加载 three.js CDN）。推荐 Chrome / Edge。窗口尺寸变化时相机会自动重新取景。

---

## 2. 坐标系与约定

| 项目 | 约定 |
|---|---|
| 网格 | 11 列 × 7 行，每格 1.2 × 1.2 |
| 格子 → 世界 | `x = (col - 5) * 1.2`，`z = (row - 3) * 1.2`（`Grid.cellToWorld`） |
| 世界 → 格子 | `col = round(x / 1.2 + 5)`，`row = round(z / 1.2 + 3)`（`Grid.worldToCell`） |
| 行方向 | 第 0 行在后方（-Z），第 6 行在前方靠近相机（+Z） |
| 相机 | 位于 +Z 上方，俯角 54°，看向 `(0, 0.3, 0.15)`；屏幕"上" = 世界 -Z，屏幕"右" = 世界 +X |
| 模型朝向 | 所有台面建造函数的"正面细节"（柜门、旋钮、标志）朝**本地 +Z**；`Grid.rotationFor` 根据格子所在边旋转，使正面朝厨房内部；出餐口是例外，其窗框 / 标牌 / 箭头朝本地 -Z（外侧） |
| 厨师朝向 | 厨师正面朝本地 +Z；`rotY = atan2(dirX, dirZ)`。`rotY = 0` 面向 +Z（相机），`π/2` 面向 +X |
| 原点 | 每个台面 / 厨师 Group 的原点位于格子中心的地面（y = 0） |

---

## 3. 代码架构

```
index.html
├── <style>            HUD 样式（标题 / 对准提示 / 按键提示）
├── <script importmap> three CDN
└── <script type="module">
    ├── 模块 0  CONFIG            全局参数（网格、厨师、相机、光照）
    ├── 模块 1  MAP_LAYOUT        2D 字符数组地图 + TILE_DEFS 字符定义表
    ├── 模块 2  工具              clamp / lerp / damp / lerpAngle / enableShadows
    │                           mat / box / cyl / sphere / place（几何体快捷构造）
    ├── 模块 3  Engine            渲染器、场景、相机、光照、resize 自适应取景
    ├── 模块 4  Textures          Canvas 程序化纹理
    ├── 模块 5  Models            模型工厂（每个建造函数返回 THREE.Group）
    ├── 模块 6  Entity / Grid     实体注册表、网格坐标换算、碰撞 AABB、碰撞解决
    ├── 模块 7  InteractionHighlight / InteractionSystem   交互目标检测与高亮
    ├── 模块 8  InputManager      键盘输入 → 归一化移动向量
    ├── 模块 9  Chef              厨师对象：移动 / 转向 / 动画
    └── 模块 10 Game              组装所有模块 + requestAnimationFrame 循环
```

依赖方向严格单向：后面的模块依赖前面的，前面的不依赖后面的（`Game` 是唯一汇总点）。

---

## 4. 模块详细设计

### 4.1 CONFIG（模块 0）

```js
CONFIG = {
  COLS: 11, ROWS: 7, CELL: 1.2, COUNTER_H: 0.85,
  CHEF:   { SPEED: 3.6, RADIUS: 0.34, TURN_SPEED: 14, BOB_AMP: 0.06, BOB_FREQ: 11, SPAWN: { col: 5, row: 5 } },
  CAMERA: { FOV: 38, PITCH_DEG: 54, TARGET: (0, 0.3, 0.15) },
  LIGHT:  { SUN_POS: (7, 13, 6), SUN_COLOR: 0xfff0d6, SUN_INTENSITY: 2.6 },
}
```

| 参数 | 含义 | 调参建议 |
|---|---|---|
| `CHEF.SPEED` | 移动速度（单位/秒） | 3.2–4.2 之间手感接近原作 |
| `CHEF.RADIUS` | 碰撞半径 | 0.34 可避免伸手时手部穿进台面；不要小于 0.3 |
| `CHEF.TURN_SPEED` | 转向阻尼系数，越大转得越快 | 10–16 |
| `CHEF.BOB_AMP / BOB_FREQ` | 颠簸幅度 / 频率 | 幅度 > 0.1 会显得跳 |
| `CAMERA.PITCH_DEG` | 俯角 | 45–60；越大越俯视，前景台面越不挡视线 |
| `CAMERA.FOV` | 视场角 | 35–45 |

### 4.2 地图数据（模块 1）

```js
const MAP_LAYOUT = [        // 11 列 × 7 行
  'SSCBBCCCCCC',            // 第 0 行：顶部一排（2 灶台 / 2 操作台 / 2 切菜板 / 其余操作台）
  'O.........W',            // 第 1 行：左 洋葱箱 · 右 出餐口(上)
  'C.........W',            // 第 2 行：右 出餐口(下)，与上一格自动合并为 2 格宽整体
  'C....II...P',            // 第 3 行：中央 2 格宽岛台 · 右 餐盘台
  'C.........C',
  'C.........C',
  'CTCCCCCCCCC',            // 第 6 行：底部一排（垃圾桶在第 1 列）
];
```

| 字符 | 名称 | 建造函数 | 固体 |
|---|---|---|---|
| `.` | 地面 | — | 否 |
| `C` | 操作台 | `Models.counter()` | 是 |
| `S` | 灶台 | `Models.stove()` | 是 |
| `B` | 切菜板 | `Models.cuttingBoard()` | 是 |
| `O` | 洋葱箱 | `Models.onionCrate()` | 是 |
| `W` | 出餐口 | `Models.servingWindow(span)` | 是 |
| `P` | 餐盘台 | `Models.plateStack()` | 是 |
| `T` | 垃圾桶 | `Models.trashCan()` | 是 |
| `I` | 中央岛台 | `Models.island()` | 是 |

**扩展方式**：新增台面类型 = 在 `TILE_DEFS` 加一个字符条目 + 在 `Models` 加一个同名方法。`Grid.build()` 会自动实例化、按边旋转、注册实体、加碰撞盒。地图改动只需改字符串（注意每行必须恰好 11 个字符）。

**出餐口合并规则**：`build()` 遇到 `W` 时沿同一列向下扫描连续的 `W`，合并为一个 `span = n` 的整体模型与一个 `Entity`（`entities` 表中两格都指向它，高亮框会自动覆盖两格）。

### 4.3 工具函数（模块 2）

- `damp(rate, dt) = 1 - e^(-rate·dt)`：帧率无关的阻尼插值系数，所有平滑都用它。
- `lerpAngle(a, b, t)`：走最短路径的角度插值（转向用）。
- `mat(color, opts)`：带缓存的 `MeshStandardMaterial`，相同颜色/参数共享材质，减少 draw call 状态切换。
- `box / cyl / sphere`：快捷构造；`place(mesh, x, y, z, parent)`：设置位置并挂到父节点。

### 4.4 Engine：渲染 / 相机 / 光照（模块 3）

**渲染器**：抗锯齿，像素比上限 2，`ACESFilmic` 色调映射（曝光 1.05），sRGB 输出，PCF 软阴影。场景背景 `0x3a2a1e`，雾 26→48（只影响远处地面，不影响厨房）。

**光照**：

| 灯 | 参数 | 作用 |
|---|---|---|
| `HemisphereLight` | 天 `0xcfe6ff` / 地 `0xffd0a0`，强度 1.1 | 环境光，暗面不死黑 |
| `DirectionalLight` 日光 | 色 `0xfff0d6`，强度 2.6，位置 (7, 13, 6)，阴影正交范围 ±9，bias -0.0005，normalBias 0.02 | 主光 + 软阴影 |
| `DirectionalLight` 补光 | 色 `0xdfeaff`，强度 0.55，位置 (-6, 8, -5)，无阴影 | 冷色补光 |

**相机自动取景**（`Engine.resize()`）：
```
pitch   = 54°
halfW   = COLS·CELL/2 + 0.8                       需要容纳的半宽
halfD   = (ROWS·CELL/2 + 0.6)·sin(pitch) + 1.8    需要容纳的半高（近似）
dist    = max(halfW / (tan(FOV/2)·aspect), halfD / tan(FOV/2), 9)
camera  = TARGET + (0, sin(pitch), cos(pitch))·dist
```
宽屏时按宽度取景，窄屏时按高度取景，保证整个厨房始终完整可见。

### 4.5 程序化纹理（模块 4）

| 纹理 | 内容 | 用途 |
|---|---|---|
| `checkerFloor()` | 2×2 棋盘格（`#f7ebd1` / `#e2c093`）+ 噪点 + 砖缝；repeat = 11×7，每格 2×2 块砖（砖 0.6） | 地面 |
| `conveyorArrows()` | 深灰底 + 履带纹 + 两个黄色向上箭头；"上" = 本地 -Z = 朝外 | 出餐口传送带 |
| `trashIcon()` | 透明白色垃圾桶图标 | 垃圾桶贴花 |
| `windowSky()` | 天空渐变 + 太阳 + 云 | 后墙窗户 |
| `sign(text, sub)` | 木底 + 中文标题 + 英文副标题 | 后墙招牌 |
| `Models.textTexture(text, bg, fg)` | 纯色底 + 文字 | 出餐口标牌 |

所有纹理 `colorSpace = SRGBColorSpace`、`anisotropy = 8`。

### 4.6 模型工厂（模块 5）

全部由基础几何体拼接，原点在格子中心地面。

| 模型 | 主要构成 |
|---|---|
| `counter(body, top)` | 踢脚 + 柜体 + 木质台面 + 正面两扇柜门 + 金属把手 |
| `island()` | `counter` 变体，深色台面，正反两面都有柜门 |
| `stove()` | 深灰柜体 + 烤箱门（玻璃 + 把手）+ 两个红色旋钮 + 黑色灶面 + 两个火眼（Torus 圈 + 自发光橙色火盘 + 十字格栅） |
| `cuttingBoard()` | 操作台 + 斜放木砧板（带把手）+ 菜刀（刀身 / 刀尖 / 刀柄） |
| `onionCrate()` | 木板条箱（横板 + 四角立柱）+ 箱内阴影 + 4 个洋葱（球体 + 嫩芽 + 根须） |
| `servingWindow(span)` | 传送带（箭头纹理平面 + 两端滚轴 + 侧板）+ 外侧两根立柱 + 顶梁 + 窗台横档 + "出 餐 口"标牌 |
| `plateStack()` | 操作台 + 叠放 3 个白色圆盘（中心凹陷） |
| `trashCan()` | 锥形金属桶身 + 两道环箍 + 盖子 + 把手 + 脚踏 + 图标贴花 |
| `chef()` | 鞋子 ×2、蛋形白身体、蓝色围裙（局部圆柱面）+ 口袋 + 纽扣、圆头、眼睛、腮红、鼻子、嘴巴、帽箍 + 蘑菇形帽顶、两只向前伸出的手臂（袖子 + 手）。返回 `{ group, inner, arms }` 供动画使用 |
| `room()` | 地砖、底座、外围深色地面、后墙 + 踢脚线、窗户 + 窗框、招牌、置物架 + 4 个调料罐、三面矮墙 |

**建模约定**：正面细节朝本地 +Z；用 `mat()` 共享材质；返回前由调用方 `enableShadows()`。

### 4.7 网格与实体（模块 6）

```js
class Entity {
  id, type(地图字符), def(TILE_DEFS 条目), col, row,
  span(占用格数), rotY, centerX, centerZ(合并后的中心),
  mesh, item(预留：台面上放的食材 / 锅 / 盘子)
}

class Grid {
  solids[]        // 碰撞 AABB { minX, maxX, minZ, maxZ }，每格比格子小 0.03
  entities: Map   // "col,row" → Entity
  cellToWorld / worldToCell / inBounds / tileAt / entityAt
  rotationFor(col, row)   // 顶 0 · 底 π · 左 π/2 · 右 -π/2
  build()                 // 遍历地图 → 建模 → 旋转 → 注册 → 加碰撞盒
  resolveAxis(pos, radius, axis, dir)   // 单轴碰撞解决
}
```

**碰撞解决算法**（`Chef.update` 调用）：
1. X 轴：`pos.x += vx·step`，然后 `resolveAxis('x', vx)`：遍历所有 AABB，若与厨师圆（按方形近似）重叠，则按移动方向把 `pos.x` 贴回该盒边缘。
2. Z 轴同理。
3. X/Z 分开处理 → 斜着撞台面时，被挡住的轴停住、另一轴继续 → 顺滑滑动，不卡死。
4. **重叠判定带 `EPS = 1e-4` 容差**：刚好贴合（穿透 ≤ EPS）不算重叠。这是为了消除浮点误差导致的"贴台面沿另一轴移动时被弹开 / 卡死"问题（阶段 1 测试中发现并修复）。
5. 最后把位置夹在房间边界内作为兜底。

### 4.8 交互高亮与目标检测（模块 7）

`InteractionSystem.targetFor(chef)`：
```
idx  = round(chef.rotY / (π/2)) mod 4       // 0:+Z  1:+X  2:-Z  3:-X
cell = Grid.worldToCell(chef.pos)
target = Grid.entityAt(cell.col + DIRS[idx][0], cell.row + DIRS[idx][1])   // 只对固体格有效
```

`InteractionHighlight`：一个 Group，含顶框 + 底框（4 根黄色方条 ×2）、四角立柱、半透明发光盒。高度 `COUNTER_H + 0.2`，跟随目标实体的中心 / 旋转 / `span`；每帧做呼吸脉冲（发光透明度 0.08–0.20，缩放 1–1.02）。目标变化时同步更新 HUD `#targetName`。

### 4.9 输入（模块 8）

`InputManager` 监听 `keydown / keyup`（`KeyW/A/S/D` + 方向键，`preventDefault` 防止方向键滚动页面），窗口失焦清空按键。`update()` 返回归一化向量 `{x, z}`：W = -Z，S = +Z，A = -X，D = +X。

### 4.10 厨师（模块 9）

```js
class Chef {
  group（位置 + rotY） ⊃ inner（颠簸 / 摇摆 / 前倾） ⊃ arms[2]（摆臂）
  pos: Vector3, radius, rotY, bobT, moveAmt
  update(dt, v)
}
```

| 行为 | 实现 |
|---|---|
| 移动 | 分轴位移 + 分轴碰撞解决（见 4.7） |
| 平滑转向 | `rotY = lerpAngle(rotY, atan2(v.x, v.z), damp(14, dt))`，之后归一化到 (-π, π] |
| 走路颠簸 | `moveAmt` 平滑到 1；`inner.y = |sin(bobT)| · 0.06 · moveAmt` |
| 左右摇摆 | `inner.rotation.z = sin(bobT) · 0.07 · moveAmt` |
| 前倾 | `inner.rotation.x = -0.05 · moveAmt` |
| 摆臂 | `arms[i].rotation.x = 0.35 ± sin(bobT) · 0.45 · moveAmt` |

停止时 `moveAmt` 在约 0.3 秒内衰减到 0，动画平滑收尾。

### 4.11 Game 主循环（模块 10）

```
loop():
  dt = min(clock.getDelta(), 0.05)     // 防止切后台回来后大步穿模
  v  = input.update()
  chef.update(dt, v)
  interaction.update(chef, dt)
  engine.render()
```

### 4.12 HUD

左上标题（关卡名 + 阶段），左下"对准：×××"，右下按键提示。全部 `pointer-events: none`，不拦截操作。

---

## 5. 验证记录

| 项目 | 方法 | 结果 |
|---|---|---|
| 语法 | 提取 module 脚本 → `node --check` | 通过 |
| 运行时 | 无头 Chrome（SwiftShader）加载页面，抓控制台 | 无报错 |
| 画面 | 全景截图 + 厨师正/背面、灶台区近景截图 | 地砖 / 台面 / 阴影 / 高亮框 / 传送带箭头均正确 |
| 碰撞 | 注入脚本同步驱动 `chef.update()`，模拟按键序列并记录坐标 | 正撞岛台停住（z=0.87，x 不漂移）；贴岛台斜向滑动 x 1.86→4.41；沿顶部整排台面滑动 z 恒 -2.73；四周边界 -5.13 / 5.13 / ±2.73；对准目标名称正确 |

复测脚本示例（注入到测试副本末尾，`window.__game = new Game()` 后）：
```js
const g = window.__game;
const key = (t, c) => window.dispatchEvent(new KeyboardEvent(t, { code: c }));
const step = s => { for (let t = 0; t < s; t += 1 / 60) { g.chef.update(1 / 60, g.input.update()); g.interaction.update(g.chef, 1 / 60); } };
key('keydown', 'KeyW'); step(1.5); key('keyup', 'KeyW');
console.log(g.chef.pos);   // 期望 (0, 0, 0.87)
```

> 注意：无头 Chrome 的 `--virtual-time-budget` 只推进定时器、几乎不触发 `requestAnimationFrame`，所以要直接同步调用 `chef.update()`，而不是依赖渲染循环。

---

## 6. 已知细节与注意事项

- 出餐口两个 `W` 必须在同一列上下相邻才会被合并；`span` 沿本地 X 展开，旋转后对应世界 Z。
- `Grid.addSolid` 默认 shrink 0.03：碰撞盒比格子略小，视觉上台面之间有细缝，厨师不会卡在缝里。
- 垃圾桶是圆柱体，但碰撞仍按整格 AABB 处理。
- `mat()` 的缓存键包含 `JSON.stringify(opts)`，传 `null` 与传 `{}` 会得到两个等价材质（无功能影响）。
- 修改 `CONFIG.COLS/ROWS` 时需同步修改 `MAP_LAYOUT` 的行列数。

---

## 7. 后续阶段扩展路线

### 阶段 2：食材、拾取与放置
- 新增 `Item` 类：`{ kind: 'onion' | 'chopped' | 'pot' | 'plate' | 'soup', mesh, state }`。
- `Chef.held = null`；`Entity.item` 已预留，直接使用。
- `InputManager` 增加 `Space / KeyE` → `Game` 调用 `interaction.targetFor(chef)` 得到目标台面，执行"手持 ↔ 台面"交换。
- 在 `Models` 增加 `onion()`（球 + 嫩芽）、`pot()`（圆柱 + 双耳把手）、`plate()`；洋葱箱无限供应（`item = null` 时拿取自动生成）。
- 手持物挂在 `chef.inner` 上方（y ≈ 1.1），随颠簸动画一起动。

### 阶段 3：切菜、烹饪、出餐
- 台面行为表 `TILE_DEFS[x].onInteract(ent, chef)`：切菜板启动切割进度（按住 / 连按），灶台放锅后开始烹饪，出餐口校验盘子内容。
- 进度条：用 `CanvasTexture` 的 Sprite 或缩放的 Box 放在台面上方；`Progress` 工具类统一管理。
- 垃圾桶：`Entity.item` 与手持物直接清除。

### 阶段 4：订单、计时、计分
- `OrderManager`：订单队列（洋葱汤 ×3），倒计时，HUD 用现有 `.hud` 样式扩展。
- `Game.loop` 增加 `orderManager.update(dt)`；得分与时间在 HUD 展示。

### 阶段 5：双人本地合作 / 关卡扩展
- `Chef` 改为 `chefs[]`，第二位厨师用方向键 + 右 Shift 交互；`Game` 循环遍历更新。
- `MAP_LAYOUT` 换成新关卡字符串；`TILE_DEFS` 可按关卡覆盖。

每个阶段只新增模块或扩展已有的 `TILE_DEFS / Entity / InteractionSystem`，不需要改动引擎、纹理、网格碰撞等底层模块。
