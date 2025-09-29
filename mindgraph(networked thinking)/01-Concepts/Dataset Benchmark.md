
### 1. **Early era (1990s–2000s): small datasets for recognition

- **MNIST (1998)**: 70k handwritten digits (0–9).  
    👉 A “toy” problem used by Yann LeCun’s LeNet to show CNNs actually worked.
- **CIFAR-10/100 (2009)**: 32×32 natural images, small-scale classification with more diversity.
- **Caltech-101 (2004), Caltech-256 (2007)**: internet images, few thousand samples, diverse but limited.

🔑 **Limitation**: only simple classification → couldn’t test recognition in complex scenes with multiple objects.

---
### 2. **ImageNet era (2009–2012)**

- **ImageNet (2009)**: ~14M images, 20k classes, built from the _WordNet hierarchy_.
- [[(ILSVRC) - ImageNet Large Scale Visual Recognition Challenge]] (2010 - 2017): annual challenge using ~1.2M images, 1k classes.
- **AlexNet (2012)**: won ILSVRC with deep CNN, GPU training, dropout → marked the “deep learning revolution.”

🔑 **Impact**: first **large-scale benchmark**, requiring models to learn from massive datasets, kicking off the CNN race (VGG, GoogLeNet, ResNet...).

---
### 3. **Benchmarks for Object Detection**

- **PASCAL VOC (2005–2012)**: first dataset with **bounding boxes** + segmentation. VOC 2007 became the gold standard at the time.
- **MS COCO (2014)**: ~330k images, 80 object classes, with bbox + segmentation + keypoints.  
    👉 Much harder than ImageNet: multiple objects per image, occlusions, small-scale objects.
- **Open Images (2016, Google)**: millions of images with bbox + hierarchical labels, much more diverse.
    

🔑 **Impact**: enabled **object detection/instance segmentation** research → foundation for R-CNN, Faster R-CNN, SSD, YOLO.

---

### 4. **Beyond detection: Segmentation, Tracking, Action**

- **Cityscapes (2016)**: pixel-level segmentation for urban street scenes (cars, pedestrians, lane markings).
- **KITTI (2012)**: detection, tracking, depth → self-driving research.
- **ADE20K (2017)**: semantic segmentation, 150 classes → benchmark for Scene Parsing Challenge.
- **AVA (2017)**: action recognition dataset in videos.
    
🔑 **Impact**: expanded vision tasks from classification/detection to **scene understanding, 3D perception, temporal reasoning**.

---
### 5. **Transformer & foundation model era (2020+)**

- **ImageNet**: saturated (>90% accuracy), no longer discriminative among top models.
- **JFT-300M (Google, internal)**: massive web-scale dataset, used to pretrain Vision Transformer (ViT).

- **LAION-400M/5B (2021–2022)**: large-scale open dataset scraped from the web, used for CLIP, DALL·E, diffusion models.
- **SA-1B (2023, Meta)**: 1 billion segmentation masks for **Segment Anything Model (SAM)**.
    

🔑 **Impact**: datasets are no longer just **benchmarks**, but **foundation corpora** for large-scale pretraining (similar to GPT/LLaMA in NLP).