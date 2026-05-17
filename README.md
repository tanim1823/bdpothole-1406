# BDPothole-1406 🇧🇩

[![DOI](https://img.shields.io/badge/DOI-10.17632%2Fktnx66vtmc.1-blue)](https://doi.org/10.17632/ktnx66vtmc.1)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-green)](https://creativecommons.org/licenses/by/4.0/)
[![GitHub release](https://img.shields.io/github/v/release/tanim1823/bdpothole-1406)](https://github.com/tanim1823/bdpothole-1406/releases/tag/v1.0)

Companion repository for the paper:
> **"BDPothole: A Balanced, Annotated Benchmark Dataset for Pothole Detection on Bangladesh Road Networks with Multi-Architecture Evaluation"**
>
> Tanvir Hasan Tanim, Md. Rafiz Khan, Md. Monirul Islam Moni
> Department of Computer Science and Engineering, Khwaja Yunus Ali University, Sirajganj, Bangladesh

---

## 📦 Dataset

| Field | Details |
|---|---|
| Total Images | 1,406 (703 pothole + 703 normal) |
| Annotation Format | YOLO normalized TXT |
| Classes | 1 (`pothole`) |
| Train / Val / Test | 984 / 281 / 141 |
| Collection Sites | Enayetpur, Betil, Gopalpur, Belkuchi, Ullapara (Sirajganj, Bangladesh) |
| Surface Types | Asphalt, Concrete, Laterite/Unpaved |
| License | CC BY 4.0 |
| DOI | [10.17632/ktnx66vtmc.1](https://doi.org/10.17632/ktnx66vtmc.1) |

### Download Dataset
- **Mendeley Data:** https://doi.org/10.17632/ktnx66vtmc.1
- **Roboflow Universe:** https://universe.roboflow.com/bdpothole/bdpothole-1406

---

## 📊 Benchmark Results

All models trained for **30 epochs** on **2× NVIDIA Tesla T4 GPUs** (Kaggle),
image size **640×640**, initialized from COCO pre-trained weights.

| Model | mAP@0.5 | mAP@0.5:0.95 | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|---|
| **YOLOv8s ⭐** | **0.515** | **0.208** | **0.798** | 0.580 | **0.672** | **0.997** |
| YOLOv11s | 0.448 | 0.191 | 0.748 | 0.490 | 0.592 | 0.997 |
| YOLOv8n | 0.444 | 0.186 | 0.772 | 0.497 | 0.605 | 0.978 |
| YOLOv8m | 0.416 | 0.168 | 0.758 | 0.478 | 0.586 | 0.997 |
| RT-DETR-L | 0.137 | 0.067 | 0.174 | 0.325 | 0.227 | 0.952 |

> ⭐ YOLOv8s is the recommended model for deployment.

---

## 🚀 Pre-trained Weights

Download all model weights from [GitHub Releases v1.0](https://github.com/tanim1823/bdpothole-1406/releases/tag/v1.0):

| File | Model | mAP@0.5 |
|---|---|---|
| `best_YOLOv8s.pt` | YOLOv8s ⭐ | 0.515 |
| `best_YOLOv11s.pt` | YOLOv11s | 0.448 |
| `best_YOLOv8n.pt` | YOLOv8n | 0.444 |
| `best_YOLOv8m.pt` | YOLOv8m | 0.416 |
| `best_RTDETR.pt` | RT-DETR-L | 0.137 |

---

## ⚙️ How to Use

### Install
```bash
pip install ultralytics
```

### Run Inference
```python
from ultralytics import YOLO

# Load best model
model = YOLO("best_YOLOv8s.pt")

# Predict on an image
results = model.predict("your_road_image.jpg", conf=0.25)
results[0].show()
```

### Run Evaluation
```python
from ultralytics import YOLO

model = YOLO("best_YOLOv8s.pt")
metrics = model.val(split='test', conf=0.25, iou=0.5)
print(metrics.box.map)   # mAP@0.5
```

---

## 🗂️ Repository Structure

```
bdpothole-1406/
├── README.md
├── requirements.txt
└── releases/
    └── v1.0/              ← Model weights (see Releases tab)
        ├── best_YOLOv8s.pt
        ├── best_YOLOv8n.pt
        ├── best_YOLOv8m.pt
        ├── best_YOLOv11s.pt
        └── best_RTDETR.pt
```

> Model weights are in the [Releases](https://github.com/tanim1823/bdpothole-1406/releases/tag/v1.0) tab.

---

## 🖥️ Training Details

| Parameter | YOLO Models | RT-DETR-L |
|---|---|---|
| Epochs | 30 | 30 |
| Image size | 640 | 640 |
| Batch size | 32 | 8 |
| Optimizer | SGD | AdamW |
| Hardware | 2× Tesla T4 (Kaggle) | 1× Tesla T4 (Kaggle) |
| Framework | Ultralytics 8.4.47 | Ultralytics 8.4.47 |
| Pre-training | COCO | COCO |
| Seed | 42 | 42 |

---

## 📝 Citation

If you use this dataset or weights, please cite both:

**Dataset (Mendeley Data):**
```bibtex
@data{tanim2026dataset,
  author    = {Tanim, Tanvir Hasan and Khan, Md Rafiz and Moni, Md. Monirul Islam},
  title     = {Bangladesh Road Damage Detection Dataset},
  publisher = {Mendeley Data},
  version   = {1},
  year      = {2026},
  doi       = {10.17632/ktnx66vtmc.1},
  url       = {https://doi.org/10.17632/ktnx66vtmc.1}
}
```

**Paper:**
```bibtex
@article{tanim2026bdpothole,
  author = {Tanim, Tanvir Hasan and Khan, Md. Rafiz and Moni, Md. Monirul Islam},
  title  = {BDPothole: A Balanced, Annotated Benchmark Dataset for Pothole Detection
            on Bangladesh Road Networks with Multi-Architecture Evaluation},
  year   = {2026}
}
```

---

## 📄 License

Released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

---

## 👥 Authors

| Name | Email |
|---|---|
| Tanvir Hasan Tanim | tanvirhasantanim1823@gmail.com |
| Md. Rafiz Khan | khanrafiz633@gmail.com |
| Md. Monirul Islam Moni | monirulislammoni72@gmail.com |

Department of Computer Science and Engineering,
Khwaja Yunus Ali University, Sirajganj, Bangladesh
