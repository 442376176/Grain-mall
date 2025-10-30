# Vue3拓扑组态设计系统 - 项目文档

## 📋 项目简介

Vue3拓扑组态设计系统是一个基于现代Web技术栈的工业组态编辑器，专为工业自动化、SCADA系统、智慧城市等场景设计。它提供了直观的拖拽式界面，支持实时数据展示、动态效果渲染、多协议数据源集成等功能。

### 核心特性

- 🎨 **可视化设计**: 拖拽式组件库，所见即所得的设计体验
- ⚡ **高性能渲染**: Canvas 2D渲染引擎，支持500+组件流畅渲染
- 📊 **实时数据**: WebSocket/HTTP/MQTT多协议数据源支持
- 🎬 **动态效果**: 旋转、闪烁、流动等多种动画效果
- 🔧 **丰富组件**: 20+工业设备组件（风机、泵、阀门、锅炉等）
- 📐 **精确布局**: 网格吸附、对齐辅助线、多层级管理
- ⏱️ **历史管理**: 30步撤销/重做，完整的编辑历史
- 💾 **工程管理**: JSON格式工程文件，支持导入/导出/PNG导出

## 🏗️ 技术架构

### 技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| Vue 3 | 3.4+ | 前端框架 (Composition API) |
| TypeScript | 5.0+ | 开发语言 (严格模式) |
| Canvas 2D | - | 主渲染引擎 |
| Pinia | 2.0+ | 状态管理 |
| Vite | 5.0+ | 构建工具 |
| Element Plus | - | UI组件库 |

### 系统架构

```
┌──────────────────────────────────────────┐
│            展示层 (Presentation)         │
│  Vue组件: 工具栏、画布、属性面板、组件库  │
└────────────┬─────────────────────────────┘
             │
┌────────────┴─────────────────────────────┐
│          应用层 (Application)            │
│  控制器: EditorController, ToolbarCtrl   │
└────────────┬─────────────────────────────┘
             │
┌────────────┴─────────────────────────────┐
│              核心层 (Core)               │
│  RenderEngine, ComponentSystem, Event    │
│  ConnectionManager, SelectionManager     │
│  HistoryManager, AnimationEngine         │
│  DataFlowEngine, LayerManager            │
└────────────┬─────────────────────────────┘
             │
┌────────────┴─────────────────────────────┐
│        基础设施层 (Infrastructure)       │
│  DataSourceAdapter, StorageManager       │
│  Utils (geometry, color, canvas, id)     │
└──────────────────────────────────────────┘
```

## 📁 项目文档

本项目包含以下文档：

### 1. [需求规格说明书](./REQUIREMENTS.md)

详细描述了系统的功能需求、验收标准、技术约束和数据模型。

**主要章节**:
- 功能需求（组件库、画布、连接线、属性面板、动效、图层、数据展示、工程管理、数据集成、工具栏、UI交互）
- 技术约束（技术栈、性能指标、浏览器兼容性、数据格式）
- 数据模型（Component, Connection, Layer, DataBinding, Project, DataSource）
- 非功能需求（可用性、可维护性、可扩展性、安全性）
- 成功标准（基础功能、高级功能、性能、用户体验）
- 边界和约束

### 2. [设计文档](./DESIGN.md)

描述了系统的技术架构、核心模块设计、数据流、性能优化策略。

**主要章节**:
- 设计目标与技术选型
- 系统架构（分层架构、模块职责）
- 核心模块设计：
  - 渲染引擎（脏矩形优化、视口裁剪）
  - 组件系统（工厂模式、锚点系统）
  - 连接线管理器（路径算法、动画）
  - 事件系统（命中测试、拖拽）
  - 选择管理器（框选、缩放、旋转）
  - 历史管理器（命令模式）
  - 动画引擎（RAF循环）
  - 数据流引擎（数据源适配器）
- 关键技术实现（高DPI适配、PNG导出、网格吸附、对齐辅助线）
- 性能优化策略
- 测试策略
- 部署方案
- 扩展性设计（插件系统、主题系统）

### 3. [实施任务清单](./TASKS.md)

提供了分阶段的实施计划和详细任务列表。

