# Neural Network & Machine Learning Projects

Welcome to the Neural Network and Machine Learning Projects repository! This repository contains end-to-end machine learning pipelines demonstrating both Classification and Regression techniques using real-world datasets.

## 📂 Repository Structure

This project is divided into two primary modules:
- **Classification Model**: Fraudulent Job Posting Detection (Artificial Neural Network)
- **Regression Model**: Student Placement Score Prediction (Linear Regression Pipeline)

---

## 1️⃣ Classification Model: Fraudulent Job Detector

### 📝 Overview
This model is designed to identify and classify fraudulent job postings. Using Natural Language Processing (NLP) and an Artificial Neural Network (ANN), the system analyzes job descriptions and structured features to accurately detect fake listings.

### 📊 Dataset
- **Dataset File**: `fake_job_postings.csv`
- **Description**: Contains thousands of job postings with various attributes, including text descriptions, company profiles, and metadata. The target variable indicates whether a job posting is fraudulent or legitimate.

### 🛠️ Key Features & Pipeline
- **Data Preprocessing**: Handling missing values and encoding categorical data.
- **NLP Text Cleaning**: Tokenization, stop-word removal, and text vectorization of job descriptions.
- **Feature Engineering**: Extracting meaningful features from raw text and structured data.
- **Model Architecture**: Artificial Neural Network (ANN) built using TensorFlow/Keras.
- **Evaluation**: Performance is measured using comprehensive evaluation metrics to handle potential class imbalances.

### 💻 Usage
The complete training and evaluation pipeline is available in the Jupyter Notebook:
`Classification Model/fake_job_detection_ann.ipynb`

---

## 2️⃣ Regression Model: Placement Score Predictor

### 📝 Overview
An end-to-end regression-based machine learning pipeline that predicts a student's placement score (custom "resume score"). This project evaluates academic performance and work experience to estimate the likelihood of campus placement.

### 📊 Dataset
- **Dataset File**: `Placement_Data_Full_Class.csv`
- **Description**: The Campus Placement Dataset contains academic records (high school, degree percentages), work experience, and placement status of students.

### 🛠️ Key Features & Pipeline
- **Custom Target Variable**: Engineered a "resume_score" based on academic and experiential metrics.
- **Data Cleaning & Scaling**: Addressed outliers and scaled continuous features.
- **Categorical Encoding**: Handled categorical variables like degree type and work experience.
- **Model Architecture**: Linear Regression model.
- **Evaluation Metrics**: Evaluated using R-squared (R²), Mean Absolute Error (MAE), and Mean Squared Error (MSE).
- **Deployment Ready**: Exports the trained model and scaler artifacts for seamless deployment.

### 💻 Usage
The complete data processing, training, and prediction pipeline is available in the Jupyter Notebook:
`Regression Model/placement_regression_pipeline.ipynb`

---

## 🚀 Getting Started

### Prerequisites
To run these notebooks locally, you will need Python 3.x and the following core libraries:
- `pandas`, `numpy` (Data manipulation)
- `scikit-learn` (Machine learning & preprocessing)
- `tensorflow` / `keras` (Deep learning for the classification model)
- `matplotlib`, `seaborn` (Data visualization)

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/Dev-hub05/Neural_Network_Project.git
   ```
2. Navigate to the project directory:
   ```bash
   cd Neural_Network_Project
   ```
3. Install the required dependencies:
   ```bash
   pip install -r "Regression Model/requirements.txt"
   ```

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.
