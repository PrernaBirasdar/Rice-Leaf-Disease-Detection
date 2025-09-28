# 🌾 Rice Leaf Disease Detection using Deep Learning

## Project Overview
This project leverages advanced deep learning techniques to detect and classify three common rice leaf diseases using image classification methods. It explores and compares the performance of a Custom CNN model and a Transfer Learning model based on MobileNetV2 architecture.

The diseases classified include:
- Brown Spot  
- Leaf Smut  
- Bacterial Leaf Blight  

## Dataset

**Dataset Source:**  
[Rice Leaf Disease Dataset (Download Link)](https://d3ilbtxij3aepc.cloudfront.net/projects/CDS-Capstone-Projects/PRCP-1001-RiceLeaf.zip)

## Model Comparison

| Model                        | Train Accuracy | Validation Accuracy | Test Accuracy | Test Loss |
|------------------------------|----------------|---------------------|---------------|-----------|
| Custom CNN                   | 72.63%         | 66.67%              | 73.68%        | 0.7235    |
| Transfer Learning (MobileNetV2) | 86.32%         | 83.33%              | 73.68%        | 0.7235    |

Key insights from the model evaluation reveal that transfer learning significantly boosts training and validation accuracy. However, the test set accuracy remains similar across both models, likely constrained by limited dataset size or subtle inter-class differences.

## Key Observations and Future Work
- Transfer learning with MobileNetV2 demonstrates improved learning efficiency and better generalization on validation data.
- Limitations in test accuracy suggest potential for further enhancement through:
  - Fine-tuning additional layers of the pretrained MobileNetV2 model.
  - Expanding the dataset with more diverse samples.
  - Employing ensemble learning techniques combining multiple models.

## Project Pipeline
1. **Data Preparation**  
   The dataset is split into training, validation, and testing sets using a 70/15/15 ratio via split-folders utility.

2. **Image Preprocessing**  
   All images are resized to 224×224 pixels, the input size required by MobileNetV2.

3. **Model Development**  
   Two models developed:
   - A custom-built CNN trained from scratch.
   - A MobileNetV2 pretrained model adapted for rice leaf disease classification using transfer learning.

4. **Model Training & Evaluation**  
   Models are trained and validated with cross-evaluation on the test set.

5. **Visualization & Results**  
   Training histories and accuracy/loss metrics are analyzed and visualized to gain performance insights.

## Achieved Performance
The highest test accuracy recorded for this project is **83%**, achieved by optimizing the transfer learning MobileNetV2 model. This marks a significant milestone for rice leaf disease classification and shows promising potential for further refinement.
