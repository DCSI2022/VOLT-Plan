# VOLT-Plan

Vision–Language Segmentation and Obstacle-Aware Multi-View LiDAR Ray-Tracing Planner for UAV Power Substation Inspection

Zhiye Wang, Chi Chen, Ang Jin, Shaolong Wu, Zhengfei Yan, Yuhang Xu and Miaozhong Xu

> **Code Release Status:** This manuscript is currently under review. The standalone offline research implementation (training, inference, localization, planning, ablation scripts, and synthetic smoke test) will be publicly released in this repository upon paper acceptance / publication.

## Overview

**VOLT-Plan** is an offline research framework for UAV power substation inspection. It converts text-prompted equipment masks into 3D inspection targets using calibrated multi-view imagery and a registered LiDAR point cloud, then selects viewpoints, groups co-visible targets, and constructs an obstacle-aware closed inspection route. Planned routes are offline candidate polylines and are not intended for direct upload to an aircraft.

## Planned Code Release

Upon publication, this repository will include the implementation and ablation scripts for the three main stages:

- **Vision–Language Perception**: Prompt-guided YOLOE instance segmentation across nine substation equipment classes (`bushing`, `post_insulator`, `surge_arrester`, `current_transformer`, `voltage_transformer`, `circuit_breaker`, `disconnector`, `power_transformer`, `conservator`), with single-scale and multi-scale WBF post-processing.
- **Multi-View LiDAR Ray-Tracing Localization**: 10 cm voxelized point-cloud ray tracing from calibrated camera poses with depth-layer filtering and multi-view consensus to estimate 3D inspection target records (ITRs).
- **Obstacle-Aware Inspection Planning**: Uncertainty-scaled viewpoint shell generation, co-visibility grouping, composite 2-opt tour optimization, 3D voxel A\* obstacle repair, and continuous point-to-segment clearance validation.

A synthetic smoke test using synthetic LAS data and mock segmentation outputs will be included alongside the core pipeline.

## Data and Scope Notice

Field substation datasets (images, camera poses, LiDAR point clouds, annotations, and trained checkpoints) are restricted and will not be distributed in this repository. Third-party dependencies—including [YOLOE](https://github.com/THU-MIG/yoloe), [Ultralytics](https://github.com/ultralytics/ultralytics), [MobileCLIP](https://github.com/apple/ml-mobileclip), [CLIP](https://github.com/openai/CLIP), and [laspy](https://github.com/laspy/laspy)—remain subject to their respective licenses and terms.

## Citation

If you find this work useful in your research, please cite:

```bibtex
@article{wang2026voltplan,
  author  = {Wang, Zhiye and Chen, Chi and Jin, Ang and Wu, Shaolong and Yan, Zhengfei and Xu, Yuhang and Xu, Miaozhong},
  title   = {{VOLT-Plan}: Vision--Language Segmentation and Obstacle-Aware Multi-View {LiDAR} Ray-Tracing Planner for {UAV} Power Substation Inspection},
  journal = {Remote Sensing},
  year    = {2026},
  note    = {Manuscript under review}
}
```
