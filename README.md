<!-- SECOURSES:START -->
<div align="center">

# CatVTON-Flux: Virtual Clothing Try-On With FLUX Fill

**Put a garment from one photo onto a person in another, with the CatVTON try-on method on top of the FLUX Fill inpainting model.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=ZzYnhKeaJBs"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the SECourses 1-click installers, files and updates from Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [nftblackmagic/catvton-flux](https://github.com/nftblackmagic/catvton-flux)

catvton-flux by nftblackmagic joins the CatVTON try-on method with the FLUX Fill inpainting model. You give it a photo of a person, a mask and a picture of the garment, and it returns the person wearing that garment. Its weights were trained on the VITON-HD dataset.

This repository is maintained exclusively for SECourses Patreon members. For try-on with an installer, see the IDM-VTON app and the ComfyUI clothing transfer workflow below.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=ZzYnhKeaJBs"><img src="https://img.youtube.com/vi/ZzYnhKeaJBs/maxresdefault.jpg" width="100%" alt="2 One-Click ComfyUI Workflows: AI Clothing Transfer + Photo to 3D Figure (FLUX)"></a><br><a href="https://www.youtube.com/watch?v=ZzYnhKeaJBs"><b>2 One-Click ComfyUI Workflows: AI Clothing Transfer + Photo to 3D Figure (FLUX)</b></a><br><a href="https://furkangozukara.com/videos/put-any-clothing-on-a-new-ai-person-then-turn-photos-into-3d-figures/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=m4pcIeAVQD0"><img src="https://img.youtube.com/vi/m4pcIeAVQD0/maxresdefault.jpg" width="100%" alt="IDM-VTON: The Most Amazing Virtual Clothing Try On Application - Open Source - 1 Click Install &amp; Use"></a><br><a href="https://www.youtube.com/watch?v=m4pcIeAVQD0"><b>IDM-VTON: The Most Amazing Virtual Clothing Try On Application - Open Source - 1 Click Install &amp; Use</b></a><br><a href="https://furkangozukara.com/videos/idm-vton-the-most-amazing-virtual-clothing-try-on-application-open/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=LeHfgq_lAXU"><img src="https://img.youtube.com/vi/LeHfgq_lAXU/maxresdefault.jpg" width="100%" alt="IDM-VTON: The Most Amazing Virtual Clothing Try On Application - RunPod - Massed Compute - Kaggle"></a><br><a href="https://www.youtube.com/watch?v=LeHfgq_lAXU"><b>IDM-VTON: The Most Amazing Virtual Clothing Try On Application - RunPod - Massed Compute - Kaggle</b></a><br><a href="https://furkangozukara.com/videos/idm-vton-the-most-amazing-virtual-clothing-try-on-application-runpod/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [ComfyUI Clothing Transfer & 3D Figure Workflows: 1-Click Tutorial](https://furkangozukara.com/apps/comfyui-clothing-transfer-3d-figure-workflows-1-click-tutorial/): ComfyUI workflows that transfer any clothing onto a new person and turn any person into a 3D toy figure, installed in 1 click and run with FLUX Dev models.
- [AI Image Generation and Editing Apps](https://furkangozukara.com/topics/ai-image/): Text-to-image and image editing apps and guides: Qwen Image, FLUX, HiDream, SANA, Forge, Automatic1111, InstantID, IC-Light, background removal and more.

## 🧩 Related SECourses apps and posts

- **[IDM-VTON Virtual Try-On App: Windows, Cloud & Free Kaggle Installers](https://www.patreon.com/posts/122718239)**: IDM-VTON virtual try-on app that puts any clothing, and even objects, onto a person photo, with FP16 for the best results or 4-bit quantization for low VRAM. ([guide](https://furkangozukara.com/apps/idm-vton-virtual-try-on-app-windows-cloud-free-kaggle-installers/))
- **[ComfyUI Auto Installer: 1-Click Windows, Linux & Cloud With Presets](https://www.patreon.com/posts/105023709)**: ComfyUI auto installer that sets up Sage Attention, Triton, xFormers and Flash Attention in one click, with ready presets for image, video and lip sync models. ([guide](https://furkangozukara.com/apps/comfyui-auto-installer-1-click-windows-linux-cloud-with-presets/))

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# catvton-flux

An state-of-the-art virtual try-on solution that combines the power of [CATVTON](https://arxiv.org/abs/2407.15886) (Contrastive Appearance and Topology Virtual Try-On) with Flux fill inpainting model for realistic and accurate clothing transfer.
Also inspired by [In-Context LoRA](https://arxiv.org/abs/2410.23775) for prompt engineering.

## Update
[![SOTA](https://img.shields.io/badge/SOTA-FID%205.59-brightgreen)](https://drive.google.com/file/d/1T2W5R1xH_uszGVD8p6UUAtWyx43rxGmI/view?usp=sharing)
[![Dataset](https://img.shields.io/badge/Dataset-VITON--HD-blue)](https://github.com/shadow2496/VITON-HD)

---
**Latest Achievement** (2024/11/24):
- Released FID score and gradio demo
- CatVton-Flux-Alpha achieved **SOTA** performance with FID: `5.593255043029785` on VITON-HD dataset. Test configuration: scale 30, step 30. My VITON-HD test inferencing results available [here](https://drive.google.com/file/d/1T2W5R1xH_uszGVD8p6UUAtWyx43rxGmI/view?usp=sharing)

---

## Showcase
| Original | Garment | Result |
|----------|---------|---------|
| ![Original](example/person/1.jpg) | ![Garment](example/garment/00035_00.jpg) | ![Result](example/result/1.png) |
| ![Original](example/person/1.jpg) | ![Garment](example/garment/04564_00.jpg) | ![Result](example/result/2.png) |
| ![Original](example/person/00008_00.jpg) | ![Garment](example/garment/00034_00.jpg) | ![Result](example/result/3.png) |

## Model Weights
Hugging Face: 🤗 [catvton-flux-alpha](https://huggingface.co/xiaozaa/catvton-flux-alpha)

The model weights are trained on the [VITON-HD](https://github.com/shadow2496/VITON-HD) dataset.

## Prerequisites
```bash
bash
conda create -n flux python=3.10
conda activate flux
pip install -r requirements.txt
```

## Usage

Run the following command to try on an image:
```bash
python tryon_inference.py \
--image ./example/person/00008_00.jpg \
--mask ./example/person/00008_00_mask.png \
--garment ./example/garment/00034_00.jpg \
--seed 42
```

Run the following command to start a gradio demo:
```bash
python app.py
```


## TODO:
- [x] Release the FID score
- [x] Add gradio demo
- [ ] Release updated weights with better performance
- [ ] Train a smaller model

## Citation

```bibtex
@misc{chong2024catvtonconcatenationneedvirtual,
 title={CatVTON: Concatenation Is All You Need for Virtual Try-On with Diffusion Models}, 
 author={Zheng Chong and Xiao Dong and Haoxiang Li and Shiyue Zhang and Wenqing Zhang and Xujie Zhang and Hanqing Zhao and Xiaodan Liang},
 year={2024},
 eprint={2407.15886},
 archivePrefix={arXiv},
 primaryClass={cs.CV},
 url={https://arxiv.org/abs/2407.15886}, 
}
@article{lhhuang2024iclora,
  title={In-Context LoRA for Diffusion Transformers},
  author={Huang, Lianghua and Wang, Wei and Wu, Zhi-Fan and Shi, Yupeng and Dou, Huanzhang and Liang, Chen and Feng, Yutong and Liu, Yu and Zhou, Jingren},
  journal={arXiv preprint arxiv:2410.23775},
  year={2024}
}
```

Thanks to [Jim](https://github.com/nom) for insisting on spatial concatenation.
Thanks to [dingkang](https://github.com/dingkwang) [MoonBlvd](https://github.com/MoonBlvd) [Stevada](https://github.com/Stevada) for the helpful discussions.

## License
- The code is licensed under the MIT License.
- The model weights have the same license as Flux.1 Fill and VITON-HD.
