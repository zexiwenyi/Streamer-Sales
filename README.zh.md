# Streamer-Sales · 中文使用说明

> 卖货主播大模型：根据商品特点自动生成解说文案，并串联语音、数字人、检索增强与网络查询，面向电商直播与门店推广场景。
>
> 来源仓库：https://github.com/zexiwenyi/Streamer-Sales ｜ 可见性：公开 ｜ 主分支：main
> 最后同步：2026-06-21 ｜ 文件数：372

## 一、这是什么

`Streamer-Sales`（销冠）是一个能够根据给定商品特点、从激发用户购买意愿的角度生成商品解说的卖货主播大模型。它用 `xtuner` 在 `InternLM2` 基础上指令微调而来，并集成为一套可用的前后端系统：既有大模型文案生成，也有 ASR 语音转文字、TTS 文字转语音、RAG 检索增强、Agent 网络查询和数字人视频生成。项目附带完整的数据生成、微调、说明书生成、向量数据库与模型合并量化流程，适合想搭建 AI 导购/直播助手的开发者研究与二次开发。本仓库为上游项目的 fork/镜像副本。

## 二、核心机制

- **模型底座**：基于 `InternLM2` 用 `xtuner` 指令微调，发布【乐乐喵】7B 及 4bit 量化版（`lelemiao-7b` / `lelemiao-7b-4bit`）。
- **推理加速**：集成 `LMDeploy`，使用 KV cache + Turbomind，原 README 称推理效率提升 3 倍以上。
- **RAG 检索增强**：主播回答时参考商品说明书，新增商品无需重新微调即可让回答贴近商品实际；说明书生成流程为 Web 图片 → OCR → LLM → 说明书。
- **Agent 网络查询**：通过 Agent 调用外部 API 查询快递、天气等实时信息，配置 `DELIVERY_TIME_API_KEY`、`WEATHER_API_KEY`。
- **多模态链路**：ASR（语音转文字，`FunASR` 系）、TTS（带情感的文字转语音，`GPT-SoVITS` 系）、数字人视频生成（`ComfyUI` Workflow，`MuseTalk` 系）。
- **前后端架构**：前端 Vue + pinia + element-plus；后端 FastAPI + Uvicorn + PostgreSQL，JWT 身份验证，RESTful API；支持 Docker-Compose 一键分布式部署。
- **微调数据流水线**：从商品品类到亮点、对话、说明书的脚本化生成，详见"详细指南"章节。

## 三、目录结构

```
Streamer-Sales/
├── benchmark/          # 基准评测相关代码
├── configs/            # 配置与部署配置
├── dataset/            # 训练/微调数据集与生成脚本
├── doc/                # 详细指南文档（数据库、前端、数字人等）
├── docker/             # Docker 构建文件
├── finetune_configs/   # 微调训练配置
├── frontend/           # Vue 前端（pinia + element-plus）
├── requirements/       # 分模块依赖清单
├── server/             # FastAPI 后端服务与 API
├── static/             # 静态资源
├── utils/              # 通用工具函数
├── weights/            # 权重文件说明与下载指引
├── compose.yaml        # Docker-Compose 编排
├── deploy.sh           # 各服务启动脚本（tts/dg/asr/llm/base/frontend）
├── environment.yml     # conda 环境定义
├── requirements.txt    # Python 依赖
└── README.md           # 原英文/中文说明
```

## 四、快速开始

### 在线体验

`v0.7.1` 版本已部署到 OpenXLab：<https://openxlab.org.cn/apps/detail/HinGwenWong/Streamer-Sales>。在线版因计费与显存限制关闭了 Agent 和 ASR，本地部署可自行开启。

### 方式一：Docker-Compose（推荐，目前仅后端）

```bash
git clone https://github.com/PeterH0323/Streamer-Sales.git

cd Streamer-Sales
docker build -t streamer-sales:v0.10.0 -f docker/Dockerfile .

docker-compose up
```

首次启动需下载模型，可能出现服务间 connect fail，等待下载完成后重启即可；多卡机器可修改 `compose.yaml` 中的 `device_ids`。

### 方式二：宿主机直接部署（环境搭建）

```bash
git clone https://github.com/PeterH0323/Streamer-Sales.git
cd Streamer-Sales
conda env create -f environment.yml
conda activate streamer-sales
pip install -r requirements.txt
```

权重下载超时可参考 `weights/README.md` 中的源模型链接自行下载。前后端分离版（> v0.7.1）各服务需分别在一个终端启动：

```bash
# TTS 服务
bash deploy.sh tts
# 数字人服务
bash deploy.sh dg
# ASR 服务
bash deploy.sh asr
# LLM 服务（默认 lelemiao-7b，建议 40G 显存；24G 显卡用 4bit）
bash deploy.sh llm
bash deploy.sh llm-4bit
# 中台服务（需先配置 PostgreSQL，见 doc/database/README.md）
export DELIVERY_TIME_API_KEY="${快递 EBusinessID},${快递 api_key}"
export WEATHER_API_KEY="${天气 API key}"
export POSTGRES_PASSWORD=""
bash deploy.sh base
# 前端（需先搭建前端环境，见 doc/frontend/README.md）
bash deploy.sh frontend
```

前后端融合版（<= v0.7.1）适合初学者：

```bash
git checkout v0.7.1
export USING_4BIT=true    # 使用 4bit 模型
export KV_CACHE=0.05      # KV cache 占剩余显存比例
streamlit run app.py --server.address=0.0.0.0 --server.port 7860
```

## 五、注意事项

- **上游关系**：本仓库为 fork/镜像，上游为 `PeterH0323/Streamer-Sales`（https://github.com/PeterH0323/Streamer-Sales）；引用与再发布请遵循上游 LICENSE 并保留原作者署名。
- **硬件门槛高**：原 README 开发机为 128G 内存、A100、Ubuntu 20.04、CUDA 12.2、Python 3.10；微调显存 24G~80G（batch 2/8/16 分别约 20G/40G/80G）。
- **服务显存占用**：TTS 约 2G、数字人约 5G、ASR 约 5.5G、RAG 约 2G、`lelemiao-7b` 约 16G（建议 40G 卡）、4bit 版约 6.5G（可适配 24G 卡）。显存不足时不启动 ASR 可缓解 OOM。
- **外部 API 计费**：Agent 的快递/天气查询依赖第三方 API，需自行申请 Key；在线 Demo 已关闭这些功能。
- **文档长度**：原 README 约 31 KB，含架构图、视频、媒体转载、获奖、赞助等大量运营内容；本说明基于介绍、快速体验、配置需求与详细指南章节提炼，完整训练流程请查阅原 README 与 `doc/`。
- **免责声明**：原仓库含免责声明与开源许可证章节，使用前请阅读；模型输出仅供学习研究，不构成购买或投资建议。

## 六、相关链接

- 原仓库：https://github.com/zexiwenyi/Streamer-Sales
- 上游项目：https://github.com/PeterH0323/Streamer-Sales
- 模型（魔搭）：https://modelscope.cn/models/HinGwenWoong/streamer-sales-lelemiao-7b
- 在线体验：https://openxlab.org.cn/apps/detail/HinGwenWong/Streamer-Sales
