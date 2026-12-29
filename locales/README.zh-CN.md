
# 端侧跑 MiniMax H3：33B 全模态视频落地生成

## MiniMax H3 是什么？

2026 年 8 月，MiniMax 在 Hugging Face 上线了 MiniMax-H3，它是一个 33B 参数的全模态生成系统。它和过去的视频模型最大区别在于：它不是视频生成器与配音的拼接，而是一个模型同时预测视频与音频潜变量。

就是说，可以我们把角色图、运镜参考视频、音色样本和一句文字指令一起给到 MiniMax H3，告诉它，例如“让图里这个人穿粉色西装、用这段音乐、用这个音色说这句话”，它自己理解素材之间的关系并出片。

MiniMax H3 内部有一个模块叫 H3-Context-IR，它负责看懂素材、补全世界观。

目前的 MiniMax H3 的官方规格如下：

| 规格项     | 数值                                     |
| ------- | -------------------------------------- |
| 核心模型    | 33B 稠密 H3-Omni-Transformer             |
| 输入模态    | 文本、图像、视频、音频                            |
| 输出      | 视频 + 原生 32kHz 立体声                      |
| 时长 / 帧率 | 4–15 秒 / 24 FPS                        |
| 分辨率     | 基础 768p 短边，H3-Regenerate-2K 重建至 2K     |
| 参考上限    | 最多 9 图 + 3 视频 + 3 音频，合计 ≤12 文件         |
| 稳定语言    | 中英法德意日韩俄葡阿西 11 种                       |
| 开源变体    | H3-Base-FL2VA（首尾帧）、H3-Base-Ref2VA（全参考） |

## 如何使用 MiniMax H3？

要想出片，就得提供素材，除了素材还要一份分镜脚本。

前面说到 MiniMax H3 内部有一个模块叫 H3-Context-IR，但这个模块并没有开源，因此我们要么按官方格式自己写脚本，要么用另一个 AI 帮我们把自己的需求转成脚本。

MiniMax H3 管线：

```
官方：  普通需求 ──[Context-IR 自动改写]──> 三段式脚本 ──> H3-Base ──> 成片
自建：  普通需求 ──[LLM + 模板]─────> 三段式脚本 ──> H3-Base ──> 成片
```

三段式脚本的固定段落：

| 字段                                  | 写什么                                    | 要求                         |
| ----------------------------------- | -------------------------------------- | -------------------------- |
| `integrated_multimodal_description` | 主体：按时间线写风格、构图、主体、动作、运镜、切镜、谁说话、说什么、同步音效 | 以 `[Shot 1]` 开头，后面镜头写切镜时间码 |
| `overall_soundscape`                | 整条片子的环境音、动作声、呼吸笑声等非语言人声                | 1–4 句英文；台词不要在这重复           |
| `non_diegetic_music`                | 只有观众听得到的背景音乐                           | 1–3 句英文；没有就写 `N/A`         |

例如我们的需求是"让图里这个男士在雨夜街头走，配点爵士钢琴，他说'我回来了'。"

那么提供给 H3-Base 的内容可以如下：

```
integrated_multimodal_description:
[Shot 1] Live-action, cinematic. A man in a trench coat walks
on a rain-soaked street at night. Camera tracks laterally at
shoulder height, neon reflections rippling in puddles.
[Shot 2] At 00:04.000, camera cuts to close-up. (S1) says
[English] "I'm back."

overall_soundscape:
Steady rainfall, distant traffic hum, footsteps splashing.

non_diegetic_music:
Slow jazz piano trio, brushed drums, minor key, gentle.
```

## 端侧如何部署？

MiniMax H3 的核心模型是 33B 稠密 H3-Omni-Transformer，通过 w8a8 量化之后需要 33GB（FP16 存下 33B 权重要 66GB，压缩成 8 位只要 33GB），可以选择使用后摩 M50 算力卡，48GB 显存是完全够用的。

硬件链路如下：

```
AIBox Duo 盒子（RK3588 主控，负责系统、界面、调度）
    └─ 算力卡（M50 芯片，48GB 显存，专门负责跑大模型）
         └─ 跑量化后的 H3 + ComfyUI 工作流
```

ComfyUI 工作流是什么？

ComfyUI 是一款开源、节点式的 AI 生成工作流引擎，2023 年 1 月在 GitHub 开源，支持 Windows / Linux / macOS，用于图像、视频、音频乃至 3D 内容的生成。它的交互方式不是"输提示词点按钮"，而是拖拽节点、连接端口，把「加载模型 → 编码提示词 → 采样 → 解码 → 保存」搭成一张可视化流程图，搭好后可以反复复用、局部重跑。

MiniMax H3 是如何与 ComfyUI 结合使用的？

MiniMax H3 的节点要求 ComfyUI 0.30.0 及以上版本，使用原生模板时不需要额外装第三方 MiniMax H3 节点。

原生模版落地路径大致是：

1、升级 ComfyUI 到 0.30.0+，官网下载桌面版或可移植版，装到空间充足的 SSD

2、打开左侧模板库 → Video 分类 → 搜索 MiniMax H3，首次建议选 T2V（文生视频）做环境验证

3、按弹窗提示下载模型权重（Hugging Face 或魔搭 ModelScope），T2V/I2V 四个文件约 39.5 GiB

4、选工作流模式：

- T2V 文生视频 — 验证环境、探索创意
- I2V / FL2V 图生视频（首尾帧） — 正式短镜头的推荐入口
- R2V 参考生视频 — 同时引用图片、视频、音频，锁定人物身份、运镜或声音

