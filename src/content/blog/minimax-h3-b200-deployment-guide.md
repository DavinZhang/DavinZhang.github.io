---
title: "MiniMax-H3 在 NVIDIA B200 上的部署与完整 API 测试"
description: "使用 vLLM-Omni 在 NVIDIA B200 上部署 MiniMax-H3：覆盖单卡、双卡、四卡、八卡，Docker、uv、pip，以及 T2VA、FL2VA、Ref2VA 完整 API 测试。"
date: "2026-08-09"
draft: false
sticky: false
heroImage: ''
showHeroImage: false
tags:
  - MiniMax-H3
  - vLLM-Omni
  - NVIDIA B200
  - 文生视频
  - Docker
categories:
  - AI 基础设施
series: []
comments: true
sidebar:
  enable: true
  toc: true
  relatedPosts: true
---

# MiniMax-H3 在 NVIDIA B200 上的部署与完整 API 测试

本文记录如何使用 vLLM-Omni，在 NVIDIA B200 上部署 MiniMax-H3，并覆盖单卡、双卡、四卡和八卡配置。安装方式同时包含 Docker、uv 和传统 pip；测试部分覆盖文字生成音视频、首帧生成音视频、图片与音频参考生成、单视频参考、多视频参考、同步 API、异步 API，以及输出文件检查和性能记录。

> 更新时间：2026-08-09。MiniMax-H3 与 vLLM-Omni 仍在快速演进，正式部署时应固定源码提交、镜像摘要和 Python 依赖，不要让生产环境自动追踪 `main`。

## 1. 先看结论

如果只想快速选配置，可以按下面的表执行。

| B200 数量 | 建议并行配置 | 建议用途 | 说明 |
| ---: | --- | --- | --- |
| 1 | USP 1、Text Encoder TP 1、VAE Patch 1 | 功能验证、短视频、单一 DiT | 建议启用 CPU offload；主机内存要充足 |
| 2 | Ulysses 2、Ring 1、Text Encoder TP 2、VAE Patch 2 | 开发测试、低并发服务 | 比单卡稳妥；不建议使用 Ulysses 2 × Ring 2 |
| 4 | Ulysses 4、Ring 1、Text Encoder TP 4、VAE Patch 4 | 推荐的单实例生产配置 | 与官方四卡范式最接近，部署和排障较简单 |
| 8 | Ulysses 8、Ring 1、Text Encoder TP 8、VAE Patch 8 | 单条长视频、最大单实例 | 已在 8×B200 上实际跑通；追求吞吐时通常更适合拆成两个四卡实例 |

这里有三个必须先理解的结论：

1. MiniMax-H3 根目录包含两个大 DiT：`FL2VA` 和 `Ref2VA`。`FL2VA` 服务承担 T2VA、FL2VA；`Ref2VA` 服务承担参考图片、音频和视频生成。B200 上优先用 `--task-type fl2va` 或 `--task-type ref2va` 只加载当前需要的 DiT。
2. Ulysses 是序列并行，不会像张量并行那样简单地把 66GB 级 DiT 权重均分到每张卡。增加 GPU 主要是在分摊序列计算、激活和 VAE 工作，因此卡数翻倍不代表每卡权重显存减半。
3. 同一随机种子会得到高度一致、通常完全一致的输出。希望每次结果不同，就不要发送 `seed`；需要回归测试时再固定 `seed`。

### 本文配置的证据等级

- **官方事实**：来自 MiniMax-H3 vLLM Recipe、vLLM-Omni 文档、模型仓库或 NVIDIA 文档。
- **B200 建议**：根据 B200 180GB HBM、官方四卡配置和并行机制推导，不等同于官方 B200 性能基准。
- **本机实测**：8×B200 已成功启动并生成 15 秒 T2VA；一次 15 秒生成约耗时 3 分钟。该数字只代表当时的软件版本、提示词和参数，不能直接作为其他机器的 SLA。

## 2. MiniMax-H3 的服务结构与功能

MiniMax-H3 是联合生成视频与原生立体声音频的扩散模型。公开模型目录中最重要的两条路径是：

| 服务类型 | API 中的 `task` | 输入 | 输出 |
| --- | --- | --- | --- |
| FL2VA / T2VA | `t2va` | 文字 | 视频 + 原生音频 |
| FL2VA / 首帧生成 | `fl2va` | 文字 + 首帧图片 | 视频 + 原生音频 |
| Ref2VA / 图片与音频参考 | `ref2va` | 文字 + 图片 + 音频 | 视频 + 原生音频 |
| Ref2VA / 视频参考 | `ref2va` | 文字 + 一个或多个视频 | 视频 + 原生音频 |

模型的官方说明给出的常用约束包括：

- 时长：4～15 秒。
- 帧率：24 FPS。
- 常用 768 短边分辨率；16:9 可使用 1344×768。
- 宽高应为 32 的倍数。
- 推荐推理步数为 50，`flow_shift=12`，`audio_flow_shift=3`。
- 提示词上限为 7000 字符。
- 当前服务端对参考素材组合的支持仍少于模型本身的理论能力，部署前要以当前 Recipe 和源码为准。

权重规模也解释了为什么需要大显存：两个 DiT 各约 66.3GB，共享文本编码器约 51.5GB，视频 VAE 约 10GB，音频 VAE 约 0.6GB。单卡 B200 虽然有 180GB HBM，但还要为激活、注意力、CUDA 图和运行时工作区留余量，所以不应只按权重文件大小判断能否稳定运行。

## 3. 环境准备

### 3.1 硬件和系统检查

NVIDIA 官方 Blackwell 调优文档说明 B200 支持最高 180GB HBM，并且计算能力为 10.0。部署前先确认驱动、GPU、NVLink 和容器运行时：

