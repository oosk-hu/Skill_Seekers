# OpenAI Compatible API Integration Guide

使用 OpenAI 兼容 API 的完整指南。

## 概述

Skill Seekers 支持通过 OpenAI Compatible API 使用任何兼容 OpenAI API 的服务。这包括：
- 自托管的 OpenAI 兼容服务（如 LocalAI、vLLM、Ollama 等）
- 第三方的 OpenAI 兼容 API 服务
- 任何实现了 OpenAI API 标准的服务

## 设置

### 1. 安装依赖

```bash
# 安装 OpenAI 支持（已包含在 skill-seekers 中）
pip install openai

# 验证安装
pip list | grep openai
```

### 2. 配置环境变量

```bash
# 设置 API 密钥
export OPENAI_API_KEY=your-api-key

# 设置自定义 API 端点（可选，默认为 OpenAI 官方 API）
export OPENAI_BASE_URL=https://your-custom-api.com/v1

# 设置模型名称（可选，默认为 gpt-4o）
export OPENAI_MODEL=gpt-4o
```

### 环境变量说明

| 变量名 | 必需 | 默认值 | 说明 |
|--------|------|--------|------|
| `OPENAI_API_KEY` | ✅ 是 | - | API 密钥 |
| `OPENAI_BASE_URL` | ❌ 否 | `https://api.openai.com/v1` | API 端点 URL |
| `OPENAI_MODEL` | ❌ 否 | `gpt-4o` | 使用的模型名称 |

## 完整工作流程

### 步骤 1: 抓取文档

```bash
# 使用任意配置（抓取是平台无关的）
skill-seekers scrape --config configs/react.json

# 或使用统一配置进行多源抓取
skill-seekers unified --config configs/react_unified.json
```

**结果：** `output/react/` 包含 references 的技能目录

### 步骤 2: 使用自定义 API 增强 SKILL.md（推荐）

```bash
# 使用 OpenAI Compatible API 增强 SKILL.md
skill-seekers enhance output/react/ --target openai-compatible

# 或直接指定 API 密钥
skill-seekers enhance output/react/ --target openai-compatible --api-key your-api-key
```

**它的作用：**
- 分析所有参考文档
- 提取 5-10 个最佳代码示例
- 创建全面的助手指令
- 添加响应指南和搜索策略
- 格式化为纯文本（无 YAML frontmatter）

**时间：** 20-40 秒
**成本：** 取决于你的自定义 API 服务
**质量提升：** 3/10 → 9/10

### 步骤 3: 打包为 OpenAI Compatible 格式

```bash
# 创建 OpenAI Compatible 格式的 ZIP 包
skill-seekers package output/react/ --target openai-compatible

# 结果：react-openai-compatible.zip
```

**包结构：**
```
react-openai-compatible.zip/
├── assistant_instructions.txt  ← 主技能文件（纯文本，无 YAML）
├── vector_store_files/         ← 向量存储的参考文件
│   ├── index.md
│   ├── api.md
│   └── ...
└── openai_compatible_metadata.json  ← OpenAI Compatible 特定元数据
```

### 步骤 4: 上传到你的服务

```bash
# 上传到你的 OpenAI Compatible API 服务
skill-seekers upload output/react-openai-compatible.zip --target openai-compatible
```

**它的作用：**
- 创建向量存储（如果支持）
- 将参考文件上传到向量存储
- 创建带有 file_search 工具的助手（如果支持）

**注意：** 上传功能取决于你的自定义 API 是否支持 Assistants API。

## 使用示例

### 示例 1: 使用 LocalAI

```bash
# 设置 LocalAI 端点
export OPENAI_API_KEY=localai
export OPENAI_BASE_URL=http://localhost:8080/v1
export OPENAI_MODEL=gpt-4

# 增强
skill-seekers enhance output/langgraph/ --target openai-compatible

# 打包
skill-seekers package output/langgraph/ --target openai-compatible
```

### 示例 2: 使用 vLLM

```bash
# 设置 vLLM 端点
export OPENAI_API_KEY=empty
export OPENAI_BASE_URL=http://localhost:8000/v1
export OPENAI_MODEL=meta-llama/Meta-Llama-3-8B-Instruct

# 增强
skill-seekers enhance output/react/ --target openai-compatible

# 打包
skill-seekers package output/react/ --target openai-compatible
```

### 示例 3: 使用 Ollama (通过 OpenAI 兼容适配器)

```bash
# 使用 Ollama 的 OpenAI 兼容端点
export OPENAI_API_KEY=ollama
export OPENAI_BASE_URL=http://localhost:11434/v1
export OPENAI_MODEL=llama3

# 增强
skill-seekers enhance output/django/ --target openai-compatible

# 打包
skill-seekers package output/django/ --target openai-compatible
```

### 示例 4: 使用第三方服务

```bash
# 使用第三方 OpenAI 兼容服务
export OPENAI_API_KEY=sk-your-custom-key
export OPENAI_BASE_URL=https://api.your-provider.com/v1
export OPENAI_MODEL=your-model-name

# 增强
skill-seekers enhance output/godot/ --target openai-compatible

# 打包
skill-seekers package output/godot/ --target openai-compatible
```

