# RuleForge Rules 文件生成规约

## 核心原则

每条 Rule 必须包含四个要素：

1. **CONTEXT** — 什么场景下触发这条规则
2. **DO** — AI 应该怎么做（含代码示例）
3. **DON'T** — AI 绝对不能做什么（含反例）
4. **WHY** — 为什么这么做（让 AI 理解意图，不只是机械遵守）

## 格式适配规则

### .cursorrules 格式
- 纯 markdown
- 每条规则用 `## Rule N:` 标题
- 代码块用对应语言标记
- 开头声明项目元信息（tech stack, conventions）

### .cursor/rules/*.mdc 格式
- 使用 frontmatter 声明 description 和 globs
- 每个文件聚焦一个主题领域
- 格式：
  ```
  ---
  description: <规则描述>
  globs: <适用文件 glob pattern>
  ---
  <规则内容>
  ```

### CLAUDE.md 格式
- 纯 markdown
- 开头声明项目元信息（tech stack, conventions）
- 规则用 bullet list，更紧凑
- 可以更长更详细（Claude 上下文窗口更大）

### copilot-instructions.md 格式
- 放在 `.github/copilot-instructions.md`
- 更简洁，每条规则不超过 3-5 行
- Copilot 的 instructions 权重较弱，需要更强的措辞

### codex.md 格式
- 类似 CLAUDE.md 结构
- 需要额外声明沙箱环境约束
- 开头明确声明技术栈和约定

## 质量标准
- 每条规则的代码示例必须语法正确、可运行
- DO/DON'T 要有鲜明对比
- WHY 要解释技术原因，不是重复 DO 的内容
- 规则之间不能有矛盾
- 每个技术栈 15-20 条规则
