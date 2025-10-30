# Vue3拓扑组态设计系统 - 设计文档

## 1. 概述

本文档描述了基于Vue3+TypeScript的工业组态拓扑设计系统的技术架构和设计方案。系统采用Canvas 2D渲染引擎、分层架构设计，支持拖拽式组态设计、实时数据展示、动态效果渲染等功能。

### 1.1 设计目标
- **高性能**: 支持500+组件的流畅渲染（≥15 FPS）
- **可扩展**: 插件化组件库，易于添加新组件类型
- **易维护**: 模块化设计，清晰的职责划分
- **用户友好**: 直观的拖拽操作，实时预览效果

### 1.2 技术选型

| 技术领域 | 选型 | 理由 |
|---------|------|------|
| 前端框架 | Vue 3 Composition API | 更好的TypeScript支持，逻辑复用能力强 |
| 开发语言 | TypeScript 5.0+ | 类型安全，提升代码质量 |
| 渲染引擎 | Canvas 2D API | 性能优于DOM/SVG，适合大量图形渲染 |
| 状态管理 | Pinia | Vue 3官方推荐，API简洁 |
| 构建工具 | Vite | 开发体验好，构建速度快 |
| UI组件库 | Element Plus | 成熟稳定，组件丰富 |
| 动画库 | 自定义RAF循环 | 更好的性能控制 |

### 1.3 Canvas vs SVG 技术对比

| 特性 | Canvas 2D | SVG | 选型结论 |
|------|-----------|-----|----------|
| 渲染性能 | 大量对象时性能好 | 对象多时性能下降 | ✅ Canvas |
| 事件处理 | 需要手动实现命中测试 | 原生支持元素事件 | ⚠️ 需要封装 |
| 缩放质量 | 缩放后有锯齿 | 矢量无损缩放 | ⚠️ 高DPI优化 |
| DOM操作 | 无DOM节点 | 每个图形都是DOM | ✅ 内存占用小 |
| 动画性能 | 需要重绘整个画布 | 可以只更新部分元素 | ⚠️ 脏矩形优化 |
| 导出能力 | 易于导出位图 | 易于导出矢量图 | ✅ 支持PNG导出 |

**最终选择**: Canvas 2D（主要考虑大规模组件渲染性能）

## 2. 系统架构

### 2.1 分层架构

```
┌─────────────────────────────────────────────────────────┐
│                    展示层 (Presentation)                 │
│  ┌──────────────┬──────────────┬──────────────────────┐ │
│  │ 组件库面板    │  画布视图     │   属性配置面板        │ │
│  │ ComponentLib │  CanvasView  │   PropertyPanel      │ │
│  └──────────────┴──────────────┴──────────────────────┘ │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                   应用层 (Application)                   │
│  ┌──────────────┬──────────────┬──────────────────────┐ │
│  │ 编辑器控制器  │  数据绑定器   │   工具栏控制器        │ │
│  │ EditorCtrl   │  DataBinder  │   ToolbarCtrl        │ │
│  └──────────────┴──────────────┴──────────────────────┘ │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                    核心层 (Core)                         │
│  ┌──────────────┬──────────────┬──────────────────────┐ │
│  │ 渲染引擎      │  组件系统     │   连接线管理器        │ │
│  │ RenderEngine │  ComponentSys│   ConnectionMgr      │ │
│  ├──────────────┼──────────────┼──────────────────────┤ │
│  │ 图层管理器    │  事件系统     │   选择管理器          │ │
│  │ LayerManager │  EventSystem │   SelectionMgr       │ │
│  ├──────────────┼──────────────┼──────────────────────┤ │
│  │ 历史管理器    │  动画引擎     │   数据流引擎          │ │
│  │ HistoryMgr   │  AnimEngine  │   DataFlowEngine     │ │
│  └──────────────┴──────────────┴──────────────────────┘ │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                   基础设施层 (Infrastructure)             │
│  ┌──────────────┬──────────────┬──────────────────────┐ │
│  │ 数据源适配器  │  存储管理器   │   工具函数库          │ │
│  │ DataAdapter  │  StorageMgr  │   Utils              │ │
│  └──────────────┴──────────────┴──────────────────────┘ │
└─────────────────────────────────────────────────────────┘
```

### 2.2 模块职责

#### 展示层 (Presentation)
- **ComponentLibPanel**: 左侧组件库面板，展示分类组件，处理拖拽开始
- **CanvasView**: 画布容器，包含Canvas元素，处理视口变换（缩放、平移）
- **PropertyPanel**: 右侧属性面板，展示选中组件的属性，处理属性修改

#### 应用层 (Application)
- **EditorController**: 编辑器总控制器，协调各模块工作
- **DataBindingController**: 数据绑定控制器，管理数据源和组件的绑定关系
- **ToolbarController**: 工具栏控制器，处理工具切换和命令执行

