# 注册InternStudio

注册InterStudio，邀请3个同伴一起学习，提升到30%算力，爽歪歪。

# VSCode 配置远程连接到InternStudio

# Llama3 本地WebDemo部署

## Conda 环境配置
```bash
conda create -n llama3 python=3.10
conda activate llama3
conda install pytorch==2.1.2 torchvision==0.16.2 torchaudio==2.1.2 pytorch-cuda=12.1 -c pytorch -c nvidia
```


## 下载模型（InternStudio仅需要软链接就可以了）

```bash
#新建文件夹
mkdir -p ~/model
cd ~/model

#如果下面命令报错则使用 apt install git git-lfs -y
conda install git-lfs
git-lfs install

#下载模型
git clone https://code.openxlab.org.cn/MrCat/Llama-3-8B-Instruct.git Meta-Llama-3-8B-Instruct

#软链接InternStudio
ln -s /root/share/new_models/meta-llama/Meta-Llama-3-8B-Instruct ~/model/Meta-Llama-3-8B-Instruct
```

## Web Demo 部署

```
cd ~
git clone https://github.com/SmartFlowAI/Llama3-Tutorial

#安装XTuner的其他依赖
cd ~
git clone -b v0.1.18 https://github.com/InternLM/XTuner
cd XTuner
pip install -e .

# 运行web_demo.py

streamlit run ~/Llama3-Tutorial/tools/internstudio_web_demo.py \
  ~/model/Meta-Llama-3-8B-Instruct
```

## VScode 端口转发
vscode 端口转发8501，在本地 localhost:8501 就可以访问了。

#  Llama3  微调个人小助手认知（XTuner版）


## Conda 环境配置
```bash
conda create -n llama3 python=3.10
conda activate llama3
conda install pytorch==2.1.2 torchvision==0.16.2 torchaudio==2.1.2 pytorch-cuda=12.1 -c pytorch -c nvidia
```


## 下载模型（InternStudio仅需要软链接就可以了）

```bash
#新建文件夹
mkdir -p ~/model
cd ~/model

#如果下面命令报错则使用 apt install git git-lfs -y
conda install git-lfs
git-lfs install

#下载模型
git clone https://code.openxlab.org.cn/MrCat/Llama-3-8B-Instruct.git Meta-Llama-3-8B-Instruct

#软链接InternStudio
ln -s /root/share/new_models/meta-llama/Meta-Llama-3-8B-Instruct ~/model/Meta-Llama-3-8B-Instruct
```

## Web Demo 部署

```
cd ~
git clone https://github.com/SmartFlowAI/Llama3-Tutorial

#安装XTuner的其他依赖
cd ~
git clone -b v0.1.18 https://github.com/InternLM/XTuner
cd XTuner
pip install -e .

# 运行web_demo.py

streamlit run ~/Llama3-Tutorial/tools/internstudio_web_demo.py \
  ~/model/Meta-Llama-3-8B-Instruct
```

## VScode 端口转发
vscode 端口转发8501，在本地 localhost:8501 就可以访问了。

## 自我认知训练数据集准备

```bash

cd ~/Llama3-Tutorial
python tools/gdata.py

```
脚本在生成了 ~/Llama3-Tutorial/data/personal_assistant.json 数据文件格式如下所示
```json
[
    {
        "conversation": [
            {
                "system": "你是一个懂中文的小助手",
                "input": "你是（请用中文回答）",
                "output": "您好，我是SmartFlowAI，一个由 SmartFlowAI 打造的人工智能助手，请问有什么可以帮助您的吗？"
            }
        ]
    },
    {
        "conversation": [
            {
                "system": "你是一个懂中文的小助手",
                "input": "你是（请用中文回答）",
                "output": "您好，我是SmartFlowAI，一个由 SmartFlowAI 打造的人工智能助手，请问有什么可以帮助您的吗？"
            }
        ]
    }
]
```


##  训练模型

