<div align="center" style="font-family: charter;">

<h1><i>Robo-SGG</i>:</br> Exploiting Layout-Oriented Normalization and Restitution for Robust Scene Graph Generation</h1>

<a href="https://arxiv.org/pdf/2504.12606" target="_blank">
    <img alt="arXiv" src="https://img.shields.io/badge/arXiv-Robo--SGG-red?logo=arxiv" height="20" />
</a>
<a href="https://cvpr.thecvf.com/" target="_blank">
    <img alt="CVPR" src="https://img.shields.io/badge/CVPR-2026-blue?logo=cvpr" height="20" />
</a>

<div>
  <a href="https://scholar.google.com/citations?user=iFz5h28AAAAJ&hl=zh-CN" target="_blank">Changsheng Lv</a>,
  <a href="#" target="_blank">Zijian Fu</a>,
  <a href="https://jueduilingdu.github.io/" target="_blank">Mengshi Qi</a><sup>*</sup>
</div>
<div style="font-size: small; color:rgb(200, 200, 200); margin-top: 4px;">
  State Key Laboratory of Networking and Switching Technology, Beijing University of Posts and Telecommunications, China<br>
  <sup>*</sup> Corresponding Author
</div>

<img src="Fig1.png" width="90%"/>

<p align="justify">
<i>
In real-world scenarios, visual data is rarely "clean." Images often suffer from various corruptions such as noise, blur, and adverse weather, causing significant domain shifts that degrade the performance of Scene Graph Generation (SGG) models. Existing methods struggle to maintain robust structural reasoning under these conditions. 
Can we leverage the inherent stability of global layout information to guide robust scene understanding? 
We introduce <b>Robo-SGG</b>, a plug-and-play framework that enhances SGG robustness by exploiting layout-oriented features. Specifically, we propose a <b>Layout-Oriented Normalization and Restitution Module (NRM)</b> to alleviate domain-specific disturbances and recover structural features, and a <b>Layout-Embedded Encoder (LEE)</b> that adaptively fuses visual and spatial cues via gating mechanisms. Extensive experiments on VG-C and GQA-C benchmarks demonstrate that Robo-SGG achieves state-of-the-art performance, significantly improving robustness against diverse image corruptions with minimal computational overhead.
</i>
</p>

</div>

## Release
- `2026-02-21` : Our paper `Robo-SGG` is accepted by **CVPR 2026**! 🎉
- `Coming Soon` : Code will be released here. Stay tuned!

## Contents

- [Release](#release)
- [Contents](#contents)
- [Results](#results)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Dataset Preparation](#dataset-preparation)
  - [Train and Evaluate](#train-and-evaluate)
- [Acknowledgement](#acknowledgement)
- [Citation](#citation)

## Results

**Evaluation Setups:** We report comparative results between our model and baselines on the **VG-C** and **GQA-C** benchmarks across three tasks: Predicate Classification (PredCls), Scene Graph Classification (SGCls), and Scene Graph Detection (SGDet). The metric is Mean Recall at K (mR@K).

### VG-C Benchmark (mR@50)

| Method | PredCls (Clean → Corrup.) | SGCls (Clean → Corrup.) | SGDet (Clean → Corrup.) |
| :--- | :---: | :---: | :---: |
| MOTIFS [51] | 12.6 | 4.5 | 2.8 |
| MOTIFS + **Ours** | **13.2** (+4.8%) | **4.9** (+8.8%) | **2.9** (+3.6%) |
| VCTree [38] | 12.8 | 5.4 | 2.5 |
| VCTree + **Ours** | **13.6** (+6.3%) | **6.0** (+11.1%) | **2.7** (+8.3%) |
| HiKER [52] | 32.6 | 3.5 | - |
| HiKER + **Ours** | **33.8** (+3.7%) | **3.7** (+5.7%) | - |
| DPL [18] | 24.5 | 7.2 | 4.8 |
| DPL + **Ours** | **24.8** (+1.1%) | **7.8** (+8.3%) | **5.1** (+6.3%) |

<img src="Fig2.png" width="100%"/>
<p align="center"><i>Performance comparison under different corruption severities. Robo-SGG consistently outperforms baselines, with gains increasing as corruption severity rises.</i></p>

## Getting Started

### Dataset Preparation

Our experiments are conducted on **Visual Genome (VG)** and **GQA**, evaluated on their corrupted versions **VG-C** and **GQA-C**.

1. Download the original datasets:
   - [Visual Genome](https://visualgenome.org/)
   - [GQA](https://cs.stanford.edu/people/dorarad/gqa/download.html)
2. Follow the protocol in [HiKER-SGG](https://github.com/ce-zhang/HiKER-SGG) to generate the 20 types of corruptions (Noise, Blur, Weather, Digital, etc.) to create the VG-C and GQA-C benchmarks.
3. Organize the directory structure as follows:
   ```text
   data/
   ├── vg/
   │   ├── images/
   │   └── annotations/
   ├── gqa/
   │   ├── images/
   │   └── annotations/
   └── vg_c/ (corrupted validation/test sets)
   ```

### Prerequisites

- Linux
- Python 3.8+
- NVIDIA GPU + CUDA 11.1+
- PyTorch 1.9.1+
- torchvision 0.10.1+
- Dependencies:
  ```bash
  pip install numpy scipy pillow opencv-python tqdm
  # Additional dependencies may vary based on the baseline SGG model used (e.g., Motifs, VCTree)
  ```

### Train and Evaluate

> **Note:** Since the code is currently being organized for release, the specific training scripts below are placeholders illustrating the intended usage. Detailed commands will be updated in the next release.

Set the environment variables:
```bash
export TORCH_HOME=./work_dirs/
export PYTHONPATH=$PYTHONPATH:"./"
```

#### Train
We support integrating Robo-SGG into various baseline models (e.g., MOTIFS, VCTree, HiKER).

```bash
# Example for training MOTIFS with Robo-SGG on VG
# Script will be available soon
./tools/dist_train.sh configs/robo_sgg_motifs.py 8 --work-dir work_dirs/robo_sgg_motifs
```

#### Evaluate
Evaluate on the corrupted benchmarks (VG-C / GQA-C):

```bash
# Example for evaluation
# Script will be available soon
./tools/dist_test.sh configs/robo_sgg_motifs.py work_dirs/robo_sgg_motifs/latest.pth 8 --eval mR
```

> **Code Status:** 🚧 The full source code, including the NRM and LEE modules implementation and training scripts, is being cleaned up and documented. It will be released shortly. Please check back soon or contact the authors for early access.

## Acknowledgement

Our implementation builds upon several excellent open-source projects. We particularly thank the authors of:
- [Scene-Graph-Benchmark](https://github.com/KaihuaTang/Scene-Graph-Benchmark.pytorch)
- [HiKER-SGG](https://github.com/ce-zhang/HiKER-SGG)
- [DPL](https://github.com/jaehyeongjeon/DPL-SGG)

Their contributions have been invaluable to this work.

## Citation

If you find **Robo-SGG** useful in your research or applications, please consider citing our paper:

```bibtex
@InProceedings{Lv_2026_CVPR,
    author    = {Lv, Changsheng and Fu, Zijian and Qi, Mengshi},
    title     = {Robo-SGG: Exploiting Layout-Oriented Normalization and Restitution Can Improve Robust Scene Graph Generation},
    booktitle = {Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)},
    month     = {June},
    year      = {2026}
}
```

---
<div align="center">
  <p>If you have any questions, feel free to open an issue or contact us directly.</p>
</div>