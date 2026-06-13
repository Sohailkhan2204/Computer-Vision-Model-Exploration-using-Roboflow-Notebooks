🤖 Computer Vision Notebooks — Study Fork
### *Sohail Khan · NIT Jamshedpur · Production Engineering (3rd Year)*

> A hands-on exploration of state-of-the-art Computer Vision models and workflows using [Roboflow Notebooks](https://github.com/roboflow/notebooks) as the primary learning resource. This fork documents my personal experiments, learnings, and extended implementations across detection, segmentation, tracking, and vision-language models.

---

## 🧑‍💻 About Me

| | |
|---|---|
| **Name** | Sohail Khan |
| **Institute** | National Institute of Technology, Jamshedpur |
| **Branch** | Production Engineering (B.Tech) |
| **Year** | 3rd Year (entering) |
| **Portfolio** | [sohailkhan.netlify.app](https://sohailkhan.netlify.app) *(retro/cinematic aesthetic)* |
| **Interests** | Computer Vision · Generative AI · AI-assisted content creation |

---

## 📖 What Is This Repository?

[`roboflow/notebooks`](https://github.com/roboflow/notebooks) is an open-source collection of **Jupyter Notebooks** covering the hottest Computer Vision models and techniques. It covers:

- **Object Detection** — YOLOv5 → YOLO11, RF-DETR, YOLOv8, YOLOv10
- **Image Segmentation** — SAM (Segment Anything Model), SAM 2, SAM 3, SegFormer
- **Classification** — ResNet, Vision Transformer (ViT), OpenAI CLIP
- **Object Tracking** — ByteTRACK, BotSort with YOLOv8
- **Pose Estimation** — YOLOv8 Pose
- **Vision-Language Models** — Florence-2, PaliGemma 2, Qwen2.5-VL, Qwen3-VL
- **Practical CV Skills** — vehicle speed estimation, polygon zone counting, OCR, data extraction

> ⭐ 8.3k stars · 🍴 1.3k forks — one of the most active open CV learning repositories

---

## 🗂️ My Study Structure

```
notebooks/
├── detection/          # YOLO variants, RF-DETR object detection experiments
├── segmentation/       # SAM, SAM 2 — zero-shot segmentation walkthroughs
├── classification/     # ResNet, ViT, CLIP-based classification
├── tracking/           # ByteTRACK vehicle & person tracking pipelines
├── vlm/                # Vision-Language Model experiments (Florence-2, Qwen)
├── skills/             # Speed estimation, zone counting, OCR workflows
└── notes/              # Personal annotations and experiment logs
```

---

## 🚀 Models Explored

| Model | Task | Framework | Key Result |
|---|---|---|---|
| **YOLOv8** | Object Detection | PyTorch / Ultralytics | ~50+ mAP on COCO |
| **YOLO11** | Detection + Segmentation | Ultralytics | SOTA speed-accuracy tradeoff |
| **SAM / SAM 2** | Zero-shot Segmentation | PyTorch | Prompt-based mask generation |
| **RF-DETR** | Real-time Detection | PyTorch | Transformer-based, Apache 2.0 |
| **Florence-2** | Vision-Language | PyTorch | Captioning + OCR + grounding |
| **ByteTRACK** | Multi-object Tracking | Python | Vehicle counting in polygon zones |
| **Qwen2.5-VL** | VLM | PyTorch | Structured data extraction from images |

---

## 🛠️ Tech Stack

**Frameworks:** PyTorch · Ultralytics  
**Libraries:** Roboflow · supervision · OpenCV · Hugging Face Transformers · scikit-learn  
**Platforms:** Google Colab · Kaggle Notebooks · Amazon SageMaker Studio Lab  
**Data:** COCO Dataset (25 GB / 1.5M images) · Roboflow Universe custom datasets  

---

## ⚡ Quick Start

```bash
# Clone this fork
git clone https://github.com/<your-username>/notebooks.git
cd notebooks

# Set up virtual environment
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install notebook
jupyter notebook
```

Or run any notebook directly in **Google Colab** (zero setup):

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/roboflow/notebooks/blob/main/)

---

## 📊 Key Datasets Used

| Dataset | Size | Task |
|---|---|---|
| COCO 2017 | ~25 GB / 1.5M images | Detection, Segmentation |
| Roboflow Universe (custom) | Varies | Domain-specific detection |
| Rock-Paper-Scissors | Small | Classification |
| Kaggle Open Images | Large | Multi-label detection |

---

## 📝 Personal Learnings & Extensions

### 🔍 Experiment Log

- **YOLOv8 on Custom Dataset** — Fine-tuned on a custom Roboflow dataset; achieved ~78% mAP@0.5 after 50 epochs on Colab T4.
- **SAM Zero-shot Segmentation** — Explored point-prompt and box-prompt modes for generating masks without any training data.
- **ByteTRACK Vehicle Tracking** — Implemented polygon-zone counting for traffic analysis using `supervision` library.
- **Florence-2 OCR** — Used for structured text extraction from documents and scene images.

### 💡 Key Insights
1. `supervision` library dramatically simplifies annotation, zone logic, and tracking pipelines.
2. YOLOv8's modular API (detect / segment / pose / classify) in one package is extremely developer-friendly.
3. SAM's zero-shot capability is surprisingly powerful even for domain-shifted images.
4. Running notebooks on Kaggle (free P100 GPU) is often faster than Colab's T4 for large models.

---

## 🔗 Resources

- 📦 [Original Roboflow Notebooks Repo](https://github.com/roboflow/notebooks)
- 📚 [Roboflow Blog](https://blog.roboflow.com)
- 🎥 [Roboflow YouTube Channel](https://youtube.com/@Roboflow)
- 🌐 [Roboflow Universe (datasets)](https://universe.roboflow.com)
- 📖 [supervision docs](https://supervision.roboflow.com)

---

## 📜 License

Original notebooks are © Roboflow under their respective licenses.  
Personal extensions and notes in this fork are under MIT License.

---

*Made with curiosity by Sohail Khan · [Portfolio](https://sohailkhan.netlify.app)*