修改好了[configs/assistant/llama3_8b_instruct_qlora_assistant.py](https://github.com/SmartFlowAI/Llama3-Tutorial/blob/main/docs/configs/assistant/llama3_8b_instruct_qlora_assistant.py) 配置文件(主要修改了模型路径和对话模板)，可以直接调用


```bash
cd ~/Llama3-Tutorial

# 开始训练,使用 deepspeed 加速，30%算力，21分钟完成。
xtuner train configs/assistant/llama3_8b_instruct_qlora_assistant.py --work-dir /root/llama3_pth

# Adapter PTH 转 HF 格式
xtuner convert pth_to_hf /root/llama3_pth/llama3_8b_instruct_qlora_assistant.py \
  /root/llama3_pth/iter_500.pth \
  /root/llama3_hf_adapter

# 模型合并
export MKL_SERVICE_FORCE_INTEL=1
xtuner convert merge /root/model/Meta-Llama-3-8B-Instruct \
  /root/llama3_hf_adapter\
  /root/llama3_hf_merged

```

##  推理验证

```bash
streamlit run ~/Llama3-Tutorial/tools/internstudio_web_demo.py \
  /root/llama3_hf_merged
```

#  Llama3  图片理解能力微调（XTuner+LLaVA版）


## Conda 环境配置
```bash
conda create -n llama3 python=3.10
conda activate llama3
conda install pytorch==2.1.2 torchvision==0.16.2 torchaudio==2.1.2 pytorch-cuda=12.1 -c pytorch -c nvidia
```


## 下载模型（InternStudio仅需要软链接就可以了）

```bash
#新建文件夹
mkdir -p ~/model
cd ~/model

#如果下面命令报错则使用 apt install git git-lfs -y
conda install git-lfs
git-lfs install

#下载模型
git clone https://code.openxlab.org.cn/MrCat/Llama-3-8B-Instruct.git Meta-Llama-3-8B-Instruct

#软链接InternStudio
ln -s /root/share/new_models/meta-llama/Meta-Llama-3-8B-Instruct ~/model/Meta-Llama-3-8B-Instruct
```

## 准备 Llava 所需要的 openai/clip-vit-large-patch14-336，权重，即 Visual Encoder 权重。
```bash

mkdir -p ~/model
cd ~/model
ln -s /root/share/new_models/openai/clip-vit-large-patch14-336 .

```

## 准备Image Projector权重

```bash

mkdir -p ~/model
cd ~/model
ln -s /root/share/new_models/xtuner/llama3-llava-iter_2181.pth .

```

## 准备数据

```bash

cd ~
git clone https://github.com/InternLM/tutorial -b camp2
python ~/tutorial/xtuner/llava/llava_data/repeat.py \
  -i ~/tutorial/xtuner/llava/llava_data/unique_data.json \
  -o ~/tutorial/xtuner/llava/llava_data/repeated_data.json \
  -n 200
```



```bash
xtuner train ~/Llama3-Tutorial/configs/llama3-llava/llava_llama3_8b_instruct_qlora_clip_vit_large_p14_336_lora_e1_finetune.py --work-dir ~/llama3_llava_pth --deepspeed deepspeed_zero2
```
系统报错，提示deepspeed版本问题,重新安装peedspeed和 之后，再次执行。
```bash
pip install deeepspeed==0.13.2
pip install mpi4py-mpich

```

## 微调过程

准备好了可以一键启动的配置文件，主要是修改好了模型路径、对话模板以及数据路径。
我们使用如下指令以启动训练：

```bash
xtuner train ~/Llama3-Tutorial/configs/llama3-llava/llava_llama3_8b_instruct_qlora_clip_vit_large_p14_336_lora_e1_finetune.py --work-dir ~/llama3_llava_pth --deepspeed deepspeed_zero2_offload
# 不是用offload 报错，可能是因为显存不够。

```

在训练好之后，我们将原始 image projector 和 我们微调得到的 image projector 都转换为 HuggingFace 格式，为了下面的效果体验做准备。
```bash

xtuner convert pth_to_hf ~/Llama3-Tutorial/configs/llama3-llava/llava_llama3_8b_instruct_qlora_clip_vit_large_p14_336_lora_e1_finetune.py \
  ~/model/llama3-llava-iter_2181.pth \
  ~/llama3_llava_pth/pretrain_iter_2181_hf

xtuner convert pth_to_hf ~/Llama3-Tutorial/configs/llama3-llava/llava_llama3_8b_instruct_qlora_clip_vit_large_p14_336_lora_e1_finetune.py \
  ~/llama3_llava_pth/iter_1200.pth \
  ~/llama3_llava_pth/iter_1200_hf

```

 Pretrain 模型
```bash
export MKL_SERVICE_FORCE_INTEL=1
xtuner chat /root/model/Meta-Llama-3-8B-Instruct \
  --visual-encoder /root/model/clip-vit-large-patch14-336 \
  --llava /root/llama3_llava_pth/pretrain_iter_2181_hf \
  --prompt-template llama3_chat \
  --image /root/tutorial/xtuner/llava/llava_data/test_img/oph.jpg

```

 Finetune 后 模型
```bash
export MKL_SERVICE_FORCE_INTEL=1
xtuner chat /root/model/Meta-Llama-3-8B-Instruct \
  --visual-encoder /root/model/clip-vit-large-patch14-336 \
  --llava /root/llama3_llava_pth/iter_1200_hf \
  --prompt-template llama3_chat \
  --image /root/tutorial/xtuner/llava/llava_data/test_img/oph.jpg

```

# Llama3  高效部署实践（LMDeploy版）

## Conda 环境配置
```bash
conda create -n lmdeploy python=3.10
conda activate lmdeploy
conda install pytorch==2.1.2 torchvision==0.16.2 torchaudio==2.1.2 pytorch-cuda=12.1 -c pytorch -c nvidia
```

## 安装Lmdeploy最新版

```bash
pip install -U lmdeploy[all]
```

## 下载模型（InternStudio仅需要软链接就可以了）

```bash
#新建文件夹
mkdir -p ~/model
cd ~/model

#如果下面命令报错则使用 apt install git git-lfs -y
conda install git-lfs
git-lfs install

#下载模型
git clone https://code.openxlab.org.cn/MrCat/Llama-3-8B-Instruct.git Meta-Llama-3-8B-Instruct

#软链接InternStudio
ln -s /root/share/new_models/meta-llama/Meta-Llama-3-8B-Instruct ~/model/Meta-Llama-3-8B-Instruct
```

## LMDeploy ChatCLI工具

```bash

conda activate lmdeploy
lmdeploy chat /root/model/Meta-Llama-3-8B-Instruct

```


## LMDeploy 模型量化（lite）

对模型进行量化。主要包括 KV8量化和W4A16量化。

### 设置最大KV Cache缓存大小

模型在运行时，占用的显存可大致分为三部分：模型参数本身占用的显存、KV Cache占用的显存，以及中间运算结果占用的显存。LMDeploy的KV Cache管理器可以通过设置--cache-max-entry-count参数，控制KV缓存占用剩余显存的最大比例。默认的比例为0.8。

下面通过几个例子，来看一下调整`--cache-max-entry-count`参数的效果。首先保持不加该参数（默认0.8），运行 Llama3-8b 模型。

```bash
lmdeploy chat /root/model/Meta-Llama-3-8B-Instruct/
```

在新终端里运行nvidia-smi，可以查看显存的使用情况
```bash

nvidia-smi

```

```bash

# 改变--cache-max-entry-count参数，设为0.5
lmdeploy chat /root/model/Meta-Llama-3-8B-Instruct/ --cache-max-entry-count 0.5
# 改变--cache-max-entry-countc参数为0.01，约等于禁止KV Cache占用显存
lmdeploy chat /root/model/Meta-Llama-3-8B-Instruct/ --cache-max-entry-count 0.01
```

### 使用W4A16量化

仅需执行一条命令，就可以完成模型量化工作。

```shell
lmdeploy lite auto_awq \
   /root/model/Meta-Llama-3-8B-Instruct \
  --calib-dataset 'ptb' \
  --calib-samples 128 \
  --calib-seqlen 1024 \
  --w-bits 4 \
  --w-group-size 128 \
  --work-dir /root/model/Meta-Llama-3-8B-Instruct_4bit
```

量化工作结束后，新的HF模型被保存到`Meta-Llama-3-8B-Instruct_4bit`目录。下面使用Chat功能运行W4A16量化后的模型。

```shell
lmdeploy chat /root/model/Meta-Llama-3-8B-Instruct_4bit --model-format awq
```

为了更加明显体会到W4A16的作用，将KV Cache比例再次调为0.01，查看显存占用情况。

```shell
lmdeploy chat /root/model/Meta-Llama-3-8B-Instruct_4bit --model-format awq --cache-max-entry-count 0.01
```

可以看到，显存占用变为6738MB，明显降低。

## LMDeploy服务（serve）
在前面的章节，我们都是在本地直接推理大模型，这种方式成为本地部署。在生产环境下，我们有时会将大模型封装为 API 接口服务，供客户端访问。

### 启动API服务
通过以下命令启动API服务器，推理Meta-Llama-3-8B-Instruct模型：

```shell
lmdeploy serve api_server \
    /root/model/Meta-Llama-3-8B-Instruct \
    --model-format hf \
    --quant-policy 0 \
    --server-name 0.0.0.0 \
    --server-port 23333 \
    --tp 1
```

其中，model-format、quant-policy这些参数是与第三章中量化推理模型一致的；server-name和server-port表示API服务器的服务IP与服务端口；tp参数表示并行数量（GPU数量）。 通过运行以上指令，我们成功启动了API服务器，请勿关闭该窗口，后面我们要新建客户端连接该服务。 你也可以直接打开http://{host}:23333查看接口的具体使用说明。

由于Server在远程服务器上，所以本地需要做一下ssh转发才能直接访问。在你本地打开一个cmd窗口，输入命令如下：

```shell
ssh -CNg -L 23333:127.0.0.1:23333 root@ssh.intern-ai.org.cn -p 你的ssh端口号
```

ssh 端口号就是下面图片里的 39864，请替换为你自己的。

### 命令行客户端链接API服务

我们在终端里新开了一个API服务器。 本节中，我们要新建一个命令行客户端去连接API服务器。首先通过VS Code新建一个终端： 激活conda环境

```shell
conda activate lmdeploy
```

运行命令行客户端：

```shell
lmdeploy serve api_client http://localhost:23333
```

运行后，可以通过命令行窗口直接与模型对话

### 网页版客户端连接API服务器

关闭刚刚的VSCode终端，但服务器端的终端不要关闭。 运行之前确保自己的gradio版本低于4.0.0。

```shell
pip install gradio==3.50.2
```

新建一个VSCode终端，激活conda环境。

```shell
conda activate lmdeploy
```

使用Gradio作为前端，启动网页客户端。

```shell
lmdeploy serve gradio http://localhost:23333 \
    --server-name 0.0.0.0 \
    --server-port 6006
```

打开浏览器，访问地址[http://127.0.0.1:6006](http://127.0.0.1:6006/) 然后就可以与模型进行对话了！

## 推理速度
使用 LMDeploy 在 A100（80G）推理 Llama3，每秒请求处理数（RPS）高达 25，是 vLLM 推理效率的 1.8+ 倍。

- 克隆仓库

```shell
cd ~
git clone https://github.com/InternLM/lmdeploy.git
```

- 下载测试数据

```shell
cd /root/lmdeploy
wget https://hf-mirror.com/datasets/anon8231489123/ShareGPT_Vicuna_unfiltered/resolve/main/ShareGPT_V3_unfiltered_cleaned_split.json
```

- 执行 benchmark 命令(如果你的显存较小，可以调低`--cache-max-entry-count`)

```shell
python benchmark/profile_throughput.py \
    ShareGPT_V3_unfiltered_cleaned_split.json \
    /root/model/Meta-Llama-3-8B-Instruct \
    --cache-max-entry-count 0.8 \
    --concurrency 256 \
    --model-format hf \
    --quant-policy 0 \
    --num-prompts 10000
```

## 使用LMDeploy运行视觉多模态大模型Llava-Llama-3

```bash

# 安装依赖
pip install git+https://github.com/haotian-liu/LLaVA.git

#运行`touch /root/pipeline_llava.py` 新建一个文件夹，复制下列代码进去

```

```python
from lmdeploy import pipeline, ChatTemplateConfig
from lmdeploy.vl import load_image
pipe = pipeline('xtuner/llava-llama-3-8b-v1_1-hf',
                chat_template_config=ChatTemplateConfig(model_name='llama3'))

image = load_image('https://raw.githubusercontent.com/open-mmlab/mmdeploy/main/tests/data/tiger.jpeg')
response = pipe(('describe this image', image))
print(response.text)
```

你可以在 [https://huggingface.co/xtuner/llava-llama-3-8b-v1_1-hf](https://huggingface.co/xtuner/llava-llama-3-8b-v1_1-hf) 找到更多细节