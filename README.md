# 学习相关的内容

## 开发模式相关
### SDD模式
SDD = Spec-Driven Development，规约驱动开发 / 规范先行开发
需求 → 写 Spec（接口 / 逻辑 / 边界 / 规则）→ AI / 人工生成代码 → 对齐 Spec → 测试验收
### Vibe 模式
Vibe 模式（即兴、快）
先有想法 → 自然语言描述 → AI 生成代码 → 跑起来 → 反复对话改到满意
焦点：做出什么样（意图），不是怎么做（实现）
口号：Prompt → Paste → Pray（提示→粘贴→祈祷能跑）
### 实战说明
1. 零散小需求、bug修复等，几十行、多则百行代码，采用vibe模式
2. 大颗粒需求、几百几千行代码的复杂需求，采用SDD模式
3. 如果更大规模的复杂需求，可以可虑采用GSD等更加复杂的模式

### 实战工具
1. Superpowers https://github.com/obra/superpowers
2. GSD https://github.com/gsd-build/get-shit-done
3. OpenSpec https://github.com/Fission-AI/OpenSpec
