# wxauto 增强版 - 智能微信机器人

## 项目说明

这是基于 [MarsZhanCZ/wxauto](https://github.com/MarsZhanCZ/wxauto) 项目的增强版本，新增了以下功能：

### 🚀 新增功能

#### 1. RAG 知识库集成 (`MyRepeaterNew_Agent.py`)
- 基于 FAISS 的向量检索
- 支持 Excel QA 对和文本文档
- 使用 LangChain Agent 架构
- 智能回复企业相关问题

#### 2. 双工具智能回复 (`MyRepeaterNew_AgentDouble.py`)
- **本地知识库搜索**: 企业内部信息查询
- **百度联网搜索**: 实时信息获取
- **智能工具选择**: AI 自动判断使用哪个工具
- **自然对话风格**: 适合微信聊天场景

#### 3. 增强的错误处理
- 自动异常恢复机制
- 连续错误保护
- 微信状态检查
- 详细的故障排除指南

### 📁 项目结构

```
wxauto-main/
├── wxauto/                          # 原 wxauto 库
├── MyRepeaterNew_Agent.py           # RAG 版本机器人
├── MyRepeaterNew_AgentDouble.py     # 双工具版本机器人（推荐）
├── README_AgentDouble.md            # 详细功能说明
├── TROUBLESHOOTING.md               # 故障排除指南
├── .env.example                     # 环境变量模板
├── raw_docs/                        # 知识库文档目录
└── requirements.txt                 # 依赖包列表
```

### 🛠️ 技术栈

- **微信自动化**: wxauto
- **AI 框架**: LangChain + LangGraph
- **向量检索**: FAISS + OpenAI Embeddings
- **大语言模型**: DeepSeek API
- **联网搜索**: 百度千帆 AI 搜索

### 📦 安装使用

1. **环境配置**
```bash
pip install -r requirements.txt
cp .env.example .env
# 编辑 .env 文件，填入你的 API 密钥
```

2. **运行机器人**
```bash
# 双工具版本（推荐）
python MyRepeaterNew_AgentDouble.py

# 可选参数
python MyRepeaterNew_AgentDouble.py --rebuild --debug --nickname "你的微信昵称"
```

### 🔧 配置说明

需要在 `.env` 文件中配置以下 API 密钥：

```bash
# DeepSeek API（必需）
DEEPSEEK_API_KEY=your_deepseek_api_key_here

# SiliconFlow Embedding API（必需）
SILICONFLOW_API_KEY=your_siliconflow_api_key_here

# 百度搜索 API（可选，用于联网搜索）
BAIDU_SEARCH_API_KEY=your_baidu_search_api_key_here
```

### 🎯 使用场景

- **企业客服机器人**: 自动回答常见问题
- **知识库助手**: 快速查询内部文档
- **信息聚合**: 结合内部知识和外部信息
- **智能问答**: 支持自然语言交互

### 📋 功能特性

#### 智能工具选择
- 企业相关问题 → 优先使用本地知识库
- 实时信息查询 → 自动联网搜索
- 日常闲聊 → 直接友好回复

#### 稳定性保障
- 自动异常恢复
- 连续错误保护
- 微信状态监控
- 详细错误日志

#### 用户体验
- 自然的聊天风格
- 快速响应（通常 < 3秒）
- 支持私聊和群聊@
- 无需特殊命令格式

### 🤝 贡献说明

本项目基于原 wxauto 项目开发，主要贡献：

1. **AI 集成**: 将传统的消息转发升级为智能问答
2. **多模态搜索**: 结合本地知识库和联网搜索
3. **企业级应用**: 针对企业场景优化的功能设计
4. **稳定性改进**: 增强的错误处理和恢复机制

### 📄 许可证

继承原项目许可证，新增功能部分遵循相同许可协议。

### 🙏 致谢

- 感谢 [MarsZhanCZ](https://github.com/MarsZhanCZ) 提供的优秀 wxauto 基础库
- 感谢 LangChain 社区提供的 AI 开发框架
- 感谢各 API 服务提供商的技术支持

---

## 与原项目的关系

这是一个基于 wxauto 的功能扩展项目，不是简单的 fork，而是在原有基础上构建的企业级应用解决方案。我们计划：

1. 先在独立仓库中完善功能
2. 整理通用性较强的改进
3. 向原项目提交有价值的 Pull Request
4. 保持与原项目的良好协作关系