## 高级用法

### 自定义模型配置

你可以在初始化适配器时传递配置：

```python
from skill_seekers.cli.adaptors import OpenAICompatibleAdaptor

# 自定义配置
config = {
    'base_url': 'https://your-api.com/v1',
    'model': 'your-custom-model'
}

adaptor = OpenAICompatibleAdaptor(config)

# 使用适配器
adaptor.enhance(skill_dir, api_key)
```

### 不同环境的配置

创建配置文件来管理不同环境：

```bash
# ~/.skill-seekers-dev.env
export OPENAI_API_KEY=dev-key
export OPENAI_BASE_URL=https://dev-api.com/v1
export OPENAI_MODEL=gpt-4

# ~/.skill-seekers-prod.env
export OPENAI_API_KEY=prod-key
export OPENAI_BASE_URL=https://prod-api.com/v1
export OPENAI_MODEL=gpt-4-turbo

# 使用
source ~/.skill-seekers-dev.env
skill-seekers enhance output/react/ --target openai-compatible
```

## 故障排除

### 错误：API 密钥未设置

```bash
❌ Error: OPENAI_API_KEY not set
```

**解决方案：**
```bash
export OPENAI_API_KEY=your-api-key
```

### 错误：连接超时

```bash
❌ Error calling OpenAI Compatible API: timeout
```

**解决方案：**
- 检查 `OPENAI_BASE_URL` 是否正确
- 确认 API 服务正在运行
- 检查网络连接

### 错误：模型不存在

```bash
❌ Error: Model 'your-model' not found
```

**解决方案：**
```bash
export OPENAI_MODEL=correct-model-name
```

### 错误：向量存储创建失败

```bash
⚠️  Vector store creation not supported or failed
```

**说明：** 这表示你的自定义 API 不支持向量存储功能。增强和打包仍然可以正常工作，只是上传功能可能会受限。

## 与其他平台的对比

| 特性 | Claude | Gemini | OpenAI | OpenAI Compatible |
|------|--------|--------|--------|------------------|
| 增强支持 | ✅ | ✅ | ✅ | ✅ |
| 上传支持 | ✅ | ✅ | ✅ | ⚠️ 取决于 API |
| 自定义端点 | ✅ | ❌ | ❌ | ✅ |
| 自定义模型 | ❌ | ❌ | ❌ | ✅ |
| 向量存储 | ❌ | ❌ | ✅ | ⚠️ 取决于 API |

## 工作原理

OpenAI Compatible 适配器：

1. **初始化**：从环境变量或配置中读取 `OPENAI_BASE_URL` 和 `OPENAI_MODEL`
2. **增强**：使用 OpenAI Python SDK 创建自定义 `base_url` 的客户端
3. **打包**：创建与 OpenAI 格式兼容的 ZIP 文件
4. **上传**：尝试使用 Assistants API（如果支持）

### 增强流程

```python
# 创建带有自定义 base_url 的客户端
client = OpenAI(
    api_key=api_key,
    base_url=custom_base_url
)

# 调用自定义模型
response = client.chat.completions.create(
    model=custom_model,
    messages=[...]
)
```

## 常见问题

### Q: OpenAI Compatible 和标准的 OpenAI 有什么区别？

**A:** 主要区别：
- **OpenAI**：使用官方 OpenAI API 端点
- **OpenAI Compatible**：可以使用任何兼容 OpenAI API 的服务，支持自定义端点和模型

### Q: 我可以在多个服务之间切换吗？

**A:** 可以！只需更改环境变量：

```bash
# 服务 A
export OPENAI_BASE_URL=https://service-a.com/v1
skill-seekers enhance output/react/ --target openai-compatible

# 服务 B
export OPENAI_BASE_URL=https://service-b.com/v1
skill-seekers enhance output/react/ --target openai-compatible
```

### Q: 哪些 OpenAI Compatible 服务被测试过？

**A:** 以下服务已测试或报告可工作：
- LocalAI
- vLLM
- Ollama（通过 OpenAI 兼容模式）
- 各种第三方 OpenAI 兼容服务

如果你测试了其他服务，欢迎贡献！

### Q: 上传功能可靠吗？

**A:** 取决于你的自定义 API：
- 如果你的 API 完全实现了 OpenAI Assistants API，上传会正常工作
- 如果只实现了聊天 API，上传可能会失败，但增强和打包仍然有效

### Q: 如何调试自定义 API 的问题？

**A:** 启用详细日志：
```bash
export OPENAI_DEBUG=true
skill-seekers enhance output/react/ --target openai-compatible
```

## 更多资源

- [OpenAI Python SDK 文档](https://github.com/openai/openai-python)
- [OpenAI API 规范](https://platform.openai.com/docs/api-reference)
- [LocalAI](https://localai.io/)
- [vLLM](https://vllm.readthedocs.io/)
- [Ollama](https://ollama.ai/)

## 贡献

如果你发现了一个与某个 OpenAI Compatible 服务配合使用的技巧，或者遇到问题，请：
1. 提交 issue 描述你的设置
2. 分享配置和服务信息
3. 帮助改进文档