```bash
nvidia-smi
nvidia-smi topo -m
nvidia-smi --query-gpu=index,name,memory.total,driver_version --format=csv
docker info | sed -n '/Runtimes/,+2p'
```

建议条件：

- Linux x86_64；8 卡服务器优先使用 HGX B200/NVSwitch 拓扑。
- 本地 NVMe 至少预留 500GB，模型、容器层、异步结果和临时文件分盘更稳妥。
- 单卡 CPU offload 场景建议准备较大的主机内存，并观察是否触发 swap。
- 安装 `ffmpeg`、`ffprobe`、`curl`、`jq`、Git 和 Git LFS。

Ubuntu/Debian 示例：

```bash
sudo apt-get update
sudo apt-get install -y git git-lfs curl jq ffmpeg
git lfs install
```

### 3.2 下载模型与固定源码版本

```bash
export MODEL_ROOT=/data/models/MiniMax-H3
export VLLM_OMNI_ROOT=/data/src/vllm-omni

mkdir -p "$(dirname "$MODEL_ROOT")" "$(dirname "$VLLM_OMNI_ROOT")"

hf download MiniMaxAI/MiniMax-H3 \
  --local-dir "$MODEL_ROOT"

git clone https://github.com/vllm-project/vllm-omni.git "$VLLM_OMNI_ROOT"
git -C "$VLLM_OMNI_ROOT" rev-parse HEAD
```

把最后一条命令输出的提交 SHA 写入发布记录。升级前在另一套环境验证，不要直接覆盖可用环境。

如果使用 Hugging Face Token：

```bash
export HF_TOKEN='替换为实际令牌'
hf auth login --token "$HF_TOKEN"
```

请同时阅读模型仓库中的 MiniMax-H3 Community License；商业使用前应自行完成授权和合规评估。

## 4. 使用 uv 安装

vLLM-Omni 官方安装文档建议源码安装。下面以 Python 3.12、vLLM 0.26.0 为例，并安装 Blackwell 使用的 FA4 扩展：

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh

cd "$VLLM_OMNI_ROOT"
uv venv .venv --python 3.12
source .venv/bin/activate

uv pip install --upgrade pip setuptools wheel
uv pip install 'vllm==0.26.0'
uv pip install -e '.[fa4]' --no-build-isolation
```

检查实际安装结果：

```bash
python - <<'PY'
import torch
import vllm
import vllm_omni

print('torch:', torch.__version__)
print('torch cuda:', torch.version.cuda)
print('cudnn:', torch.backends.cudnn.version())
print('vllm:', vllm.__version__)
print('vllm_omni:', getattr(vllm_omni, '__version__', 'source build'))
print('gpu:', torch.cuda.get_device_name(0))
print('capability:', torch.cuda.get_device_capability(0))
PY
```

如果 `.[fa4]` 因上游版本暂时无法安装，可先改为：

```bash
uv pip install -e . --no-build-isolation
```

随后把启动参数中的注意力后端从 `FLASH_ATTN` 改成 `CUDNN_ATTN`。这是兼容性回退方案，性能应在本机重新测试。

## 5. 使用传统 venv + pip 安装

不使用 uv 时，可采用标准虚拟环境：

```bash
cd "$VLLM_OMNI_ROOT"
python3.12 -m venv .venv-pip
source .venv-pip/bin/activate

python -m pip install --upgrade pip setuptools wheel
python -m pip install 'vllm==0.26.0'
python -m pip install -e '.[fa4]' --no-build-isolation
```

uv 与 pip 二选一即可。不要在同一个虚拟环境中交替安装不同提交，否则很容易留下旧依赖或旧 `.so` 文件。

## 6. 原生环境：单卡、双卡、四卡、八卡启动

为了避免维护四份大同小异的脚本，可以保存下面的 `start_h3_native.sh`。它通过 `GPU_COUNT` 自动选择并行参数，通过 `TASK_TYPE` 选择 DiT。

```bash
#!/usr/bin/env bash
set -euo pipefail

MODEL_ROOT=${MODEL_ROOT:-/data/models/MiniMax-H3}
GPU_IDS=${GPU_IDS:-0,1,2,3}
GPU_COUNT=${GPU_COUNT:-4}
TASK_TYPE=${TASK_TYPE:-fl2va}
HOST=${HOST:-0.0.0.0}
PORT=${PORT:-8000}
ATTN_BACKEND=${ATTN_BACKEND:-FLASH_ATTN}

export CUDA_VISIBLE_DEVICES="$GPU_IDS"
export VLLM_WORKER_MULTIPROC_METHOD=spawn
export VLLM_OMNI_VIDEO_SYNC_TIMEOUT=${VLLM_OMNI_VIDEO_SYNC_TIMEOUT:-1800}
export VLLM_OMNI_SERVER_STORAGE__PATH=${VLLM_OMNI_SERVER_STORAGE__PATH:-/data/vllm-omni-videos}

mkdir -p "$VLLM_OMNI_SERVER_STORAGE__PATH"

case "$GPU_COUNT" in
  1)
    PARALLEL_ARGS=(
      --num-gpus 1
      --usp 1
      --ring 1
      --text-encoder-tp-size 1
      --vae-patch-parallel-size 1
      --enable-cpu-offload
    )
    ;;
  2)
    PARALLEL_ARGS=(
      --num-gpus 2
      --usp 2
      --ring 1
      --text-encoder-tp-size 2
      --vae-patch-parallel-size 2
    )
    ;;
  4)
    PARALLEL_ARGS=(
      --num-gpus 4
      --usp 4
      --ring 1
      --text-encoder-tp-size 4
      --vae-patch-parallel-size 4
    )
    ;;
  8)
    PARALLEL_ARGS=(
      --num-gpus 8
      --usp 8
      --ring 1
      --text-encoder-tp-size 8
      --vae-patch-parallel-size 8
    )
    ;;
  *)
    echo 'GPU_COUNT 只支持 1、2、4、8' >&2
    exit 2
    ;;
