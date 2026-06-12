# RAG

一个基于 OpenAI 的 RAG（检索增强生成）项目。

## 简介

本项目使用 Python + OpenAI API 构建，目标是实现一个简单的 RAG 系统，让 AI 能够基于你的私有文档进行问答。

## 技术栈

- Python 3.12
- [OpenAI API](https://platform.openai.com/)
- [uv](https://github.com/astral-sh/uv) 包管理器
- [python-dotenv](https://pypi.org/project/python-dotenv/) 环境变量管理

## 快速开始

### 1. 克隆项目

```bash
git clone https://github.com/你的用户名/rag.git
cd rag
```

### 2. 安装依赖

```bash
uv sync
```

### 3. 配置环境变量

创建 `.env` 文件，填入你的 OpenAI API Key：

```
OPENAI_API_KEY=sk-xxxx
```

### 4. 运行

```bash
uv run main.py
```

## 项目结构

```
rag/
├── main.py          # 主程序入口
├── pyproject.toml   # 项目配置和依赖
├── uv.lock          # 依赖锁定文件
├── .python-version  # Python 版本
├── .gitignore       # Git 忽略规则
└── README.md        # 项目说明
```

## 参与贡献

欢迎提交 Issue 和 Pull Request！

1. Fork 本仓库
2. 创建你的分支：`git checkout -b feature/xxx`
3. 提交你的修改：`git commit -m '添加xxx功能'`
4. 推送到你的分支：`git push origin feature/xxx`
5. 提交 Pull Request

## 提交 Bug

如果遇到问题，请在 [Issues](../../issues) 中提交，尽量包含：

- 问题描述
- 复现步骤
- 错误信息截图

## 开源协议

本项目使用 [MIT License](LICENSE) 开源。
