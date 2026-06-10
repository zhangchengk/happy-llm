# Happy-LLM — Agent 开发说明

## 项目概览

Happy-LLM 是 Datawhale 开源的 **LLM 系统性教程**，包含 Markdown 章节、Docsify 在线阅读站点，以及各章节独立的 Python 代码实验。这不是单一可部署应用，而是按章节组织的教学仓库。

## Cursor Cloud specific instructions

### 服务与入口

| 服务 | 用途 | 启动命令 | 端口 |
|------|------|----------|------|
| Docsify 文档站 | 在线阅读教程 | `cd docs && python3 -m http.server 3000` | 3000 |
| Chapter2 Transformer | 验证 PyTorch 环境 | `cd docs/chapter2/code && /workspace/.venv/bin/python transformer.py` | — |

其他章节（训练、RAG、Agent）需要额外依赖与外部资源，见下方说明。

### Python 环境

- 根目录使用 `.venv` 虚拟环境；激活：`source /workspace/.venv/bin/activate`
- 各章节有独立的 `requirements.txt`，无根级 lockfile
- 基础演示已安装 `docs/chapter2/code/requirements.txt`（PyTorch、Transformers 等）
- 若 `python3 -m venv` 失败，需系统包 `python3.12-venv`（一次性，不在 update 脚本中）

### 按章节运行其他实验

| 章节 | 目录 | 额外要求 |
|------|------|----------|
| Ch5 搭建大模型 | `docs/chapter5/code/` | GPU、ModelScope 模型下载 |
| Ch6 训练实践 | `docs/chapter6/code/` | 多 GPU、DeepSpeed |
| Ch7 RAG | `docs/chapter7/RAG/` | `OPENAI_API_KEY`（SiliconFlow）、`./data/` 文档 |
| Ch7 Agent | `docs/chapter7/Agent/` | API Key；Web UI：`streamlit run web_demo.py` |

### 注意事项

- 文档站依赖 jsDelivr CDN，需外网访问
- `transformer.py` 首次运行会从 HuggingFace 下载 `bert-base-chinese`
- 仓库无统一 lint/test 命令；验证环境以文档站 HTTP 200 + Transformer 脚本成功输出为准
- 训练类章节建议在具备 CUDA GPU 的机器上运行
