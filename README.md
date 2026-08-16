# 🫀 Explainable AI Healthcare Prediction

An **Explainable AI (XAI) healthcare application** built with **Python and Streamlit** that predicts heart disease risk using multiple Machine Learning models and provides understandable, patient-level explanations using **SHAP (SHapley Additive exPlanations)**.

The project combines machine learning prediction with explainability to help users understand **why a model predicts a particular level of heart disease risk**.

---

## 🚀 Features

### 🤖 Multi-Model Prediction

The application supports multiple Machine Learning algorithms:

* XGBoost
* Random Forest
* Gradient Boosting
* Logistic Regression

### 🔍 Explainable AI with SHAP

SHAP is used to explain individual predictions by showing how each feature contributes to the predicted result.

* 🟢 Negative SHAP value → Feature contributes toward lower predicted risk
* 🔴 Positive SHAP value → Feature contributes toward higher predicted risk
* 📊 Larger SHAP magnitude → Stronger influence on the prediction

### 📊 Interactive Dashboard

The Streamlit dashboard provides:

* Real-time heart disease risk prediction
* Risk probability visualization
* Patient-level SHAP explanations
* Interactive SHAP bar charts
* Model performance comparison

### 📈 Model Analytics

Compare the performance of different ML models using:

* Accuracy
* ROC-AUC
* Prediction performance

### 📋 Dataset Explorer

Explore the dataset through:

* Feature distributions
* Correlation analysis
* Raw patient data
* Target distribution

---

## 📂 Project Structure

```text
xai_healthcare/
│
├── app.py
├── requirements.txt
├── README.md
│
├── data/
│   ├── generate_dataset.py
│   └── heart_disease_dataset.csv
│
└── utils/
    └── model_utils.py
```

### File Description

| File                        | Description                                                   |
| --------------------------- | ------------------------------------------------------------- |
| `app.py`                    | Main Streamlit application                                    |
| `requirements.txt`          | Required Python dependencies                                  |
| `README.md`                 | Project documentation                                         |
| `generate_dataset.py`       | Generates the synthetic healthcare dataset                    |
| `heart_disease_dataset.csv` | Dataset containing 1,000 patient records                      |
| `model_utils.py`            | Model training, prediction, preprocessing, and SHAP utilities |

---

## 🧬 Features Used

The application uses the following patient features:

| Feature           | Description                               |
| ----------------- | ----------------------------------------- |
| Age               | Patient age between 20–80 years           |
| Gender            | Male / Female                             |
| Blood Pressure    | Systolic blood pressure in mmHg           |
| Cholesterol       | Normal / Above Normal / Well Above Normal |
| BMI               | Body Mass Index                           |
| Glucose Level     | Normal / Above Normal / Well Above Normal |
| Smoking           | Yes / No                                  |
| Alcohol Intake    | Yes / No                                  |
| Physical Activity | Yes / No                                  |

### Target Variable

```text
heart_disease

0 → No heart disease
1 → Heart disease
```

---

## 🧠 Machine Learning Models

### 1. XGBoost

A powerful gradient-boosting algorithm that builds an ensemble of decision trees sequentially.

### 2. Random Forest

An ensemble learning algorithm that combines multiple decision trees to improve prediction performance and reduce overfitting.

### 3. Gradient Boosting

Builds models sequentially, where each new model attempts to improve the errors made by previous models.

### 4. Logistic Regression

A simple and interpretable classification algorithm used as a baseline model.

---

## 🔬 How Explainable AI Works

The project uses **SHAP (SHapley Additive exPlanations)** to interpret machine learning predictions.

Instead of only showing:

> "High Risk"

the application can provide information about **which patient features influenced the prediction**.

For example:

```text
Blood Pressure      ↑ Risk
Cholesterol         ↑ Risk
Smoking             ↑ Risk
Physical Activity   ↓ Risk
```

This makes the prediction easier to understand compared with a traditional black-box ML model.

### SHAP Interpretation

* **Positive SHAP value:** pushes the prediction toward higher risk
* **Negative SHAP value:** pushes the prediction toward lower risk
* **Absolute SHAP value:** indicates the strength of the feature's contribution