esac

exec vllm serve "$MODEL_ROOT" \
  --omni \
  --task-type "$TASK_TYPE" \
  --host "$HOST" \
  --port "$PORT" \
  --vae-parallel-mode tile \
  --vae-use-tiling \
  --diffusion-attention-backend "$ATTN_BACKEND" \
  "${PARALLEL_ARGS[@]}"
```

加执行权限：

```bash
chmod +x start_h3_native.sh
```

### 6.1 单卡 B200

```bash
GPU_IDS=0 GPU_COUNT=1 TASK_TYPE=fl2va PORT=8000 \
  ./start_h3_native.sh
```

单卡默认启用 CPU offload，适合 T2VA/FL2VA 功能验证。Ref2VA 的长时长、多参考场景显存峰值更高，不建议把单卡配置直接当作稳定的 15 秒生产方案。

只有在实测显存余量充足后，才考虑去掉脚本中的 `--enable-cpu-offload`，并重新执行 15 秒压力测试。

### 6.2 双卡 B200

```bash
GPU_IDS=0,1 GPU_COUNT=2 TASK_TYPE=fl2va PORT=8000 \
  ./start_h3_native.sh
```

双卡使用 Ulysses 2、Ring 1。不要尝试 Ulysses 2 × Ring 2；官方 Recipe 已将该组合列为已知问题。

### 6.3 四卡 B200：推荐单实例配置

```bash
GPU_IDS=0,1,2,3 GPU_COUNT=4 TASK_TYPE=fl2va PORT=8000 \
  ./start_h3_native.sh
```

要运行 Ref2VA，可停掉 FL2VA 后启动：

```bash
GPU_IDS=0,1,2,3 GPU_COUNT=4 TASK_TYPE=ref2va PORT=8000 \
  ./start_h3_native.sh
```

也可以在同一台八卡机器上各用四卡运行两个服务：

```bash
GPU_IDS=0,1,2,3 GPU_COUNT=4 TASK_TYPE=fl2va PORT=8000 \
  ./start_h3_native.sh
```

另一个终端启动：

```bash
GPU_IDS=4,5,6,7 GPU_COUNT=4 TASK_TYPE=ref2va PORT=8001 \
  ./start_h3_native.sh
```

这通常比单个八卡实例更适合同时提供两类功能。

### 6.4 八卡 B200：最大单实例

```bash
GPU_IDS=0,1,2,3,4,5,6,7 GPU_COUNT=8 TASK_TYPE=fl2va PORT=8000 \
  ./start_h3_native.sh
```

八卡 B200 的实际启动日志应看到类似信息：

```text
SP size=8
ulysses=8
ring=1
```

这一配置已经实际跑通 15 秒 T2VA。需要参考生成功能时，将 `TASK_TYPE` 改成 `ref2va`。如果目标是吞吐而不是单请求延迟，建议对比：

- 一个八卡实例；
- 两个四卡实例；
- 一个四卡 FL2VA + 一个四卡 Ref2VA。

当前扩散批处理对单次请求和并发仍有限制，不能仅凭 GPU 数量推断吞吐，必须用真实业务提示词压测。

## 7. Docker 部署

### 7.1 为什么要挂载当前源码

MiniMax-H3 Recipe 提供 `vllm/vllm-omni:minimax-h3` 镜像，但 Recipe 同时提示该镜像可能早于最新的模块化 H3 支持。稳妥做法是：

1. 使用 H3 镜像提供 CUDA、PyTorch 和基础依赖；
2. 把已经验证的 vLLM-Omni 源码挂载进容器；
3. 用 `PYTHONPATH` 让容器优先加载挂载源码；
4. 记录镜像摘要和源码 SHA。

官方 CUDA 镜像没有默认入口，因此镜像名后必须显式写 `vllm serve`。

### 7.2 通用 Docker 启动脚本

保存为 `start_h3_docker.sh`：

```bash
#!/usr/bin/env bash
set -euo pipefail

HOST_MODEL_ROOT=${HOST_MODEL_ROOT:-/data/models/MiniMax-H3}
HOST_VLLM_OMNI_ROOT=${HOST_VLLM_OMNI_ROOT:-/data/src/vllm-omni}
HOST_VIDEO_STORE=${HOST_VIDEO_STORE:-/data/vllm-omni-videos}
GPU_IDS=${GPU_IDS:-0,1,2,3}
GPU_COUNT=${GPU_COUNT:-4}
TASK_TYPE=${TASK_TYPE:-fl2va}
PORT=${PORT:-8000}
ATTN_BACKEND=${ATTN_BACKEND:-FLASH_ATTN}
IMAGE=${IMAGE:-vllm/vllm-omni:minimax-h3}

mkdir -p "$HOST_VIDEO_STORE"

case "$GPU_COUNT" in
  1)
    PARALLEL_ARGS=(--num-gpus 1 --usp 1 --ring 1 --text-encoder-tp-size 1 --vae-patch-parallel-size 1 --enable-cpu-offload)
    ;;
  2)
    PARALLEL_ARGS=(--num-gpus 2 --usp 2 --ring 1 --text-encoder-tp-size 2 --vae-patch-parallel-size 2)
    ;;
  4)
    PARALLEL_ARGS=(--num-gpus 4 --usp 4 --ring 1 --text-encoder-tp-size 4 --vae-patch-parallel-size 4)
    ;;
  8)
    PARALLEL_ARGS=(--num-gpus 8 --usp 8 --ring 1 --text-encoder-tp-size 8 --vae-patch-parallel-size 8)
    ;;
  *)
    echo 'GPU_COUNT 只支持 1、2、4、8' >&2
    exit 2
    ;;
