# ChickenVerse: An open large-scale dataset for Chicken detection, segmentation, and behavior recognition

[![Download Dataset](https://img.shields.io/badge/Download-Dataset-blue?logoColor=white)](https://zenodo.org/records/20672799)
[![Read Paper](https://img.shields.io/badge/Read-Paper-orange)](https://doi.org/10.1016/j.compag.2026.112771)


**ChickenVerse** is a large-scale, openly released dataset for computer vision in broiler welfare monitoring. It covers imagery and video from five poultry farms and comprises two complementary datasets, **ChickenDet** and **ChickenAct**, each with an evaluation protocol that measures transfer to unseen farms.

> Published in *Computers and Electronics in Agriculture*, volume 259 (March 2027), article 112771. Read the [published paper](https://doi.org/10.1016/j.compag.2026.112771) and see the [citation](#citation) below.

The data are released on Zenodo ([10.5281/zenodo.20672799](https://doi.org/10.5281/zenodo.20672799)); all counts in this README and in the paper refer to that release.

---

## Farms

The five farms are identified as in Table 2 of the paper. ChickenAct clip file names carry a **release prefix** that differs from the paper's farm ID; the mapping is given below and in [`stats/action_recognition/farm_id_mapping.csv`](stats/action_recognition/farm_id_mapping.csv).

| Paper farm | Farm | Period | ChickenAct file prefix | ChickenAct clips |
|:-----------|:-----|:-------|:----------------------:|-----------------:|
| F01 | Research pens, JARTU, University of Tennessee (TN, USA) | 2021; 2023 | F05 | 3,204 |
| F02 | Commercial broiler research farm (AR, USA) | 2022 | F01 | 2,848 |
| F03 | Commercial broiler breeder farm (TN, USA) | 2023 to 2024 | F02 | 2,924 |
| F04 | Commercial broiler house near Cleveland (TN, USA) | n/s | F03 | 3,092 |
| F05 | Research pens, JARTU, University of Tennessee (TN, USA) | 2024 and 2025 | F04 | 3,182 |
| | | | **Total** | **15,250** |

n/s: not specified in the source.

---

## ChickenDet

ChickenDet is a COCO-format dataset for **object detection** and **instance segmentation**. It contains **6,539 images** with **153,764 annotated bird instances**. Every instance carries a bounding box, and 153,763 also carry a mutually consistent pixel-level mask (one training annotation has a degenerate polygon). Frames were sampled from overhead and oblique-view recordings at five-minute intervals to maximize visual diversity, and annotations were produced with CVAT using SAM 2–assisted mask labeling. The dataset is partitioned by source farm: the training set spans multiple farms and camera geometries, the validation set comes from the JARTU research pens (farms F05 and F01), and the test set is a fully held-out commercial broiler house (farm F04), making test scores a measure of cross-farm transfer.

![ChickenDet](ChickenDet.png)

| Split     | Images    | Instances   | Mean inst./img |
|:----------|----------:|------------:|---------------:|
| Train     |     5,222 |     116,329 |           22.3 |
| Val       |     1,067 |      24,815 |           23.3 |
| Test      |       250 |      12,620 |           50.5 |
| **Total** | **6,539** | **153,764** |       **23.5** |

Benchmarks: [`code/object_detection.ipynb`](code/object_detection.ipynb) and [`code/instance_segmentation.ipynb`](code/instance_segmentation.ipynb); results in [`stats/object_detection/`](stats/object_detection) and [`stats/instance_segmentation/`](stats/instance_segmentation).

---

## ChickenAct

ChickenAct is a video classification dataset for **broiler behavior recognition**. It contains **15,250 short single-bird video clips** spanning **15 welfare-relevant behavior classes**. Clips were generated automatically via a detect-track-crop pipeline built on a ChickenDet-finetuned RT-DETRv2 detector and a Norfair tracker, then manually labeled through a lightweight annotation interface. Each clip is stored as an MP4 file at the source frame rate, in one folder per class; the folder `pooping` holds the class reported as *defecation* in the paper.


https://github.com/user-attachments/assets/01ddf09b-962c-4c3e-a70c-004564f02543


Clip counts per farm and class (Table 7 of the paper) are in [`farm_class_counts.csv`](stats/action_recognition/farm_class_counts.csv), and per-clip records (class, release prefix, paper farm, frame count, random-split assignment) in [`dataset_stats_per_clip.csv`](stats/action_recognition/dataset_stats_per_clip.csv). All statistics files index farms by paper farm ID and also list the release prefix.

### Evaluation protocol: leave-one-farm-out (LOFO)

ChickenAct is evaluated by five-fold cross-validation over its five farms: each farm is held out in turn as the test set and models are trained on the other four. Because consecutive sliding windows of a recording overlap, a clip-level random split would place near-duplicate footage in both training and test; holding out whole farms prevents this. The fold of a clip is given by the prefix of its file name (see [Farms](#farms)). Within each fold, 15% of the training clips (stratified by class, seed 42) are held back only to monitor training; they are not used for early stopping or model selection.

| Held-out farm (paper) | File prefix | Train | Monitor | Test |
|:----------------------|:-----------:|------:|--------:|-----:|
| F01 | F05 | 10,239 | 1,807 | 3,204 |
| F02 | F01 | 10,541 | 1,861 | 2,848 |
| F03 | F02 | 10,477 | 1,849 | 2,924 |
| F04 | F03 | 10,334 | 1,824 | 3,092 |
| F05 | F04 | 10,257 | 1,811 | 3,182 |

Report macro-F1 over the 15 classes on the pooled out-of-farm predictions (every clip predicted once, by the model that did not see its farm), together with the per-fold mean and standard deviation.

### In-distribution reference: clip-level random split

The "Random split (reference)" columns of Table 11 come from a stratified 70/15/15 clip-level random split (seed 42). Its test clips share recordings with training clips, so its scores overstate performance on a new farm and serve only as a reference. The exact assignment of every clip is in [`stats/action_recognition/random_split/split_assignment.csv`](stats/action_recognition/random_split/split_assignment.csv).

| Split     | Clips      | Classes |
|:----------|-----------:|--------:|
| Train     |     10,674 |      15 |
| Val       |      2,288 |      15 |
| Test      |      2,288 |      15 |
| **Total** | **15,250** |  **15** |

*Correction:* earlier versions of this README listed 11,278 / 1,829 / 2,143 clips for this split; those numbers were incorrect. The split used in the paper is the one above.

### Baselines (Table 11)

| Model | LOFO top-1 | LOFO macro-F1 | LOFO per-fold macro-F1 | Random-split top-1 | Random-split macro-F1 |
|:------|-----------:|--------------:|-----------------------:|-------------------:|----------------------:|
| V-JEPA 2 (ViT-L) | 73.2 | 70.2 | 65.9 ± 8.3 | 89.8 | 88.7 |
| TimeSformer (K400) | 60.1 | 54.8 | 51.1 ± 14.0 | 88.8 | 86.6 |
| VideoMAE-base | 58.8 | 53.7 | 50.3 ± 10.2 | 86.1 | 84.3 |
| ResNet-18 + LSTM | 37.0 | 30.8 | 27.2 ± 8.0 | 77.8 | 71.9 |

Five further models were evaluated on the random split only; see [`random_split/benchmark_results.csv`](stats/action_recognition/random_split/benchmark_results.csv).

---

## Reproducing the experiments

**1. Setup** (Python 3.12, NVIDIA GPU with CUDA):

```bash
git clone https://github.com/amirivojdan/ChickenVerse.git && cd ChickenVerse
pip install -r code/requirements.txt
# download ChickenDet.zip and ChickenAct.zip from Zenodo into datasets/
unzip datasets/ChickenDet.zip -d datasets/ChickenDet
unzip datasets/ChickenAct.zip -d datasets/ChickenAct
```

**2. Run** the notebook for each experiment from the `code/` folder, in Jupyter or with papermill (`cd code && papermill <notebook> <notebook>`):

| Notebook | Reproduces | Results |
|:---------|:-----------|:--------|
| [`object_detection.ipynb`](code/object_detection.ipynb) | Detection baselines (Table 9) | `stats/object_detection/` |
| [`instance_segmentation.ipynb`](code/instance_segmentation.ipynb) | Instance-segmentation baselines (Table 10) | `stats/instance_segmentation/` |
| [`action_recognition_lofo.ipynb`](code/action_recognition_lofo.ipynb) | Behavior classification, leave-one-farm-out (Table 11, LOFO columns) | `stats/action_recognition/lofo_*.csv` |
| [`action_recognition_random_split.ipynb`](code/action_recognition_random_split.ipynb) | Behavior classification, random split (Table 11, reference columns) | `stats/action_recognition/random_split/` |

Figures are written to the matching folders under `figures/`. The LOFO notebook trains 4 models × 5 folds (about 6.6 h per V-JEPA 2 fold on one NVIDIA DGX Spark); it resumes interrupted runs, and `papermill action_recognition_lofo.ipynb /tmp/smoke.ipynb -p smoke_test True` runs every step on a few clips as a quick check.

**3. Check without retraining.** The per-fold predictions of the reported LOFO runs are included, so the pooled scores in Table 11 can be recomputed from the repository root:

```python
import glob
import pandas as pd
from sklearn.metrics import accuracy_score, f1_score

for model in ['vjepa2', 'timesformer', 'videomae-base', 'resnet18-lstm']:
    p = pd.concat(pd.read_csv(f) for f in glob.glob(f'stats/action_recognition/lofo/{model}/*/predictions.csv'))
    print(model, round(100 * accuracy_score(p.true, p.pred), 1), round(100 * f1_score(p.true, p.pred, average='macro'), 1))
```

---

## License

This dataset is licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/).

You are free to share and adapt the data for non-commercial purposes, provided you give appropriate credit and distribute any derivatives under the same license.

---

## Citation

If you use ChickenVerse in your research, please cite the published paper:

Amirivojdan, A., Nasiri, A., Badgujar, C. M., Zhao, Y., Hawkins, S., & Gan, H. (2027). ChickenVerse: An open large-scale dataset for Chicken detection, segmentation, and behavior recognition. *Computers and Electronics in Agriculture, 259*, 112771. [https://doi.org/10.1016/j.compag.2026.112771](https://doi.org/10.1016/j.compag.2026.112771)

```bibtex
@article{amirivojdan2027chickenverse,
  title = {{ChickenVerse}: An open large-scale dataset for {Chicken} detection, segmentation, and behavior recognition},
  author = {Amirivojdan, Ahmad and Nasiri, Amin and Badgujar, Chetan M. and Zhao, Yang and Hawkins, Shawn and Gan, Hao},
  journal = {Computers and Electronics in Agriculture},
  volume = {259},
  pages = {112771},
  year = {2027},
  doi = {10.1016/j.compag.2026.112771},
  url = {https://doi.org/10.1016/j.compag.2026.112771}
}
```
