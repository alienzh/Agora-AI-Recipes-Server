# Agora AI Recipes Server

中文 | [English](README.md)

Agora 对话式 AI 引擎服务器端示例代码集合。

## 📖 项目简介

本项目提供了多个服务器端示例代码，展示如何为 Agora 对话式 AI 引擎实现各种自定义功能，包括音频模态、视觉模态、RAG、自定义 LLM 等。

## 📁 项目结构

```
Agora-AI-Recipes-Server/
├── server-audio-modalities/    # 音频模态 LLM 示例
├── server-avatar/              # 虚拟形象示例
├── server-custom-llm/          # 自定义 LLM 示例
├── server-interrupt/           # 中断处理示例
├── server-python-lite/         # Agent 启动脚本
├── server-rag/                 # RAG（检索增强生成）示例
└── server-vision/              # 视觉模态示例
```

## 📚 模块说明

### server-audio-modalities
音频模态 LLM 示例，展示如何实现音频模态的自定义大语言模型服务。

**主要功能**：
- 音频模态接口实现
- 流式音频传输
- 文本转录和音频数据块响应

**文档**：[server-audio-modalities/README-CN.md](server-audio-modalities/README-CN.md)

### server-avatar
虚拟形象示例，展示如何集成虚拟形象功能。

**文档**：[server-avatar/README-CN.md](server-avatar/README-CN.md)

### server-custom-llm
自定义 LLM 示例，展示如何实现自定义的大语言模型服务。

**文档**：[server-custom-llm/README-CN.md](server-custom-llm/README-CN.md)

### server-interrupt
中断处理示例，展示如何实现 Agent 的中断功能。

**主要功能**：
- AIVAD（AI Voice Activity Detection）中断
- 关键词中断

**文档**：[server-interrupt/README-CN.md](server-interrupt/README-CN.md)

### server-python-lite
轻量级 Agent 启动脚本，用于快速测试和体验 Agora 对话式 AI Agent。

**主要功能**：
- 启动和停止 Agent
- 自动生成 Token
- 环境变量配置

**文档**：[server-python-lite/README-CN.md](server-python-lite/README-CN.md)

### server-rag
RAG（检索增强生成）示例，展示如何实现知识库检索和增强生成功能。

**主要功能**：
- 知识库管理
- 向量检索
- 上下文增强

**文档**：[server-rag/README-CN.md](server-rag/README-CN.md)

### server-vision
视觉模态示例，展示如何实现视觉模态的自定义大语言模型服务。

**文档**：[server-vision/README-CN.md](server-vision/README-CN.md)

## 🔗 相关资源

- 📖 [Agora 对话式 AI 引擎文档](https://doc.agora.io/doc/convoai/restful/landing-page)
- 🧩 [Agora SDK 示例](https://github.com/AgoraIO)
- 👥 [Agora 开发者社区](https://github.com/AgoraIO-Community)
- 💬 [Stack Overflow](https://stackoverflow.com/questions/tagged/agora.io)

## 💡 反馈

如果您对示例项目有任何问题或建议，欢迎提交 issue。

## 📜 许可证

本项目采用 MIT 许可证。