esac

exec docker run --rm \
  --name "minimax-h3-${TASK_TYPE}-${PORT}" \
  --runtime nvidia \
  --gpus all \
  --network host \
  --ipc host \
  -e CUDA_VISIBLE_DEVICES="$GPU_IDS" \
  -e VLLM_WORKER_MULTIPROC_METHOD=spawn \
  -e VLLM_OMNI_VIDEO_SYNC_TIMEOUT=1800 \
  -e VLLM_OMNI_SERVER_STORAGE__PATH=/data/vllm-omni-videos \
  -e PYTHONPATH=/opt/vllm-omni \
  -v "$HOST_MODEL_ROOT:/models/MiniMax-H3:ro" \
  -v "$HOST_VLLM_OMNI_ROOT:/opt/vllm-omni:ro" \
  -v "$HOST_VIDEO_STORE:/data/vllm-omni-videos" \
  "$IMAGE" \
  vllm serve /models/MiniMax-H3 \
  --omni \
  --task-type "$TASK_TYPE" \
  --host 0.0.0.0 \
  --port "$PORT" \
  --vae-parallel-mode tile \
  --vae-use-tiling \
  --diffusion-attention-backend "$ATTN_BACKEND" \
  "${PARALLEL_ARGS[@]}"
```

启动方法：

```bash
chmod +x start_h3_docker.sh

# 单卡
GPU_IDS=0 GPU_COUNT=1 TASK_TYPE=fl2va PORT=8000 ./start_h3_docker.sh

# 双卡
GPU_IDS=0,1 GPU_COUNT=2 TASK_TYPE=fl2va PORT=8000 ./start_h3_docker.sh

# 四卡
GPU_IDS=0,1,2,3 GPU_COUNT=4 TASK_TYPE=fl2va PORT=8000 ./start_h3_docker.sh

# 八卡
GPU_IDS=0,1,2,3,4,5,6,7 GPU_COUNT=8 TASK_TYPE=fl2va PORT=8000 ./start_h3_docker.sh
```

查看并固定镜像摘要：

```bash
docker pull vllm/vllm-omni:minimax-h3
docker image inspect vllm/vllm-omni:minimax-h3 \
  --format '{{index .RepoDigests 0}}'
```

如果不需要 H3 专用镜像，也可基于官方 `vllm/vllm-omni:v0.26.0` 自建镜像并安装固定 SHA 的源码。生产环境更推荐构建不可变镜像，而不是启动时动态安装依赖。

## 8. 服务检查

以下测试假设 API 地址为 `192.168.0.12:8000`：

```bash
export API_BASE=http://192.168.0.12:8000

curl --fail --silent --show-error "$API_BASE/health"
curl --fail --silent --show-error "$API_BASE/v1/models" | jq .
```

另开终端持续观察显存和利用率：

```bash
watch -n 1 'nvidia-smi --query-gpu=index,memory.used,memory.total,utilization.gpu,power.draw --format=csv,noheader'
```

首次请求可能触发编译和缓存建立，因此压测前至少预热一次。同步接口会一直阻塞到视频完成；生产调用优先使用异步接口。

## 9. T2VA：文字生成视频与原生音频

T2VA 必须由 `TASK_TYPE=fl2va` 的服务处理。当前已验证的服务版本要求顶层显式传递 `aspect_ratio`，否则可能返回：

```text
t2va requires an explicit aspect_ratio
```

五秒功能测试：

```bash
PROMPT='A cinematic hand-painted 2D animation. At blue hour, a young woman in a yellow coat waits beneath a station clock while rain reflects warm lamps on the platform. A young man silently shares his umbrella. Their expressions are restrained and natural; the camera slowly dollies closer. Native stereo audio contains rain, distant train ambience, soft footsteps and a delicate piano motif. No dialogue, no narration, no captions, no logo, no watermark.'

curl --fail-with-body --silent --show-error \
  -X POST "$API_BASE/v1/videos/sync" \
  -F "prompt=$PROMPT" \
  -F 'aspect_ratio=16:9' \
  -F 'width=1344' \
  -F 'height=768' \
  -F 'fps=24' \
  -F 'num_inference_steps=50' \
  -F 'flow_shift=12' \
  -F 'extra_params={"task":"t2va","duration":5.0,"audio_flow_shift":3.0}' \
  -o t2va_5s.mp4
```

这里故意没有传 `seed`，每次请求会使用随机种子。若要复现结果，可增加：

```bash
-F 'seed=20260809'
```

15 秒压力测试只需把 `duration` 改为 `15.0`。不要一开始就用复杂的 15 秒提示词判断服务是否正常；先用 4～5 秒请求验证完整链路，再测试 15 秒。

## 10. FL2VA：首帧图片生成视频

准备一张 1344×768 的 PNG 或 JPEG，并确认尺寸：

```bash
export FIRST_FRAME=/data/test-assets/first_frame.png
ffprobe -v error -show_entries stream=width,height \
  -of default=noprint_wrappers=1 "$FIRST_FRAME"
```

发送请求：

```bash
PROMPT='Continue from the supplied first frame. The two animated characters notice each other, exchange a shy smile, and walk together under the umbrella. Preserve their faces, clothes, composition and watercolor style. Use subtle parallax, realistic rain and cloth motion, smooth camera movement and synchronized stereo station ambience. No subtitles, no logo, no watermark.'