#### 核心层 (Core)
- **RenderEngine**: 渲染引擎，负责Canvas绘制和脏矩形优化
- **ComponentSystem**: 组件系统，管理组件注册、实例化、渲染
- **ConnectionManager**: 连接线管理器，管理组件间连接关系和路径计算
- **LayerManager**: 图层管理器，管理图层顺序和可见性
- **EventSystem**: 事件系统，处理鼠标/键盘事件和命中测试
- **SelectionManager**: 选择管理器，管理组件选中状态和操作（移动、缩放、旋转）
- **HistoryManager**: 历史管理器，实现撤销/重做功能
- **AnimationEngine**: 动画引擎，管理组件动画和帧循环
- **DataFlowEngine**: 数据流引擎，处理数据源连接和数据更新

#### 基础设施层 (Infrastructure)
- **DataSourceAdapter**: 数据源适配器，封装WebSocket/HTTP/MQTT协议
- **StorageManager**: 存储管理器，处理工程文件保存/加载
- **Utils**: 工具函数库，提供几何计算、颜色转换等工具

## 3. 核心模块设计

### 3.1 渲染引擎 (RenderEngine)

#### 3.1.1 设计思路
Canvas渲染的核心挑战是性能优化。采用**脏矩形（Dirty Rectangle）**算法，只重绘变化的区域。

#### 3.1.2 渲染流程
```
┌──────────────┐
│ RAF循环开始   │
└──────┬───────┘
       ↓
┌──────────────┐
│ 检查脏区域    │ ← 有组件更新？
└──────┬───────┘
       ↓
┌──────────────┐
│ 清空脏区域    │ → clearRect(dirtyRect)
└──────┬───────┘
       ↓
┌──────────────┐
│ 渲染背景层    │ → drawBackground()
└──────┬───────┘
       ↓
┌──────────────┐
│ 按图层顺序渲染 │ → layers.forEach(renderLayer)
└──────┬───────┘
       ↓
┌──────────────┐
│ 渲染组件      │ → components.forEach(renderComponent)
└──────┬───────┘
       ↓
┌──────────────┐
│ 渲染连接线    │ → connections.forEach(renderConnection)
└──────┬───────┘
       ↓
┌──────────────┐
│ 渲染选中框    │ → renderSelectionBox()
└──────┬───────┘
       ↓
┌──────────────┐
│ 清除脏标记    │
└──────┬───────┘
       ↓
┌──────────────┐
│ RAF循环结束   │
└──────────────┘
```

#### 3.1.3 核心接口
```typescript
interface IRenderEngine {
  // 渲染相关
  render(): void;
  renderComponent(component: Component): void;
  renderConnection(connection: Connection): void;
  markDirty(rect?: Rect): void;

  // 画布变换
  setZoom(scale: number): void;
  setPan(offset: Point): void;
  screenToCanvas(point: Point): Point;
  canvasToScreen(point: Point): Point;

  // 视口管理
  fitToView(): void;
  resetView(): void;
}
```

#### 3.1.4 性能优化策略
1. **脏矩形优化**: 只重绘变化区域，避免全画布重绘
2. **离屏Canvas**: 复杂组件预渲染到离屏Canvas，缓存位图
3. **层级缓存**: 静态图层（背景、固定组件）缓存为图片
4. **视口裁剪**: 只渲染视口内可见组件
5. **LOD（Level of Detail）**: 缩小时简化组件细节

```typescript
class RenderEngine implements IRenderEngine {
  private offscreenCanvases = new Map<string, HTMLCanvasElement>();
  private dirtyRects: Rect[] = [];

  render() {
    if (this.dirtyRects.length === 0) return;

    // 合并脏区域
    const mergedRect = this.mergeDirtyRects();

    // 裁剪渲染区域
    this.ctx.save();
    this.ctx.beginPath();
    this.ctx.rect(mergedRect.x, mergedRect.y, mergedRect.width, mergedRect.height);
    this.ctx.clip();

    // 清空脏区域
    this.ctx.clearRect(mergedRect.x, mergedRect.y, mergedRect.width, mergedRect.height);

    // 渲染各层
    this.renderLayers(mergedRect);

    this.ctx.restore();
    this.dirtyRects = [];
  }

  private renderLayers(viewport: Rect) {
    // 过滤视口内组件
    const visibleComponents = this.getVisibleComponents(viewport);

    // 按图层和zIndex排序
    visibleComponents.sort((a, b) => {
      if (a.layer !== b.layer) return a.layer.order - b.layer.order;
      return a.zIndex - b.zIndex;
    });

    // 渲染组件
    visibleComponents.forEach(comp => this.renderComponent(comp));
  }
}
```

### 3.2 组件系统 (ComponentSystem)

#### 3.2.1 组件注册机制
采用**工厂模式**实现组件注册和实例化。

```typescript
interface ComponentDefinition {
  type: string;
  category: string;
  name: string;
  icon: string;
  defaultSize: { width: number; height: number };
  render: (ctx: CanvasRenderingContext2D, props: any) => void;
  anchors?: AnchorPoint[];  // 连接点定义
  animations?: AnimationDefinition[];
}

class ComponentRegistry {
  private definitions = new Map<string, ComponentDefinition>();

  register(def: ComponentDefinition) {
    this.definitions.set(def.type, def);
  }

  create(type: string, props: Partial<Component>): Component {
    const def = this.definitions.get(type);
    if (!def) throw new Error(`Unknown component type: ${type}`);

    return {
      id: generateId(),
      type,
      name: def.name,
      position: props.position || { x: 0, y: 0 },
      size: props.size || def.defaultSize,
      rotation: props.rotation || 0,
      layer: props.layer || 'default',
      zIndex: props.zIndex || 0,
      style: props.style || {},
      dataBindings: props.dataBindings || [],
      customProps: props.customProps || {},
    };
  }

  getCategories(): string[] {
    const categories = new Set<string>();
    this.definitions.forEach(def => categories.add(def.category));
    return Array.from(categories);
  }

  getComponentsByCategory(category: string): ComponentDefinition[] {
    return Array.from(this.definitions.values())
      .filter(def => def.category === category);
  }
}
```

