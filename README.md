# Academic Insight Engine: 学术文献知识图谱自动化构建工具

这是一个基于 Python 和 Google Gemini 大语言模型的学术文献深度分析工具。它能够自动扫描文件夹中的 PDF 论文，精准提取正文中的引用上下文，并结合文末参考文献列表，构建出一个具有“实体消歧”能力的结构化知识图谱（CSV）。

## 🌟 核心特性

- **排版破解 (PDF Flattening)**：自动解析双栏排版，无缝拼接跨行单词，提取高纯度正文文本。
- **长上下文查表 (Long-Context Matching)**：利用 Gemini 的百万级 Token 窗口，在提取引用的同时实时对比文末 References 列表，获取 DOI 与文献全称。
- **降维打包 (Smart Batching)**：通过 12 句/批次的打包策略，将 API 请求次数降低 12 倍，完美绕开免费版 API 的每分钟请求频率限制（RPM）。
- **工业级实体消歧 (Fuzzy Entity Resolution)**：引入 `difflib` 模糊匹配算法，自动合并相似度 > 85% 的文献标题，消除不同期刊格式带来的命名差异。
- **双语知识库**：自动生成引文的英文原句与中文核心摘要，助力快速撰写文献综述。

## 🛠️ 环境准备

### 1. 依赖安装
推荐在 Conda 环境中运行：

```bash
pip install google-generativeai pymupdf pandas tqdm
```

### 2. 代理配置
由于 API 访问限制，请在代码开头配置你的本地代理（如默认端口 `7897`）：

```python
import os
os.environ['http_proxy'] = '[http://127.0.0.1:7897](http://127.0.0.1:7897)'
os.environ['https_proxy'] = '[http://127.0.0.1:7897](http://127.0.0.1:7897)'
```

### 3. API 配置
在 Google AI Studio 获取你的 API Key，并推荐使用 `gemini-1.5-flash` 或 `gemini-3.1-flash-lite-preview` 模型以获得充足的免费额度。

## 📂 运行流程

1. **放置文件**：将所有待分析的 PDF 文献放入项目根目录下的 `references/` 文件夹。
2. **执行提取 (Cell 3)**：
   - 扫描 PDF 并切分正文与参考文献区。
   - 正则匹配引用标记并截取语境窗口。
   - 调用 LLM 进行批量结构化处理。
3. **聚合导出 (Cell 4)**：
   - 自动运行全局巡航，汇总所有 PDF 提取结果。
   - 执行标题归一化处理与模糊匹配去重。
   - 生成按被引频次排序的 `master_reference_graph.csv`。

## 📊 输出说明

生成的 `master_reference_graph.csv` 包含以下核心维度：

| 字段名称 | 说明 |
| :--- | :--- |
| **cited_by_count** | 该文献被多少篇不同的源 PDF 共同引用（核心权重） |
| **display_name** | 文献简称 (例: Smith et al., 2020) |
| **paper_title** | 文献完整标题 (通过 References 列表对齐) |
| **doi** | 标准 DOI 链接 (唯一识别码) |
| **combined_summaries** | 多篇源文章对该文献的中文概括汇编 |
| **combined_contexts** | 所有的英文引文原句对照 |
| **cited_by_documents** | 记录是哪几篇源文档引用了它 |

## ⚠️ 注意事项

- **API 额度**：若遇到 `429 Quota Exceeded` 报错，请检查当前模型的 RPD（每日请求限额）。
- **文献格式**：目前正则主要针对 AGU (JGR/Space Weather) 等标准学术期刊风格优化，如需适配其他非常规排版期刊，可在代码中微调正则表达式。

---
*Developed by Gemini & 荣桑*