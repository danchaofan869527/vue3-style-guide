# Vue 3 风格指南完整规则

> 本文件是 `vue3-style-guide` skill 的**完整规则副文件**，按需加载。主文件见 [SKILL.md](./SKILL.md)。
>
> 来源：Vue.js 官方风格指南（英文）——
> - A 必要：https://vuejs.org/style-guide/rules-essential
> - B 强烈推荐：https://vuejs.org/style-guide/rules-strongly-recommended.html
> - C 推荐：https://vuejs.org/style-guide/rules-recommended.html
> - D 谨慎使用：https://vuejs.org/style-guide/rules-use-with-caution.html
>
> ⚠️ 官方备注：Vue 3 风格指南标注为 “outdated and needs to be reviewed”，但仍为权威参考。
> 注：Vue 3 中文站（cn.vuejs.org）**未提供**风格指南，以下为英文版规则的中文整理。
>
> 代码示例同时给出 **`<script setup>`（组合式 API，推荐）** 与 **Options API** 两种风格。

---

## 与 Vue 2 的关键差异（先看这里）

| 变化点 | Vue 2 | Vue 3 |
|--------|-------|-------|
| **组件 data** | 规则 A 强制「data 必须是函数」 | ❌ 规则**已移除**（组合式 API 用 `ref`/`reactive`） |
| **私有 property 名** | 规则 A 强制 `$_` 前缀 | ❌ 规则**已移除**（`<script setup>` 天然模块级私有） |
| **`v-if` 与 `v-for` 优先级** | `v-for` 高于 `v-if` | ⚠️ **反转**：`v-if` 高于 `v-for`，同元素使用会**直接报错** |
| **`v-if/v-else` 用 key** | 规则 D 建议 | ❌ 规则**已移除**（Vue 3 默认处理更好） |
| **全局状态管理** | 规则 D 推荐 Vuex | ➡️ 推荐 **Pinia**（Vuex 已进入维护模式） |
| **Prop 在 SFC 模板中** | 强制 kebab-case | SFC/JSX 中 kebab 或 camelCase **皆可**（保持一致即可） |
| **生命周期** | `beforeDestroy` / `destroyed` | `beforeUnmount` / `unmounted` |
| **过滤器 filters** | 支持 | ❌ 已移除（用计算属性/方法替代） |
| **全局注册** | `Vue.component(...)` | `app.component(...)`（`createApp`） |

---

## 规则归类

| 优先级 | 含义 | 违反后果 |
|--------|------|----------|
| **A 必要** | 规避错误，必须遵守 | 报错 / 反模式 |
| **B 强烈推荐** | 改善可读性与开发体验 | 代码仍可运行，但可读性差 |
| **C 推荐** | 在多个等价方案中保持一致 | 仅一致性问题 |
| **D 谨慎使用** | 有潜在风险，需警钟 | 可能导致维护困难或 bug |

---

## 优先级 A：必要的（规避错误）

> Vue 3 精简为 **5 条**（移除了「data 是函数」「私有 property 名」两条）。

### 1. 组件名为多个单词
组件名应始终是多单词，避免与 HTML 元素冲突（根组件 `App` 及 Vue 内置组件除外）。

```html
<!-- ❌ 反例 -->
<Item />
<!-- ✅ 好例子 -->
<TodoItem />
```

### 2. Prop 定义尽量详细
至少指定类型，最好包含 `type`、`required`、`validator`。

```html
<script setup>
// ✅ <script setup> 写法
const props = defineProps({
  status: {
    type: String,
    required: true,
    validator: (value) =>
      ['syncing', 'synced', 'version-conflict', 'error'].includes(value),
  },
})
</script>
```

```ts
// ✅ 基于类型的声明（推荐，配合 TS）
const props = defineProps<{
  status: 'syncing' | 'synced' | 'version-conflict' | 'error'
}>()
```

```js
// ✅ Options API
export default {
  props: {
    status: { type: String, required: true },
  },
}
```

### 3. 为 v-for 设置键值
始终用 `key` 配合 `v-for`，维护组件状态、动画对象固化等。

```html
<!-- ✅ -->
<li v-for="todo in todos" :key="todo.id">{{ todo.text }}</li>
```

### 4. 避免 v-if 和 v-for 一起用
> ⚠️ **Vue 3 变化**：`v-if` 优先级**高于** `v-for`，同元素使用会因迭代变量尚未定义而**报错**。