#### 3.2.2 组件渲染抽象
每个组件定义包含独立的render函数：

```typescript
// 示例：风机组件定义
const fanComponent: ComponentDefinition = {
  type: 'fan',
  category: '风机类',
  name: '轴流风机',
  icon: '/icons/fan.svg',
  defaultSize: { width: 80, height: 80 },
  anchors: [
    { id: 'left', position: { x: 0, y: 0.5 }, direction: 'left' },
    { id: 'right', position: { x: 1, y: 0.5 }, direction: 'right' },
  ],
  render(ctx, props) {
    const { size, rotation, animationState } = props;
    const centerX = size.width / 2;
    const centerY = size.height / 2;

    ctx.save();
    ctx.translate(centerX, centerY);

    // 如果有动画状态，应用旋转
    if (animationState?.rotation) {
      ctx.rotate(animationState.rotation);
    }

    // 绘制风机外壳
    ctx.strokeStyle = '#333';
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.arc(0, 0, size.width / 2 - 5, 0, Math.PI * 2);
    ctx.stroke();

    // 绘制叶片
    const bladeCount = 3;
    for (let i = 0; i < bladeCount; i++) {
      const angle = (Math.PI * 2 / bladeCount) * i;
      ctx.save();
      ctx.rotate(angle);
      ctx.fillStyle = '#666';
      ctx.beginPath();
      ctx.ellipse(0, 0, size.width / 3, size.width / 8, 0, 0, Math.PI * 2);
      ctx.fill();
      ctx.restore();
    }

    ctx.restore();
  },
  animations: [
    {
      type: 'rotation',
      property: 'rotation',
      duration: 2000,  // 2秒转一圈
      loop: true,
    },
  ],
};
```

#### 3.2.3 组件锚点系统
组件可定义连接锚点，用于精确连接：

```typescript
interface AnchorPoint {
  id: string;
  position: { x: number; y: number };  // 相对位置（0-1）
  direction: 'left' | 'right' | 'top' | 'bottom';
}

class ComponentSystem {
  getComponentAnchors(component: Component): AnchorPoint[] {
    const def = this.registry.get(component.type);
    if (!def.anchors) {
      // 默认锚点：四个方向中心
      return [
        { id: 'top', position: { x: 0.5, y: 0 }, direction: 'top' },
        { id: 'right', position: { x: 1, y: 0.5 }, direction: 'right' },
        { id: 'bottom', position: { x: 0.5, y: 1 }, direction: 'bottom' },
        { id: 'left', position: { x: 0, y: 0.5 }, direction: 'left' },
      ];
    }
    return def.anchors;
  }

  getAnchorWorldPosition(component: Component, anchorId: string): Point {
    const anchors = this.getComponentAnchors(component);
    const anchor = anchors.find(a => a.id === anchorId);
    if (!anchor) throw new Error(`Anchor not found: ${anchorId}`);

    return {
      x: component.position.x + anchor.position.x * component.size.width,
      y: component.position.y + anchor.position.y * component.size.height,
    };
  }
}
```

### 3.3 连接线管理器 (ConnectionManager)

#### 3.3.1 连接线类型
支持三种连接线类型：
1. **直线 (Straight)**: 起点到终点直接连接
2. **折线 (Polyline)**: 正交折线，自动路径规划
3. **曲线 (Curve)**: 贝塞尔曲线，平滑连接

#### 3.3.2 路径计算算法

**直线路径**:
```typescript
function calculateStraightPath(start: Point, end: Point): Point[] {
  return [start, end];
}
```

**折线路径（A*路径规划）**:
```typescript
function calculatePolylinePath(
  start: Point,
  end: Point,
  obstacles: Rect[]
): Point[] {
  // 简化版：曼哈顿路径
  const mid = {
    x: (start.x + end.x) / 2,
    y: (start.y + end.y) / 2,
  };

  // 优先水平连接
  if (Math.abs(end.x - start.x) > Math.abs(end.y - start.y)) {
    return [
      start,
      { x: mid.x, y: start.y },
      { x: mid.x, y: end.y },
      end,
    ];
  } else {
    return [
      start,
      { x: start.x, y: mid.y },
      { x: end.x, y: mid.y },
      end,
    ];
  }
}
```

