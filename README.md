# Vue 3 风格指南 · 中文速查 Skill

> 把 Vue.js 官方风格指南浓缩成「速查 + 完整规则」双文件，并重点标注 **Vue 2 → Vue 3 的迁移差异**。
> 可作为 [Claude Code](https://docs.claude.com/en/docs/claude-code) 的 Skill 加载，也可以当作普通文档阅读。

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Vue](https://img.shields.io/badge/Vue-3.x-42b883.svg)
![Language](https://img.shields.io/badge/Lang-中文-red.svg)

---

## 这是什么

整理自 [Vue.js 官方风格指南](https://vuejs.org/style-guide/)（英文官方站，MIT 许可）的**中文速查手册**，目标是：

- 写 / 审 Vue 3 组件代码时，能**快速翻到**该遵循的规则；
- 从 Vue 2 迁移时，一眼看清**哪些规则变了、哪些被移除**；
- 每条规则都给出 `<script setup>`（组合式 API，推荐）与 Options API **双轨代码示例**（反例 / 好例子）。

> ⚠️ 本仓库**非 Vue.js 官方维护**，不代表 Vue 团队。官方原文自身标注 “outdated and needs to be reviewed”，**若有疑问一律以官方最新文档为准**。

---

## ✨ 亮点

- **四级优先级清晰**：A 必要 / B 强烈推荐 / C 推荐 / D 谨慎使用，一眼看出「违反了会怎样」。
- **Vue 3 精简说明**：标注了 Vue 3 较 Vue 2 **移除**的规则（如「data 必须是函数」「私有 property `$_` 前缀」「v-if/v-else 加 key」）。
- **迁移杀手锏**：`v-if` 与 `v-for` 优先级在 Vue 3 中**反转**且同元素会**直接报错**——这是从 Vue 2 过来最容易踩的坑。
- **双轨示例**：组合式 API 与 Options API 对照，迁移期友好。
- **Pinia 取代 Vuex**：全局状态部分已更新为官方推荐的 Pinia 写法。

---

## ⚡ Vue 2 → Vue 3 关键差异（迁移必看）

| 变化点 | Vue 2 | Vue 3 |
|--------|-------|-------|
| 组件 `data` / 私有 property 规则 | A 级强制 | ❌ 已移除 |
| `v-if` 与 `v-for` 优先级 | `v-for` 高 | ⚠️ **`v-if` 高（反转），同元素报错** |
| `v-if`/`v-else` 加 key | D 级建议 | ❌ 已移除 |
| 全局状态管理 | Vuex | ➡️ **Pinia**（Vuex 进入维护模式） |
| 生命周期 | `beforeDestroy` / `destroyed` | `beforeUnmount` / `unmounted` |
| 过滤器 `filters` | 支持 | ❌ 已移除（用计算属性 / 方法替代） |
| 全局注册 | `Vue.component(...)` | `app.component(...)`（`createApp`） |

完整表格与每条规则的代码示例见 [`vue3-rules.md`](./vue3-rules.md)。

---

## 📖 内容概览

| 优先级 | 含义 | 违反后果 |
|--------|------|----------|
| **A 必要** | 规避错误，必须遵守 | 报错 / 反模式 |
| **B 强烈推荐** | 改善可读性与开发体验 | 代码仍可运行，但可读性差 |
| **C 推荐** | 在多个等价方案中保持一致 | 仅一致性问题 |
| **D 谨慎使用** | 有潜在风险，需警钟 | 可能导致维护困难或 bug |

**A 必要（5 条）**：组件名多词 · Prop 详细 · `v-for` 加 `:key` · 避免 `v-if`+`v-for` · 样式作用域
**B 强烈推荐**：命名规范（PascalCase / `Base`·`The`·耦合前缀 / 完整词 / Prop camelCase）· 模板简洁 · 指令缩写统一
**C 推荐**：组件选项顺序（含 `setup`/`emits`/`expose`）· attribute 顺序 · SFC 元素顺序一致
**D 谨慎**：scoped 用类选择器 · prop + event 通信 · 全局状态用 Pinia

---

## 🚀 如何使用

### 方式一：作为 Claude Code Skill（推荐）

本仓库的 `SKILL.md` 已按 Claude Code Skill 规范编写（带 YAML frontmatter）。两种安装方式：

**A. 直接用 Skill 文件**

将 `SKILL.md` 与 `vue3-rules.md` 放到你的 Claude Code skills 目录：

```
.claude/skills/vue3-style-guide/
├── SKILL.md
└── vue3-rules.md
```

之后在 Claude Code 中写或审查 Vue 3 组件代码时，它会自动按需触发。

**B. 作为项目级依赖引用**

在你自己的项目里把本仓库作为子目录或引用，让团队共享同一套规范。

### 方式二：当作普通文档阅读

直接打开这两个文件即可：

- [`SKILL.md`](./SKILL.md) —— 速查版（四级规则 + 迁移差异 + 常见错误）
- [`vue3-rules.md`](./vue3-rules.md) —— 完整规则（带反例 / 好例子双轨代码）

---

## 📁 项目结构

```
vue3-style-guide/
├── SKILL.md         # 速查手册（Skill 主文件，含 frontmatter）
├── vue3-rules.md    # 完整规则 + 双轨代码示例
├── LICENSE          # MIT License 全文
├── ATTRIBUTION.md   # 来源与许可声明（Vue 官方文档署名）
└── README.md        # 本文件
```

---

## 📜 来源与许可

- **内容来源**：[Vue.js 官方风格指南](https://vuejs.org/style-guide/)（英文官方文档站）
- **源文档许可**：[MIT License](https://github.com/vuejs/docs/blob/main/LICENSE)
- **本仓库许可**：MIT，全文见 [`LICENSE`](./LICENSE)；来源署名见 [`ATTRIBUTION.md`](./ATTRIBUTION.md)

Vue.js 文档内容为 MIT 许可，本仓库为其二次整理与中文翻译，以 MIT 许可自由使用与再分发，但**必须保留来源声明**（见 [`ATTRIBUTION.md`](./ATTRIBUTION.md)）。

---

## ⚠️ 免责声明

- 本仓库**非 Vue.js 官方维护**，不代表 Vue 团队。
- 目标框架：**Vue 3.x**。
- Vue 官方已将该风格指南标注为 “outdated and needs to be reviewed”。
- 规则会随 Vue 版本演进，**若有任何疑问，一律以官方最新文档为准**。

---

## 🤝 贡献

欢迎通过 Issue / PR 补充规则、修正翻译或更新与最新 Vue 版本的差异。

如果这个仓库对你有帮助，欢迎点个 ⭐ Star，谢谢！