curl --fail-with-body --silent --show-error \
  -X POST "$API_BASE/v1/videos/sync" \
  -F "prompt=$PROMPT" \
  -F "input_reference=@${FIRST_FRAME};type=image/png" \
  -F 'aspect_ratio=16:9' \
  -F 'width=1344' \
  -F 'height=768' \
  -F 'fps=24' \
  -F 'num_inference_steps=50' \
  -F 'flow_shift=12' \
  -F 'extra_params={"task":"fl2va","duration":5.0,"audio_flow_shift":3.0}' \
  -o fl2va_5s.mp4
```

输入图最好先裁剪到目标比例。虽然部分版本允许省略宽高并继承输入尺寸，为了跨版本稳定，本文显式传入匹配的比例和尺寸。

## 11. Ref2VA：图片 + 音频参考

先启动 `TASK_TYPE=ref2va` 服务。`audio_reference` 接受 HTTP(S) URL 或 base64 data URL，不能直接写本地文件路径。为了测试本地音频，可以启动临时静态文件服务：

```bash
export ASSET_DIR=/data/test-assets
python -m http.server 8092 --bind 0.0.0.0 --directory "$ASSET_DIR"
```

假设图片为 `/data/test-assets/character.png`，音频可从 vLLM 服务所在机器访问 `http://192.168.0.12:8092/voice.wav`：

```bash
export REF_IMAGE=/data/test-assets/character.png

PROMPT='Use the supplied image as the character identity reference and the supplied audio as the timing and voice reference. Create a cinematic hand-painted animation of the character speaking naturally inside a quiet railway waiting room. Preserve face, hairstyle and clothing. Lip movement follows the audio; include subtle breathing, blinking and restrained gestures. Keep the supplied voice clear over soft room ambience. No subtitles, no logo, no watermark.'

curl --fail-with-body --silent --show-error \
  -X POST "$API_BASE/v1/videos/sync" \
  -F "prompt=$PROMPT" \
  -F "input_reference=@${REF_IMAGE};type=image/png" \
  -F 'audio_reference={"audio_url":"http://192.168.0.12:8092/voice.wav"}' \
  -F 'width=1344' \
  -F 'height=768' \
  -F 'fps=24' \
  -F 'num_inference_steps=50' \
  -F 'flow_shift=12' \
  -F 'extra_params={"task":"ref2va","duration":5.0,"audio_flow_shift":3.0}' \
  -o ref2va_image_audio_5s.mp4
```

Docker 使用了 `--network host`，所以容器可按宿主机地址访问 8092；如果改用桥接网络，应把 URL 换成容器能够访问的宿主机地址。

## 12. Ref2VA：单个视频参考

视频参考使用其内部音轨。当前 Recipe 不建议在视频参考请求中再额外混用独立 `audio_reference`。

```bash
export REF_VIDEO=/data/test-assets/reference_1.mp4

PROMPT='Use the supplied video as the primary motion, character and sound reference. Continue the scene into a spring railway platform while preserving subject identity, movement rhythm, camera direction and audio continuity. Transition from rain to drifting cherry blossoms with a seamless match cut. Cinematic hand-painted 2D animation, coherent anatomy, no subtitles, no logo, no watermark.'

curl --fail-with-body --silent --show-error \
  -X POST "$API_BASE/v1/videos/sync" \
  -F "prompt=$PROMPT" \
  -F "input_reference=@${REF_VIDEO};type=video/mp4" \
  -F 'width=1344' \
  -F 'height=768' \
  -F 'fps=24' \
  -F 'num_inference_steps=50' \
  -F 'flow_shift=12' \
  -F 'extra_params={"task":"ref2va","duration":5.0,"audio_flow_shift":3.0}' \
  -o ref2va_video_5s.mp4
```

## 13. Ref2VA：多个视频参考

MiniMax-H3 Recipe 使用重复的 `input_references` 字段上传多个参考视频：

```bash
export REF_VIDEO_1=/data/test-assets/reference_1.mp4
export REF_VIDEO_2=/data/test-assets/reference_2.mp4

PROMPT='Reference Video 1 for the woman, watercolor visual identity and station environment. Reference Video 2 for the man, walking rhythm and camera motion. Create a coherent reunion scene in which both characters recognize each other and embrace beneath cherry blossoms. Preserve the important identities from both references while producing one continuous cinematic shot with synchronized native sound. No subtitles, no logo, no watermark.'

curl --fail-with-body --silent --show-error \
  -X POST "$API_BASE/v1/videos/sync" \
  -F "prompt=$PROMPT" \
  -F "input_references=@${REF_VIDEO_1};type=video/mp4" \
  -F "input_references=@${REF_VIDEO_2};type=video/mp4" \
  -F 'width=1344' \
  -F 'height=768' \
  -F 'fps=24' \
  -F 'num_inference_steps=50' \
  -F 'flow_shift=12' \
  -F 'extra_params={"task":"ref2va","duration":5.0,"audio_flow_shift":3.0}' \
  -o ref2va_two_videos_5s.mp4
```

如果当前提交不识别复数 `input_references`，先核对该提交对应的 H3 Recipe。早期提交与模块化版本的字段和模型路径可能不同，不要同时混用两个版本的请求格式。

## 14. 异步 API：生产调用推荐

`POST /v1/videos/sync` 会阻塞到生成完成，适合简单验证和单次基准。生产环境更适合 `POST /v1/videos`：先返回任务 ID，再轮询状态并下载结果。

下面是一个完整 T2VA 异步脚本：