**曲线路径（三次贝塞尔曲线）**:
```typescript
function calculateCurvePath(start: Point, end: Point): CubicBezier {
  const distance = Math.hypot(end.x - start.x, end.y - start.y);
  const controlOffset = distance * 0.4;

  return {
    p0: start,
    p1: { x: start.x + controlOffset, y: start.y },
    p2: { x: end.x - controlOffset, y: end.y },
    p3: end,
  };
}

function renderBezierCurve(ctx: CanvasRenderingContext2D, curve: CubicBezier) {
  ctx.beginPath();
  ctx.moveTo(curve.p0.x, curve.p0.y);
  ctx.bezierCurveTo(
    curve.p1.x, curve.p1.y,
    curve.p2.x, curve.p2.y,
    curve.p3.x, curve.p3.y
  );
  ctx.stroke();
}
```

#### 3.3.3 连接线动画（流动效果）
使用虚线偏移实现流动动画：

```typescript
class ConnectionManager {
  private flowOffset = 0;

  renderConnection(conn: Connection) {
    const path = this.calculatePath(conn);

    ctx.save();
    ctx.strokeStyle = conn.style.color;
    ctx.lineWidth = conn.style.width;

    // 流动动画
    if (conn.animation?.flow) {
      ctx.setLineDash([10, 5]);
      ctx.lineDashOffset = -this.flowOffset;
    }

    // 绘制路径
    if (conn.type === 'line') {
      this.renderStraightLine(ctx, path);
    } else if (conn.type === 'polyline') {
      this.renderPolyline(ctx, path);
    } else {
      this.renderCurve(ctx, path);
    }

    // 绘制箭头
    if (conn.style.arrow !== 'none') {
      this.renderArrow(ctx, path);
    }

    ctx.restore();
  }

  updateAnimations(deltaTime: number) {
    this.flowOffset += deltaTime * 0.05;  // 调整流速
    if (this.flowOffset > 15) this.flowOffset = 0;
  }
}
```

### 3.4 事件系统 (EventSystem)

#### 3.4.1 事件处理流程
Canvas没有原生DOM事件，需要自己实现命中测试。

```typescript
class EventSystem {
  private canvas: HTMLCanvasElement;
  private eventHandlers = new Map<string, Function[]>();

  constructor(canvas: HTMLCanvasElement) {
    this.canvas = canvas;
    this.setupListeners();
  }

  private setupListeners() {
    this.canvas.addEventListener('mousedown', this.handleMouseDown);
    this.canvas.addEventListener('mousemove', this.handleMouseMove);
    this.canvas.addEventListener('mouseup', this.handleMouseUp);
    this.canvas.addEventListener('wheel', this.handleWheel);
    this.canvas.addEventListener('contextmenu', this.handleContextMenu);

    document.addEventListener('keydown', this.handleKeyDown);
    document.addEventListener('keyup', this.handleKeyUp);
  }

  private handleMouseDown = (e: MouseEvent) => {
    const canvasPoint = this.screenToCanvas(e.clientX, e.clientY);
    const hitComponent = this.hitTest(canvasPoint);

    if (hitComponent) {
      this.emit('component:mousedown', { component: hitComponent, point: canvasPoint });
    } else {
      this.emit('canvas:mousedown', { point: canvasPoint });
    }
  };

  private hitTest(point: Point): Component | null {
    // 从上到下遍历组件（zIndex从高到低）
    const components = this.getSortedComponents();

    for (const comp of components) {
      if (this.isPointInComponent(point, comp)) {
        return comp;
      }
    }

    return null;
  }

  private isPointInComponent(point: Point, comp: Component): boolean {
    // 简单矩形碰撞检测
    const bounds = this.getComponentBounds(comp);

    // 考虑旋转
    if (comp.rotation !== 0) {
      const rotatedPoint = this.rotatePoint(
        point,
        { x: bounds.x + bounds.width / 2, y: bounds.y + bounds.height / 2 },
        -comp.rotation
      );
      return this.isPointInRect(rotatedPoint, bounds);
    }

    return this.isPointInRect(point, bounds);
  }
}
```

#### 3.4.2 拖拽实现
```typescript
class DragController {
  private isDragging = false;
  private dragStartPoint: Point | null = null;
  private draggedComponent: Component | null = null;

  handleMouseDown(component: Component, point: Point) {
    this.isDragging = true;
    this.dragStartPoint = point;
    this.draggedComponent = component;
  }

  handleMouseMove(point: Point) {
    if (!this.isDragging || !this.dragStartPoint || !this.draggedComponent) return;

    const dx = point.x - this.dragStartPoint.x;
    const dy = point.y - this.dragStartPoint.y;

    // 网格吸附
    const snappedDx = this.snapToGrid(dx);
    const snappedDy = this.snapToGrid(dy);

    this.draggedComponent.position.x += snappedDx;
    this.draggedComponent.position.y += snappedDy;

    this.dragStartPoint = point;
    this.renderEngine.markDirty();
  }

  handleMouseUp() {
    if (this.isDragging && this.draggedComponent) {
      // 记录历史
      this.historyManager.push({
        type: 'move',
        component: this.draggedComponent,
      });
    }

    this.isDragging = false;
    this.dragStartPoint = null;
    this.draggedComponent = null;
  }
}
```

### 3.5 选择管理器 (SelectionManager)

