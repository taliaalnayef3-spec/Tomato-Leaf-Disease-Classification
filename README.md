# Tomato Leaf Disease Classification Using Transfer Learning

## Project Overview

This project applies deep learning and transfer learning to classify tomato leaf images into three categories:

- Healthy.
- Early Blight
- Late Blight

The objective is to support early identification of tomato leaf diseases using image classification. MobileNetV2 is used as a pretrained model, and the performance of the baseline model is compared with the fine-tuned model.

## Course Information

- Course: ECE 5703 – Image Processing and Pattern Recognition
- Project 11: Image Classification for a Local Problem

## Team Members

- Dania Yasser
- Nour Ahmed Shafie
- Talia Hussien
- Amr Khaled

## Dataset

The PlantVillage dataset was used for training and evaluating the models. After removing 14 duplicate images, the final dataset contained 4,486 images.

| Class | Number of Images |
|---|---:|
| Healthy | 1,585 |
| Early Blight | 1,000 |
| Late Blight | 1,901 |
| Total | 4,486 |

The dataset was divided using stratified sampling.

| Dataset Split | Percentage | Images |
|---|---:|---:|
| Training | 70% | 3,140 |
| Validation | 15% | 673 |
| Testing | 15% | 673 |

- [Original PlantVillage Dataset](https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset)
- [Prepared Project Dataset](https://drive.google.com/file/d/1xlKBNJyvaR9evk6PF7YCWbz9pAicnHm0/view)

## Methodology

1. Dataset collection and exploration.
2. Data cleaning and duplicate removal.
3. Stratified dataset splitting.
4. Image resizing to 224 × 224 pixels.
5. Image preprocessing and data augmentation.
6. Baseline model training using pretrained MobileNetV2.
7. Fine-tuning the final layers of the pretrained model.
8. Model evaluation and performance comparison.
9. Misclassification analysis.
10. Interactive image classification using Gradio.

## Results

| Metric | Baseline Model | Fine-Tuned Model |
|---|---:|---:|
| Test Accuracy | 95.25% | 97.18% |
| Macro Precision | 94.37% | 97.01% |
| Macro Recall | 94.76% | 96.41% |
| Macro F1-Score | 94.55% | 96.69% |
| Test Loss | 0.1378 | 0.0801 |
| Incorrect Predictions | 32 | 19 |

Fine-tuning improved test accuracy by 1.93 percentage points and reduced incorrect predictions from 32 to 19.

![Model Comparison](results/model_comparison.png)

### Confusion Matrices

**Baseline Model**

![Baseline Confusion Matrix](results/baseline_confusion_matrix.png)

**Fine-Tuned Model**

![Fine-Tuned Confusion Matrix](results/fine_tuned_confusion_matrix.png)

## Graphical User Interface

An interactive prediction interface was developed using Gradio. Users can upload a tomato leaf image and obtain the predicted class along with the probability of each disease category.

The interface uses the saved fine-tuned MobileNetV2 model.

## Technologies Used

- Python
- TensorFlow and Keras
- MobileNetV2
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Seaborn
- Gradio
- Google Colab

## Repository Contents

- `Image12thproject.ipynb` — Complete project implementation.
- `models/` — Saved baseline and fine-tuned models.
- `results/` — Evaluation metrics, learning curves, confusion matrices and error analysis.
- `requirements.txt` — Required Python libraries.
- `README.md` — Project documentation.

## How to Run

1. Open the project notebook using Google Colab.
2. Download the prepared dataset and saved models.
3. Configure the dataset and model paths in the notebook.
4. Install the required dependencies.
5. Run the relevant notebook sections.

The saved fine-tuned model can be used for prediction without retraining.

[Open Project Notebook in Google Colab](https://colab.research.google.com/drive/1QHU8KxsU-gPKv4K647MoJMCri7TpAX86)

## Limitations

- The model is limited to three tomato leaf categories.
- Most dataset images were collected under controlled conditions.
- Performance may vary under different lighting conditions and complex backgrounds.
- Further testing on real-world agricultural images is needed.

## Conclusion

The project demonstrates the effectiveness of transfer learning and fine-tuning for tomato leaf disease classification. The fine-tuned MobileNetV2 model achieved a test accuracy of 97.18%, outperforming the baseline model across the reported evaluation metrics.

The Gradio interface provides a simple way to use the trained model for image classification.

## References

- PlantVillage Dataset.
- Sandler et al., MobileNetV2: Inverted Residuals and Linear Bottlenecks, 2018.
- TensorFlow and Keras Documentation.
- ECE 5703 Course Materials.
