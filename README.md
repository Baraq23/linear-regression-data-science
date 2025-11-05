# Linear Regression Learning Project

A hands-on exploration of linear regression concepts and implementations as part of my journey learning AI and data science.

## 🎯 Project Overview

This project contains a series of Jupyter notebooks that progressively build understanding of linear regression, from basic scikit-learn usage to implementing gradient descent from scratch. Each notebook focuses on different aspects of machine learning fundamentals.

## 🛠 Installation & Setup

### Prerequisites
- Python 3.7+
- Jupyter Notebook or JupyterLab

### Required Libraries
```bash
pip install numpy pandas matplotlib scikit-learn
```

### Alternative Installation (if using conda)
```bash
conda install numpy pandas matplotlib scikit-learn jupyter
```

## 📚 Notebook Descriptions

### 1. Notebook_01.ipynb - Scikit-learn Estimator
**Topics Covered:**
- Introduction to scikit-learn's LinearRegression
- Basic model fitting and prediction
- Understanding model coefficients and intercepts
- R² score evaluation

**Key Learning:** How to use pre-built ML tools effectively.

### 2. Notebook_02.ipynb - Linear Regression in 1D
**Topics Covered:**
- Synthetic data generation with `make_regression`
- Impact of noise on model performance
- Mean Squared Error (MSE) calculation
- Data visualization with matplotlib
- Comparing models with different noise levels

**Key Learning:** Understanding how noise affects model accuracy and the importance of data quality.

### 3. Notebook_03.ipynb - Train Test Split
**Topics Covered:**
- Data splitting concepts
- Using `train_test_split` from scikit-learn
- Understanding the importance of data separation
- Proper evaluation methodology

**Key Learning:** Why we need separate training and testing datasets to avoid overfitting.

### 4. Notebook_04.ipynb - Forecast Diabetes Progression
**Topics Covered:**
- Real-world dataset analysis (diabetes dataset)
- Multi-feature linear regression
- Model interpretation and equation building
- Training vs testing performance comparison
- Feature coefficient analysis

**Key Learning:** Applying linear regression to real medical data and interpreting results.

### 5. Notebook_05.ipynb - Gradient Descent
**Topics Covered:**
- Implementing gradient descent from scratch
- Understanding the optimization landscape
- MSE cost function visualization
- Manual parameter optimization
- Comparing custom implementation with scikit-learn

**Key Learning:** The mathematical foundations behind how linear regression actually works.

## 🚀 How to Run

1. Clone this repository:
```bash
git clone https://github.com/Baraq23/linear-regression-data-science.git
cd linear-regression
```

2. Install dependencies:
```bash
pip install -r requirements.txt  # or use the pip install command above
```

3. Start Jupyter:
```bash
jupyter notebook
```

4. Open and run the notebooks in order (01 through 05)

## 📈 What I Learned

### Technical Skills
- **Scikit-learn fundamentals**: Model fitting, prediction, and evaluation
- **Data visualization**: Creating informative plots with matplotlib
- **Mathematical concepts**: Understanding MSE, gradients, and optimization
- **Data preprocessing**: Train-test splits and data handling
- **Algorithm implementation**: Building gradient descent from scratch

### Key Concepts
- **Linear regression mechanics**: How the algorithm finds the best-fit line
- **Model evaluation**: Using MSE and R² to assess performance
- **Overfitting prevention**: Why train-test splits are crucial
- **Feature interpretation**: Understanding what model coefficients mean
- **Optimization theory**: How gradient descent minimizes cost functions

## 🔄 Next Steps

- Implement regularization techniques (Ridge, Lasso)
- Explore polynomial regression
- Study cross-validation methods
- Work with larger, more complex datasets
- Experiment with different optimization algorithms

## 📊 Dataset Sources

- **Synthetic data**: Generated using scikit-learn's `make_regression`
- **Diabetes dataset**: Built-in scikit-learn dataset for real-world application

## 🤝 Contributing

This is a personal learning project, but feedback and suggestions are welcome! Feel free to open issues or submit pull requests.

## 📝 Notes

Each notebook is designed to be self-contained but builds upon concepts from previous notebooks. It's recommended to work through them sequentially for the best learning experience.

---

*This project is part of my data science learning journey. Each notebook represents a step toward understanding machine learning fundamentals.*
