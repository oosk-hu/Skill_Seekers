# OpenAI Compatible API 快速开始

## 安装

```bash
# 重新安装以获取新命令
pip install -e .
```

## 基本使用

### 方法 1: 使用 `skill-seekers-enhance-api` 命令

```bash
# 设置环境变量
export OPENAI_API_KEY=your-api-key
export OPENAI_BASE_URL=https://your-custom-api.com/v1
export OPENAI_MODEL=gpt-4o

# 增强 SKILL.md
skill-seekers-enhance-api output/langgraph/ --target openai-compatible
```

### 方法 2: 使用 `skill-seekers` 统一命令

```bash
# 设置环境变量
export OPENAI_API_KEY=your-api-key
export OPENAI_BASE_URL=https://your-custom-api.com/v1
export OPENAI_MODEL=gpt-4o

# 增强 SKILL.md
skill-seekers enhance-api output/langgraph/ --target openai-compatible
```

### 方法 3: 直接运行 Python 脚本（不需要安装）

```bash
# 设置环境变量
export OPENAI_API_KEY=your-api-key
export OPENAI_BASE_URL=https://your-custom-api.com/v1
export OPENAI_MODEL=gpt-4o

# 直接运行
python src/skill_seekers/cli/enhance_skill.py output/langgraph/ --target openai-compatible
```

## 打包和上传

```bash
# 打包
skill-seekers package output/langgraph/ --target openai-compatible

# 上传（如果你的 API 支持）
skill-seekers upload output/langgraph-openai-compatible.zip --target openai-compatible
```

## 环境变量说明

| 变量名 | 必需 | 默认值 | 说明 |
|--------|------|--------|------|
| `OPENAI_API_KEY` | ✅ 是 | - | API 密钥 |
| `OPENAI_BASE_URL` | ❌ 否 | `https://api.openai.com/v1` | API 端点 URL |
| `OPENAI_MODEL` | ❌ 否 | `gpt-4o` | 使用的模型名称 |

## 支持的平台

`enhance-api` 和 `enhance-api` 命令支持以下平台：

- `claude` - Anthropic Claude（默认）
- `gemini` - Google Gemini
- `openai` - OpenAI 官方 API
- `openai-compatible` - 任何 OpenAI 兼容的 API

## 常见 OpenAI Compatible 服务

### LocalAI

```bash
export OPENAI_API_KEY=localai
export OPENAI_BASE_URL=http://localhost:8080/v1
export OPENAI_MODEL=gpt-4

skill-seekers-enhance-api output/react/ --target openai-compatible
```

### vLLM

```bash
export OPENAI_API_KEY=empty
export OPENAI_BASE_URL=http://localhost:8000/v1
export OPENAI_MODEL=meta-llama/Meta-Llama-3-8B-Instruct

skill-seekers-enhance-api output/react/ --target openai-compatible
```

### Ollama

```bash
export OPENAI_API_KEY=ollama
export OPENAI_BASE_URL=http://localhost:11434/v1
export OPENAI_MODEL=llama3

skill-seekers-enhance-api output/react/ --target openai-compatible
```

## 注意事项

1. **anthropic 包现在按需导入** - 只有在使用 `--target claude` 时才需要安装 anthropic 包
2. **openai 包必须安装** - 使用 `openai` 或 `openai-compatible` 时需要
3. **google-generativeai 包** - 使用 `gemini` 时需要

## 安装依赖

```bash
# 安装 OpenAI 支持
pip install openai

# 安装 Gemini 支持
pip install google-generativeai

# 安装 Claude 支持
pip install anthropic

# 或安装所有 LLM 支持
pip install skill-seekers[all-llms]
```