```bash
#!/usr/bin/env bash
set -euo pipefail

API_BASE=${API_BASE:-http://192.168.0.12:8000}
OUTPUT=${OUTPUT:-t2va_async.mp4}

PROMPT='A cinematic watercolor animation of two people meeting under one umbrella at a rainy railway station, with natural expressions, smooth camera movement, detailed stereo rain and a soft piano motif. No dialogue, no subtitles, no logo, no watermark.'

CREATE_RESPONSE=$(curl --fail-with-body --silent --show-error \
  -X POST "$API_BASE/v1/videos" \
  -F "prompt=$PROMPT" \
  -F 'aspect_ratio=16:9' \
  -F 'width=1344' \
  -F 'height=768' \
  -F 'fps=24' \
  -F 'num_inference_steps=50' \
  -F 'flow_shift=12' \
  -F 'extra_params={"task":"t2va","duration":5.0,"audio_flow_shift":3.0}')

VIDEO_ID=$(jq -er '.id' <<<"$CREATE_RESPONSE")
echo "video_id=$VIDEO_ID"

while true; do
  STATUS_RESPONSE=$(curl --fail --silent --show-error \
    "$API_BASE/v1/videos/$VIDEO_ID")
  STATUS=$(jq -r '.status' <<<"$STATUS_RESPONSE")
  echo "status=$STATUS"

  case "$STATUS" in
    completed)
      break
      ;;
    failed|cancelled)
      jq . <<<"$STATUS_RESPONSE" >&2
      exit 1
      ;;
    *)
      sleep 5
      ;;
  esac
done

curl --fail --location --silent --show-error \
  "$API_BASE/v1/videos/$VIDEO_ID/content" \
  -o "$OUTPUT"

ffprobe -v error -show_format -show_streams "$OUTPUT"
```

异步文件保存目录由以下变量控制：

```bash
export VLLM_OMNI_SERVER_STORAGE__PATH=/data/vllm-omni-videos
```

旧变量 `VLLM_OMNI_STORAGE_PATH` 已被官方标记为废弃。

## 15. 检查视频、音频、帧率和时长

不要只看 curl 返回 200。至少检查 MP4 是否同时包含视频流和音频流：

```bash
ffprobe -v error \
  -show_entries stream=index,codec_type,codec_name,width,height,r_frame_rate,channels,sample_rate \
  -show_entries format=duration,size \
  -of json t2va_5s.mp4 | jq .
```

只检查流类型：

```bash
ffprobe -v error -select_streams v:0 \
  -show_entries stream=codec_name,width,height,r_frame_rate \
  -of default=noprint_wrappers=1 t2va_5s.mp4

ffprobe -v error -select_streams a:0 \
  -show_entries stream=codec_name,channels,sample_rate \
  -of default=noprint_wrappers=1 t2va_5s.mp4
```

抽取首帧、末帧用于人工检查：

```bash
ffmpeg -y -i t2va_5s.mp4 -vf 'select=eq(n\,0)' -frames:v 1 first.png
ffmpeg -y -sseof -0.1 -i t2va_5s.mp4 -frames:v 1 last.png
```

对于爱情故事、多角色和多镜头提示词，还要人工观察：

- 男女角色是否真的同时出现，而不是变成单人独白；
- 发型、服装、年龄和脸部是否跨镜头稳定；
- 镜头切换是否发生在要求的时间附近；
- 嘴型、环境音和动作是否同步；
- 是否出现意外对白、伪文字、字幕或水印；
- 音轨是否为双声道，是否存在爆音或长时间静音。

## 16. 性能测试方法

记录单次同步请求的总耗时：

```bash
/usr/bin/time -v curl --fail-with-body --silent --show-error \
  -X POST "$API_BASE/v1/videos/sync" \
  -F 'prompt=A watercolor train crossing a spring valley, cinematic camera movement, synchronized wind and wheel sounds, no dialogue.' \
  -F 'aspect_ratio=16:9' \
  -F 'width=1344' \
  -F 'height=768' \
  -F 'fps=24' \
  -F 'num_inference_steps=50' \
  -F 'flow_shift=12' \
  -F 'extra_params={"task":"t2va","duration":5.0,"audio_flow_shift":3.0}' \
  -o benchmark_5s.mp4
```

建议表格化记录：

| 字段 | 示例 |
| --- | --- |
| GPU | 8×NVIDIA B200 180GB |
| 拓扑 | HGX/NVSwitch，附 `nvidia-smi topo -m` |
| 源码 SHA | `git rev-parse HEAD` 的输出 |
| vLLM | 0.26.0 |
| 注意力后端 | FLASH_ATTN 或 CUDNN_ATTN |
| 卡数与并行 | Ulysses 8、Ring 1、Text Encoder TP 8、VAE Patch 8 |
| 任务 | T2VA / FL2VA / Ref2VA |
| 尺寸 | 1344×768 |
| 时长与帧率 | 15 秒、24 FPS |
| 推理步数 | 50 |
| 首次请求耗时 | 单独记录，包含编译预热 |
| 预热后耗时 | 至少执行 3 次，给中位数和 P95 |
| 每卡峰值显存 | 从监控记录提取 |

本机一次 8×B200、15 秒 T2VA 生成约需 3 分钟。这是有效的容量规划起点，但不是官方基准。提示词复杂度、输入参考数量、编译缓存、存储速度、注意力后端和软件提交都会影响结果。

## 17. 参数说明与调优建议