**任务优先级**:
- **P0 - 核心基础**（第1-2周）: 项目初始化、类型定义、基础设施、渲染引擎
- **P1 - 核心功能**（第3-5周）: 组件系统、连接线、事件、选择、图层、历史、动画
- **P2 - 应用层和展示**（第6-7周）: 数据流、Store、控制器、Vue组件
- **P3 - 高级功能**（第8-9周）: 数据卡片、导出、辅助线、组合、右键菜单
- **P4 - 测试和优化**（第10周）: 测试、性能优化
- **P5 - 发布准备**（第11周）: 文档、部署
- **P6 - 扩展功能**（后续迭代）: 插件、主题、多页面、3D

**预估工作量**: 10-13周（1-2人全职）

## 🚀 快速开始

### 环境要求

- Node.js 16+
- npm 8+ 或 pnpm 7+
- 现代浏览器（Chrome 90+, Firefox 88+, Edge 90+, Safari 14+）

### 安装和运行

```bash
# 1. 创建Vue3项目
npm create vite@latest vue3-topo-editor -- --template vue-ts

# 2. 进入项目目录
cd vue3-topo-editor

# 3. 安装依赖
npm install

# 4. 安装核心依赖
npm install pinia element-plus @element-plus/icons-vue

# 5. 安装开发依赖
npm install -D vitest @vue/test-utils happy-dom eslint prettier

# 6. 启动开发服务器
npm run dev
```

### 项目结构

```
vue3-topo-editor/
├── src/
│   ├── core/                    # 核心层
│   │   ├── RenderEngine.ts      # 渲染引擎
│   │   ├── ComponentRegistry.ts # 组件注册器
│   │   ├── ConnectionManager.ts # 连接线管理器
│   │   ├── EventSystem.ts       # 事件系统
│   │   ├── SelectionManager.ts  # 选择管理器
│   │   ├── LayerManager.ts      # 图层管理器
│   │   ├── HistoryManager.ts    # 历史管理器
│   │   ├── AnimationEngine.ts   # 动画引擎
│   │   ├── DataFlowEngine.ts    # 数据流引擎
│   │   ├── DragController.ts    # 拖拽控制器
│   │   ├── ResizeController.ts  # 缩放控制器
│   │   ├── AlignmentGuide.ts    # 对齐辅助线
│   │   ├── commands/            # 命令模式实现
│   │   │   ├── Command.ts
│   │   │   ├── MoveCommand.ts
│   │   │   ├── ResizeCommand.ts
│   │   │   └── ...
│   │   └── animations/          # 动画实现
│   │       ├── RotationAnimation.ts
│   │       ├── BlinkAnimation.ts
│   │       └── FlameAnimation.ts
│   ├── components/              # Vue组件
│   │   ├── definitions/         # 组件定义
│   │   │   ├── FanComponent.ts
│   │   │   ├── PumpComponent.ts
│   │   │   ├── ValveComponent.ts
│   │   │   ├── BoilerComponent.ts
│   │   │   └── ...
│   │   ├── ComponentLibPanel.vue
│   │   ├── CanvasView.vue
│   │   ├── PropertyPanel.vue
│   │   ├── Toolbar.vue
│   │   ├── LayerPanel.vue
│   │   ├── StatusBar.vue
│   │   └── ContextMenu.vue
│   ├── views/                   # 视图
│   │   └── EditorLayout.vue
│   ├── stores/                  # Pinia状态管理
│   │   ├── editor.ts
│   │   ├── dataSource.ts
│   │   └── layer.ts
│   ├── controllers/             # 控制器
│   │   ├── EditorController.ts
│   │   ├── ToolbarController.ts
│   │   └── DataBindingController.ts
│   ├── infrastructure/          # 基础设施
│   │   ├── StorageManager.ts
│   │   └── adapters/
│   │       ├── IDataSourceAdapter.ts
│   │       ├── WebSocketAdapter.ts
│   │       ├── HttpPollingAdapter.ts
│   │       └── MqttAdapter.ts
│   ├── types/                   # 类型定义
│   │   ├── models.ts
│   │   └── enums.ts
│   ├── utils/                   # 工具函数
│   │   ├── geometry.ts
│   │   ├── color.ts
│   │   ├── canvas.ts
│   │   └── id.ts
│   ├── App.vue
│   └── main.ts
├── tests/                       # 测试文件
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── public/                      # 静态资源
│   └── icons/                   # 组件图标
├── docs/                        # 文档
│   ├── REQUIREMENTS.md
│   ├── DESIGN.md
│   ├── TASKS.md
│   └── README.md
├── .eslintrc.js
├── .prettierrc
├── tsconfig.json
├── vite.config.ts
├── vitest.config.ts
└── package.json
```

