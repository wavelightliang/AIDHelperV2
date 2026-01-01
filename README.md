# AIDHelperV2 – 本地工程知识库 + AI 问答助手（Windows）

## 1. 概览 Overview

AIDHelperV2 是一款面向工程师的 **本地部署工程知识库 + AI 问答助手**。  
它把规范、图集和内部技术文件收纳进本地知识库，在一台 Windows 电脑上实现：

- 秒级工程规范检索
- 结构化文档浏览
- 基于本地文档的可追溯 AI 问答（RAG）

AIDHelperV2 is a **local engineering knowledge base & AI assistant** for structural / geotechnical / building engineers.  
It runs as a Windows desktop app (local web UI) and provides:

- Fast full-text search over engineering codes and internal docs
- Structured document browsing
- RAG-style QA based on your local documents (with traceable sources)

> 本仓库仅提供安装包下载与产品说明，源码暂不公开。  
> This repo provides installers and documentation only; source code is not public.

---

## 2. 适用人群 & 场景 Target Users & Use Cases

- 结构 / 岩土 / 建筑 / 给排水 / 电气 / 暖通 等工程师  
- 技术负责人、校核人、审图工程师

典型场景 Examples:

- 在多本规范/图集中快速定位条文、条件说明或附录
- 结合本地规范与内部制度回答“是否满足规范 / 适用边界”
- 对新人做规范导读和案例复盘
- 将重要问答沉淀为历史记录，便于回顾与复用

---

## 3. 主要特性 Key Features

- 📚 **本地工程知识库 Local knowledge base**
  - 按“专业 → 文件夹 → 文档”组织规范、图集和内部资料（Markdown 为主）
- 🔍 **高性能全文检索 Fast search**
  - 基于 SQLite FTS5 + 专业词典，专业内搜索目标响应 < 50ms
- 🤖 **基于文档的 AI 问答 RAG QA**
  - 回答尽量附带来源文档与条文定位，便于回到原文核对
  - 支持上传临时文件参与一次性问答，不污染知识库
- 🔐 **本地部署 & 数据可控 Local-only by default**
  - 知识库、索引数据库和对话历史全部保存在本机
  - 如需云端模型，由用户自行配置 Provider（OpenAI / DeepSeek / 等）

---

## 4. 安装 Installation

### 4.1 系统要求 System Requirements

- Windows 10 / 11 64-bit
- 推荐 Recommended: 16GB RAM, 6-core CPU, ≥ 10GB free disk

### 4.2 安装步骤 Steps

1. 打开本仓库的 **Releases** 页面（右侧或下方的 “Releases” 区域）。  
2. 下载最新版本的安装包，例如：`AIDHelper_V2_Setup_v2.0.0.exe`。  
3. 双击运行安装包，按向导完成安装（默认安装到 `%LocalAppData%\AIDHelper_V2`，无需管理员权限）。  
4. 安装完成后，通过“开始菜单”或桌面快捷方式启动 AIDHelperV2。  
5. 程序启动后会自动打开浏览器访问：`http://127.0.0.1:8000`。  
   如未自动打开，请手动在浏览器输入该地址。

---

## 5. 快速上手 Quick Start

1. 在首页选择当前工作的工程专业和 AI 模型。  
2. 在“知识库/文档管理”中导入规范、图集和内部技术文件。  
3. 在“搜索”页面进行关键词检索，按专业或文档范围过滤结果，并跳转到对应条文。  
4. 在“问答”页面提问，可选定特定文档范围，必要时上传 PDF/图片等作为辅助材料。  
5. 将重要对话标记或导出，用于方案复盘与培训。

---

## 6. 使用许可 License (Summary)

- 本程序为 **免费使用软件，源代码暂不公开**。  
- 您可以在个人或企业内部免费安装和使用本程序。  
- 您可以在不修改程序的前提下，将官方安装包原样转发给他人。  
- 禁止反编译、逆向工程、修改后再发布本程序。  
- 禁止基于本程序制作或运营竞争性软件产品或付费服务。

> 详细条款请阅读 “AIDHelperV2 免费使用许可协议”。  
> For details, please refer to the “AIDHelperV2 Free Use License Agreement”.

---

## 7. 反馈 Feedback

如在使用过程中遇到问题或有功能建议，欢迎通过 GitHub Issues 提交：  

- 操作系统版本（Windows 10/11）  
- AIDHelperV2 版本号（例如 v2.0.0）  
- 复现步骤和预期行为  
- 必要时附上截图或简要日志片段

目前项目为个人开发维护，Issue 处理节奏以“稳定性优先”为原则，敬请理解。