#### 3.5.1 选择状态管理
```typescript
class SelectionManager {
  private selectedComponents = new Set<Component>();
  private selectionBox: Rect | null = null;

  select(component: Component, multiSelect = false) {
    if (!multiSelect) {
      this.selectedComponents.clear();
    }
    this.selectedComponents.add(component);
    this.emit('selection:changed');
  }

  selectMultiple(components: Component[]) {
    this.selectedComponents.clear();
    components.forEach(c => this.selectedComponents.add(c));
    this.emit('selection:changed');
  }

  deselect(component: Component) {
    this.selectedComponents.delete(component);
    this.emit('selection:changed');
  }

  clearSelection() {
    this.selectedComponents.clear();
    this.emit('selection:changed');
  }

  getSelection(): Component[] {
    return Array.from(this.selectedComponents);
  }

  // 框选
  startBoxSelection(startPoint: Point) {
    this.selectionBox = { x: startPoint.x, y: startPoint.y, width: 0, height: 0 };
  }

  updateBoxSelection(currentPoint: Point) {
    if (!this.selectionBox) return;

    const startX = this.selectionBox.x;
    const startY = this.selectionBox.y;

    this.selectionBox.width = currentPoint.x - startX;
    this.selectionBox.height = currentPoint.y - startY;

    // 查找框内组件
    const componentsInBox = this.getComponentsInRect(this.normalizeRect(this.selectionBox));
    this.selectMultiple(componentsInBox);
  }

  endBoxSelection() {
    this.selectionBox = null;
  }
}
```

#### 3.5.2 缩放控制点
```typescript
class ResizeController {
  private resizeHandles = [
    'nw', 'n', 'ne',
    'w',       'e',
    'sw', 's', 'se',
  ];

  renderResizeHandles(ctx: CanvasRenderingContext2D, component: Component) {
    const bounds = this.getComponentBounds(component);
    const handleSize = 8;

    this.resizeHandles.forEach(handle => {
      const pos = this.getHandlePosition(bounds, handle);

      ctx.fillStyle = '#fff';
      ctx.strokeStyle = '#0066ff';
      ctx.lineWidth = 2;
      ctx.fillRect(pos.x - handleSize / 2, pos.y - handleSize / 2, handleSize, handleSize);
      ctx.strokeRect(pos.x - handleSize / 2, pos.y - handleSize / 2, handleSize, handleSize);
    });
  }

  handleResize(handle: string, startBounds: Rect, delta: Point): Rect {
    const newBounds = { ...startBounds };

    if (handle.includes('n')) {
      newBounds.y += delta.y;
      newBounds.height -= delta.y;
    }
    if (handle.includes('s')) {
      newBounds.height += delta.y;
    }
    if (handle.includes('w')) {
      newBounds.x += delta.x;
      newBounds.width -= delta.x;
    }
    if (handle.includes('e')) {
      newBounds.width += delta.x;
    }

    // 保持最小尺寸
    if (newBounds.width < 20) newBounds.width = 20;
    if (newBounds.height < 20) newBounds.height = 20;

    return newBounds;
  }
}
```

### 3.6 历史管理器 (HistoryManager)

#### 3.6.1 命令模式实现撤销/重做
```typescript
interface Command {
  type: string;
  execute(): void;
  undo(): void;
}

class MoveCommand implements Command {
  type = 'move';

  constructor(
    private component: Component,
    private oldPosition: Point,
    private newPosition: Point
  ) {}

  execute() {
    this.component.position = { ...this.newPosition };
  }

  undo() {
    this.component.position = { ...this.oldPosition };
  }
}

class HistoryManager {
  private undoStack: Command[] = [];
  private redoStack: Command[] = [];
  private maxStackSize = 30;

  push(command: Command) {
    // 执行命令
    command.execute();

    // 添加到撤销栈
    this.undoStack.push(command);
    if (this.undoStack.length > this.maxStackSize) {
      this.undoStack.shift();
    }

    // 清空重做栈
    this.redoStack = [];
  }

  undo() {
    const command = this.undoStack.pop();
    if (!command) return;

    command.undo();
    this.redoStack.push(command);
  }

  redo() {
    const command = this.redoStack.pop();
    if (!command) return;

    command.execute();
    this.undoStack.push(command);
  }

  clear() {
    this.undoStack = [];
    this.redoStack = [];
  }
}
```

### 3.7 动画引擎 (AnimationEngine)

#### 3.7.1 动画循环
```typescript
class AnimationEngine {
  private animations = new Map<string, Animation>();
  private rafId: number | null = null;
  private lastTime = 0;

  start() {
    this.lastTime = performance.now();
    this.rafId = requestAnimationFrame(this.tick);
  }

  stop() {
    if (this.rafId !== null) {
      cancelAnimationFrame(this.rafId);
      this.rafId = null;
    }
  }

  private tick = (currentTime: number) => {
    const deltaTime = currentTime - this.lastTime;
    this.lastTime = currentTime;

    // 更新所有动画
    this.animations.forEach(anim => {
      anim.update(deltaTime);
    });

    // 触发重绘
    this.renderEngine.markDirty();

    // 继续下一帧
    this.rafId = requestAnimationFrame(this.tick);
  };

  addAnimation(componentId: string, animation: Animation) {
    this.animations.set(componentId, animation);
  }

  removeAnimation(componentId: string) {
    this.animations.delete(componentId);
  }
}
```

