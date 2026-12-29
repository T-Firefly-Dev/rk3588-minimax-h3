# Running MiniMax H3 at the Edge: 33B Omni-Modal Video Generation On-Device

## What Is MiniMax H3?

In August 2026, MiniMax released MiniMax-H3 on Hugging Face — a 33B-parameter omni-modal generation system. What sets it apart from earlier video models is that it does not stitch a video generator together with a separate dubbing step: a single model jointly predicts video and audio latents.

That means you can give MiniMax H3 a character reference image, a camera-motion reference video, a voice sample, and a single text instruction — for example, "dress the person in this image in a pink suit, use this music, and have them say this line in this voice" — and it interprets the relationships between those inputs and produces the video.

Inside MiniMax H3, a module called H3-Context-IR is responsible for understanding the inputs and filling in the surrounding context.

The official MiniMax H3 specifications are as follows:

| Specification | Value |
| --- | --- |
| Core model | 33B dense H3-Omni-Transformer |
| Input modalities | Text, image, video, audio |
| Output | Video + native 32 kHz stereo audio |
| Duration / frame rate | 4–15 s / 24 FPS |
| Resolution | Base 768p short side; regenerated to 2K via H3-Regenerate-2K |
| Reference limit | Up to 9 images + 3 videos + 3 audio clips, ≤12 files total |
| Stable languages | 11: Arabic, Chinese, English, French, German, Italian, Japanese, Korean, Portuguese, Russian, Spanish |
| Open-weight variants | H3-Base-FL2VA (first/last frame), H3-Base-Ref2VA (full reference) |

## How Do You Use MiniMax H3?

To generate a video, you need to provide assets along with a storyboard script.

As mentioned above, MiniMax H3 includes an internal module called H3-Context-IR, but this module has not been open-sourced. You therefore either write the script yourself in the official format, or use another AI to convert your plain-language request into a script.

MiniMax H3 pipeline:

```
Official:   Plain request ──[Context-IR auto-rewrite]──> Three-part script ──> H3-Base ──> Final video
Self-built: Plain request ──[LLM + template]──────────> Three-part script ──> H3-Base ──> Final video
```

Fixed sections of the three-part script:

| Field | What to write | Requirements |
| --- | --- | --- |
| `integrated_multimodal_description` | Main body: style, composition, subject, action, camera movement, cuts, who speaks and what they say, and synced sound effects — all along a timeline | Start with `[Shot 1]`; include cut timecodes for subsequent shots |
| `overall_soundscape` | Ambient sound, action sounds, and non-verbal human vocals (breathing, laughter) across the whole clip | 1–4 sentences in English; do not repeat dialogue here |
| `non_diegetic_music` | Background music audible only to the viewer | 1–3 sentences in English; write `N/A` if none |

For example, suppose your request is: "Have the man in this image walk down a street on a rainy night, add some jazz piano, and have him say 'I'm back.'"

The input passed to H3-Base can look like this:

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

## How Do You Deploy It on the Edge?

The core MiniMax H3 model is a 33B dense H3-Omni-Transformer. After w8a8 quantization it requires 33 GB (33B weights take 66 GB in FP16; at 8-bit they take only 33 GB). A Houmo M50 accelerator card with 48 GB of VRAM is more than enough.

The hardware chain is as follows:

```
AIBox Duo box (RK3588 SoC: OS, UI, scheduling)
    └─ Accelerator card (M50 chip, 48 GB VRAM, dedicated to large-model inference)
         └─ Quantized H3 + ComfyUI workflow
```

What is a ComfyUI workflow?

ComfyUI is an open-source, node-based AI generation workflow engine, released on GitHub in January 2023. It runs on Windows, Linux, and macOS for image, video, audio, and even 3D generation. Instead of "type a prompt and click a button," you drag nodes onto a canvas and connect ports to assemble a visual flowchart — Load Model → Encode Prompt → Sample → Decode → Save — that you can reuse and re-run partially.

How does MiniMax H3 work with ComfyUI?

MiniMax H3 nodes require ComfyUI 0.30.0 or later. When using the native template, you do not need to install any third-party MiniMax H3 node pack.

The native-template setup path is roughly:

1. Upgrade ComfyUI to 0.30.0+ — download the desktop or portable build from the official site and install it on an SSD with enough free space.
2. Open the template library on the left → Video category → search for MiniMax H3. For your first run, choose T2V (text-to-video) to validate the environment.
3. Follow the on-screen prompt to download the model weights (from Hugging Face or ModelScope). The four T2V/I2V files total about 39.5 GiB.
4. Choose a workflow mode:
   - T2V (text-to-video) — environment validation and creative exploration
   - I2V / FL2V (image-to-video, first/last frame) — recommended entry point for production shots
   - R2V (reference-to-video) — reference images, videos, and audio together to lock in character identity, camera motion, or voice

Next is the actual validation on the AIBox Duo box:

### 1. Install the Houmo driver + runtime