## 🎯 核心概念

### 1. 组件系统

组件采用**工厂模式**注册和实例化：

```typescript
// 定义组件
const fanComponent: ComponentDefinition = {
  type: 'fan',
  category: '风机类',
  name: '轴流风机',
  defaultSize: { width: 80, height: 80 },
  render(ctx, props) {
    // Canvas绘制逻辑
  },
  anchors: [
    { id: 'left', position: { x: 0, y: 0.5 }, direction: 'left' },
    { id: 'right', position: { x: 1, y: 0.5 }, direction: 'right' },
  ],
};

// 注册组件
componentRegistry.register(fanComponent);

// 创建实例
const instance = componentRegistry.create('fan', {
  position: { x: 100, y: 100 },
});
```

### 2. 渲染优化

使用**脏矩形（Dirty Rectangle）**算法提升性能：

```typescript
// 标记需要重绘的区域
renderEngine.markDirty({ x: 100, y: 100, width: 80, height: 80 });

// 只重绘脏区域
renderEngine.render(); // 自动合并脏区域并优化渲染
```

### 3. 事件系统

Canvas没有原生DOM事件，需要自己实现命中测试：

```typescript
// 命中测试
const hitComponent = eventSystem.hitTest({ x: mouseX, y: mouseY });

// 事件监听
eventSystem.on('component:mousedown', ({ component, point }) => {
  selectionManager.select(component);
});
```

### 4. 历史管理

使用**命令模式**实现撤销/重做：

```typescript
// 创建命令
const command = new MoveCommand(component, oldPos, newPos);

// 执行并记录
historyManager.push(command);

// 撤销
historyManager.undo();

// 重做
historyManager.redo();
```

### 5. 数据绑定

组件可以绑定实时数据源：

```typescript
// 连接数据源
const dataSource = await dataFlowEngine.connectDataSource({
  type: 'websocket',
  url: 'ws://localhost:8080',
});

// 绑定组件数据
dataFlowEngine.bindComponentData(componentId, {
  dataPointId: 'sensor1.temperature',
  propertyPath: 'customProps.value',
  transform: {
    formula: 'value * 1.8 + 32', // 摄氏度转华氏度
  },
  threshold: {
    min: 0,
    max: 100,
    warningAction: 'changeColor',
  },
});
```

## 📊 性能指标

| 指标 | 目标值 | 说明 |
|------|--------|------|
| 100个组件渲染帧率 | ≥30 FPS | 常规项目 |
| 500个组件渲染帧率 | ≥15 FPS | 大型项目 |
| 拖拽响应延迟 | <50ms | 流畅交互 |
| 画布缩放重绘时间 | <100ms | 快速响应 |
| 数据更新延迟 | <200ms | 实时性 |
| 1000组件工程加载 | <3s | 工程启动 |

## 🔧 开发指南

### 添加新组件

1. 在 `src/components/definitions/` 创建组件文件：

```typescript
// MyComponent.ts
import { ComponentDefinition } from '@/types/models';

export const myComponent: ComponentDefinition = {
  type: 'my-component',
  category: '自定义',
  name: '我的组件',
  icon: '/icons/my-component.svg',
  defaultSize: { width: 100, height: 100 },
  render(ctx, props) {
    // Canvas绘制逻辑
    ctx.fillStyle = '#0066ff';
    ctx.fillRect(0, 0, props.size.width, props.size.height);
  },
};
```

2. 在 `main.ts` 中注册组件：

```typescript
import { myComponent } from './components/definitions/MyComponent';

componentRegistry.register(myComponent);
```

### 编写测试

```typescript
// tests/unit/geometry.test.ts
import { describe, it, expect } from 'vitest';
import { isPointInRect } from '@/utils/geometry';

describe('geometry utils', () => {
  it('should detect point in rectangle', () => {
    const rect = { x: 0, y: 0, width: 100, height: 100 };
    expect(isPointInRect({ x: 50, y: 50 }, rect)).toBe(true);
    expect(isPointInRect({ x: 150, y: 50 }, rect)).toBe(false);
  });
});
```

