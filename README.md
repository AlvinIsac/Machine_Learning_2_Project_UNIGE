# 🐾 Animal Image Classification using Machine Learning

<div align="center">

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0+-orange.svg)
![Status](https://img.shields.io/badge/status-complete-success.svg)
![University](https://img.shields.io/badge/University-UNIGE-red.svg)

**A comprehensive machine learning project implementing SVM and KNN algorithms for multi-class animal image classification**

[About](#-about) • [Features](#-key-features) • [Algorithms](#-algorithms) • [Dataset](#-dataset) • [Installation](#-installation) • [Results](#-results)

</div>

---

## 📋 About

This project, completed as part of my **Master's Degree in Machine Learning at UNIGE (University of Genoa)**, demonstrates the application of classical machine learning algorithms to solve real-world image classification problems. The implementation focuses on comparing the performance of **Support Vector Machines (SVM)** and **K-Nearest Neighbors (KNN)** for classifying images across 10 distinct animal categories.

## ✨ Key Features

- 🎯 **Multi-Class Classification** - 10 animal categories with balanced data handling
- 🔧 **Hyperparameter Optimization** - GridSearchCV for optimal model performance
- 🖼️ **Advanced Preprocessing** - Grayscale conversion, image resizing, and normalization
- 📊 **Comprehensive Analysis** - Detailed classification reports and accuracy metrics
- 🧪 **Multiple Experiments** - Comparative study of SVM and KNN performance
- 📈 **Visualizations** - ROC curves, confusion matrices, and performance plots

## 🎯 Algorithms Implemented

### Support Vector Machine (SVM)
- RBF and linear kernel implementations
- Grid search for hyperparameter tuning (C, gamma)
- ROC curve analysis for multi-class classification
- Cross-validation for robust performance estimation

### K-Nearest Neighbors (KNN)
- Custom centroid-based classification
- Distance metric optimization
- Efficient nearest neighbor search
- K-value optimization experiments

## 📊 Dataset

### Animals-10 Dataset
A curated collection of animal images across **10 distinct classes**:

| Class | Class | Class | Class | Class |
|-------|-------|-------|-------|-------|
| 🦋 Butterfly | 🐱 Cat | 🐔 Chicken | 🐄 Cow | 🐕 Dog |
| 🐘 Elephant | 🐴 Horse | 🐑 Sheep | 🕷️ Spider | 🐿️ Squirrel |

**Dataset Details:**
- Source: [Kaggle Animals-10 Dataset](https://www.kaggle.com/datasets/alessiocorrado99/animals10)
- Total Images: ~25,000+ images
- Format: JPG/PNG
- Preprocessing: Resized to 100x100 pixels, converted to grayscale

> **Note:** 
> - `animals10classes.zip` is included in this repository
> - `raw-img.zip` is too large for GitHub. Download it from [Kaggle](https://www.kaggle.com/datasets/alessiocorrado99/animals10) or use kagglehub (see Installation)
> - Extract both zip files before running the notebooks

## 🛠️ Technologies & Libraries

```python
numpy          # Numerical computing
pandas         # Data manipulation
scikit-learn   # Machine learning algorithms
scikit-image   # Image processing
matplotlib     # Data visualization
kagglehub      # Dataset download
```

## 📓 Project Structure

```
Machine_Learning_2/
│
├── ML_2.ipynb              # Main SVM implementation & experiments
├── Svm.ipynb               # Advanced SVM variations & ROC analysis
├── KNN.ipynb               # KNN algorithm implementation
├── animals10classes.zip    # Included: Full dataset (10 classes)
├── raw-img/                # Download separately: Raw image dataset
└── README.md               # Project documentation
```

## 🚀 Installation

```bash
# Clone the repository
git clone https://github.com/AlvinIsac/Machine_Learning_2_Project_UNIGE.git
cd Machine_Learning_2_Project_UNIGE

# Extract the included dataset
unzip animals10classes.zip

# Download and extract raw-img dataset (choose one method):

# Method 1: Using kagglehub (automatic)
pip install kagglehub
python -c "import kagglehub; path = kagglehub.dataset_download('alessiocorrado99/animals10'); print(path)"

# Method 2: Manual download from Kaggle
# Download from https://www.kaggle.com/datasets/alessiocorrado99/animals10
# Then extract: unzip raw-img.zip

# Install required dependencies
pip install numpy pandas scikit-learn scikit-image matplotlib
```

## 💻 Usage

```python
# Open Jupyter Notebook
jupyter notebook

# Run notebooks in order:
# 1. ML_2.ipynb - For SVM implementation
# 2. KNN.ipynb - For KNN implementation
# 3. Svm.ipynb - For SVM experiments
```

## 📈 Results

The project successfully demonstrates:

✅ **High Accuracy** - Achieved competitive classification accuracy using classical ML algorithms  
✅ **Model Comparison** - Detailed performance analysis between SVM and KNN  
✅ **Scalability** - Efficient processing of large image datasets  
✅ **Reproducibility** - Well-documented code with clear explanations  

### Performance Metrics
- Comprehensive classification reports with precision, recall, and F1-scores
- Confusion matrices for detailed error analysis
- ROC curves for multi-class classification evaluation
- Cross-validation scores for model reliability

## 🎓 Learning Outcomes

- Hands-on experience with classical ML algorithms
- Image preprocessing and feature extraction techniques
- Hyperparameter tuning and model optimization
- Performance evaluation and metrics interpretation
- Real-world dataset handling and preparation

<!-- ## 📝 License

This project is licensed under the MIT License - feel free to use it for educational purposes.

## 🤝 Contributing

Suggestions and improvements are welcome! Feel free to open an issue or submit a pull request. -->

---

<div align="center">

**Master's Degree Project in Machine Learning - UNIGE**

🎓 University of Genoa (UNIGE)

Made with ❤️ and lots of ☕

*If you found this project helpful, please consider giving it a ⭐*

</div>