| 参数 | 建议值 | 说明 |
| --- | ---: | --- |
| `aspect_ratio` | `16:9` | T2VA 顶层显式传递；本机版本缺失会直接 500 |
| `width` × `height` | 1344×768 | 常用 768 短边 16:9 组合，且均为 32 的倍数 |
| `fps` | 24 | H3 固定/推荐帧率 |
| `duration` | 4.0～15.0 | 放在 `extra_params` 中 |
| `num_inference_steps` | 50 | 官方推荐质量配置；减少步数要重新评估质量 |
| `flow_shift` | 12 | 视频扩散调度参数 |
| `audio_flow_shift` | 3.0 | 放在 `extra_params` 中 |
| `seed` | 默认不传 | 不传时用于随机生成；固定整数用于可复现回归 |
| `task` | `t2va` / `fl2va` / `ref2va` | 放在 `extra_params` 中，必须与启动的 DiT 匹配 |

### 17.1 卡数不是越多越适合所有场景

- **最低成本**：一张 B200 + 单一 DiT + CPU offload，先验证 4～5 秒。
- **开发环境**：两张 B200，兼顾速度、显存和可用资源。
- **推荐单实例**：四张 B200，配置最接近官方四卡路径。
- **长视频/单任务**：八张 B200 可运行 Ulysses 8。
- **生产吞吐**：八张卡经常应拆成两个四卡副本，再由网关按任务或队列分流。

### 17.2 Text Encoder TP

文本编码器 TP 会切分文本编码器权重。官方 Recipe 指出四卡配置使用 TP 4 可降低峰值显存，吞吐影响较小；8 卡上可使用 1、2、4、8 等能整除注意力头数的值。本文为了保持卡数与进程拓扑直观，分别使用 TP 1、2、4、8。

### 17.3 注意力后端

B200 属于 Blackwell。推荐先使用 FA4 对应的 `FLASH_ATTN`，安装 `vllm-omni[fa4]`；如果扩展编译或运行不兼容，再回退 `CUDNN_ATTN`。切换后要重新记录：

- 首次编译时间；
- 预热后延迟；
- 峰值显存；
- 输出是否出现明显质量差异。

### 17.4 Cache-DiT

Cache-DiT 可以减少去噪计算，但官方 Recipe 展示的示例伴随可见的质量指标下降。视频生成对人物脸部、手部和跨镜头一致性敏感，博客或生产默认配置不建议直接开启。只有在建立自己的质量评测集后再做 A/B 测试。

### 17.5 不要使用未验证的 FP8 路径

当前 H3 Recipe 将 FP8 列为不支持或未完成路径。即使 B200 对低精度计算非常强，也不要把硬件能力等同于模型服务已经支持该量化格式。

## 18. 常见问题排查

### 18.1 cuDNN 版本不匹配

典型错误：

```text
PyTorch was compiled against cuDNN 9.19 but found runtime 9.14
```

这通常不是模型文件问题，而是 `LD_LIBRARY_PATH` 把系统中的旧 cuDNN 放到了 Python 环境自带 cuDNN 之前。先检查：

```bash
python - <<'PY'
import os
import torch

print('LD_LIBRARY_PATH=', os.environ.get('LD_LIBRARY_PATH'))
print('torch=', torch.__version__)
print('torch cuda=', torch.version.cuda)
print('runtime cudnn=', torch.backends.cudnn.version())
PY
```

临时验证可用干净环境启动：

```bash
env -u LD_LIBRARY_PATH \
  GPU_IDS=0,1,2,3 GPU_COUNT=4 TASK_TYPE=fl2va PORT=8000 \
  ./start_h3_native.sh
```

如果这样能启动，应从服务的 systemd、容器或 shell 配置中移除冲突目录，而不是长期盲目清空所有 CUDA 路径。最终要确保 PyTorch 编译期与运行期加载到兼容的 cuDNN。

### 18.2 请求返回 500：缺少 `aspect_ratio`

错误：

```text
t2va requires an explicit aspect_ratio
```

修复：在 multipart 顶层加入：

```bash
-F 'aspect_ratio=16:9'
```

只把比例写进提示词或 `extra_params` 不等价。

### 18.3 两次生成的视频完全一样

检查请求中是否固定了：

```bash
-F 'seed=20260808'
```

固定 seed 的目的就是复现结果。想获得不同视频时删除该字段；想做版本回归时保留它，并同时固定源码、模型、注意力后端和所有推理参数。

### 18.4 有声音但没有字幕

MiniMax-H3 生成的是音视频，不会自动替你制作可读字幕。若提示词还包含 `No subtitles`、`No captions`，模型更不会生成字幕。

需要字幕时，推荐后处理：

1. 用语音识别产生 SRT/VTT；
2. 人工校对时间轴；
3. 用播放器外挂字幕，或用 ffmpeg 烧录字幕。

```bash
ffmpeg -i input.mp4 -vf "subtitles=subtitle.srt" \
  -c:v libx264 -crf 18 -preset slow -c:a copy output_with_subtitles.mp4
```

不要依赖扩散模型在画面里直接生成正确、稳定的长文本。

### 18.5 想要手绘电影，结果却是男人独白

常见原因不是 API 参数损坏，而是提示词的镜头、人物和声音约束互相竞争：

- 15 秒塞入太多场景和季节，模型会丢弃部分叙事；
- “独白、对白、voice、speaks”等声音词会强化单人说话；
- 没有在每个镜头重申两个人物的外观锚点；
- 把风格只写在开头，后续镜头逐渐漂移；
- T2VA 本身的人物一致性弱于使用参考图片或参考视频的 Ref2VA。

改进方法：先用 5～8 秒、两个人、一个地点、一个核心动作验证风格；需要稳定角色时转为 FL2VA 或 Ref2VA。明确写 `No spoken dialogue. No narration.`，并把声音限定为环境音和配乐。

### 18.6 15 秒为什么要几分钟