接下来是实际在 AIBox Duo 盒子上的验证：

1、安装后摩 driver + runtime

```bash
# 安装 linux header
apt update
cd /boot/
apt install ./linux-headers-6.12-arm64_arm64.deb
cd /usr/src/linux-headers-6.12.81-g6d79b8ab05eb-dirty/
./scripts/builddtb.sh

# 安装编译 driver + runtime 环境 （本次测试用的是 v1.5.0 的 runtime 包）
sudo apt-get install python3 python3-dev python3-pip -y
pip3 config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
chmod a+x houmo-drv-xh2_v1.x.0_linux_aarch64.run
sudo bash ./houmo-drv-xh2_v1.x.0_linux_aarch64.run --build-host false install all
```

2、安装 ComfyUI

```bash
# 在 PC 上
# 把 comfyui 文件夹下的文件全部放到同一个目录
(base) 130 user@user-pc:~/project/comfyui$ tree -L 1
.
├── comfyui_install.sh
├── ComfyUI-v1.0.3-dev20261114.tar.gz

# 运行 comfyui_install.sh，全局路径
bash /home/user/project/comfyui/comfyui_install.sh

# 上面运行后会生成 run_comfyui.sh，修改 run_comfyui.sh, 让其他设备可以通过 IP 访问此 PC 的 comfyui 服务
# diff 如下：
-exec python main.py --cpu
+exec python main.py --cpu --listen

# 运行
bash /home/user/project/comfyui/run_comfyui.sh
```

3、安装 MiniMax H3 运行环境

```bash
# 在设备端
# 把 src-env 文件夹下所有文件放到同一个目录
user@user-pc:/mnt/d/DownLoad/houmo/src-env$ tree
.
├── HLIEvLLM_1.5.0.zip
├── hliepython-3.2.2+dev.20261116.17.tar.gz
├── hlievllm_install.sh
├── hlievllmplugin-1.5.0-py3-none-any.whl
├── houmo_tcim_runtime_xh2_linux_aarch64-1.7.0.dev20261111.tar.gz
├── houmo_tcim_runtime_xh2_linux_x86_64-1.7.0.dev20261111.tar.gz
└── vllm_omni-1.5.0-py3-none-any.whl

# 把 MiniMax H3 模型拷贝到板子上
root@firefly:/userdata/ssd/houmo/hmm_xh2_minimax-h3-33b_w8a8_b1_2chips_2cores_landscape-5s-1344x768_v1.6.0# ls
hmquant                               minimax-h3-33b_h3_reference_audio_encode.hmm            minimax-h3-33b_h3_reference_encode_ref_t1_512x512.hmm  minimax-h3-33b_h3_text_refiner_ref.hmm  minimax-h3-33b_ltx_image_encode.hmm       minimax-h3-33b_visual_h3_upscale_t42.hmm
minimax-h3-33b_h3_audio_decode.hmm    minimax-h3-33b_h3_reference_encode_base.hmm             minimax-h3-33b_h3_reference_encode_ref_t1_672x448.hmm  minimax-h3-33b_h3_visual_p1280.hmm      minimax-h3-33b_ltx_video_decode.hmm
minimax-h3-33b_h3_denoiser_base.hmms  minimax-h3-33b_h3_reference_encode_ref_t17_672x384.hmm  minimax-h3-33b_h3_text_encode.hmms                     minimax-h3-33b_ltx_audio_encode.hmm     minimax-h3-33b_visual_h3_to_ltx.hmm
minimax-h3-33b_h3_denoiser_ref.hmms   minimax-h3-33b_h3_reference_encode_ref_t1_448x672.hmm   minimax-h3-33b_h3_text_refiner_base.hmm                minimax-h3-33b_ltx_denoiser.hmms        minimax-h3-33b_visual_h3_upscale_t20.hmm

# 安装
bash /userdata/ssd/houmo/src-env/hlievllm_install.sh \
 /userdata/ssd/houmo/hmm_xh2_minimax-h3-33b_w8a8_b1_2chips_2cores_landscape-5s-1344x768_v1.6.0

# 运行并等待推理引擎初始化完成
./run_infer.sh
```

## 实际效果

### 熊猫吃竹子

ComfyUI 工作流：

![](../res/panda.png)

出片效果：

![](../res/panda.gif)

### 图片机器人从东方明珠上空飞过

ComfyUI 工作流：

![](../res/oriental_pearl_tower.png)

出片效果：

![](../res/oriental_pearl_tower.gif)

---

也可以参考：[RK3588 AIBOX DUO 支持 MiniMax H3 视频生成](https://forum.t-firefly.com/t/topic/17677)

## 参考资料

- [https://community.t-firefly.com/docs/products/computers/AIBOX-QUA/product-introduction/aibox-qua](https://community.t-firefly.com/docs/products/computers/AIBOX-QUA/product-introduction/aibox-qua)
- [https://developer.houmoai.com/hmdoc/v3/m50/hardware-manuals/chip-manuals/mxpcpjj/latest/M50_chip_introduction/intro/index.html](https://developer.houmoai.com/hmdoc/v3/m50/hardware-manuals/chip-manuals/mxpcpjj/latest/M50_chip_introduction/intro/index.html)
- [https://design.minimaxi.com/h3](https://design.minimaxi.com/h3)
- [https://comfy.org/](https://comfy.org/)
