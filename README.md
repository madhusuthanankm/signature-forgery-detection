# Signature Forgery Detection

A machine learning system that automatically classifies handwritten signatures as **Genuine** or **Forged** using image processing and gradient boosting techniques.

---

## Overview

Signature forgery is a serious threat in banking, legal documentation, and identity verification. Traditional manual verification methods are time-consuming, inconsistent, and prone to human error. This project presents an automated machine learning approach to detect forged signatures efficiently and reliably.

---

## How It Works

1. **Load Data** — Genuine and forged signature images are loaded from separate folders
2. **Preprocess Images** — Each image is resized to 128×128, converted to grayscale, and cleaned using a median filter to remove noise
3. **Extract Features** — Local Binary Patterns (LBP) capture the texture details of each signature stroke
4. **Reduce Dimensions** — PCA reduces the feature size while keeping the most useful information
5. **Balance Classes** — Tomek Links undersampling ensures the model isn't biased toward one class
6. **Train Model** — An XGBoost classifier is trained to tell apart genuine and forged signatures
7. **Predict** — Upload any signature image and the system outputs **Genuine** or **Forged**

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| OpenCV | Image loading and preprocessing |
| scikit-image | LBP feature extraction |
| scikit-learn | PCA, normalization, train-test split |
| imbalanced-learn | Tomek Links resampling |
| XGBoost | Classification model |
| Matplotlib & Seaborn | Visualization and confusion matrix |

---

## Project Structure

```
signature-forgery-detection/
│
├── SignForg.ipynb        # Main notebook (Google Colab)
├── README.md             # Project documentation
```

---

## 🚀 How to Run

1. Open **SignForg.ipynb** in [Google Colab](https://colab.research.google.com)
2. Mount your Google Drive:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```
3. Place your dataset in the following structure:
   ```
   signatures/
   ├── full_org/    ← genuine signature images
   └── full_forg/   ← forged signature images
   ```
4. Run all cells from top to bottom
5. Use the `predict_and_display()` function at the end to test your own signature images

---

## Dataset

This project uses a publicly available offline signature dataset containing:
- `full_org/` — genuine signature samples
- `full_forg/` — forged signature samples

> You can find similar datasets on [Kaggle](https://www.kaggle.com) by searching **"signature forgery dataset"**.

---

## Future Scope

- Integration of **CNN / Siamese Networks** for deeper feature learning directly from raw images
- **Generative Adversarial Networks (GANs)** to generate synthetic signatures for better training
- **Multi-modal biometric fusion** combining signatures with fingerprint or facial recognition
- **Real-time web deployment** for use in banking and e-governance systems
- **Adaptive models** that evolve with a user's signature changes over time

---

## Author

**Madhusuthanan K M**  
[GitHub Profile](https://github.com/madhusuthanankm)

---

## License

This project is open source and available under the [MIT License](LICENSE).