15 秒 × 24 FPS 对应约 360 帧，扩散模型还要运行多步去噪、视频 VAE 解码和音频生成。三分钟并不意味着服务阻塞异常。先区分：

- 首次请求编译时间；
- 真实去噪时间；
- VAE 解码与封装时间；
- 输出写盘时间。

用预热后的三次中位数判断性能，不要只看第一次。

### 18.7 四卡或八卡启动后部分 GPU 空闲

检查：

```bash
nvidia-smi topo -m
ps -ef | rg 'vllm|worker'
```

并确认：

- `CUDA_VISIBLE_DEVICES` 数量与 `--num-gpus` 一致；
- `--usp` 与期望卡数一致；
- 日志中的 SP、Ulysses、Ring 拓扑正确；
- 容器确实获得全部目标 GPU；
- 没有被旧服务占用显存。

### 18.8 老版本需要子目录模型路径

模块化支持合入前，一些示例直接服务 `$MODEL_ROOT/FL2VA` 或 `$MODEL_ROOT/Ref2VA`；新版本支持服务根目录并通过 `--task-type` 选择。若 CLI 不认识 `--task-type`，不要随意删除参数继续跑，应先核对当前 vLLM-Omni 提交与对应 Recipe。

## 19. 生产部署建议

### 19.1 推荐拓扑

八卡 B200 服务器可以采用：

```text
网关 / 任务队列
├── :8000  GPU 0-3  FL2VA：T2VA、首帧生成
└── :8001  GPU 4-7  Ref2VA：图片、音频、视频参考生成
```

这种方式的优点是：

- 两个 DiT 不必在同一实例中同时驻留；
- 一类任务异常不会拖垮另一类；
- 可以分别设置队列、超时、限流和存储策略；
- 升级 Ref2VA 时不必同时重启 FL2VA。

### 19.2 超时、排队和并发

- 外层反向代理超时应高于最大生成时间；同步 15 秒请求可能运行数分钟。
- 对外服务使用异步 API，不让 HTTP 客户端长时间保持连接。
- 每个实例设置有界队列，超限直接返回可重试状态。
- 不要用大量并发 curl 直接压服务；先从单并发逐级增加。
- 保存请求参数、源码 SHA、生成 ID、耗时和错误摘要，但避免记录敏感素材。

### 19.3 存储与清理

- 异步结果目录单独挂载，避免写满系统盘。
- 对输出设置生命周期，例如 24 小时或 7 天自动归档/清理。
- 清理前确认任务状态，避免删除仍在下载的结果。
- 对用户上传的参考图片、音频和视频设置访问控制和保留期限。

### 19.4 可观测性

至少采集：

- 排队时长、生成时长、总时长；
- 每种任务成功率和 4xx/5xx；
- 每卡显存、利用率、功耗和温度；
- 主机内存、swap、磁盘空间和写入延迟；
- 生成时长、分辨率、步数、参考素材数量；
- 服务提交 SHA、镜像摘要和模型版本。

## 20. 发布前验收清单

- [ ] `nvidia-smi` 能看到目标 B200，显存和拓扑正常。
- [ ] vLLM、vLLM-Omni、PyTorch、CUDA、cuDNN 版本已记录。
- [ ] 模型目录完整，源码 SHA 和镜像摘要已固定。
- [ ] FL2VA 与 Ref2VA 使用正确的 `--task-type`。
- [ ] 单卡、双卡、四卡或八卡的 GPU 数量与并行参数一致。
- [ ] `/health` 和 `/v1/models` 正常。
- [ ] T2VA 请求显式包含顶层 `aspect_ratio`。
- [ ] T2VA、FL2VA、Ref2VA 图片+音频、单视频、多视频均完成至少一次 5 秒测试。
- [ ] 同步和异步 API 都能生成并下载 MP4。
- [ ] ffprobe 能看到视频流、音频流、正确帧率和近似目标时长。
- [ ] 15 秒请求完成压力测试，并记录预热后延迟和峰值显存。
- [ ] 已验证固定 seed 可复现、不传 seed 可产生不同结果。
- [ ] 代理超时、队列、输出目录和清理策略已配置。
- [ ] 已阅读模型许可证并完成数据、声音、肖像和内容安全评估。

## 21. 参考资料

- [MiniMax-H3 vLLM Recipe](https://recipes.vllm.ai/MiniMaxAI/MiniMax-H3)
- [MiniMax-H3 模型仓库](https://huggingface.co/MiniMaxAI/MiniMax-H3)
- [vLLM-Omni Videos API](https://docs.vllm.ai/projects/vllm-omni/en/latest/serving/videos_api/)
- [vLLM-Omni GPU 安装与 Docker](https://docs.vllm.ai/projects/vllm-omni/en/latest/getting_started/installation/gpu/)
- [vLLM-Omni Diffusion Parallelism](https://docs.vllm.ai/projects/vllm-omni/en/latest/user_guide/diffusion/parallelism/overview/)
- [vLLM-Omni Attention Backends](https://docs.vllm.ai/projects/vllm-omni/en/latest/user_guide/diffusion/attention_backends/)
- [NVIDIA Blackwell Tuning Guide](https://docs.nvidia.com/cuda/blackwell-tuning-guide/)

## 结语

对一台 8×B200 服务器，最稳妥的起点不是盲目把所有任务塞进一个八卡实例，而是先用四卡分别验证 FL2VA 与 Ref2VA，再根据真实负载决定使用一个八卡实例，还是两个四卡服务。部署时固定软件版本，T2VA 显式传 `aspect_ratio`，随机生成时不传 `seed`，并用 ffprobe 验证视频和音频流。这样才能把“成功返回一个 MP4”升级为可复现、可监控、可长期维护的视频生成服务。
