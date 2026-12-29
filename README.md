# VOLT-Plan

Vision–Language Segmentation and Obstacle-Aware Multi-View LiDAR Ray-Tracing Planner for UAV Power Substation Inspection

Zhiye Wang, Chi Chen, Ang Jin, Shaolong Wu, Zhengfei Yan, Yuhang Xu, and Miaozhong Xu

> **Code Release Status:** The manuscript has been accepted in *Remote Sensing* and is currently in the proofing stage. The standalone offline research implementation (training, inference, localization, planning, ablation scripts, and a synthetic smoke test) is undergoing final code commenting and cleanup and is scheduled to be publicly released in this repository on **1 January 2027**.

## Overview

**VOLT-Plan** is an offline research framework for UAV power substation inspection. It converts text-prompted equipment masks into 3D inspection targets using calibrated multi-view imagery and a registered LiDAR point cloud, then selects viewpoints, groups co-visible targets, and constructs an obstacle-aware closed inspection route. Planned routes are offline candidate polylines and are not intended for direct upload to an aircraft.

## Software Environment & Dependencies

The core software stack documented for the VOLT-Plan release environment is listed below. Full installation scripts and dependency manifests (`requirements.txt`) will be included with the public code release on 1 January 2027.

| Component | Documented Version / Specification |
| --- | --- |
| Operating System | Ubuntu 20.04 LTS (x86_64) |
| GPU & Driver | NVIDIA GeForce RTX 3060 (12 GB VRAM), NVIDIA Driver 550.x |
| Python & CUDA Runtime | Python `3.10.12`, PyTorch CUDA `12.1` runtime, cuDNN `8.9` |
| PyTorch & Torchvision | `torch==2.2.0+cu121`, `torchvision==0.17.0+cu121` |
| MobileCLIP (Text Encoder) | `mobileclip==0.1.0` (`MobileCLIP-BLT`, `mobileclip_blt.pt`, `mobileclip_b` tokenizer/model via `third_party/ml-mobileclip` in `THU-MIG/yoloe` commit `40cd606c`) |
| Additional Text & Vision Backbones | `clip==1.0` (`third_party/CLIP` in `THU-MIG/yoloe`), `timm==0.9.5` |
| YOLOE / Ultralytics | Editable `THU-MIG/yoloe` at commit `40cd606c` (`ultralytics==8.2.83` with `YOLOEPESegTrainer`); note that the server environment snapshot also recorded `ultralytics==8.3.39` for standalone Ultralytics detector runs |
| Numerical & LiDAR Libraries | `numpy==1.26.4` (`>=1.26,<2`), `scipy==1.15.3`, `laspy==2.7.0` |
| Imaging & Configuration | `opencv-python==4.11.0.86`, `matplotlib==3.10.8`, `PyYAML==6.0.3`, `pillow>=10.0` |

### Reference Environment Setup

```bash
conda create -n volt-plan python=3.10.12 -y && conda activate volt-plan
pip install torch==2.2.0 torchvision==0.17.0 --index-url https://download.pytorch.org/whl/cu121

git clone https://github.com/THU-MIG/yoloe.git
(
  cd yoloe &&
  git checkout 40cd606c &&
  pip install -e . -e third_party/ml-mobileclip -e third_party/CLIP
)

# Remaining Python dependencies (`requirements.txt`, including numpy<2, scipy, laspy,
# opencv-python, matplotlib, PyYAML, pillow, timm==0.9.5, tqdm, ftfy, regex)
# will be uploaded with the code release on 1 January 2027.
```

## Planned Code Release (Scheduled: 1 January 2027)

The upcoming release will include the implementation and ablation scripts for the three main stages:

- **Vision–Language Perception**: Prompt-guided YOLOE instance segmentation across nine substation equipment classes (`bushing`, `post_insulator`, `surge_arrester`, `current_transformer`, `voltage_transformer`, `circuit_breaker`, `disconnector`, `power_transformer`, `conservator`), with single-scale and multi-scale WBF post-processing.
- **Multi-View LiDAR Ray-Tracing Localization**: 10 cm voxelized point-cloud ray tracing from calibrated camera poses with depth-layer filtering and multi-view consensus to estimate 3D inspection target records (ITRs).
- **Obstacle-Aware Inspection Planning**: Uncertainty-scaled viewpoint shell generation, co-visibility grouping, composite 2-opt tour optimization, 3D voxel A\* obstacle repair, and continuous point-to-segment clearance validation.

A synthetic smoke test using synthetic LAS data and mock segmentation outputs will be included alongside the core pipeline.

## Data and Scope Notice

Field substation datasets (images, camera poses, LiDAR point clouds, annotations, and trained checkpoints) are restricted and will not be distributed in this repository. Third-party dependencies—including [YOLOE](https://github.com/THU-MIG/yoloe), [Ultralytics](https://github.com/ultralytics/ultralytics), [MobileCLIP](https://github.com/apple/ml-mobileclip), [CLIP](https://github.com/openai/CLIP), and [laspy](https://github.com/laspy/laspy)—remain subject to their respective licenses and terms.

## Citation

If you find this work useful in your research, please cite:

```bibtex
@article{wang2027voltplan,
  author  = {Wang, Zhiye and Chen, Chi and Jin, Ang and Wu, Shaolong and Yan, Zhengfei and Xu, Yuhang and Xu, Miaozhong},
  title   = {{VOLT-Plan}: Vision--Language Segmentation and Obstacle-Aware Multi-View {LiDAR} Ray-Tracing Planner for {UAV} Power Substation Inspection},
  journal = {Remote Sensing},
  year    = {2027},
  note    = {Accepted; in proofing}
}
```