#### 3.7.2 旋转动画实现
```typescript
class RotationAnimation implements Animation {
  private currentRotation = 0;

  constructor(
    private component: Component,
    private rpm: number  // 每分钟转速
  ) {}

  update(deltaTime: number) {
    // deltaTime单位为ms
    const rotationSpeed = (this.rpm / 60) * (Math.PI * 2);  // rad/s
    const deltaRotation = rotationSpeed * (deltaTime / 1000);

    this.currentRotation += deltaRotation;
    if (this.currentRotation > Math.PI * 2) {
      this.currentRotation -= Math.PI * 2;
    }

    // 更新组件动画状态
    this.component.animationState = {
      ...this.component.animationState,
      rotation: this.currentRotation,
    };
  }
}
```

### 3.8 数据流引擎 (DataFlowEngine)

#### 3.8.1 数据源管理
```typescript
class DataFlowEngine {
  private dataSources = new Map<string, DataSource>();
  private dataPoints = new Map<string, any>();
  private subscriptions = new Map<string, Set<string>>();  // dataPointId -> componentIds

  async connectDataSource(config: DataSourceConfig): Promise<DataSource> {
    const adapter = this.createAdapter(config.type);
    const dataSource = await adapter.connect(config);

    this.dataSources.set(dataSource.id, dataSource);

    // 监听数据更新
    dataSource.on('data', (data) => {
      this.handleDataUpdate(dataSource.id, data);
    });

    return dataSource;
  }

  private createAdapter(type: string): IDataSourceAdapter {
    switch (type) {
      case 'websocket':
        return new WebSocketAdapter();
      case 'http':
        return new HttpPollingAdapter();
      case 'mqtt':
        return new MqttAdapter();
      default:
        throw new Error(`Unsupported data source type: ${type}`);
    }
  }

  private handleDataUpdate(sourceId: string, data: any) {
    // 更新数据点
    Object.keys(data).forEach(pointId => {
      this.dataPoints.set(pointId, data[pointId]);

      // 通知订阅的组件
      const subscribers = this.subscriptions.get(pointId);
      if (subscribers) {
        subscribers.forEach(componentId => {
          this.updateComponentData(componentId, pointId, data[pointId]);
        });
      }
    });
  }

  bindComponentData(componentId: string, binding: DataBinding) {
    const { dataPointId } = binding;

    if (!this.subscriptions.has(dataPointId)) {
      this.subscriptions.set(dataPointId, new Set());
    }
    this.subscriptions.get(dataPointId)!.add(componentId);
  }

  private updateComponentData(componentId: string, dataPointId: string, value: any) {
    const component = this.componentSystem.getComponent(componentId);
    if (!component) return;

    const binding = component.dataBindings.find(b => b.dataPointId === dataPointId);
    if (!binding) return;

    // 应用数据转换
    const transformedValue = this.transformValue(value, binding.transform);

    // 更新组件属性
    this.setComponentProperty(component, binding.propertyPath, transformedValue);

    // 检查阈值
    if (binding.threshold) {
      this.checkThreshold(component, transformedValue, binding.threshold);
    }

    // 标记重绘
    this.renderEngine.markDirty();
  }

  private transformValue(value: any, transform?: ValueTransform): any {
    if (!transform) return value;

    // 公式计算
    if (transform.formula) {
      // 简单的eval替代，实际应使用安全的表达式解析器
      return this.evaluateFormula(transform.formula, { value });
    }

    // 映射表
    if (transform.mapping) {
      const mapping = transform.mapping.find(m => m.value === value);
      return mapping ? mapping.result : value;
    }

    return value;
  }
}
```

#### 3.8.2 WebSocket适配器
```typescript
class WebSocketAdapter implements IDataSourceAdapter {
  private ws: WebSocket | null = null;
  private eventEmitter = new EventEmitter();

  async connect(config: DataSourceConfig): Promise<DataSource> {
    return new Promise((resolve, reject) => {
      this.ws = new WebSocket(config.url);

      this.ws.onopen = () => {
        const dataSource: DataSource = {
          id: generateId(),
          name: config.name,
          type: 'websocket',
          config,
          status: 'connected',
          on: (event, handler) => this.eventEmitter.on(event, handler),
        };
        resolve(dataSource);
      };

      this.ws.onmessage = (event) => {
        try {
          const data = JSON.parse(event.data);
          this.eventEmitter.emit('data', data);
        } catch (err) {
          console.error('Failed to parse WebSocket message:', err);
        }
      };

      this.ws.onerror = (err) => {
        reject(err);
      };

      this.ws.onclose = () => {
        this.eventEmitter.emit('disconnect');
        this.reconnect(config);
      };
    });
  }

  private reconnect(config: DataSourceConfig, attempt = 1) {
    if (attempt > 5) {
      console.error('Max reconnection attempts reached');
      return;
    }

    setTimeout(() => {
      console.log(`Reconnecting (attempt ${attempt})...`);
      this.connect(config).catch(() => {
        this.reconnect(config, attempt + 1);
      });
    }, 1000 * attempt);
  }

  disconnect() {
    if (this.ws) {
      this.ws.close();
      this.ws = null;
    }
  }
}
```

