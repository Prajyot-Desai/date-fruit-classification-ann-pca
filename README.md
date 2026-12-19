# Date Fruit Classification using ANN and PCA

## Project Overview

This project focuses on classifying date fruits into seven different varieties using an Artificial Neural Network (ANN). It also explores the application of Principal Component Analysis (PCA) to reduce the dimensionality of the dataset and evaluate its effect on classification performance.

The objective is to compare the performance of the original ANN model with ANN models trained using different numbers of PCA components.

## Dataset

- **Dataset:** Date Fruit Dataset
- **Total Records:** 898
- **Original Features:** 34
- **Target Variable:** Class
- **Number of Classes:** 7

The seven date fruit varieties are:
- BERHI
- DEGLET
- DOKOL
- IRAQI
- ROTANA
- SAFAVI
- SOGAY

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- PyTorch
- Jupyter Notebook

## Methodology

### 1. Data Preprocessing
- Loaded and explored the dataset.
- Separated input features and target labels.
- Encoded the target classes using Label Encoding.
- Split the dataset into 80% training and 20% testing.
- Applied feature scaling using StandardScaler.

### 2. Artificial Neural Network (ANN)

Developed a neural network with:
- Input layer: 34 features
- Hidden layer 1: 64 neurons with ReLU activation
- Hidden layer 2: 64 neurons with ReLU activation
- Output layer: 7 neurons

The model was trained using the Adam optimizer and Cross Entropy Loss.

### 3. Principal Component Analysis (PCA)

PCA was applied to reduce the original 34 features into different component counts:

- 5 Components
- 10 Components
- 15 Components
- 20 Components
- 25 Components
- 30 Components

Separate ANN models were trained using each reduced dataset and their classification accuracies were compared.

## Experimental Results

| Model | Components | Accuracy |
|---|---:|---:|
| Original ANN | 34 | 94.44% |
| ANN + PCA | 30 | 95.56% |
| ANN + PCA | 25 | 95.00% |
| ANN + PCA | 20 | 92.78% |
| ANN + PCA | 15 | 93.89% |
| ANN + PCA | 10 | 92.78% |
| ANN + PCA | 5 | 91.67% |

## Explained Variance Analysis

The cumulative explained variance obtained from PCA:

| Components | Explained Variance |
|------------|--------------------|
| 5          | 86.61%             |
| 10         | 97.07%             |
| 15         | 99.21%             |
| 20         | 99.88%             |
| 25         | 99.996%            |
| 30         | 99.99999%          |

## Conclusion

The experimental results show that PCA can reduce the number of input features while maintaining good classification performance.

Among the tested configurations, ANN with 30 PCA components achieved the highest observed accuracy of 95.56%, compared to 94.44% for the original ANN model.

The results demonstrate how dimensionality reduction can be combined with neural networks for classification tasks.

## Project Files

- `ANN_Classification.ipynb` – Jupyter Notebook containing data preprocessing, ANN implementation, PCA experiments, training, evaluation and visualizations.
- `DateFruit_Dataset.csv` – Dataset used for classification.

## Author

**Prajyot Desai**