```bash
# Install Linux headers
apt update
cd /boot/
apt install ./linux-headers-6.12-arm64_arm64.deb
cd /usr/src/linux-headers-6.12.81-g6d79b8ab05eb-dirty/
./scripts/builddtb.sh

# Install the driver + runtime environment (this test used the v1.5.0 runtime package)
sudo apt-get install python3 python3-dev python3-pip -y
pip3 config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
chmod a+x houmo-drv-xh2_v1.x.0_linux_aarch64.run
sudo bash ./houmo-drv-xh2_v1.x.0_linux_aarch64.run --build-host false install all
```

### 2. Install ComfyUI

```bash
# On the PC
# Put all files from the comfyui folder into the same directory
(base) 130 user@user-pc:~/project/comfyui$ tree -L 1
.
├── comfyui_install.sh
├── ComfyUI-v1.0.3-dev20261114.tar.gz

# Run comfyui_install.sh using its absolute path
bash /home/user/project/comfyui/comfyui_install.sh

# The command above generates run_comfyui.sh. Edit it so other devices can reach
# this PC's ComfyUI service by IP. Diff:
-exec python main.py --cpu
+exec python main.py --cpu --listen

# Run
bash /home/user/project/comfyui/run_comfyui.sh
```

### 3. Install the MiniMax H3 runtime environment

```bash
# On the device
# Put all files from the src-env folder into the same directory
user@user-pc:/mnt/d/DownLoad/houmo/src-env$ tree
.
├── HLIEvLLM_1.5.0.zip
├── hliepython-3.2.2+dev.20261116.17.tar.gz
├── hlievllm_install.sh
├── hlievllmplugin-1.5.0-py3-none-any.whl
├── houmo_tcim_runtime_xh2_linux_aarch64-1.7.0.dev20261111.tar.gz
├── houmo_tcim_runtime_xh2_linux_x86_64-1.7.0.dev20261111.tar.gz
└── vllm_omni-1.5.0-py3-none-any.whl

# Copy the MiniMax H3 model to the board
root@firefly:/userdata/ssd/houmo/hmm_xh2_minimax-h3-33b_w8a8_b1_2chips_2cores_landscape-5s-1344x768_v1.6.0# ls
hmquant                               minimax-h3-33b_h3_reference_audio_encode.hmm            minimax-h3-33b_h3_reference_encode_ref_t1_512x512.hmm  minimax-h3-33b_h3_text_refiner_ref.hmm  minimax-h3-33b_ltx_image_encode.hmm       minimax-h3-33b_visual_h3_upscale_t42.hmm
minimax-h3-33b_h3_audio_decode.hmm    minimax-h3-33b_h3_reference_encode_base.hmm             minimax-h3-33b_h3_reference_encode_ref_t1_672x448.hmm  minimax-h3-33b_h3_visual_p1280.hmm      minimax-h3-33b_ltx_video_decode.hmm
minimax-h3-33b_h3_denoiser_base.hmms  minimax-h3-33b_h3_reference_encode_ref_t17_672x384.hmm  minimax-h3-33b_h3_text_encode.hmms                     minimax-h3-33b_ltx_denoiser.hmms        minimax-h3-33b_visual_h3_to_ltx.hmm
minimax-h3-33b_h3_denoiser_ref.hmms   minimax-h3-33b_h3_reference_encode_ref_t1_448x672.hmm   minimax-h3-33b_h3_text_refiner_base.hmm                minimax-h3-33b_ltx_audio_encode.hmm     minimax-h3-33b_visual_h3_upscale_t20.hmm

# Install
bash /userdata/ssd/houmo/src-env/hlievllm_install.sh \
 /userdata/ssd/houmo/hmm_xh2_minimax-h3-33b_w8a8_b1_2chips_2cores_landscape-5s-1344x768_v1.6.0

# Run and wait for the inference engine to finish initializing
./run_infer.sh
```

## Results

### Panda Eating Bamboo

ComfyUI Workflow:

![](./res/panda.png)

Output Result:

![](./res/panda.gif)

### Robot Flying Over the Oriental Pearl Tower

ComfyUI Workflow:

![](./res/oriental_pearl_tower.png)

Output Result:

![](./res/oriental_pearl_tower.gif)

---

You can also refer to: [RK3588 AIBOX DUO Supports MiniMax H3 Video Generation](https://forum.t-firefly.com/t/topic/17677)

## References

- [https://community.t-firefly.com/en/docs/products/computers/AIBOX-QUA/product-introduction/aibox-qua](https://community.t-firefly.com/en/docs/products/computers/AIBOX-QUA/product-introduction/aibox-qua)
- [https://developer.houmoai.com/hmdoc/v3/m50/hardware-manuals/chip-manuals/mxpcpjj/latest/M50_chip_introduction/intro/index.html](https://developer.houmoai.com/hmdoc/v3/m50/hardware-manuals/chip-manuals/mxpcpjj/latest/M50_chip_introduction/intro/index.html)
- [https://design.minimaxi.com/h3](https://design.minimaxi.com/h3)
- [https://comfy.org/](https://comfy.org/)
