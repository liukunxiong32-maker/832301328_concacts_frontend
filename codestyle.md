# Vue.js 代码规范

本项目遵循 **Vue.js 官方风格指南** 和 **JavaScript Standard Style**。

**规范来源**: 
- [Vue.js 官方风格指南](https://cn.vuejs.org/style-guide/)
- [JavaScript Standard Style](https://standardjs.com/)
- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)

## 1. Vue 组件规范

### 1.1 组件命名
- 单文件组件文件名使用 PascalCase 或 kebab-case
- 组件名应该始终是多个单词

```javascript
// 推荐
App.vue
ContactList.vue
contact-list.vue

// 不推荐
Contact.vue
```

### 1.2 组件选项顺序
```vue
<script setup>
// 1. 导入
import { ref, onMounted } from 'vue'
import axios from 'axios'

// 2. 常量定义
const API_BASE = '/api/contacts'

// 3. 响应式数据
const contacts = ref([])

// 4. 计算属性
// const computedValue = computed(() => ...)

// 5. 方法
const loadContacts = async () => {}

// 6. 生命周期钩子
onMounted(() => {})
</script>
```

### 1.3 模板规范
```vue
<template>
  <!-- 使用 kebab-case 命名自定义组件 -->
  <my-component />
  
  <!-- 使用 v-bind 简写 -->
  <input :value="value" />
  
  <!-- 使用 v-on 简写 -->
  <button @click="handleClick">点击</button>
  
  <!-- 指令缩写保持一致 -->
  <div :class="className" @click="handleClick" />
</template>
```

## 2. JavaScript 规范

### 2.1 变量声明
```javascript
// 推荐：使用 const 和 let
const API_BASE = '/api/contacts'
let count = 0

// 不推荐：使用 var
var count = 0
```

### 2.2 命名规范
```javascript
// 变量和函数：camelCase
const userName = 'John'
function getUserName() {}

// 常量：UPPER_CASE
const MAX_COUNT = 100
const API_BASE_URL = 'http://localhost:5000'

// 类名：PascalCase
class UserManager {}

// 私有变量：下划线前缀
const _privateVar = 'private'
```

### 2.3 函数
```javascript
// 推荐：箭头函数
const add = (a, b) => a + b

// 推荐：async/await
const fetchData = async () => {
  try {
    const response = await axios.get('/api/data')
    return response.data
  } catch (error) {
    console.error(error)
  }
}

// 不推荐：回调地狱
getData(function(data) {
  processData(data, function(result) {
    // ...
  })
})
```

### 2.4 对象和数组
```javascript
// 推荐：使用扩展运算符
const newObj = { ...oldObj, newProp: 'value' }
const newArr = [...oldArr, newItem]

// 推荐：解构赋值
const { name, phone } = contact
const [first, second] = array
```

## 3. Vue 3 Composition API 规范

### 3.1 响应式数据
```javascript
import { ref, reactive } from 'vue'

// 基本类型使用 ref
const count = ref(0)
const name = ref('')

// 对象使用 reactive 或 ref
const formData = ref({
  name: '',
  phone: ''
})

// 或
const formData = reactive({
  name: '',
  phone: ''
})
```

### 3.2 计算属性
```javascript
import { computed } from 'vue'

const fullName = computed(() => {
  return `${firstName.value} ${lastName.value}`
})
```

### 3.3 侦听器
```javascript
import { watch } from 'vue'

watch(count, (newValue, oldValue) => {
  console.log(`count changed from ${oldValue} to ${newValue}`)
})
```

## 4. CSS 规范

### 4.1 类命名
- 使用 kebab-case
- 语义化命名

```css
/* 推荐 */
.contact-card {}
.btn-primary {}
.form-group {}

/* 不推荐 */
.contactCard {}
.button1 {}
.fg {}
```

### 4.2 选择器
```css
/* 推荐：使用类选择器 */
.contact-card {
  padding: 20px;
}

/* 避免：过度嵌套 */
.app .container .list .item .title {
  /* 不推荐 */
}
```

### 4.3 scoped 样式
```vue
<style scoped>
/* 组件样式使用 scoped 避免污染全局 */
.contact-card {
  background: white;
}
</style>
```

## 5. 代码格式

### 5.1 缩进
- 使用 2 个空格缩进（Vue/JavaScript 标准）

### 5.2 分号
- 语句末尾可以省略分号（遵循 Standard Style）

### 5.3 引号
- 优先使用单引号
- 模板字符串使用反引号

```javascript
const name = 'John'
const message = `Hello, ${name}!`
```

### 5.4 空格
```javascript
// 推荐
if (condition) {
  doSomething()
}

function add(a, b) {
  return a + b
}

// 不推荐
if(condition){
  doSomething()
}
```

## 6. 最佳实践

### 6.1 组件通信
- Props down, Events up
- 使用 provide/inject 进行跨层级通信

### 6.2 性能优化
- 使用 v-show 代替频繁切换的 v-if
- 列表渲染使用唯一 key
- 大列表使用虚拟滚动

### 6.3 错误处理
```javascript
try {
  await apiCall()
} catch (error) {
  console.error('Error:', error)
  // 用户友好的错误提示
  alert('操作失败，请重试')
}
```

## 参考资料

- [Vue.js 官方风格指南](https://cn.vuejs.org/style-guide/)
- [JavaScript Standard Style](https://standardjs.com/)
- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- [Vue 3 Composition API 文档](https://cn.vuejs.org/guide/extras/composition-api-faq.html)