### 性能优化建议

1. **减少重绘**: 使用 `markDirty()` 而不是全画布重绘
2. **离屏Canvas**: 复杂组件预渲染到离屏Canvas
3. **视口裁剪**: 只渲染可见组件
4. **防抖节流**: 数据更新使用防抖/节流
5. **对象池**: 复用临时对象（Point, Rect等）

## 📖 使用示例

### 创建简单工程

```typescript
// 1. 初始化编辑器
const editor = new EditorController(canvasElement);
editor.init();

// 2. 添加风机组件
const fan = editor.addComponent('fan', { x: 100, y: 100 });

// 3. 添加泵组件
const pump = editor.addComponent('pump', { x: 300, y: 100 });

// 4. 创建连接线
editor.createConnection(fan.id, pump.id, {
  type: 'polyline',
  style: { color: '#0066ff', width: 2 },
});

// 5. 保存工程
const json = editor.saveProject();
localStorage.setItem('project', json);

// 6. 加载工程
const loadedJson = localStorage.getItem('project');
editor.loadProject(loadedJson);
```

### 数据绑定示例

```typescript
// 1. 配置WebSocket数据源
const dataSource = await editor.connectDataSource({
  type: 'websocket',
  name: '主数据源',
  url: 'ws://192.168.1.100:8080/data',
});

// 2. 绑定风机转速
editor.bindComponentData(fan.id, {
  dataPointId: 'fan1.rpm',
  propertyPath: 'animation.params.rpm',
  transform: {
    formula: 'value / 60', // 转换为RPS
  },
});

// 3. 绑定状态颜色
editor.bindComponentData(fan.id, {
  dataPointId: 'fan1.status',
  propertyPath: 'style.fillColor',
  transform: {
    mapping: [
      { value: 'running', result: '#00ff00' },
      { value: 'stopped', result: '#666666' },
      { value: 'fault', result: '#ff0000' },
    ],
  },
});
```

## 🧪 测试

```bash
# 运行单元测试
npm run test:unit

# 运行集成测试
npm run test:integration

# 运行E2E测试
npm run test:e2e

# 测试覆盖率
npm run test:coverage
```

## 📦 构建和部署

```bash
# 开发构建
npm run dev

# 生产构建
npm run build

# 预览生产构建
npm run preview

# 类型检查
npm run type-check

# 代码检查
npm run lint

# 代码格式化
npm run format
```

## 🤝 贡献指南

1. Fork 本项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

### 代码规范

- 遵循 TypeScript 严格模式
- 使用 ESLint + Prettier 格式化代码
- 编写单元测试（覆盖率≥60%）
- 遵循组件命名规范
- 添加JSDoc注释

## 📄 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情。

## 🙏 致谢

本项目的设计灵感来自于：
- [Fabric.js](http://fabricjs.com/) - Canvas对象模型
- [Konva.js](https://konvajs.org/) - 2D绘图库
- [Excalidraw](https://excalidraw.com/) - 手绘风格画板
- [tldraw](https://tldraw.com/) - 无限画布
- [Figma](https://figma.com/) - 设计工具

## 📞 联系方式

- 项目地址: https://github.com/your-org/vue3-topo-editor
- 问题反馈: https://github.com/your-org/vue3-topo-editor/issues
- 文档: https://your-org.github.io/vue3-topo-editor

## 🗺️ 路线图

### v1.0 (当前版本)
- [x] 基础编辑功能
- [x] 组件库（20+组件）
- [x] Canvas渲染引擎
- [x] 撤销/重做
- [x] 工程保存/加载

### v1.1 (计划中)
- [ ] WebSocket数据源
- [ ] 实时数据展示
- [ ] 动画系统
- [ ] 数据绑定

### v1.2 (计划中)
- [ ] 插件系统
- [ ] 主题系统
- [ ] 多页面工程
- [ ] 协作编辑

### v2.0 (未来)
- [ ] 3D组件（WebGL）
- [ ] AI辅助设计
- [ ] 云端协作
- [ ] 移动端支持

---

**注意**: 本项目目前处于规格设计阶段，上述文档和代码示例仅为设计方案。实际实施时需要按照 TASKS.md 中的任务清单逐步完成。
