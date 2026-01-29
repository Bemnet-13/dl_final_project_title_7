# Transport Mode Recognition in the Ethiopian Context

This repository contains the implementation of a Multi-Class Transport Type Recognition system tailored for the Ethiopian environment. This project was developed as part of the curriculum at the School of Information Technology and Engineering, Addis Ababa University.

## 📌 Project Overview
Existing transport recognition models often fail to capture modes unique to developing regions. This study addresses this gap by introducing a custom dataset and deep learning pipeline that includes traditional transport modes like horse-drawn carts (**Gari**) alongside modern vehicles.

### Transport Categories (7 Classes):
*   Airplane
*   Bicycle
*   Bus
*   Car
*   Horse-drawn carts (*Gari*)
*   Motorcycle
*   Train

## 📊 Dataset
*   **Total Images:** 3,507
*   **Source:** Hybrid strategy (Field photography in Addis Ababa + Automated image retrieval).
*   **Organization:** Directory-based labeling.

## 🚀 Model Architectures
We evaluated three different approaches:
1.  **Standard CNN:** A baseline sequential model (75.78% Accuracy).
2.  **ResNet-20:** A deep residual network trained from scratch (64.96% Accuracy).
3.  **ResNet-18 (Transfer Learning):** Pre-trained ImageNet model fine-tuned on $64 \times 64$ localized imagery (**87.75% Accuracy**).

## 🛠️ Requirements
*   Python 3.10+
*   PyTorch
*   Torchvision
*   Matplotlib
*   Seaborn
*   Pillow (PIL)

## 💻 Usage
1.  **Data Preparation:** Ensure your dataset is zipped and follows the directory-per-class structure.
2.  **Training:** Open the `.ipynb` file in Google Colab.
3.  **GPU:** Ensure the runtime is set to **T4 GPU** for optimal performance.
4.  **Run:** Execute the cells in order to unzip data, clean the dataset, train the model, and generate evaluation plots.

## 📈 Results
The fine-tuned ResNet-18 model achieved the highest performance, demonstrating the effectiveness of transfer learning for localized transportation datasets.

| Model | Resolution | Accuracy |
| :--- | :--- | :--- |
| Standard CNN | $32 \times 32$ | 75.78% |
| ResNet-20 | $32 \times 32$ | 64.96% |
| **ResNet-18 (Fine-Tuned)** | **$64 \times 64$** | **87.75%** |

## 👥 Authors
*   **Bemnet Aschalew**
*   **Sifan Fita**
*   **Sura Itana**
*   **Yohannes Solomon**

## 🎓 Acknowledgments
Special thanks to **Dr. Tewodros Alemu Ayall** for his guidance and support throughout this study.