**两种正确做法：**
- 用**计算属性**过滤列表；
- 或用 `<template v-for>` 包裹，把 `v-if` 放在内层 `<li>` 上。

```html
<script setup>
import { computed } from 'vue'
// ✅ 做法 1：计算属性过滤
const activeUsers = computed(() => users.value.filter((u) => u.isActive))
</script>

<!-- ✅ 遍历计算属性 -->
<ul>
  <li v-for="user in activeUsers" :key="user.id">{{ user.name }}</li>
</ul>
```

```html
<!-- ✅ 做法 2：<template> 包裹 -->
<ul>
  <template v-for="user in users" :key="user.id">
    <li v-if="user.isActive">{{ user.name }}</li>
  </template>
</ul>
```

### 5. 为组件样式设置作用域
除顶级 `App` 和布局组件外，所有组件都应有作用域（`scoped`、CSS Modules 或 BEM）。组件库更倾向用基于 class 的策略而非 `scoped`。

```html
<template>
  <button class="button button-close">×</button>
</template>

<!-- ✅ scoped -->
<style scoped>
.button { border: none; border-radius: 2px; }
.button-close { background-color: red; }
</style>
```

---

## 优先级 B：强烈推荐（增强可读性）

### 命名相关
| 规则 | 推荐 |
|------|------|
| 组件文件 | 每个组件单独成文件 |
| 单文件组件文件名 | 始终用 PascalCase 或 kebab-case |
| 基础组件名 | 统一前缀 `Base`/`App`/`V`（如 `BaseButton`） |
| 单例组件名 | 用 `The` 前缀（每个页面只用一次，如 `TheHeading`） |
| 紧密耦合组件 | 子组件以父组件名为前缀（`TodoListItem.vue`） |
| 组件名单词顺序 | 高级别词在前，描述性词在后（`SearchButtonClear`） |
| 完整单词 | 避免缩写，`StudentDashboardSettings` 而非 `SdSettings` |
| Prop 名 | 声明用 camelCase；**SFC/JSX 模板 kebab 或 camelCase 皆可（保持一致）**，DOM 模板用 kebab-case |

> Vue 3 全局自动注册基础组件可用 Vite 的 `import.meta.glob`：
> ```js
> const modules = import.meta.glob('./src/**/Base*.vue', { eager: true })
> for (const path in modules) {
>   const config = modules[path].default
>   const name = config.name || path.match(/Base[A-Z]\w+/)[0]
>   app.component(name, config)
> }
> ```

### 模板写法
- **自闭合组件**：SFC/字符串模板/JSX 中自闭合（`<MyComponent/>`）；DOM 模板中**不可**自闭合。
- **模板中组件名**：SFC/字符串模板用 PascalCase，DOM 模板用 kebab-case。
- **JS/JSX 组件名**：始终 PascalCase（仅用 `app.component` 全局注册的简单应用可用 kebab-case）。
- **多 attribute 元素**：每个 attribute 独占一行。
- **简单表达式**：模板只放简单表达式，复杂的移入计算属性/方法。
- **简单的计算属性**：拆分复杂计算属性为多个更简单的。
- **带引号的 attribute 值**：始终加引号。
- **指令缩写**：`:` `@` `#` 要么都用，要么都不用。

```html
<script setup>
import { computed, ref } from 'vue'
// ✅ 简单计算属性：拆分
const basePrice  = computed(() => manufactureCost.value / (1 - profitMargin.value))
const discount   = computed(() => basePrice.value * (discountPercent.value || 0))
const finalPrice = computed(() => basePrice.value - discount.value)
</script>
```

```js
// ✅ Options API
export default {
  computed: {
    basePrice()  { return this.manufactureCost / (1 - this.profitMargin) },
    discount()   { return this.basePrice * (this.discountPercent || 0) },
    finalPrice() { return this.basePrice - this.discount },
  },
}
```

---

## 优先级 C：推荐（最小化认知成本）

### 1. 组件/实例选项顺序（Vue 3 更新版）
推荐顺序（已移除 `filters`、`parent`、`model`、`delimiters`、`comments`、`renderError`，新增 `compilerOptions`、`provide/inject`、`emits`、`expose`、`setup`）：
1. **全局感知**：`name`
2. **模板编译选项**：`compilerOptions`
3. **模板依赖**：`components`、`directives`
4. **组合**：`extends`、`mixins`、`provide`/`inject`
5. **接口**：`inheritAttrs`、`props`、`emits`、`expose`
6. **组合式 API 入口**：`setup`
7. **本地状态**：`data`、`computed`
8. **事件**：`watch` + 生命周期钩子（按调用顺序）
   - `beforeCreate` → `created` → `beforeMount` → `mounted`
   - `beforeUpdate` → `updated` → `activated` → `deactivated`
   - `beforeUnmount` → `unmounted`（⚠️ 取代 Vue 2 的 `beforeDestroy`/`destroyed`）
   - `errorCaptured` → `renderTracked` → `renderTriggered` → `serverPrefetch`（仅 SSR）
