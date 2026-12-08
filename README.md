<div align="center">

# GenComplete: Scan Completion with Generative Shape Priors

[Yu Chi](https://ychgoaround.github.io/)<sup>1</sup>, &nbsp;
[Quan Meng](https://quan-meng.github.io)<sup>1</sup>, &nbsp;
[Jozef Hladký](https://scholar.google.com/citations?user=CDy95WwAAAAJ&hl=en)<sup>2</sup>, &nbsp;
[Angela Dai](https://www.3dunderstanding.org/team.html)<sup>1</sup>, &nbsp;
[Matthias Nießner](https://niessnerlab.org)<sup>1</sup>

<sup>1</sup>Technical University of Munich &nbsp; <sup>2</sup>Huawei Technologies Ltd.

[![Project Page](https://img.shields.io/badge/Project-Page-blue?logo=googlechrome&logoColor=white)](https://ychgoaround.github.io/projects/GenComplete/)
[![arXiv](https://img.shields.io/badge/arXiv-2612.09978-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.09978)

![Teaser](assets/teaser.jpg)

</div>

## ✨ Abstract

We present GenComplete, which uses generative shape priors to complete real-world indoor scans. We condition a pretrained 3D shape generative model on the scan and its occupied, free, and unknown space, so that the completion matches the scanned surfaces and fills in the rest. The completion of the unscanned regions is plausible but may not match the real scene, so we further condition on posed RGB images, which often capture these regions. To improve pixel alignment to the input images, our sub-voxel feature aggregation samples image features at the eight octants of each voxel rather than only at its center. GenComplete predicts the missing geometry on ScanNet++ and ARKitScenes more accurately than methods trained on real scans, although we train it only on synthetic scenes. Compared to the best baseline for each input, it lowers the Chamfer distance by 39% on laser scans, 29% on mobile RGB-D scans, and 34% on feed-forward reconstructions from RGB images.

## 📅 Timeline

✅ Paper release (06.12.2026)  
⬜ Code release (coming soon)

## 📖 Citation

```bibtex
@misc{chi2026gencomplete,
  title         = {{GenComplete}: Scan Completion with Generative Shape Priors},
  author        = {Chi, Yu and Meng, Quan and Hladk{\'y}, Jozef
                   and Dai, Angela and Nie{\ss}ner, Matthias},
  year          = {2026},
  eprint        = {2612.09978},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2612.09978}
}
```
