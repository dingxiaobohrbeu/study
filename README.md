# 学习相关的内容

## 开发工具和开发模式相关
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
2. GSD https://github.com/gsd-build/get-shit-done  --复杂项目
3. OpenSpec https://github.com/Fission-AI/OpenSpec   --存量项目更合适
4. spec-kit https://github.com/github/spec-kit   --新项目更合适
优秀实践：Superpowers+OpenSpec
可以定期从git上寻找stars最多的工具学习
### 编程工具
可以多个编程工具混合使用，例如有些编程工具和模型做架构设计、有些编码、有些搞前端。
#### 国产的字节trae、国际版本的可以选更多模型
支持solo模式，自定义角色等，安装sdd等相关工具结合使用
https://www.trae.cn/
#### claude code
业界最强工具，学习资料多、掌握相关技能
#### Cursor
相对较强

## AI开发学习相关
### RAG相关
RAG是基础，AI应用开发中需要大量使用rag来检索知识
文档分块（chunking）、向量化（embedding models）。
向量数据库：Chroma, Qdrant, Milvus, Pinecone 等。
检索融合策略（如混合检索、重排序 rerank）
### 大模型相关
掌握业界相关的模型，目前主流的模型glm5、minmax27、gpt5等，熟悉每个模型的特点，强项
了解多模态模型、非多模态模型的区别，编程模型、非编程模型
掌握大模型相关的标准协议，openapi协议
掌握基础的知识：system prompt、few-shot、function calling / tool use
### Agent开发相关
理解 ReAct、Plan-and-execute、Multi-agent 架构、**harnes架构**
主流框架：LangChain, LlamaIndex,  Dify、deerflow等，目前开发主要是使用langgraph（原生开发）、**deerflow**（harnes框架）
掌握mcp协议、skill协议、记忆、上下文压缩、规划等关键的模块，harnes架构的关键元素
### AI评估
评估与可观测性，知道如何评估 AI 应用：准确率、召回、端到端成功率、延迟、Token 成本等。
特别是输入token、输出token，并发量、换算成卡、相关的关系
基本可观测性：日志、追踪（如 LangSmith, LangFuse），我们使用的是longfuse
### python编程
掌握基本的python编程，大概的一些类库，如fastmcp、fastapi框架，这两个最常用的
### AI workflow开发
可以直接使用字节在线提供的coze平台拖拉拽，掌握业务真正落地时用的workflow来实现的助手
新的模式就是采用deerflow、hermes这种框架+skill+mcp实现的业务应用落地
### 实战场景举例
#### AI辅助风险的识别
1. 用户通过聊天创建询问xx项目的风险情况
2. 该信息agent拿到之后，调用风险识别的skill进行处理
3. 风险识别的skill会先进行获取项目相关的基本数据，通过调用mcp来直接获取项目的基本数据
4. skill加载风险识别的规则，让大模型进行判断
5. 判断了风险之后，汇总判断结果，并用户希望的形式输出
6. 本skill能力固化之后，就可以通过hermes或者deerflow等框架实现定时执行、也可以和其他skill组合执行，如识别完风险之后邮件发给我，则会有agent来规划调用两个skill来完成，或者skill+发邮件mcp来完成。
#### 数据获取
常规的数据获取只要提供mcp给agent即可，agent会自动调用

## 个人超级助手相关
### openclaw 
超级个人助手，安全问题较多，需要做好安全
https://github.com/openclaw/openclaw
### hermes 
安全相关更好，可以自我学习
https://github.com/NousResearch/hermes-agent

### 个人技能要求
1. 掌握skill的安装、新建
2. git上有大量优秀的skill可以直接一句话下载安装部署
3. 掌握工具的使用，极大提升个人效率
### 实战场景
1. 自媒体行业的自动化，日常的拍照、剪辑、写文章、发帖全流程自动化
2. 资讯获取自动化，每日从git等相关网站获取最新的自己关注的开源软件等，掌握第一手信息
3. 处理个人电脑信息等

