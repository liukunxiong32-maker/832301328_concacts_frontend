# 通讯录管理系统 - 前端

这是一个基于 Vue 3 + Vite 的通讯录管理系统前端应用。

## 技术栈

- **Vue 3**: 渐进式 JavaScript 框架
- **Vite**: 下一代前端构建工具
- **Axios**: HTTP 客户端
- **Composition API**: Vue 3 组合式 API

## 项目结构

```
StudentID_contacts_frontend/
├── src/
│   ├── App.vue            # 主应用组件
│   ├── main.js            # 应用入口文件
│   └── style.css          # 全局样式
├── index.html             # HTML 模板
├── vite.config.js         # Vite 配置文件
├── package.json           # 项目配置文件
├── README.md              # 项目说明文档
└── codestyle.md           # 代码规范文档
```

## 安装依赖

```bash
npm install
```

## 运行项目

```bash
# 开发模式
npm run dev

# 构建生产版本
npm run build

# 预览生产版本
npm run preview
```

开发服务器将在 `http://localhost:5173` 启动。

## 功能特性

### 1. 添加联系人
- 填写姓名、电话（必填）
- 可选填写邮箱、地址
- 数据提交到后端数据库

### 2. 修改联系人
- 点击"编辑"按钮
- 从后端数据库重新读取最新数据（不使用缓存）
- 修改后提交更新

### 3. 删除联系人
- 点击"删除"按钮
- 确认后从数据库删除
- 自动刷新列表

### 4. 查看联系人列表
- 卡片式展示所有联系人
- 显示姓名、电话、邮箱、地址
- 响应式布局，自适应不同屏幕

## 界面设计

### 颜色方案
- 主色调：紫色渐变 (#667eea - #764ba2)
- 成功色：绿色 (#28a745)
- 危险色：红色 (#dc3545)
- 中性色：灰色 (#6c757d)

### 布局特点
- 响应式网格布局
- 卡片式设计
- 渐变背景
- 悬停动画效果

## API 调用

所有 API 请求通过 Axios 发送到后端：

```javascript
// 获取所有联系人
GET /api/contacts

// 获取单个联系人
GET /api/contacts/:id

// 添加联系人
POST /api/contacts

// 更新联系人
PUT /api/contacts/:id

// 删除联系人
DELETE /api/contacts/:id
```

## 开发说明

### 代理配置
在 `vite.config.js` 中配置了开发代理：
```javascript
proxy: {
  '/api': {
    target: 'http://localhost:5000',
    changeOrigin: true
  }
}
```

这样前端可以直接请求 `/api/contacts`，Vite 会自动代理到 `http://localhost:5000/api/contacts`。

### 响应式数据
使用 Vue 3 Composition API 的 `ref` 创建响应式数据：
```javascript
const contacts = ref([])
const formData = ref({ name: '', phone: '', email: '', address: '' })
```

### 生命周期
使用 `onMounted` 钩子在组件挂载时加载数据：
```javascript
onMounted(() => {
  loadContacts()
})
```

## 浏览器兼容性

- Chrome (最新版)
- Firefox (最新版)
- Safari (最新版)
- Edge (最新版)

## 注意事项

1. 确保后端服务已启动（http://localhost:5000）
2. 修改联系人时会从后端重新读取数据，确保数据一致性
3. 所有表单都有基本的验证（必填项检查）
4. 删除操作会弹出确认对话框

## 构建部署

```bash
# 构建生产版本
npm run build

# 构建产物在 dist 目录
# 可以部署到任何静态文件服务器
```

## 参考资料

- [Vue 3 官方文档](https://cn.vuejs.org/)
- [Vite 官方文档](https://cn.vitejs.dev/)
- [Axios 文档](https://axios-http.com/)