9. **非响应式 property**：`methods`
10. **渲染**：`template`/`render`

### 2. 元素 attribute 顺序
1. **定义**：`is`
2. **列表渲染**：`v-for`
3. **条件渲染**：`v-if`、`v-else-if`、`v-else`、`v-show`、`v-cloak`
4. **渲染方式**：`v-pre`、`v-once`
5. **全局感知**：`id`
6. **唯一 attribute**：`ref`、`key`
7. **双向绑定**：`v-model`
8. **其它 attribute**（普通绑定/未绑定）
9. **事件**：`v-on`
10. **内容**：`v-html`、`v-text`

### 3. 选项中的空行
property 多时可在块之间加空行，提升可读性（Vim 等编辑器可快速导航）。

### 4. SFC 顶级元素顺序
`<script setup>`、`<template>`、`<style>` 顺序保持一致，`<style>` 放最后。

```html
<!-- ✅ -->
<script setup>/* ... */</script>
<template>...</template>
<style>/* ... */</style>
```

---

## 优先级 D：谨慎使用（有潜在危险）

> Vue 3 精简为 **2 条**（移除了「v-if/v-else 加 key」和「非 Flux 全局状态管理」——后者改为推荐 Pinia，见文末）。

### 1. 避免 scoped 中用元素选择器
`scoped` 样式中元素选择器（如 `button`）会编译为 `button[data-v-xxx]`，比类选择器（`.btn-close[data-v-xxx]`）慢，优先用类选择器。

### 2. 避免隐性父子通信
优先用 **prop + 事件**，而非 `this.$parent`、`getCurrentInstance().parent` 或变更 prop。理想数据流：**prop 向下，事件向上**。

```html
<!-- ❌ 反例：直接 v-model 修改 prop -->
<script setup>
defineProps({ todo: { type: Object, required: true } })
</script>
<template>
  <input v-model="todo.text" />
</template>
```

```html
<!-- ✅ 好例子：prop 向下，事件向上 -->
<script setup>
defineProps({ todo: { type: Object, required: true } })
const emit = defineEmits(['input'])
</script>
<template>
  <input
    :value="todo.text"
    @input="emit('input', $event.target.value)"
  />
</template>
```

---

## 补充：全局状态管理用 Pinia（取代 Vuex）

> Vue 2 风格指南 D 类曾要求「避免非 Flux 全局状态、用 Vuex」。Vue 3 中 **Pinia 是官方推荐**，Vuex 进入维护模式。

```js
// stores/todos.js —— Pinia store（组合式风格）
import { defineStore } from 'pinia'
import { ref } from 'vue'

export const useTodoStore = defineStore('todos', () => {
  const list = ref([])

  function removeTodo(todoId) {
    list.value = list.value.filter((t) => t.id !== todoId)
  }

  return { list, removeTodo }
})
```

```html
<!-- TodoItem.vue -->
<script setup>
import { useTodoStore } from '@/stores/todos'
const todos = useTodoStore()

defineProps({ todo: { type: Object, required: true } })
</script>

<template>
  <span>
    {{ todo.text }}
    <button @click="todos.removeTodo(todo.id)">×</button>
  </span>
</template>
```

---

## 速记口诀

- **A 必要（5 条）**：组件名多词、Prop 详细、v-for 加 key、v-if/v-for 不并存（用计算属性或 `<template>` 包裹）、样式作用域。
- **B 强烈推荐**：命名（PascalCase/前缀 `Base`/`The`/耦合前缀/完整词/Prop camelCase）、模板简洁、指令缩写统一。
- **C 推荐**：选项顺序（含 `setup`/`emits`/`expose`）、attribute 顺序、SFC 元素顺序一致。
- **D 谨慎**：scoped 用类选择器、prop+event 通信；全局状态用 **Pinia**。
- **迁移提醒**：`v-if` 优先级已反转为高于 `v-for`；生命周期用 `beforeUnmount`/`unmounted`；filters 已移除。