> Note: SHAP explanations describe how the trained model arrived at its prediction. They do not prove that a feature medically caused the outcome.

---

## 📊 Model Performance

Typical performance on the included synthetic dataset:

| Model               | Accuracy | ROC-AUC |
| ------------------- | -------: | ------: |
| XGBoost             |     ~89% |   ~0.93 |
| Random Forest       |     ~87% |   ~0.91 |
| Gradient Boosting   |     ~88% |   ~0.92 |
| Logistic Regression |     ~82% |   ~0.87 |

**Note:** Actual performance may vary depending on the dataset generation process, train/test split, preprocessing, and model parameters.

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/xai-healthcare.git
cd xai-healthcare
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Generate the Dataset

The project includes a synthetic dataset. If you need to regenerate it:

```bash
python data/generate_dataset.py
```

### 4. Run the Streamlit Application

```bash
streamlit run app.py
```

The application will open in your browser.

---

## 📦 Requirements

The project uses Python libraries including:

```text
streamlit
pandas
numpy
scikit-learn
xgboost
shap
matplotlib
seaborn
```

Install all dependencies using:

```bash
pip install -r requirements.txt
```

---

## 🔄 Application Workflow

```text
Patient Input
      ↓
Data Preprocessing
      ↓
Machine Learning Model
      ↓
Heart Disease Risk Prediction
      ↓
Risk Probability
      ↓
SHAP Explanation
      ↓
Feature Contribution Visualization
```

---

## 🔧 Using Your Own Dataset

You can replace the included dataset with your own CSV file.

Your dataset should contain the following feature columns:

```text
Age
Gender
Blood Pressure
Cholesterol
BMI
Glucose Level
Smoking
Alcohol Intake
Physical Activity
```

It must also contain the target column:

```text
heart_disease
```

Where:

```text
0 = No heart disease
1 = Heart disease
```

If your column names are different, update the feature configuration in:

```text
utils/model_utils.py
```

Make sure the preprocessing and encoding logic also matches your dataset.

---

## 🧪 Dataset

The included dataset contains **1,000 synthetic patient records** created for educational and research purposes.

The dataset is **not intended to represent real patients or real-world clinical populations**.

---

## 🛠️ Technologies Used

* **Python**
* **Streamlit**
* **Scikit-learn**
* **XGBoost**
* **SHAP**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**

---

## 🎯 Project Objectives

The main objectives of this project are:

1. Build a machine learning system for heart disease risk prediction.
2. Compare multiple classification algorithms.
3. Provide patient-level explanations using SHAP.
4. Visualize model predictions through an interactive dashboard.
5. Demonstrate how Explainable AI can improve the interpretability of ML systems.
6. Provide an educational example of combining Machine Learning with XAI.

---

## ⚠️ Medical Disclaimer

**This application is intended strictly for educational, research, and demonstration purposes.**

It is **not a medical device, diagnostic system, or substitute for professional medical advice, diagnosis, or treatment**.

The predictions generated by this application should **not be used to make medical decisions**. The models are trained using a synthetic dataset and have not been clinically validated or approved for healthcare use.

If you have concerns about your health or heart disease risk, consult a **qualified healthcare professional**.

---

## 🔮 Future Improvements

Possible future enhancements include:

* Integration with validated real-world datasets
* Additional Machine Learning models
* Advanced SHAP visualizations
* Model calibration and uncertainty estimation
* Hyperparameter optimization
* Cross-validation
* Model monitoring
* Improved accessibility
* Secure deployment
* Integration with clinically validated healthcare systems

---

## 👨‍💻 Author

**Roshan Gaikwad**

Data Science & Big Data Analytics Student

Interested in:

* Data Science
* Artificial Intelligence
* Machine Learning
* Explainable AI
* Big Data Analytics

---

## ⭐ Support

If you find this project useful for learning about **Machine Learning, Healthcare AI, or Explainable AI**, consider giving the repository a ⭐ on GitHub.

---

### 📄 License

This project is intended for educational and research purposes. Add an appropriate open-source license to the repository if you plan to distribute or reuse the project publicly.
