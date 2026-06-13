---
name: vue3-style-guide
description: Use when writing or reviewing Vue 3 component code — naming components, defining props with defineProps, using v-for with :key, combining v-if with v-for, scoped styles, <script setup>, Pinia state, or migrating from Vue 2. Covers .vue SFC files.
---

# Vue 3 风格指南速查

## ⚠️ 来源与时效性（必读）

- 整理自 **Vue.js 官方风格指南**（英文站，MIT 许可）。本 skill **非官方维护**。
- 来源：https://vuejs.org/style-guide/ （A/B/C/D 四级规则页面）
- 目标框架：**Vue 3.x**
- 最后核对：2026-06-13
- ⚠️ 官方原文自身标注 “outdated and needs to be reviewed”。**若有疑问以官方为准。**
- 完整规则与代码示例（反例 / 好例子）→ 见 [vue3-rules.md](./vue3-rules.md)

## Overview

官方 Vue 特有代码风格指南，用于规避错误与反模式。规则分 A（必要）/ B（强烈推荐）/ C（推荐）/ D（谨慎使用）四级。Vue 3 较 Vue 2 **精简了** A 类（去掉「data 必须是函数」「私有 property `$_` 前缀」）和 D 类（去掉「v-if/v-else 加 key」，全局状态改为推荐 Pinia）。

## When to Use

- 写或审查 Vue 3 组件代码（命名、prop、`v-for` / `v-if`、scoped 样式）
- 用 `<script setup>` / Pinia
- 从 Vue 2 迁移、对照旧写法
- 不确定某写法是否符合规范时

## 速查：A 必要（5 条）

| 规则 | 要点 |
|------|------|
| 组件名多词 | 多单词，避免与 HTML 冲突（根 `App` 除外） |
| Prop 详细 | 至少指定 type，最好 required + validator |
| v-for 加 key | 始终 `:key` |
| 避免 v-if + v-for | Vue 3 中 v-if 优先级**高于** v-for，同元素会**报错**；用计算属性或 `<template v-for>` 包裹 |
| 样式作用域 | scoped / CSS Modules / BEM（组件库优先用 class 策略） |

## 速查：B 强烈推荐

**命名**：每个组件单文件；SFC 文件名 PascalCase 或 kebab-case；基础组件前缀 `Base`/`App`/`V`；单例组件 `The` 前缀；紧耦合子组件用父名前缀（`TodoListItem`）；组件名高级别词在前（`SearchButtonClear`）；用完整单词。

**Prop**：声明用 camelCase；SFC/JSX kebab 或 camelCase **二选一必须统一**；DOM 模板用 kebab-case。

**模板**：只放简单表达式（复杂逻辑移入 computed）；复杂 computed 拆成简单的；多属性换行；指令缩写 `:`/`@`/`#` 要么全用要么不用；SFC/JSX 自闭合，DOM 模板不可。

## 速查：C 推荐

- 组件选项顺序（Vue 3 含 `setup`/`emits`/`expose`/`compilerOptions`，生命周期 `beforeUnmount`/`unmounted`）
- 元素 attribute 顺序：`is` → `v-for` → 条件 → `ref`/`key` → `v-model` → 其它 → `v-on` → 内容
- 选项间空行；SFC 顶级元素 `<script>`/`<template>`/`<style>` 顺序一致

## 速查：D 谨慎（2 条）

- scoped 里避免元素选择器（用类选择器）
- 父子通信用 prop + 事件，不用 `this.$parent` / 变更 prop

## ⚡ 与 Vue 2 关键差异（迁移必看）

| 点 | Vue 2 | Vue 3 |
|----|-------|-------|
| 组件 data / 私有 property 规则 | A 级强制 | 已移除 |
| v-if 与 v-for 优先级 | v-for 高 | **v-if 高（反转），同元素报错** |
| v-if/v-else 加 key | D 级建议 | 已移除 |
| 全局状态 | Vuex | **Pinia** |
| 生命周期 | beforeDestroy / destroyed | beforeUnmount / unmounted |
| filters | 支持 | 已移除（用 computed/方法） |
| 全局注册 | `Vue.component` | `app.component`（`createApp`） |

## Common Mistakes

- ❌ `v-if` 和 `v-for` 同元素 → Vue 3 直接报错（与 Vue 2 相反）
- ❌ 用 `beforeDestroy`/`destroyed` → Vue 3 是 `beforeUnmount`/`unmounted`
- ❌ 全局状态用 Vuex / `this.$root` → Vue 3 推荐 Pinia
- ❌ SFC 模板里混用 `greeting-text` 和 `greetingText` → Vue 3 二选一必须统一
- ❌ scoped 里写 `button {}` → 用 `.btn-close {}` 类选择器

## 完整规则与代码

详细反例 / 好例子（`<script setup>` + Options API 双轨）→ [vue3-rules.md](./vue3-rules.md)
