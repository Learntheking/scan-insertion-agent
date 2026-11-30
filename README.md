# Scan Insertion Agent

基于大语言模型的 Scan Insertion 智能体系统 —— 2026 中国研究生创「芯」大赛 · EDA 精英挑战赛「赛题二：基于大语言模型的 Scan Insertion 智能体系统设计」参赛作品。

比赛页面：<http://competition.nctieda.com:30080/competitions/38/>

## 这个 Agent 做什么

- 读取自然语言描述的插链任务与约束（`input_parser.py`）
- 抽取门级网表的时钟、复位、时序单元等事实（`netlist_analyzer.py` / `netlist_facts.py`）
- 生成 Scan Insertion Dofile 脚本（`dofile_generator.py`）
- 调用 EDA 工具执行、解析报告并诊断违例（`tool_runner.py` / `report_parser.py` / `task2_diagnoser.py`）
- 在失败时自动修复 Dofile 与约束配置，并做 LEC 校验（`dofile_fixer.py` / `spec_fixer.py` / `lec_verifier.py`）
- 记录可审计的决策过程（`decision_logger.py` / `output_manager.py`）
- 可选的手册 RAG 检索：把工具用户手册切块建索引，按命令名 / 错误码 / DRC 规则号注入上下文（`manual_rag.py`）

LLM 配置全部从环境变量读取，代码中没有硬编码密钥。未配置 LLM 时会自动降级到确定性规则路径。

## 仓库结构

```
.
├── LICENSE
├── requirements.txt -> submission/requirements.txt
└── submission/
    ├── agent_system        # 比赛容器入口脚本（bash）
    ├── scan_agent.py       # 主程序：python3 -m scan_agent
    ├── config.py           # 环境变量与全局配置
    ├── llm_client.py       # OpenAI 兼容 API 客户端
    ├── input_parser.py     # 任务理解
    ├── netlist_*.py        # 网表分析
    ├── dofile_*.py         # Dofile 生成与修复
    ├── spec_*.py           # 约束配置生成与修复
    ├── *_verifier.py       # 规则 / LEC 验证
    ├── task2_diagnoser.py  # 任务二违例诊断
    ├── manual_rag.py       # 手册 RAG 检索
    └── manual/             # 手册放置目录（见下方说明）
```

## 运行

环境依赖：Python 3.10+，以及 `requirements.txt` 中的包：

```bash
pip install -r submission/requirements.txt
```

需要配置 LLM 凭据（复制 `.env.example` 为 `.env` 并填写，或直接注入环境变量）：

```bash
export LLM_API_KEY="你的 API Key"
export LLM_BASE_URL="https://dashscope.aliyuncs.com/compatible-mode/v1"
export LLM_MODEL="deepseek-v4-pro-0813"
```

本地运行：

```bash
cd submission
python3 -m scan_agent --input <输入目录> --output <输出目录>
```

比赛容器中通过入口脚本运行：

```bash
bash /submission/agent_system -input <输入目录> -output <输出目录>
```

入口脚本中的 `cd /submission` 是比赛镜像内的固定路径；本地运行请直接调用 Python 模块。

## 关于工具手册（重要）

比赛提供的 Scan 引擎用户手册明确标注「仅供本次大赛参赛使用，未经许可不得转发、复制或用于其他用途」。因此本仓库**不包含**手册 PDF、从手册抽取的 Markdown 以及索引缓存。程序在手册缺失时会优雅降级，主流程不受影响。

如需在本地启用手册 RAG，请自行从比赛方获取手册原件，放到 `submission/manual/` 下任意 `*.pdf` 文件；程序首次运行时会自动解析并重建 `.index_cache.json`。这些本地文件已被 `.gitignore` 排除，不会被提交到公开仓库。

## 授权

MIT License，详见 [LICENSE](LICENSE)。
