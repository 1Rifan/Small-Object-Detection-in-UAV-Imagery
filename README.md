# Detecting Small Objects with Faster R-CNN ResNet50-FPN + SAHI

Object detection is one of the fundamental tasks in computer vision, but detecting small objects can be particularly challenging in aerial datasets such as VisDrone. This project trains and evaluates **Faster R-CNN ResNet50-FPN** from Torchvision, then uses **SAHI (Slicing Aided Hyper Inference)** to improve small-object detection, comparing standard full-image inference with sliced inference.

---

## ⚙️ Technologies Used

- Python
- PyTorch / Torchvision
- FiftyOne
- SAHI (Slicing Aided Hyper Inference)
- Hugging Face Hub
- Pillow (PIL)
- Matplotlib
- Pandas
- tqdm

---

## 🧪 Features

### 1. Dataset Loading and Preparation
- Loading the VisDrone2019-DET dataset via FiftyOne's Hugging Face Hub integration
- Mapping and filtering labels (`pedestrians`/`people` → `person`, `van` → `car`)
- Train/validation split with fallback to a fixed-seed random split

### 2. Model Training
- Faster R-CNN ResNet50-FPN initialized from COCO-pretrained weights
- Custom classification head for VisDrone target classes
- Smaller anchor sizes tuned for small-object detection
- Optional backbone freezing and mixed-precision training
- Training loss tracking and visualization

### 3. Standard Inference
- Full-image inference using the fine-tuned Faster R-CNN model
- Prediction visualization with bounding boxes and class labels

### 4. SAHI Sliced Inference
- Slicing Aided Hyper Inference for improved small-object detection
- Multiple slicing configurations (varying slice size and overlap ratio)
- Support for external image uploads and predictions

### 5. Evaluation
- Full-image evaluation across all object sizes using FiftyOne's `evaluate_detections()`
- Dedicated small-object evaluation (boxes smaller than 32×32 absolute pixels)
- Side-by-side comparison of base model vs. SAHI configurations
- Summary results table (precision, recall, and related metrics)

---

## ▶️ How to Run

1. Install dependencies:

```bash
pip install fiftyone huggingface_hub sahi tqdm matplotlib pandas pillow torch torchvision
```

2. Open and run `FasterRCNN_ResNet50_FPN_SAHI_VisDrone.ipynb` in Jupyter or Google Colab.
3. Run the cells in order: dataset loading → label mapping → training → standard inference → SAHI inference → evaluation.

---

## 📚 Additional Resources

- [FiftyOne Documentation](https://docs.voxel51.com/)
- [FiftyOne Hugging Face Hub Integration](https://docs.voxel51.com/integrations/huggingface.html)
- [SAHI GitHub Repository](https://github.com/obss/sahi)
- [Torchvision Faster R-CNN Documentation](https://pytorch.org/vision/stable/models/faster_rcnn.html)
- [VisDrone Dataset](https://github.com/VisDrone/VisDrone-Dataset)