## 4. 数据流设计

### 4.1 状态管理（Pinia Store）

```typescript
// stores/editor.ts
export const useEditorStore = defineStore('editor', () => {
  const project = ref<Project | null>(null);
  const currentTool = ref<EditorTool>('select');
  const zoom = ref(1);
  const pan = ref({ x: 0, y: 0 });
  const selectedComponentIds = ref<string[]>([]);

  // Getters
  const selectedComponents = computed(() => {
    if (!project.value) return [];
    return project.value.components.filter(c =>
      selectedComponentIds.value.includes(c.id)
    );
  });

  // Actions
  function addComponent(component: Component) {
    if (!project.value) return;
    project.value.components.push(component);
  }

  function updateComponent(id: string, updates: Partial<Component>) {
    if (!project.value) return;
    const comp = project.value.components.find(c => c.id === id);
    if (comp) {
      Object.assign(comp, updates);
    }
  }

  function deleteComponent(id: string) {
    if (!project.value) return;
    const index = project.value.components.findIndex(c => c.id === id);
    if (index !== -1) {
      project.value.components.splice(index, 1);
    }
  }

  return {
    project,
    currentTool,
    zoom,
    pan,
    selectedComponentIds,
    selectedComponents,
    addComponent,
    updateComponent,
    deleteComponent,
  };
});
```

### 4.2 组件通信流程

```
用户操作（拖拽组件）
     ↓
ComponentLibPanel 触发 dragstart 事件
     ↓
CanvasView 监听 drop 事件
     ↓
调用 EditorController.addComponent()
     ↓
EditorController 调用 ComponentSystem.create()
     ↓
更新 Pinia Store (editorStore.addComponent)
     ↓
Store 变更触发 CanvasView 重新渲染
     ↓
RenderEngine.markDirty() → render()
```

## 5. 关键技术实现

### 5.1 高DPI屏幕适配

```typescript
function setupCanvas(canvas: HTMLCanvasElement) {
  const dpr = window.devicePixelRatio || 1;
  const rect = canvas.getBoundingClientRect();

  // 设置Canvas实际像素
  canvas.width = rect.width * dpr;
  canvas.height = rect.height * dpr;

  // 设置CSS尺寸
  canvas.style.width = `${rect.width}px`;
  canvas.style.height = `${rect.height}px`;

  // 缩放上下文
  const ctx = canvas.getContext('2d')!;
  ctx.scale(dpr, dpr);

  return ctx;
}
```

### 5.2 导出PNG图片

```typescript
function exportToPNG(canvas: HTMLCanvasElement, scale = 2): Promise<Blob> {
  return new Promise((resolve, reject) => {
    // 创建临时Canvas
    const tempCanvas = document.createElement('canvas');
    tempCanvas.width = canvas.width * scale;
    tempCanvas.height = canvas.height * scale;

    const tempCtx = tempCanvas.getContext('2d')!;
    tempCtx.scale(scale, scale);

    // 重绘到临时Canvas
    tempCtx.drawImage(canvas, 0, 0);

    // 转换为Blob
    tempCanvas.toBlob((blob) => {
      if (blob) {
        resolve(blob);
      } else {
        reject(new Error('Failed to export canvas'));
      }
    }, 'image/png');
  });
}
```

### 5.3 网格吸附

```typescript
function snapToGrid(value: number, gridSize: number): number {
  return Math.round(value / gridSize) * gridSize;
}

function snapPointToGrid(point: Point, gridSize: number): Point {
  return {
    x: snapToGrid(point.x, gridSize),
    y: snapToGrid(point.y, gridSize),
  };
}
```

### 5.4 对齐辅助线

```typescript
class AlignmentGuide {
  private guides: { type: 'horizontal' | 'vertical'; position: number }[] = [];

  calculateGuides(movingComponent: Component, allComponents: Component[]) {
    this.guides = [];
    const threshold = 5;  // 吸附阈值

    const movingBounds = this.getComponentBounds(movingComponent);

    allComponents.forEach(comp => {
      if (comp.id === movingComponent.id) return;

      const bounds = this.getComponentBounds(comp);

      // 检查左边缘对齐
      if (Math.abs(movingBounds.x - bounds.x) < threshold) {
        this.guides.push({ type: 'vertical', position: bounds.x });
        movingComponent.position.x = bounds.x;
      }

      // 检查中心对齐
      const movingCenterX = movingBounds.x + movingBounds.width / 2;
      const centerX = bounds.x + bounds.width / 2;
      if (Math.abs(movingCenterX - centerX) < threshold) {
        this.guides.push({ type: 'vertical', position: centerX });
        movingComponent.position.x = centerX - movingBounds.width / 2;
      }

      // 类似检查右边缘、顶部、底部...
    });
  }

  render(ctx: CanvasRenderingContext2D) {
    ctx.save();
    ctx.strokeStyle = '#ff0000';
    ctx.lineWidth = 1;
    ctx.setLineDash([5, 5]);

    this.guides.forEach(guide => {
      if (guide.type === 'vertical') {
        ctx.beginPath();
        ctx.moveTo(guide.position, 0);
        ctx.lineTo(guide.position, ctx.canvas.height);
        ctx.stroke();
      } else {
        ctx.beginPath();
        ctx.moveTo(0, guide.position);
        ctx.lineTo(ctx.canvas.width, guide.position);
        ctx.stroke();
      }
    });

    ctx.restore();
  }
}
```

