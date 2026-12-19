# 天纪大模型 S22（GGUF）

基于 Qwen2.5 的紫微斗数解盘模型，用 LoRA / QLoRA 在真实盘例上微调，输出 16 字段结构化 JSON。本仓库放 Q4_K_M 权重和 Modelfile，Q8_0 与 F16 在百度网盘。

## 文件

| 文件 | 精度 | 大小 | 获取 |
|---|---|---|---|
| `wh-ai-psa-s22-Q4_K_M.gguf` | Q4_K_M（约 4.8 bit） | 1.8 GB | 本仓库直接下载 |
| `wh-ai-psa-s22-Q8_0.gguf` | Q8_0（约 8 bit） | 3.06 GB | 百度网盘 |
| `wh-ai-psa-s22-F16.gguf` | F16（16 bit，未量化） | 5.75 GB | 百度网盘 |
| `Modelfile` | — | 3.7 KB | 本仓库 / 百度网盘 |

## 下载

Q4_K_M 在仓库页面点开直接下载，或者：

```bash
curl -L -o wh-ai-psa-s22-Q4_K_M.gguf \
  https://github.com/mango91Ei/mllmm-open-source-s22-model/raw/main/wh-ai-psa-s22-Q4_K_M.gguf
```

这个文件在仓库里走 Git LFS，用 `curl -L` 或浏览器下载拿到的就是真实权重，不用装 git-lfs；如果用 `git clone`，先执行 `git lfs install`。

Q8_0、F16 和配套的 Modelfile 在百度网盘「ollama」目录：

- 链接：https://pan.baidu.com/s/1HMPZ75qJu7xn1wcn-mY3uA?pwd=mmx2
- 提取码：`mmx2`

## 导入 Ollama

把 `Modelfile` 和下载好的 GGUF 放在同一目录：

```bash
ollama create wh-ai-psa:s22 -f Modelfile
ollama list | grep wh-ai-psa
```

仓库里的 `Modelfile` 默认 `FROM` 指向 Q4_K_M，网盘那份指向 Q8_0；用 F16 就把 `FROM` 改成 `./wh-ai-psa-s22-F16.gguf`。三个版本也可以建成不同标签并存，比如 `wh-ai-psa:s22`、`wh-ai-psa:s22-q8`、`wh-ai-psa:s22-f16`，方便对比。

## 三个版本的区别

三个文件是同一个模型，底座、参数量、词表和微调结果都相同，区别只在权重存多少位。位数高，数值更接近训练结束时的原始权重，文件和资源占用也更大；位数低，体积小、普通电脑好跑，代价是一点舍入误差。

| 版本 | 原理 | 适合 |
|---|---|---|
| Q4_K_M | 大部分权重 4 位，少数关键层保留 5–6 位 | 日常使用、笔记本、纯 CPU、快速部署 |
| Q8_0 | 每 32 个权重一组，配 16 位缩放系数做 8 位量化 | 有独显或 16 GB 内存，想要更接近原版的输出 |
| F16 | 不量化，直接保存半精度权重，是另外两档的源头 | 评测基线、研究对比、重新量化其他档位 |

质量上 F16 ≥ Q8_0 ≥ Q4_K_M，正常使用差别不大，尤其是配合后端的收口层（分数回填、方位回填、别名归一）之后，Q4_K_M 的线上表现同样稳定。拿不准就从 Q4_K_M 开始，不够再换 Q8_0。GitHub 单文件上限 2 GB，所以仓库里只放了 Q4_K_M。

## 运行环境

用 Ollama 加载 GGUF 即可，不需要 Python，不用自己编 CUDA，纯 CPU 也能跑，显卡只负责加速。

| 版本 | 内存（纯 CPU） | 显存（全量 GPU） | 磁盘预留 |
|---|---|---|---|
| Q4_K_M | 8 GB 起，推荐 16 GB | 4 GB 起，6 GB+ 更稳 | ≥ 4 GB |
| Q8_0 | 8 GB 起，推荐 16 GB | 6 GB 起，8 GB+ 更稳 | ≥ 7 GB |
| F16 | 16 GB 起，推荐 32 GB | 8 GB 起，12 GB+ 更充裕 | ≥ 12 GB |

内存按权重加上下文缓存和运行时开销估算，上下文越长、并发越高占用越大。显存不够时 Ollama 会自动把部分层留在 CPU 上，只是慢一些。CPU 用 4 核以上的 x86_64 或 ARM64 就行，只影响生成速度。磁盘要预留「下载文件 + 导入副本」，导入后模型会在 `~/.ollama/models` 再存一份。

软件方面：

- 系统：Windows 10/11 x64、macOS 12+、Linux x86_64 / arm64
- Ollama：建议最新稳定版，默认接口 `http://localhost:11434`，端口被占用可以设 `OLLAMA_HOST`
- 驱动：NVIDIA / AMD 官方驱动可选，Apple Silicon 走 Metal
- 装 Ollama 和下载权重需要联网，之后可以完全离线运行

## 在线演示

[元局奇门](http://39.105.88.194/qm/) - [元局紫微](http://39.105.88.194/psa/) - [网页版](http://39.105.88.194/web/)

演示站只放了界面和排盘交互，没有解盘模型；本地导入模型后就能完整体验。

## 配套工程

- 解盘后端（Spring Boot）：[mllmm-open-source-backend-psa](https://github.com/mango91Ei/mllmm-open-source-backend-psa)
- 移动端 H5（Vue 3）：[mllmm-open-source-mobile-web](https://github.com/mango91Ei/mllmm-open-source-mobile-web)
- 训练工程（QLoRA 数据构建 / 训练 / 早验 / 导出）：[mllmm-open-source-psa-train](https://github.com/mango91Ei/mllmm-open-source-psa-train)

模型输出是结构化 JSON，线上使用建议配合后端的确定性收口层。

## 许可

代码与权重采用 Apache License 2.0，可商用、可二次微调。底座 Qwen2.5 同为 Apache 2.0。本模型用于传统文化研究与辅助参考，不构成任何命理、医疗或投资建议。
