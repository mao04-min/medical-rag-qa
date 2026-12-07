# 医疗领域 RAG 问答系统

**SZ2615068 冒鑫焱 · 2026 年 01-NLP 综合作业**

[独立项目仓库](https://github.com/mao04-min/medical-rag-qa) · [实验报告](./SZ2615068-冒鑫焱-01-NLP.md) · [课程 Fork 中的作业代码](https://github.com/mao04-min/LLM-Course/tree/nlp/sz2615068-medical-qa/LLM-Course-Assignments-2026/01-NLP/submissions/SZ2615068-medical-qa)

系统使用 Qwen3-0.6B、本地 SQLite 稀疏向量库和 FastAPI。问答页支持连续追问、附加长文、逐项引用、证据不足时拒答，以及打开指南对应的 PDF 页。

在 FastAPI 页面中，“成人高血压指南”回答健康教育问题。“模拟医院服务制度”查询 WorkBuddy 项目中的门诊流程和资料管理规范。切换资料库会开启新对话，模拟制度中的时间、材料与流程仅用于教学。

![融合版的两轮模拟门诊问答与可定位的原文](results/fusion-demo.png)

### 两个项目怎样结合

系统沿用 6,000 对真实研究语料、SQLite 向量索引和实际 Qwen 推理。融合版移植 WorkBuddy 的字符 n-gram、BM25 加权、证据门槛和原文偏移定位方法。指南候选同时由向量与词项检索产生；若初选结论漏掉提问中的明确实体，而其他候选的陈述包含该实体，则用 Qwen 复核一次。模拟制度检索要求当前问题本身能匹配足够的词项，前一轮只辅助候选排序。

WorkBuddy 本地版本 `e765e21` 的 `data/corpus.json` 提供 D01、D07 两份教学文档，共 11 个原始段落。采用其章节及段落编号规则，保留原文、行号和半开字符区间。页面支持定位高亮。WorkBuddy 的 5,200 条模板变体没有计入真实医疗问答规模，其 44,222 tokens 历史预算测试也未计入本机模型推理成绩。[所用示例原文](service_corpus.json) · [融合检索实现](hybrid.py)

## 在本机运行

实测环境为 Windows x64、Python 3.12.16、RTX 5060 Laptop GPU（8 GB）、llama.cpp b13043 Vulkan。工作目录为本 README 所在目录。首次启动需要下载约 610 MiB 模型文件、运行器和 cMedQA2 原始压缩包。请保留至少 2 GB 磁盘空间。默认监听本机回环地址。

1. 在 PowerShell 中准备 Python 环境和索引：

   ```powershell
   python -m venv .venv
   .\.venv\Scripts\python -m pip install -r requirements.txt
   .\.venv\Scripts\python corpus.py
   ```

2. 在同一目录的另一个 PowerShell 中启动模型，保持窗口运行。脚本会核验模型和运行器的 SHA-256。

   ```powershell
   .\start-model.ps1
   ```

3. 在第一个窗口启动网页服务，再打开 [本机 Demo](http://127.0.0.1:8000/)。

   ```powershell
   .\.venv\Scripts\python -m uvicorn app:app --host 127.0.0.1 --port 8000
   ```

先问“我爸有高血压，平时吃饭要注意什么？”，再问“那酱油也算吗？”。点击回答的编号即可看指南原文。网页可展开“附加长文资料”，每轮的“查看本轮处理”会显示模型服务实际接收的 token 数。两个服务窗口可用 Ctrl+C 关闭。

双击 `index.html` 可以运行保留的离线交互样例。课程的模型推理和实验通过 FastAPI 或命令行入口完成。局域网外无需访问网页服务；仓库提供实拍界面与本机复现入口。

### 已有 llama.cpp 或其他操作系统

实测模型为 `Qwen/Qwen3-0.6B-GGUF` 的 Q8_0 文件。其他平台可使用相同构建版本的 llama-server，指定 `-m <模型路径> --alias medical-qwen --port 18461 -c 40960 -np 1 -ngl 99 -fa on --reasoning off --no-context-shift`。后端可通过 `QA_BASE_URL`、`QA_MODEL` 更改模型地址和别名。长文实验另用 llama.cpp 的 `/tokenize` 和 `/detokenize` 接口。[官方模型卡](https://huggingface.co/Qwen/Qwen3-0.6B-GGUF)

## 数据、训练与推理

- **数据准备与检索器训练**：`corpus.py` 下载四个官方压缩包并比对固定哈希，按官方训练正例对齐问答，排除测试问题及相同题面，清理空白、HTML 和常见联系方式，按问题去重，优先采样与心血管相关的问法。长度超过 320 字符的答案按 32 字符重叠切块。随后在训练语料及指南卡上拟合一元、二元字符 IDF，持久化归一化 TF-IDF 向量的非零坐标。SQLite 按词项索引计算精确余弦相似度。6000 条问答用于相似问法检索；面向患者的回答限定到 10 条带出处的指南卡。[数据来源及非商业研究说明](https://github.com/zhangsheng93/cMedQA2)
- **推理**：`rag.py` 与 Web 接口共用一条推理路径。优化版解析前文对象和人群、补充省略的主题、扩展同义词、筛选并排序指南段落。Qwen 从候选段落编号或拒答项中作出选择。系统显示预先与指南对应的陈述，因此回答内容、章节和链接能一起核查。社区问答的原始内容和模型二进制只在本机缓存中保存。
- **命令行示例**：`python rag.py "那酱油也算吗？" --history "我爸平时吃饭要注意什么"`。加 `--background-file 文件.txt` 传入 UTF-8 资料。输出中可见检索到的编号、实际模型输入长度和采用的引用。
- **可选 LoRA**：另设 Python 环境，安装与显卡兼容的 PyTorch 2.6+、`transformers==4.52.4 peft==0.15.2 accelerate==1.7.0`，先建好库，再执行 `python train_lora.py --model Qwen/Qwen3-0.6B --samples 128 --seed 2026`。脚本使用训练集正负候选进行监督学习，遮蔽提示词损失，保存适配器到 `.cache/lora`、合并权重到 `.cache/merged`。本次报告实测采用原始量化权重；LoRA 脚本为可选实验。

## 复现实验

下列命令在建库并启动模型服务后执行。评测只保存选项编号、统计及自拟题目，不上传社区问答原文。

```powershell
python evaluate.py --suite dialogues --development
python evaluate.py
python evaluate.py --suite dialogues --release-check
python long_context.py
python evaluate.py --suite fusion
python long_context.py --api-url http://127.0.0.1:8000
python -m pip install matplotlib==3.10.3
python plot_results.py
```

| 文件 | 可核查内容 |
|---|---|
| [语料统计](results/corpus.json) | 训练/测试划分、清洗后条数、切块数及索引规模 |
| [开发题](eval/cases.json) · [开发结果](results/development.json) | 基线、首次优化和修正后的版本，包括首次优化的退化 |
| [验收题](eval/heldout.json) · [逐题输出](results/dialogues.json) | 同一冻结题集上的行为、引用、正确性和实际输入长度 |
| [发布版回归](results/release-regression.json) | 在验收后补充口语儿童称谓，再用同一批题检查影响 |
| [cMedQA2 结果](results/cmedqa.json) | 随机种子、官方测试题编号和每个正确候选的首个排名 |
| [长文结果](results/long_context.json) | 真实背景、证据位置、实际输入长度、预测编号和耗时 |
| [实验图](results/comparison.png) | 官方数据候选召回曲线与端到端问答指标 |
| [同题融合对照](results/fusion-guide.json) | 34 道指南回归题，上一发布版和融合版均为 31/34 |
| [服务制度验证](results/fusion-service.json) | 12 道功能回归，覆盖原文选择、越界拒答及追问 |
| [融合版长文](results/fusion-long.json) | 经 FastAPI 提交长文和历史，记录首次选择、复核和最终引用 |

原始压缩包、数据库、模型权重和运行器存放在 `.cache/`，可按上面的脚本重建。实验报告位于本仓库根目录。[查看报告](./SZ2615068-冒鑫焱-01-NLP.md)

## 自查后提交

课程报告文件名为 `SZ2615068-冒鑫焱-01-NLP.md`。从个人 fork 面向课程仓库创建 PR 时，课程规定的标题为 `[作业01-NLP] SZ2615068 冒鑫焱 - 领域特定RAG问答系统`。基础版本 `dba9b6e` 未包含 PR 模板文件；提交时如已有模板，请使用当时的模板。描述可附本分支代码链接、报告、Demo 截图、实测指标和未覆盖范围。