## 6. 性能优化策略

### 6.1 渲染优化
1. **脏矩形**: 只重绘变化区域
2. **视口裁剪**: 只渲染可见组件
3. **离屏Canvas**: 复杂组件预渲染
4. **层级缓存**: 静态图层缓存为图片
5. **LOD**: 缩小时简化细节

### 6.2 数据更新优化
1. **防抖/节流**: 数据频繁更新时限制刷新频率
2. **批量更新**: 合并多个数据点的更新
3. **虚拟化**: 大量组件时只渲染可见部分

### 6.3 内存优化
1. **对象池**: 复用临时对象（Point, Rect等）
2. **弱引用**: 缓存使用WeakMap
3. **及时清理**: 删除组件时清理事件监听器

### 6.4 代码分割
```typescript
// 动态导入组件定义
const componentModules = {
  fan: () => import('./components/FanComponent'),
  pump: () => import('./components/PumpComponent'),
  // ...
};

async function loadComponent(type: string) {
  const module = await componentModules[type]();
  return module.default;
}
```

## 7. 测试策略

### 7.1 单元测试
- 工具函数测试（几何计算、颜色转换等）
- 数据模型测试（组件创建、属性更新）
- 命令模式测试（撤销/重做逻辑）

### 7.2 集成测试
- 渲染引擎测试（Canvas绘制正确性）
- 事件系统测试（命中测试准确性）
- 数据绑定测试（数据更新流程）

### 7.3 端到端测试
- 完整操作流程测试（创建工程 → 添加组件 → 保存加载）
- 性能测试（大量组件渲染帧率）

### 7.4 测试工具
- Vitest（单元测试框架）
- @vue/test-utils（Vue组件测试）
- Playwright（E2E测试）

## 8. 部署方案

### 8.1 构建优化
```typescript
// vite.config.ts
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          'vendor': ['vue', 'pinia'],
          'ui': ['element-plus'],
          'core': ['./src/core/RenderEngine', './src/core/ComponentSystem'],
        },
      },
    },
    chunkSizeWarningLimit: 1000,
  },
  optimizeDeps: {
    include: ['vue', 'pinia', 'element-plus'],
  },
});
```

### 8.2 CDN部署
- 静态资源（组件图标、图片）部署到CDN
- 组件定义按需加载

### 8.3 浏览器缓存
- Service Worker缓存核心资源
- 组件库缓存到IndexedDB

## 9. 扩展性设计

### 9.1 插件系统
```typescript
interface Plugin {
  name: string;
  version: string;
  install(app: App, editor: EditorController): void;
}

class PluginManager {
  private plugins = new Map<string, Plugin>();

  register(plugin: Plugin) {
    this.plugins.set(plugin.name, plugin);
  }

  install(app: App, editor: EditorController) {
    this.plugins.forEach(plugin => {
      plugin.install(app, editor);
    });
  }
}

// 示例插件：自定义工具
const customToolPlugin: Plugin = {
  name: 'custom-tool',
  version: '1.0.0',
  install(app, editor) {
    // 注册自定义组件
    editor.componentRegistry.register({
      type: 'custom-gauge',
      category: '自定义',
      name: '仪表盘',
      // ...
    });

    // 注册自定义工具栏按钮
    editor.toolbar.addButton({
      icon: 'custom-icon',
      tooltip: '自定义工具',
      handler: () => {
        // ...
      },
    });
  },
};
```

### 9.2 主题系统
```typescript
interface Theme {
  name: string;
  colors: {
    primary: string;
    background: string;
    grid: string;
    selectionBox: string;
  };
  componentStyles: Record<string, any>;
}

class ThemeManager {
  private currentTheme: Theme;

  applyTheme(theme: Theme) {
    this.currentTheme = theme;
    this.updateCanvasStyles();
  }
}
```

## 10. 安全性考虑

### 10.1 输入验证
- 工程文件加载时验证JSON Schema
- 用户输入的公式进行安全检查（禁止eval）
- 数据源URL白名单验证

### 10.2 XSS防护
- 文本内容使用Canvas绘制，避免innerHTML
- 数据源返回的HTML内容进行转义

### 10.3 数据源安全
- 支持HTTPS/WSS加密连接
- 支持Token认证
- 超时和错误处理

## 11. 总结

本设计文档提供了Vue3拓扑组态设计系统的完整技术方案，核心要点：

1. **架构**‍: 分层架构，职责清晰，易于维护
2. **渲染**‍: Canvas 2D + 脏矩形优化，高性能
3. **组件**‍: 注册机制 + 独立渲染函数，易扩展
4. **事件**‍: 自定义事件系统 + 命中测试
5. **数据**‍: 数据流引擎 + 适配器模式，支持多种协议
6. **动画**‍: RAF循环 + 组件动画状态
7. **历史**‍: 命令模式实现撤销/重做
8. **性能**‍: 多种优化策略，支持大规模组件

下一步可直接基于此设计文档进行实施。
